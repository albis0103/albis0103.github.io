

1. 查看附載趨勢：短暫、長期？`update`看 1 / 5 / 15 min 三個值
	- 持續高於 core 數 （`nproc` / `sysctl -n hw.logicalcpu`）表示有任務在排隊
	- $1>5>15$表示負載正在上升，$1<5<15$表示正在下降（高峰已過）
	- load 高包含 **runnable(R)** 與 **uninterruptible sleep (D)** 狀態的任務，不一定 cpu 不夠，可能 I/O 卡住
2. 查看 cpu 各項任務佔比 `top`

|           | 表示                                            | 偏高時問題                                              |
| --------- | --------------------------------------------- | -------------------------------------------------- |
| `us`      | user space<br>應用程式                            | 業務計算、死迴圈、GC<br>用 `pidstat` / `perf`找熱點process      |
| `sy`      | kernel space<br>(system call, context switch) | 大量 system call, lock contention, thread 切換         |
| `wa`      | waiting disk I / O                            | disk 瓶頸，<br>用 `iostat -x`(%util、%await)、`iotop` 確認 |
| `si`/`hi` | 軟中斷、硬中斷<br>（網路封包）                             | 網路流量大或封包量大<br>看 `/proc/softirqs`、`mpstat -P ALL`   |
3. 確認是 cpu 競爭 or I/O block `vmstat 1`確認 `r` or `b` 
- `r`: runnable process 數，持續大於 core 數代表 cpu 不足
- `b`：blocked 在 I/O 的 process 數，配合 `wa`判斷
- 若 r 長期小於 core 數，瓶頸不在 CPU 數量，而在 I/O、鎖、單執行緒或外部依賴，加 core 無效。
4. 負載高但業務指標沒變
常見原因：
- **批次/排程任務**：cron、備份、日誌壓縮、資料匯出。用 `ps aux --sort=-%cpu`、`crontab -l`、對照負載上升的時間點。
- **系統層背景工作**：kswapd（記憶體不足導致 swap/回收）、`jbd2`（檔案系統 journal）、updatedb、logrotate。
- **記憶體壓力**：`free -m`、`vmstat` 的 si/so（這裡是 swap in/out，與 top 的 si 不同，注意區分）。
- **D state 行程堆積**：NFS 或儲存後端變慢，`ps -eo stat,pid,cmd | awk '$1 ~ /D/'`。
- **外部依賴變慢**：DB、下游服務延遲導致執行緒堆積，業務量不變但處理時間拉長。
### 判斷流程
1. `uptime` 看趨勢與 core 比。
2. `top`/`mpstat` 看 us/sy/wa/si 哪項高。
3. `vmstat 1` 確認 r（CPU 競爭）或 b（I/O 阻塞）。
4. 依分類往下查：`pidstat`（行程）、`iostat -x`（磁碟）、`sar -n DEV`（網路）、`perf top`（熱點函式）。
5. 對照時間點找變更：排程、部署、流量。
#### Example 1: CPU 真的不夠
```bash
$ nproc
4
$ update
load average: 9.2, 8.7, 6.1
$ top
%Cpu(s): 88.0 us, 7.0 sy, 0.0 wa, 0.5 si
$ vmstat 1
 r  b  ...  us sy id wa
 9  0  ...  88  7  5  0
```

- load 9.2 對 4 core，約 2.3 倍；1 > 5 > 15，負載仍在上升。
- us 88%、wa 0，r = 9 遠大於 4，表示有 9 個任務搶 4 個 core。
- 結論：CPU-bound。用 `pidstat 1` 找出吃 CPU 的行程（例如某 Java 服務），再用 `perf top` 或 profiler 找熱點。**此時加 core 有效。**

#### Example 2: load 高但 CPU idle(wa 高，b大)
```bash
$ nproc
8
$ uptime
load average: 12.0, 11.5, 10.8
$ top
%Cpu(s): 5.0 us, 3.0 sy, 0.0 ni, 20.0 id, 72.0 wa
$ vmstat 1
 r  b  ...  us sy id wa
 1  14 ...   5  3 20 72
 $ iostat -x 1
 Device  r/s  w/s  await  %util
 sda     20   900  180    100
```
- load 12 > 8 core，但 us 只有 5%，wa 高達 72%。
- r = 1（沒人搶 CPU），b = 14（14 個行程卡在 I/O），這些 D state 行程被算進 load。
- `iostat` 顯示 %util 100%、await 180ms，磁碟已飽和。
- 結論：I/O 瓶頸。查 `iotop` 找誰在大量寫入（可能是備份、日誌暴增、資料庫 checkpoint）。**加 core 完全無效**，需優化 I/O 或換更快的儲存。

#### Example 3: 業務量沒變，負載卻上升（批次任務）
監控顯示 QPS 與昨天相同，但每天凌晨 2:00 load 從 1 飆到 6
```bash
$ crontab -l
0 2 * * * /opt/scripts/backup.sh
$ ps aux --sort=-%cpu | head
/backup/db_dump.sql
root 8124 40.0 ... mysqldump ...
```
- 時間點與 cron 排程吻合，行程為 `mysqldump` 與 `gzip -9`。
- 結論：備份任務造成的暫時性負載，非業務異常。
- 處理：以 `nice`/`ionice` 降低優先級、改用 `gzip -1` 或 `pigz` 壓縮、把備份移到從庫，或錯開尖峰時段。