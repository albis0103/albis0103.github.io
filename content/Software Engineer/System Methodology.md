軟體工程的方法詳細實現如何完成軟體的流程

### Waterfall Model
一系列階段活動，每階段產生文件 Artifact 作為其他階段輸入。需求分析 → 系統設計 → 實作 → 測試 → 維護 ，嚴格順序不回頭![[Pasted image 20261212164131.png]]

- 優點：利於規劃、排程、追蹤。適用大型專案
- 缺點：開發週期長，因應需求變更
![[Pasted image 20261212233957.png]]
### Agile and Scrum
#### Agile Principle（可以作為列差異的構面）
- 個人互動 > 流程與工具
- 可用軟體 > 詳細文件
- 使用者參與 > 合約談判
- 回應變化 > 遵循計劃

#### Scrum 開發
以 Agile 原則為核心做快速迭代系統開發。
1. Release Planning 決定 Product backlog 
2. 開始 Sprint 2~4 周，每天有 Dialy Standup 會議，
3. 產出後有 Sprint review 讓客戶反饋新需求
4.  Scrum Master 協助 Sprint retrospective 檢視流程並開始下輪 Sprint
![[Pasted image 20261212234744.png]]

|      | Waterful   | Agile       |
| ---- | ---------- | ----------- |
| 需求依賴 | 高，初始需求決定流程 | 低，使用者高度互動   |
| 客戶參與 | 初期合約跟驗收    | 全程參與        |
| 交付   | 里程碑或文件     | 可運行的增量軟體    |
| 流程   | 循序、不回頭     | 迭代增量，快速回應變化 |
