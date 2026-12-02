# Step-by-Step Evaluator Demo Guide — Resource Engine Team 4

This guide walks evaluators through building, launching, and verifying the **Distributed Resource Allocation & Workload Orchestration Engine** on Windows (`MSYS2 / UCRT64 C++17`).

---

## 1. Prerequisites & Recommended Screen Setup

Before starting the demo, ensure the following are ready on the Windows host:

- **Compiler Toolchain:** **MSYS2 UCRT64** (`g++` with C++17 support and `make`).
- **Optional — MySQL 8.3.0 (for durable ACID audit logs):**
  - Running on `127.0.0.1:3306` (user `root`, empty password `""`, database `resource_db`).
  - DLLs (`libmysql.dll`, `libssl-3-x64.dll`, `libcrypto-3-x64.dll`, etc.) are already bundled in `Resource-Engine-Team4/`.
  - *Note:* If MySQL is offline, `master.exe` automatically runs in memory-only mode using a 50-entry circular ring buffer (`gLogRingBuffer`), so all demo steps and the web dashboard continue working without interruption.
- **Optional — Docker Desktop (only for Step 8 `--mode docker`):**
  - Pre-pull the image so container startup isn't delayed by network download:
    ```powershell
    docker pull alpine:3.19
    ```
- **Recommended Windows to Keep Visible During Evaluation:**
  1. **MSYS2 UCRT64 Terminal** (for building and viewing `master.exe` CLI/control-plane logs)
  2. **Browser** opened to `http://localhost:8080`
  3. **Windows Task Manager → Details tab** (sort by *Name* or *Memory* to observe `workload_runner.exe` PIDs and live Working Set RAM)

---

## 2. Step 1 — Clean Build (MSYS2 UCRT64)

Open an **MSYS2 UCRT64** terminal inside the repository and compile all three binaries:

```bash
cd /path/to/MP/Resource-Engine-Team4
make clean && make
```

**Expected output:**
```text
g++ -std=c++17 -O2 -Iinclude src/workload_runner.cpp -o workload_runner.exe
g++ -std=c++17 -O2 -Iinclude src/worker.cpp -o worker.exe -lws2_32
g++ -std=c++17 -O2 -Iinclude src/master.cpp -o master.exe -lws2_32
```

Verify that `workload_runner.exe`, `worker.exe`, and `master.exe` exist in `Resource-Engine-Team4/`.

---

## 3. Step 2 — Optional MySQL Database Preparation

If demonstrating durable MySQL ACID persistence, ensure `resource_db` exists on `127.0.0.1:3306`:

```sql
CREATE DATABASE IF NOT EXISTS resource_db;
```

`master.exe` creates the `allocation_logs` table automatically on startup if it does not exist.

---

## 4. Step 3 — Launch the 3-Node Cluster & Web Dashboard

From `Resource-Engine-Team4/`, run either launch script:

* **Command Prompt / Batch:**
  ```bat
  start_cluster.bat
  ```
* **PowerShell:**
  ```powershell
  .\start_cluster.ps1
  ```

**What happens automatically:**
1. Starts three `worker.exe` daemons listening on loopback TCP ports **`9001`** (Worker 1), **`9002`** (Worker 2), and **`9003`** (Worker 3).
2. Starts `master.exe`, which:
   - Dynamically loads `libmysql.dll` (or enters memory-only ring buffer fallback).
   - Queries live host CPU count, CPU busy % (`GetSystemTimes`), and available physical RAM (`GlobalMemoryStatusEx`).
   - Partitions up to half of available RAM (capped at `4096 MB`) and logical CPUs across the 3 nodes (**25% / 25% / 50%** split).
   - Connects persistent Winsock2 sockets to `127.0.0.1:9001–9003` and launches 3 dispatcher threads (`CONDITION_VARIABLE`-backed).
   - Starts the embedded `cpp-httplib` HTTP server on **`0.0.0.0:8080`**.
3. Opens **`http://localhost:8080`** in the default browser.

**Verify in the `master.exe` console:**
- `[DBMS] Connected to MySQL database 'resource_db'.` *(or `running in memory-only mode`)*
- `[OS TELEMETRY] Logical CPUs: ... | Live CPU Busy: ...% | Physical RAM: ... MB free / ... MB total`
- `[CN] Worker 1 (127.0.0.1:9001) [ONLINE] -> ...`
- `[CN] Worker 2 (127.0.0.1:9002) [ONLINE] -> ...`
- `[CN] Worker 3 (127.0.0.1:9003) [ONLINE] -> ...`
- `[HTTP] Web telemetry server listening on http://0.0.0.0:8080 (serving ./web)`

---

## 5. Step 4 — Demo 1: Live Web Dashboard & Host Telemetry Sampling

In the browser at `http://localhost:8080`:

1. **Point out the Top Control Bar & KPIs:**
   - Status badge (`ONLINE · C++17 WIN32 + WINSOCK2 + MYSQL` or `MEMLOG`).
   - Live host CPU, RAM, and Queue Depth readout (polled every `750ms`).
   - Four KPI cards: **Fragmentation Index ($\Phi$)**, **Stranded RAM / CPU**, **Active Child Processes**, and **Average TCP RTT**.
   - Three topology cards showing hop distances (`0 / 1 / 2 hops` for Node 1, `1 / 0 / 1 hops` for Node 2 Central Hub, `2 / 1 / 0 hops` for Node 3 High-Capacity).
2. **Click `Sample Live Host Load`** (triggers `POST /api/sample`):
   - `master.exe` samples current host CPU busy % and free RAM to synthesize a proportional 5-second workload (`WL 1001`).
   - Watch the assigned node card highlight `RUNNING WL #1001` with a **live Windows Child PID**, then return to `IDLE` and update `Done` and `Avg RTT` when finished.
   - Watch the **Live ACID Audit Log Stream** at the bottom record `DISPATCHED` followed by `COMPLETED` with the worker reply string (`OK|WORKER=...|WL=1001|PID=...|EXEC_MS=...|EXIT=0`).

---

## 6. Step 5 — Demo 2: Real OS Child Process Verification in Task Manager

Demonstrate that workloads are **real isolated Windows processes** allocating physical RAM pages and burning real CPU cores (not `Sleep()` simulations):

1. In the dashboard, click **`+ Submit Single Workload`** and enter values that fit within Node 3's capacity (check Node 3's card for its `totalCpu` / `totalRamMb`):
   - **CPU Threads:** `2` *(or Node 3's max CPU if host has fewer cores)*
   - **RAM (MB):** `512` *(adjust if Node 3 has `< 512 MB`; e.g., `256`)*
   - **Duration (sec):** `10`
   - **Parent Dep ID:** `0`
2. Click **`Queue Workload`** (or run `submit 2 512 0 10` in the `master.exe` CLI).
3. **Immediately inspect the dashboard & Windows Task Manager:**
   - On the dashboard node card, note the displayed **`PID: <child_pid>`** (streamed immediately via `STARTED|WORKER=...|WL=...|PID=<pid>`).
   - Switch to **Windows Task Manager → Details tab** and locate **`workload_runner.exe`** with that exact **PID**:
     - **Memory (Working Set):** ~`512 MB` committed immediately because `workload_runner.cpp` calls `VirtualAlloc(..., MEM_COMMIT | MEM_RESERVE, PAGE_READWRITE)` and writes `0xAA` to every `4096`-byte page.
     - **CPU:** Saturates `2` logical cores executing 4×4 floating-point matrix and trig math loops for `10` seconds.
   - After 10 seconds, `workload_runner.exe` calls `VirtualFree`, exits with code `0`, disappears from Task Manager, and the dashboard logs `COMPLETED`.

---

## 7. Step 6 — Demo 3: Best-Fit Packing, 1-Hop Locality & Fragmentation Telemetry

Demonstrate the scheduling algorithms under heterogeneous load:

1. In the dashboard, click **`Inject Mixed Batch (8 Tasks)`** (sends 8 tasks to `POST /api/workloads` including CPU-heavy, RAM-heavy, small Best-Fit tasks, and 3 IPC-dependent tasks via `dep_index`).
2. **Walk evaluators through the live behavior:**
   - **Priority Queue Ordering:** Tasks with higher composite weight (`reqCpu + reqRamMb / 64`) are prioritized ahead of smaller tasks.
   - **Best-Fit Bin Packing:** Smaller tasks fit tightly into Nodes 1 and 2 (`leftoverScore = (freeCpu - reqCpu) * 64 + (freeRamMb - reqRamMb)`), avoiding unnecessary fragmentation on Node 3.
   - **1-Hop IPC Locality (`ADJACENCY_MATRIX`):** Dependent tasks filter out 2-hop peers (`Node 1 ↔ Node 3` is 2 hops; `Node 2` is 1 hop from both) and favor 0-hop co-location (`leftoverScore -= 1`).
   - **BFD vs. Round-Robin Baseline Panel (FR08–FR10):** Point out the side-by-side comparison card comparing active **Best-Fit Decreasing (BFD + 1-Hop)** against the live **Shadow Round-Robin (FIFO)** baseline across Live & Average Fragmentation ($\Phi$), Peak Stranded RAM, Avg IPC Hop Distance, and Fragmentation Advantage %.
   - **Live Fragmentation ($\Phi$) & Stranded Capacity:** While nodes are occupied or queue items wait, observe the **Fragmentation Index ($\Phi$)** bar and **Stranded RAM / CPU** KPI rise, then settle back once all 8 tasks complete.
3. **Optional — Demonstrate Capacity Rejection & Head-of-Line Unblocking (CLI):**
   In the `master.exe` console, type an oversized task followed immediately by a valid small task:
   ```text
   submit 999 99999
   submit 1 64 0 3
   ```
   - `WL` with `999 CPU / 99999 MB` is immediately popped and logged as **`REJECTED`** (`Exceeds total worker capacity`), while the valid `1 CPU / 64 MB` task runs cleanly without blocking.

---

## 8. Step 7 — Verify REST API & MySQL Audit Logs

### A. REST API Verification (PowerShell or `curl`)
```bash
curl -s http://localhost:8080/api/cluster/state
curl -s http://localhost:8080/api/logs
```
- `/api/cluster/state` returns live host telemetry, all 3 worker node states (`activeWlId`, `activeChildPid`, `completedCount`, `avgRttMs`), `fragmentationIndex`, `strandedCpu`, and `strandedRamMb`.
- `/api/logs` returns the latest 40 audit events as a JSON array (with `X-Log-Source: mysql` or `X-Log-Source: memory`).

### B. MySQL ACID Audit Verification (if MySQL is enabled)
```sql
SELECT log_id, workload_id, dep_workload_id, node_id, req_cpu, req_ram,
       rtt_ms, stage, status, worker_reply, created_at
FROM resource_db.allocation_logs
ORDER BY log_id DESC
LIMIT 20;
```
Point out that every workload records paired `DISPATCHED` (`rtt_ms = 0.000`) and `COMPLETED` (`rtt_ms > 0`, `worker_reply` containing `PID`, `EXEC_MS`, `EXIT=0`) rows committed under `START TRANSACTION` / `COMMIT`.

---

## 9. Step 8 — Optional Demo: Isolated Docker Container Mode (`--mode docker`)

If Docker Desktop is running with `alpine:3.19` pulled:

1. In the `master.exe` console, type `quit` to cleanly shut down the native cluster.
2. Relaunch in Docker mode:
   ```bat
   start_cluster.bat --mode docker
   ```
   *(or `.\start_cluster.ps1 -Mode docker`)*
3. Verify in the minimized worker windows (or logs) that workers report `Real OS daemon (INodeDriver=DOCKER)`.
4. Submit a workload (`submit 1 128 0 8` or via the dashboard).
5. While running, execute `docker ps` in another terminal to show the live `wl-<id>` container constrained by `--cpus=1 --memory=128m`.
6. Once finished, confirm the exact same `OK|WORKER=...|WL=...|PID=...|EXEC_MS=...|EXIT=0` wire response appears in the dashboard log stream.

---

## 10. Step 9 — Clean Shutdown

In the `master.exe` terminal, type:
```text
quit
```

This stops the HTTP server (`svr.stop()`), wakes and joins all dispatcher threads, sends `QUIT\n` over TCP to Workers 1–3, closes sockets and MySQL connections, and exits cleanly (`start_cluster.bat` / `start_cluster.ps1` automatically terminates the worker processes).

---

## Troubleshooting Quick Reference

| Symptom | Cause | Resolution |
| :--- | :--- | :--- |
| `http://localhost:8080` fails to bind or shows old content | Another process is using port `8080`, or `master.exe` wasn't rebuilt | Stop conflicting service on `:8080`; run `make clean && make` |
| Workers show `[OFFLINE]` in `master.exe` | `worker.exe` not running or ports `9001–9003` blocked | Run via `start_cluster.bat` or check `netstat -ano \| findstr 900` |
| `[DBMS] libmysql.dll not loaded` or MySQL skipped | WAMP/MySQL not running or `resource_db` not created | Start MySQL on `:3306` and `CREATE DATABASE resource_db;` (or continue in memory fallback mode) |
| `workload_runner.exe` vanishes too fast in Task Manager | Default duration is `5s` | Submit with `duration_sec = 10` or `15` during Step 5 |
| Docker mode returns `ERR\|...\|EXIT=125` | Docker Desktop stopped or `alpine:3.19` not pulled | Start Docker Desktop and run `docker pull alpine:3.19` |
