### Iptables
ptables 本身是 user space 的設定工具，實際比對與處理封包的是核心的 netfilter。結構分三層：
- **Table**：依功能分類 table，每個 tables 是一個 chain，例如 `filter`（放行或丟棄）、`nat`（位址與埠轉換）、`mangle`（修改封包欄位）、`raw`（在 connection tracking 之前處理）
- **Chain**：以 linked list 紀錄 rule，即 `PREROUTING`、`INPUT`、`FORWARD`、`OUTPUT`、`POSTROUTING`
- **Rule**：由比對條件與 target 組成（`ACCEPT`、`DROP`、`DNAT`、`SNAT`，或跳到自訂 chain）
```
table (nat)
 ├─ chain PREROUTING : rule → rule → rule
 ├─ chain OUTPUT     : rule → rule
 └─ chain 自訂       : rule → rule
```
規則在 chain 內**依序比對**，最壞情況的成本是 $O(n)$。`nat` table 只處理連線的第一個封包，後續封包沿用 conntrack 紀錄。

##### Example: DNAT Rule
指定 `nat` table 在 `OUTPUT` chain 新增將目標 IP為 `10.96.0.10:80` 的封包 DNAT 成 `10.244.1.5` 的 Rule
```bash
# 新增 DNAT rule
iptables -t nat -A OUTPUT -p tcp -d 10.96.0.10 -dport 80 -j DNAT --to-destination 10.244.1.5:8000
# 查看
iptables -t nat -L OUTPUT -n
# 刪除第一條
iptables -t nat -D OUTPUT 1
```

```
Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination         
DNAT       tcp  --  0.0.0.0/0            10.96.0.10           tcp dpt:80 to:10.244.1.5:8000
```

### IPVS (IP Virtual Server)
IPVS 是 LVS (Linux Virtual Server) 的 kernel 元件，定義一個 Virtual Server (`VIP:Port`)把連線分配給多個 real server
- 查找用 hash table $O(1)$ 
- 排程演算法：`rr`, `wrr`, `lc` (least connection), `wlc`,  `sh`(source hashing)..
- 轉送：NAT, DR (Direct Routing), TUN (IP tunneling)
##### Example: DNAT Rule
指定 `nat` table 在 `OUTPUT` chain 新增將目標 IP為 `10.96.0.10:80` 的封包 DNAT 成 `10.244.1.5` 的 Rule
##### Example: DNAT Rule
新增 tcp virtual server `10.96.0.10:80` 用 rr 演算法，在新增 real server，NAT 模式轉送
```bash
# 新增 vritual server
ipvsadm -A -t 10.96.0.10:80 -s rr
# 掛上 real server，用 NAT
ipvsadm -a -t 10.96.0.10:80 -r 10.244.1.5:8080 -m
# 查看 
ipvsadm -Ln
# 刪除
ipvsadm -d -t 10.96.0.10:80 -r 19.244.1.5:8080
```

```
Prot LocalAddress:Port Scheduler Flags
  -> RemoteAddress:Port           Forward Weight ActiveConn InActConn
TCP  10.96.0.10:80 rr
  -> 10.244.1.5:8000              Masq    1      0          0
```
