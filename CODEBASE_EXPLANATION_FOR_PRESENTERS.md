# Complete Codebase Explanation Guide (For Presenters)

Use this guide to understand and explain **every file, algorithm, and design choice** in `Resource-Engine-Team4`—even if you haven't read C++ code before.

---

## 1. The 30-Second Pitch (Say This First)

> *"We built a **Distributed Resource Allocation & Workload Orchestration Engine** in pure userspace C++17 on Windows. Instead of using fake numbers or `Sleep()` simulations, our Master reads real CPU and RAM from the host laptop, splits capacity across 3 TCP worker daemons (`9001–9003`), schedules tasks using **Priority + Best-Fit bin packing + 1-Hop network locality**, spawns **real isolated Windows child processes** (or Docker containers) that physically consume RAM and CPU visible in Task Manager, logs every state change to **MySQL using ACID transactions**, and displays live metrics—including a **BFD vs. Round-Robin comparison**—on an embedded web dashboard at `http://localhost:8080`."*

---

## 2. Mental Model & File Map (How Everything Connects)

Think of the system like an **Air Traffic Control Tower + 3 Runways + Actual Planes**:

| Component | File | Real-World Analogy | What It Actually Does |
| :--- | :--- | :--- | :--- |
| **Master** | `src/master.cpp` | **Air Traffic Control Tower** | Reads host CPU/RAM, decides *which* worker runs *which* task, talks to MySQL, and runs the web server (`:8080`). |
| **Workers (×3)** | `src/worker.cpp` | **3 Runway Supervisors** (`:9001`, `:9002`, `:9003`) | Listen on TCP ports, accept jobs from Master, launch the workload process/container, and report back the OS PID & execution time. |
| **Workload Runner** | `src/workload_runner.cpp` | **The Actual Plane** | A standalone `.exe` that reserves real physical RAM pages (`VirtualAlloc`) and burns real CPU cores (`CreateThread`) for `N` seconds. |
| **Dashboard** | `web/index.html` | **Live Radar Screen** | Browser UI polling Master every `750ms` to display live KPIs, node bars, child PIDs, BFD vs. Round-Robin comparison, and logs. |
| **Vendored Libraries** | `include/httplib.h`, `include/nlohmann/json.hpp` | **Radio & Translator** | Single-header C++ libraries for the HTTP web server (`cpp-httplib`) and JSON formatting (`nlohmann/json`). |
| **MySQL DLLs** | `libmysql.dll`, `libssl-3-x64.dll`, `libcrypto-3-x64.dll`, etc. | **Database Cable Drivers** | Windows MySQL 8.3.0 client + OpenSSL libraries loaded dynamically at runtime by `master.exe`. |
| **Build & Launch** | `Makefile`, `start_cluster.bat`, `start_cluster.ps1` | **Ignition Switch** | Compiles the 3 `.exe` files (`make`) and starts all 3 workers + master + browser in one click. |

---

## 3. End-to-End Flow: What Happens When You Submit a Task?

Suppose you click **Submit** in the browser for `CPU=2, RAM=512 MB, Duration=10s`:

1. **Browser → Master (`POST /api/workloads`):** `web/index.html` sends JSON to `master.exe` on port `8080`.
2. **Master Queues It (`enqueueWorkloadLocked`):** Master assigns a unique ID (e.g., `WL 1001`), puts it into the priority queue (`pq`) **and** into a shadow Round-Robin simulator (`gRrShadow`) so we can compare both algorithms fairly, then wakes up the 3 worker dispatcher threads (`WakeAllConditionVariable`).
3. **Master Picks the Best Worker (`isBestCandidateForWorkerLocked`):** All 3 worker threads check the queue. Only the **single best-fit idle worker** (e.g., Worker 3 on `:9003`) wins the task.
4. **Master Logs `DISPATCHED` (`logAllocationTxLocked`):** Master deducts `2 CPU` and `512 MB` from Worker 3's free pool and writes a `DISPATCHED` row to MySQL (`START TRANSACTION` → `INSERT` → `COMMIT`) and to the 50-entry in-memory ring buffer.
5. **Master → Worker over TCP:** Master sends:
   `SUBMIT|WL=1001|CPU=2|RAM=512|DUR=10|NOTIFY_START=1\n`
6. **Worker Spawns Real OS Process (`INodeDriver`):** Worker 3 calls `CreateProcessA` to launch:
   `workload_runner.exe --cpu 2 --ram 512 --duration 10`
7. **Live PID Streaming:** As soon as Windows creates the process (say `PID=26936`), Worker immediately sends `STARTED|WORKER=3|WL=1001|PID=26936` back to Master. The web dashboard immediately shows `PID: 26936` on Node 3—and you can find that **exact same PID** in Windows Task Manager!
8. **Real Hardware Footprint (`workload_runner.exe`):** For 10 seconds, `workload_runner.exe` holds 512 MB of committed Working Set RAM and runs 2 threads doing heavy 4×4 matrix + trig math.
9. **Completion & Cleanup:** After 10 seconds, `workload_runner.exe` frees its RAM (`VirtualFree`) and exits `0`. Worker measures elapsed ms and sends `OK|WORKER=3|WL=1001|PID=26936|EXEC_MS=10015.40|EXIT=0`.
10. **Master Restores & Logs `COMPLETED`:** Master adds `2 CPU` and `512 MB` back to Worker 3, commits `COMPLETED` with exact TCP round-trip time (`rtt_ms`) to MySQL, and the dashboard updates within `750ms`.

---

## 4. File-by-File Code Explanation (Easy Mode)

### File A: `src/workload_runner.cpp` (89 lines — "The Physical Workload")
This is the simplest file. Its only job is to **actually consume real CPU and real RAM** on Windows so evaluators can see it in Task Manager.

* **`main()` (lines 66–113):**
  * Reads `--cpu <threads>`, `--ram <mb>`, and `--duration <sec>` from command-line arguments.
  * Calls **`VirtualAlloc(..., MEM_COMMIT | MEM_RESERVE, PAGE_READWRITE)`** to ask Windows for `ramMb * 1024 * 1024` bytes.
  * **Important trick (`pageStride = 4096` loop):** Windows uses *lazy allocation*—if you allocate memory without touching it, Task Manager won't count it as real Working Set RAM! So we loop every 4 KB page (`offset += 4096`) and write `0xAA` to force Windows to commit real physical RAM pages immediately.
  * Spawns `numThreads` Win32 threads (`CreateThread`) running `cpuBurnThreadProc`.
  * Waits for all threads to finish, calls `VirtualFree`, and exits with code `0`.
* **`cpuBurnThreadProc()` (lines 18–58):**
  * Runs a tight loop multiplying 4×4 floating-point matrices plus `std::sin` / `std::cos` (writing to a `volatile double sink` so the C++ `-O2` optimizer cannot delete the loop) until `std::chrono::steady_clock::now() >= deadline`.

---

### File B: `src/worker.cpp` (353 lines — "The Worker Daemon + `INodeDriver`")
You run 3 instances of `worker.exe` (one each on ports `9001`, `9002`, `9003`).

* **Key Pattern — `INodeDriver` (lines 158–204):**
  * `INodeDriver` is an abstract C++ interface with one main method: `execute(const WorkloadSpec& spec)`.
  * **`NativeProcessDriver`** (default): Builds `"workload_runner.exe" --cpu ... --ram ... --duration ...` and runs it directly on Windows.
  * **`DockerContainerDriver`** (`--mode docker`): Builds `docker run --rm --name wl-<id> --cpus=<c> --memory=<m>m alpine:3.19 ...` and runs it inside an isolated container.
  * Both drivers share **`launchAndAwaitProcess()`** (lines 102–156), which calls Win32 `CreateProcessA(..., CREATE_NO_WINDOW)`, streams `STARTED|...|PID=<pid>` immediately while the child is still running, blocks on `WaitForSingleObject(pi.hProcess, INFINITE)`, measures elapsed time, and returns the exit code.
* **TCP Server Loop (`main()`, lines 208–353):**
  * Parses `<port> [workerId]` and `--mode native|docker`.
  * Opens a Winsock2 TCP server bound to `127.0.0.1:<port>`.
  * Handles `PING` → `PONG`, `QUIT` → `BYE`, and `SUBMIT|WL=...|CPU=...|RAM=...|DUR=...|NOTIFY_START=1` → calls `driver->execute(spec)` → sends back `OK|...` or `ERR|...`.

---

### File C: `src/master.cpp` (1,500+ lines — "The Control Plane Brain")
Even though `master.cpp` is the largest file, it is cleanly divided into **7 logical parts**:

#### Part 1: Reading Real Host Hardware (`queryLiveHostTelemetry` & `buildClusterFromRealLaptop`, lines 209–272)
* Calls `GetSystemInfo` to count logical CPUs on your laptop.
* Calls `GlobalMemoryStatusEx` to read total and free physical RAM in MB.
* Calls `GetSystemTimes` twice (`80ms` apart) to calculate true live CPU busy %.
* Partitions **50% of available RAM** (capped at `4096 MB`) and logical CPUs across 3 worker nodes:
  * **Worker 1 (`:9001`):** 25% of CPUs, 25% of pooled RAM
  * **Worker 2 (`:9002`):** 25% of CPUs, 25% of pooled RAM *(Central Hub)*
  * **Worker 3 (`:9003`):** 50% of CPUs, 50% of pooled RAM *(High-Capacity Node)*

#### Part 2: Priority Queue Sorting (`Workload::operator<`, lines 48–58)
* When tasks sit in `std::priority_queue<Workload>`, they aren't processed blind FIFO.
* They are ranked by a **composite resource weight**: `reqCpu + (reqRamMb / 64)` (treating 64 MB of RAM as roughly 1 CPU unit). Heavy tasks are placed ahead of tiny tasks so big tasks don't get starved by small ones.

#### Part 3: Topology-Aware Best-Fit Scheduling (`isBestCandidateForWorkerLocked`, lines 471–545)
This is the core DSA + CN algorithm:
1. **1-Hop Topology Filter (`ADJACENCY_MATRIX`, lines 151–155):**
   ```text
   Node 1 <--(1 hop)--> Node 2 <--(1 hop)--> Node 3
   Node 1 <-----------(2 hops)-------------> Node 3
   ```
   If a workload has a `dep_id` (`ipcDependencyId > 0`), we look up where its parent ran (`placementHistory`) and **exclude** any node more than 1 hop away (`ADJACENCY_MATRIX[parentIdx][i] > 1`). If no 1-hop node has room, a fallback pass (`allowFallback = false`) relaxes the rule so the task never starves.
2. **Best-Fit Bin Packing:**
   Among eligible idle nodes that have enough CPU & RAM, we calculate leftover slack:
   `leftoverScore = (freeCpu - reqCpu) * 64 + (freeRamMb - reqRamMb)`
   The node with the **smallest** leftover slack wins! *(Why? Put small jobs on small nodes so the big 50% node stays free for big jobs.)*
3. **Co-Location Tie-Breaker:**
   If a node is the *exact same node* where the parent ran (0 hops!), we subtract `1` from `leftoverScore` so it wins ties.
4. **Head-of-Line Unblocking (in `workerDispatcherProc`, lines 1070–1090):**
   * If the top task exceeds *even the largest node's total capacity*, it is immediately popped and marked **`REJECTED`** (OOM guard).
   * If the top task simply can't run right now because large nodes are busy, it is temporarily set aside in a `skipped` vector, smaller runnable tasks behind it are dispatched, and the skipped tasks are pushed back into `pq`—preventing queue stall!

#### Part 4: Multithreaded Dispatchers & Locking (`gStateCs`, `gWorkCv`, `workerDispatcherProc`, lines 1019–1189)
* Master spawns **3 background threads**—one per worker node.
* Shared state (`pq`, `cluster`, `placementHistory`, MySQL connection, `gRrShadow`) is protected by a Win32 `CRITICAL_SECTION` (`gStateCs`, wrapped cleanly with RAII `LockGuardCS`).
* Threads sleep efficiently on `SleepConditionVariableCS(&gWorkCv, &gStateCs, 25)` and wake immediately on `WakeAllConditionVariable(&gWorkCv)` when a job arrives.
* **Crucial concurrency optimization:** Before sending data over TCP (`sendAll` / `recvLine`), the thread **releases `gStateCs`**. That way, all 3 workers run child processes in parallel without blocking each other or blocking the web dashboard!

#### Part 5: Live Shadow Round-Robin Baseline (`stepRoundRobinShadowLocked` & `computeClusterMetricsLocked`, lines 649–936)
* Evaluators want proof that **Best-Fit + 1-Hop** is better than naive scheduling.
* Every time a task is submitted, `enqueueWorkloadLocked` *also* puts a copy into `gRrShadow`—a real-time simulated 3-node cluster with identical capacities that places tasks using **pure FIFO Round-Robin** (no priority queue, no Best-Fit slack, no 1-hop locality).
* Both clusters use the exact same `computeClusterMetricsLocked()` function to compute:
  * **Stranded Capacity:** Free CPU/RAM on busy nodes (locked while a job runs) + idle nodes too small for the waiting queue head.
  * **Fragmentation Index ($\Phi \in [0, 1]$):** `0.5 * (ramFrag + cpuFrag)` where `frag = 1 - (largestIdleFreeBlock / totalFree)`. Higher $\Phi$ means free space is chopped up into small unusable pieces across nodes!
  * **Avg IPC Hops:** Average `ADJACENCY_MATRIX` hop distance for dependent tasks.

#### Part 6: Dynamic MySQL ACID Logging + Ring Buffer Fallback (`loadMySqlRuntime`, `logAllocationTxLocked`, lines 298–455)
* Instead of link-time `.lib` issues between MSVC MySQL binaries and MSYS2 `g++`, `master.cpp` loads `libmysql.dll` dynamically using `LoadLibraryA` and `GetProcAddress`.
* Every event (`DISPATCHED`, `COMPLETED`, `REJECTED`, `ERR`) is:
  1. Stored in a 50-entry in-memory circular buffer (`gLogRingBuffer`), **and**
  2. Inserted into MySQL `resource_db.allocation_logs` wrapped inside `START TRANSACTION` → `INSERT` → `COMMIT` (with `ROLLBACK` on SQL error).
* If MySQL isn't running, `gDbReady` stays `false` and everything continues seamlessly using `gLogRingBuffer`.

#### Part 7: Embedded HTTP Server & REST API (`httpServerThreadProc`, lines 1214–1363)
* Runs `cpp-httplib` on `0.0.0.0:8080` in its own Win32 thread:
  * `GET /` → serves `web/index.html`
  * `GET /api/cluster/state` → returns live host metrics, 3 node states, queue depth, $\Phi$, stranded capacity, and the `comparison` object (BFD vs. Round-Robin)
  * `GET /api/logs` → queries latest 40 rows from MySQL (or falls back to `gLogRingBuffer`) and returns JSON array
  * `POST /api/workloads` → validates and queues single or batch workloads (supports `dep_id` and intra-batch `dep_index`), returning HTTP `202 Accepted`
  * `POST /api/sample` → creates a workload sized from current live host CPU/RAM load

---

### File D: `web/index.html` ("The Live Telemetry Dashboard")
A single-file frontend built with HTML5 + Tailwind CSS (CDN) + Vanilla JS. Every `750ms`, `setInterval` calls `pollClusterState()` and `pollLogs()`:
* **Top Bar:** System status badge, live host CPU/RAM/Queue Depth, and 3 buttons (`+ Submit Single Workload`, `Inject Mixed Batch (8 Tasks)`, `Sample Live Host Load`).
* **KPI Cards:** Live $\Phi$, Stranded RAM/CPU, Active Child Processes (with PIDs), and Average TCP RTT.
* **BFD vs. Round-Robin Card:** Side-by-side comparison of Live $\Phi$, Avg $\Phi$ bars, Peak Stranded RAM, Avg IPC Hops, and % fragmentation reduction.
* **3-Node Matrix:** Live CPU & RAM bars, hop distances (`0 / 1 / 2`), active workload ID, and live OS child PID.
* **Live ACID Audit Log Table:** Color-coded `DISPATCHED`, `COMPLETED`, `REJECTED`, `ERR` stream.

---

## 5. Team Boundary Cheat Sheet (If Asked Who Owns What)

| Engine | Domain | Code Modules / Symbols |
| :--- | :--- | :--- |
| **E1** | **DSA & Scheduling** | `Workload::operator<`, `std::priority_queue`, Best-Fit `leftoverScore`, `skipped` head-of-line unblocking, `RoundRobinShadowState` |
| **E2** | **Operating Systems** | `queryLiveHostTelemetry` (`GetSystemTimes`, `GlobalMemoryStatusEx`), `gStateCs` / `gWorkCv`, `INodeDriver`, `CreateProcessA`, `VirtualAlloc` (`0xAA` 4 KB page commit), `CreateThread` |
| **E3** | **Computer Networks** | Winsock2 TCP (`9001–9003`), `SUBMIT`/`STARTED`/`OK`/`ERR` protocol, RTT measurement, `ADJACENCY_MATRIX` 1-hop filtering & co-location |
| **E4** | **DBMS & Web Telemetry** | Dynamic `libmysql.dll` loading, `START TRANSACTION`/`COMMIT`/`ROLLBACK` in `allocation_logs`, `gLogRingBuffer`, `cpp-httplib` `:8080` APIs, `web/index.html` |

---

## 6. Top 12 Evaluator Questions & Ready-to-Speak Answers

1. **Q: Are the CPU and RAM numbers fake or `Sleep()` calls?**
   **A:** *No. Every task spawns a real Windows child process (`workload_runner.exe`) via `CreateProcessA`. It calls `VirtualAlloc` and writes `0xAA` to every 4 KB page so Windows commits real Working Set RAM, and spawns `CreateThread` workers executing floating-point 4×4 matrix loops. You can verify the exact PID in Task Manager.*

2. **Q: Why did you write `0xAA` every `4096` bytes after `VirtualAlloc`?**
   **A:** *Windows uses lazy page allocation—reserving/committing virtual memory alone doesn't map physical RAM until a page is touched. Writing one byte per 4 KB page forces the OS to back every page in the process Working Set immediately.*

3. **Q: Why does `master.cpp` use `LoadLibraryA("libmysql.dll")` instead of `#include <mysql.h>` and `-lmysql`?**
   **A:** *WAMP's `libmysql.dll` is compiled with MSVC, while our project compiles with MSYS2 UCRT64 `g++`. Loading `libmysql.dll` dynamically via `LoadLibraryA` + `GetProcAddress` avoids C++ ABI/import-library mismatches and lets the app gracefully fall back to memory-only mode if MySQL isn't installed.*

4. **Q: What happens if MySQL crashes or isn't running during the demo?**
   **A:** *`gDbReady` stays `false`, and `master.cpp` automatically writes every audit event to a 50-entry circular ring buffer (`gLogRingBuffer`). `/api/logs` falls back to that ring buffer, so the dashboard keeps working.*

5. **Q: Why do you release `gStateCs` before calling `sendAll()` and `recvLine()` in `workerDispatcherProc`?**
   **A:** *Because executing a child process takes 5–10 seconds. If a thread held the global `CRITICAL_SECTION` during TCP I/O, the other 2 workers, the CLI, and the HTTP dashboard would all freeze. Releasing the lock before network I/O lets all 3 workers run concurrently.*

6. **Q: How does the dashboard show the child PID *while* the job is still running?**
   **A:** *When `master.cpp` sends `NOTIFY_START=1`, `worker.cpp` immediately sends a `STARTED|...|PID=<pid>` line right after `CreateProcessA` succeeds—before waiting for `WaitForSingleObject`—so Master updates `activeChildPid` in real time.*

7. **Q: What happens if a huge job (`999 CPU`) is submitted before small jobs?**
   **A:** *Two safeguards handle this: (1) If it exceeds every node's total capacity, `exceedsTotalClusterCapacityLocked` pops and logs it as `REJECTED` immediately. (2) If it fits a node's total capacity but that node is currently busy, head-of-line unblocking temporarily moves it into a `skipped` vector so smaller runnable jobs behind it execute immediately.*

8. **Q: Why does `Workload::operator<` use `reqCpu + (reqRamMb / 64)`?**
   **A:** *It normalizes 2D CPU+RAM demand into one scalar priority key (64 MB RAM ≈ 1 CPU unit) so `std::priority_queue` schedules heavier multi-resource workloads before small ones, avoiding late-stage fragmentation.*

9. **Q: How does your `ADJACENCY_MATRIX` work?**
   **A:** *Node 2 (`:9002`) is the central hub: 1 hop to Node 1 and 1 hop to Node 3, while Node 1 and Node 3 are 2 hops apart. For a workload with `dep_id`, nodes >1 hop from the parent are filtered out, same-node execution gets a `-1` tie-breaker bonus, and `allowFallback = false` prevents starvation if all adjacent nodes are busy.*

10. **Q: How is the Fragmentation Index ($\Phi$) calculated, and how do you compare against Round-Robin?**
    **A:** *For both clusters, `computeClusterMetricsLocked` measures `1 - (largestIdleNodeFree / totalClusterFree)` averaged across CPU and RAM. Our live shadow `RoundRobinShadowState` simulates naive FIFO Round-Robin on identical node capacities in parallel, letting the dashboard show real-time and cumulative $\Phi_{\text{BFD}}$ vs. $\Phi_{\text{RR}}$, peak stranded RAM, and average IPC hops.*

11. **Q: What is `INodeDriver` and how does Docker mode work?**
    **A:** *`INodeDriver` is the abstract execution driver interface in `src/worker.cpp`. By default `NativeProcessDriver` runs `workload_runner.exe`; passing `--mode docker` swaps in `DockerContainerDriver` (`docker run --rm ... alpine:3.19`) without changing a single line of Master or TCP protocol code.*

12. **Q: How do you prevent race conditions between the HTTP server thread, CLI thread, and 3 dispatcher threads?**
    **A:** *All shared cluster state, the priority queue, the Round-Robin shadow state, the ring buffer, and the MySQL connection handle are accessed strictly inside `LockGuardCS(&gStateCs)` (RAII wrapper around Win32 `CRITICAL_SECTION`). Even the `80ms` `Sleep(80)` inside `queryLiveHostTelemetry()` runs **outside** `gStateCs` so web polling never blocks dispatchers.*
