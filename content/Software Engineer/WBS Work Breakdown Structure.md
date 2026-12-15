把 project 全部結構分解成樹狀結構的模型
![[Pasted image 20261212160944.png]]

*Bruegge* 定義

| Element  | 定義                                                  |
| -------- | --------------------------------------------------- |
| Task     | 可以指派、追蹤的最小工作單位<br>包括描述、持續時間、負責角色..等，產出 work product |
| Acitvity | 相關 task 的集合，可以包含子 activity                          |
| WBS      | activity 與 task 的 aggregation                       |
##### Example : 線上購票系統 WBS

|          |               |                   | 購票系統專案      |                    |             |      |
| -------- | ------------- | ----------------- | ----------- | ------------------ | ----------- | ---- |
| Activity | ==🟠需求截取==    |                   | ==🟡系統設計==  |                    | ==🟢測試==          |      |
| Task     | ==🟠訪談 User== | ==🟠寫 Used Case== | ==🟡劃分子系統== | ==🟡設計 DB Schema== | ==🟢寫 Test Case== | ==🟢系統測試== |
建立順序： Bottom up （列出 all Task $\rightarrow$ Activity）