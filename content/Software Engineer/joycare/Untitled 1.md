

---
type: handoff
title: "成員3 工作交辦：後端骨架、資料表重建、seed、M3 推薦"
to: 成員3（M3 照服員推薦／後端基礎）
from: 成員1（組長）
date: 2026-10-30
status: 待成員3 確認
sources:
  - _bmad-output/initiative-joycare/decisions-2026-10-29.md
  - _bmad-output/initiative-joycare/architecture-joycare/architecture-joycare.md
  - _bmad-output/initiative-joycare/question-bank-v1.md
---

# 成員3 工作交辦（2026-10-30）

> **給 AI 助手的說明**：這份文件是組長交給成員3 的工作說明。規則的最終依據是 `architecture-joycare.md`（AD-1～AD-24）與 `decisions-2026-10-29.md`，本文件與兩者衝突時，以架構文件為準，並回報組長。本文件中 `AD-n` 指架構文件的條目編號。實作時一次只做一個任務，先產出計畫再寫程式。

## 0. 一句話總結

全組都在等你的**後端骨架**與**新資料表**。請依序完成四個任務；任務 1、2 完成前，其他人無法接上真的 API。

| # | 任務 | 截止 | 為什麼急 |
| --- | --- | --- | --- |
| 1 | FastAPI 後端骨架 | **11/1（六）** | 成員1 的登入（story 1.1）與所有 API 都要掛在上面 |
| 2 | 資料表重建＋單一乾淨 migration | **11/2（日）** | 成員2、4、6 都要用新資料表 |
| 3 | seed 測試資料擴充 | 11/3（一） | 推薦與期中 demo 都靠它 |
| 4 | M3 推薦（計分＋服務＋API）＋算法規格 | 11/8（六） | 期中 demo 主流程 |

每個任務一個分支、一個 PR（分支名 `feat/m3-<任務>`，例如 `feat/m3-skeleton`），PR 盡量小於 400 行。

---

## 1. 開工前必讀

1. `_bmad-output/initiative-joycare/decisions-2026-10-29.md`：組會決議全文（以此為準）。
2. `architecture-joycare.md` 中與你相關的 AD：
   - 全部都要懂：AD-1 分層、AD-2 交易、AD-11 錯誤碼目錄、AD-13 Session、AD-15 寫入者、AD-16 列舉、AD-17 字典與 migration、AD-20 時間儲存。
   - 你的模組：AD-4 推薦計分、AD-5 時段代碼、AD-6 JSON 欄位、AD-14 推薦輸入、AD-23 分級編碼。
   - 資料表會用到：AD-8、AD-9、AD-10、AD-19、AD-21、AD-22、AD-24。
3. 架構文件最後的「**Brownfield 落差**」一節：現況與目標的完整對照表。
4. `question-bank-v1.md`：題庫 v1（成員2 之後會出 v2，刪除 A3、1-3、「全天住家」）。

**先回覆組長兩件事**：你本機有沒有還沒 push 的進度？骨架做到哪了？（組長看到的是 10/28 的版本。）

---

## 2. 現況盤點（你已經做好的，請保留）

| 檔案 | 狀態 | 處理 |
| --- | --- | --- |
| `core/database.py`（讀寫兩種 Session、WAL、`BEGIN IMMEDIATE`、`busy_timeout`） | ✅ 很好 | 只補 `ReadSession` 的 `PRAGMA query_only=ON`（任務 1） |
| `core/security.py`（argon2） | ✅ | 不動；JWT 由成員1 在 story 1.1 加 |
| `domain/tags.py`、`styles.py`、`conditions.py`、`areas.py`、`languages.py` | ✅ | 不動 |
| `domain/enums.py` | 🔧 | 依 AD-16 改（任務 2） |
| `domain/slots.py` | 🔧 | 刪 `LIVE_IN`，變 22 碼（任務 2） |
| `domain/districts.py` | ❌ | 刪除（與 `areas.py` 重複） |
| `models/base.py`（MutableList／MutableDict） | ✅ | 補 `naming_convention`（任務 2） |
| `models/*.py` | 🔧／❌ | 依任務 2 改寫 |
| `alembic/env.py`（`render_as_batch=True`） | ✅ | 不動 |
| `alembic/versions/` 兩個 initial schema | ❌ | 兩個都刪，重建一個（任務 2） |
| `app/__Init__.py` | ❌ | 改名 `app/__init__.py`（大寫 I 在部分環境不被當成套件） |
| `seed.py`（字典驗證、`check_caregiver`） | ✅ 架構好 | 擴充資料（任務 3） |
| `try_scripts/` | — | 試驗用，任務 1 建好 `tests/` 後可刪 |
| `doc/Database.md`、`Joycare_backend_usage.md` | 🔧 | 任務 2、3 完成後更新 |

---

## 3. 任務 1：FastAPI 後端骨架（截止 11/1）

### 3.1 要產出的檔案

```text
backend/
  app/
    __init__.py                # 由 __Init__.py 改名
    main.py                    # create_app()：註冊 router、錯誤 handler
    core/
      config.py                # pydantic-settings 設定（見 3.3）
      clock.py                 # now_taipei()：唯一的「現在時間」來源
      errors.py                # DomainError、ErrorCode 目錄、統一 handler
      database.py              # 既有；補 query_only
    api/
      __init__.py
      deps.py                  # get_session（依 HTTP 方法選 Session）；get_current_user 留給成員1
      v1/
        __init__.py            # api_router，prefix=/api/v1
        health.py              # GET /api/v1/health
        dictionaries.py        # GET /api/v1/dictionaries（AD-17）
    services/__init__.py
    repositories/__init__.py
    schemas/__init__.py
  tests/
    conftest.py                # 暫存 SQLite、TestClient fixture
    unit/  integration/
  .env.example
  requirements.txt             # 補套件（見 3.2）
```

### 3.2 套件

在 `requirements.txt` 補上下列套件，版本依架構 Stack 表；**實際安裝成功後**用 `pip freeze` 確認並以 `==` 鎖定（AD-18）。既有的 SQLAlchemy 2.1.6、Alembic 1.20.1 若已能正常運作就維持，PR 說明裡註明與 Stack 表的差異，組長會請 BMAD 更新 Stack 表。

`fastapi[standard-no-fastapi-cloud-cli]==0.143.3`、`uvicorn==0.54.0`、`pydantic==2.14.1`、`pydantic-settings==2.16.0`、`PyJWT==2.15.1`、`httpx==0.28.1`、`pytest==9.1.1`、`pytest-cov==7.1.0`

### 3.3 `core/config.py` 要有的設定（AD「Consistency Conventions」）

`SECRET_KEY`、`DATABASE_URL`、`JWT_EXPIRE_HOURS=8`、`INVITE_TTL_HOURS=48`、`MIN_VISIT_GAP_MIN=60`、`BOOKING_WINDOW_DAYS=30`、`VISIT_START_STEP_MIN=30`、`SCHEDULE_MAX_HOURS=24`、`PUNCH_END_GRACE_HOURS=12`、`FEEDBACK_WINDOW_DAYS=7`、`FEEDBACK_MAX_TAGS=5`、`LOW_RATING_THRESHOLD=3`、`LOW_RATING_MIN_COUNT=3`、機構聯絡方式（名稱、電話）。`.env.example` 列出同樣的鍵。

### 3.4 必須遵守的規則

- **Session 依 HTTP 方法自動選（AD-13）**：`api/deps.py` 的 `get_session` 依 `request.method` 決定，`GET` 一律 `ReadSession`，`POST/PUT/PATCH/DELETE` 一律 `WriteSession`。`ReadSession` 的引擎在 connect 事件執行 `PRAGMA query_only=ON`，在讀取 Session 寫入會直接失敗。Service 不得自行換 Session。
- **commit 只在最外層（AD-2）**：Repository 只 `flush`；只有 request 最外層的 Service 方法 `commit`，被其他 Service 呼叫的方法不得 commit。骨架裡請寫一個範例 Service 示範。
- **時間（AD-20）**：`core/clock.py` 的 `now_taipei()` 回傳 **naive** 的 Asia/Taipei `datetime`；服務時間類欄位都用它。純稽核欄位（`created_at`）存 UTC。不得拿兩者互相比較。
- **錯誤（AD-11）**：`core/errors.py` 定義 `DomainError(code, message, http_status)`，以及把 AD-11 錯誤碼目錄**整張表**做成常數（code、HTTP、中文訊息）。Service 只能拋目錄內的代碼。`main.py` 註冊 handler，把 `DomainError` 轉成 `{"detail": {"code": "...", "message": "..."}}`。FastAPI 自己的 422 驗證錯誤也轉成同格式。
- **domain 不得 import SQLAlchemy／FastAPI（AD-1）**。

### 3.5 驗收條件

- `uvicorn app.main:app --reload` 能啟動；`GET /api/v1/health` 回 200。
- `GET /api/v1/dictionaries` 回傳地區、能力標籤、風格、條件、語言、時段（22 碼）。
- 寫一個整合測試證明：GET 路由裡寫入資料庫會失敗（`query_only` 生效）。
- 寫一個整合測試證明：Service 拋 `DomainError("NOT_FOUND"...)` 時，API 回 404 且格式符合 AD-11。
- `pytest` 全部通過。
- `backend/doc/Joycare_backend_usage.md` 更新啟動方式。

---

## 4. 任務 2：資料表重建＋單一乾淨 migration（截止 11/2）

### 4.1 原則

- 目前開發初期、沒有真實資料：**刪除兩個舊 migration，重建一個乾淨的 initial migration**，不要一步步改舊的。
- `models/base.py` 的 `Base` 加 `MetaData(naming_convention=...)`（AD-17），讓所有約束都有名字。
- JSON 欄位一律 `MutableList`／`MutableDict.as_mutable(JSON)`（AD-6），比對在 `domain/` 用 Python 算，不寫 JSON SQL。
- 每張表都要有 `created_at`（UTC）。
- 部分唯一索引用 SQLAlchemy 的 `Index(..., unique=True, sqlite_where=text("status='invited'"))` 寫法，產生 migration 後**打開檔案確認索引條件有被寫進去**。

### 4.2 各資料表的目標

欄位名稱以架構文件為準；表中「建議」表示架構沒寫死，你可以決定，但請在 PR 說明。

| 實體 | 目標（依據） |
| --- | --- |
| `User` | 不變 |
| `CareRecipient` | 刪 `mobility_level`；`age` 改 `birth_year`；補 `address`；`district` 存 `areas.py` 代碼（如 `TYC/zhongli`）；`health_notes` 保留；`family_user_id` **UNIQUE**（AD-10、AD-22） |
| `CaregiverProfile` | 刪 `service_types`；`intro` 改 150 字；其餘照題庫欄位保留（`skills`、`style`、`conditions`、`service_areas`、`available_slots`、`languages`、`transport`、`*_band`、`is_verified`、`gender`）（AD-6、AD-14） |
| `Question` | 刪 `next_question_rule`、`mapped_tag`；`category` 改 `part`（`A`–`F`）；加 `code`（如 `A1`）（AD-7 retired、AD-16、AD-22） |
| `Assessment` | 保留 `answers`（以題號為 key）、`profile`、`questionnaire_version`、`status`（`in_progress`/`completed`） |
| `Recommendation` | 加 `recipient_id`（由 Assessment 帶入的冗餘欄位）、`invited_at`（naive Taipei）；`status` 依 AD-16（`recommended`/`invited`/`matched`/`declined`/`expired`/`not_selected`）；保留 `breakdown`、`algo_version`、`round`、`rank`、`score`；部分唯一索引 `UNIQUE(recipient_id) WHERE status='invited'`（AD-9） |
| **`Match`（新）** | `match_id`、`rec_id`（UNIQUE）、`recipient_id`、`caregiver_id`、`status`（`active`/`ended`）、`ended_at`、`created_at`；部分唯一索引 `UNIQUE(recipient_id) WHERE status='active'`（AD-19） |
| `Booking`（重寫） | 刪 `rec_id`、`time_slot`、`status`、`start_date`、`end_date`；改為 `booking_id`、`match_id`、`service_item_ids`（JSON）、`created_at`。Booking 沒有狀態（AD-3、AD-19） |
| **`Visit`（新）** | `visit_id`、`booking_id`、`caregiver_id`（自己存，不從 Match 推導）、`start_at`、`end_at`（naive Taipei）、`duration_min`、`service_snapshot`（JSON：`[{item_id, name, duration_min}]`）、`status`（`scheduled`/`in_progress`/`ended`/`cancelled`）、`started_at`、`ended_at`、`report`（文字）、`cancelled_at`、`cancelled_by`、`created_at`（AD-19、AD-24） |
| **`WorkSchedule`（新）** | `id`、`caregiver_id`、`start_at`、`end_at`（naive Taipei，可跨午夜）、`created_at`；檢查約束 `start_at < end_at`（AD-20） |
| **`WorkScheduleMonth`（新）** | `caregiver_id`、`month`（建議存 `YYYY-MM` 字串或該月 1 號日期）、`locked_at`（可空）；`(caregiver_id, month)` UNIQUE（AD-20） |
| **`ServiceItem`（新）** | `item_id`、`name`、`duration_min`、`is_active`（AD-21） |
| `Feedback`（重寫） | `visit_id`（UNIQUE）、`rating`（1–5）、`comment`、`tags`（JSON）、`created_at`；刪 `booking_id`、`issue_category`、`is_flagged`、`handled_by`、`handled_status`；`rating_punctual/focus/integrity` 可先保留為可空欄位（P1–P3，期中後決定）（AD-8） |
| **`CaregiverAlert`（新）** | `caregiver_id`、`status`（`open`/`closed`）、觸發當下的平均與則數、`created_at`、`handled_by`、`handled_at`、`note`；部分唯一索引 `UNIQUE(caregiver_id) WHERE status='open'`（AD-8） |
| `ScheduleEvent` | `booking_id` 改 `recipient_id`；保留 `created_by`（期中後才用，可先改欄位不寫功能）（AD-10） |

### 4.3 `domain/` 同步修改

- `enums.py`：依 AD-16 改。刪 `ServiceType`、`MobilityLevel`（改由 `mobility_summary` 輸出，不存欄位）、`IssueCategory`、`GenderPref`、`Booking` 狀態；新增 `MatchStatus`、`VisitStatus`、`RecommendationStatus`（含 `expired`、`not_selected`）、`AlertStatus`、`QuestionPart`。
- `slots.py`：刪 `LIVE_IN` 與 `FULL_LIVE_IN`，`overlaps()` 中與 `LIVE_IN` 有關的邏輯一併移除；時段只用於媒合粗篩（AD-5）。
- 新增 `bands.py`：`weekly_hours_band`、`min_rate_band`、`exp_band`、`age_band` 的整數對照（1 起算）（AD-23）。
- 刪 `districts.py`。

### 4.4 驗收條件

- `alembic heads` 只有一個 head；從空資料庫 `alembic upgrade head` 成功。
- 寫整合測試證明三個部分唯一索引生效：同一被照顧者第二筆 `invited`、第二筆 `active` Match、同一照服員第二筆 `open` 示警都會被資料庫拒絕。
- `doc/Database.md` 更新為新結構（可請 Claude 依 models 產生）。
- PR 說明列出所有「建議」項目你的選擇。

---

## 5. 任務 3：seed 擴充（截止 11/3）

| 項目 | 要求 |
| --- | --- |
| 照服員 | 桃園市 13 區**每區至少 5 位**能服務（一位可服務多區）；照服員表單**全部填完**（未填完的不進推薦）；能力、風格、性別、`available_slots` 要有差異，讓推薦結果看得出排名 |
| 個管師 | 至少 1 位 |
| 家屬＋被照顧者 | 數位，涵蓋不同行政區與需求；至少一位的問卷填好，可直接 demo 推薦 |
| 服務項目 | 初始清單與所需分鐘數，例如：洗澡、用藥提醒、備餐、陪同就醫、翻身擺位等（**清單內容請跟成員6 確認**，ServiceItem 由 M6 的 CatalogService 維護） |
| 班表 | 為 demo 用的照服員建立**本月與下個月**的班表時段，並把月份設為已鎖定（`locked_at`），否則依 AD-20 無法預約 |
| 問卷題目 | 從 `domain/` 的問卷定義寫入 Question（AD-22）。**問卷定義由成員2 負責**：他的定義檔還沒好之前，先保留現有的範例，題目寫入的部分等他完成再接 |

- 保留並擴充 `check_caregiver` 這類驗證：所有代碼必須在字典內（AD-17）。
- seed 要能**重跑**（先清空再寫入，或判斷已存在就跳過），方便大家重置 demo 資料。
- 驗收：`python -m app.seed` 成功；寫一個測試確認 13 區每區至少 5 位照服員。

---

## 6. 任務 4：M3 推薦（截止 11/8）

### 6.1 範圍

| 做 | 不做 |
| --- | --- |
| `domain/scoring.py`：硬篩＋計分純函式 | `build_profile`（題庫答案 → 需求等級）：**成員2 負責**，你只接收 `Assessment.profile` |
| `RecommendationService.generate(assessment)`：產生 2～5 位並寫入 Recommendation | 問卷送出流程：成員2 的 AssessmentService 在同一交易內呼叫你的 `generate`，**由他 commit**（AD-2） |
| 推薦清單 API（家屬查看推薦卡片） | 邀請、同意、建立 Match：程式寫在 RecommendationService／BookingService，**由成員4 撰寫**（依分工；你負責提供 Recommendation 的 repository 與狀態欄位，請與成員4 對齊介面） |
| 算法規格文件 | 回饋評價加入計分（期中後） |

### 6.2 規則（AD-4）

- **硬篩只有四項**，任一不符即排除，**不得多加**：
  1. 服務地區：被照顧者行政區 ∈ 照服員 `service_areas`。
  2. 時段：家屬 A5 需求時段**全部**落在照服員 `available_slots`（照服員表單 1-4 的常態時段）。**推薦不讀班表**，不呼叫 WorkSchedule。
  3. 性別：只有家屬選「必須」時才篩；「偏好」期中前不計分。
  4. 能力：家屬 M 級需求的能力，照服員沒有（非 `can`／`expert`）就排除。
- 另外：照服員表單沒填完、帳號停用的不進推薦。F04 時數、F07 語言、C01–C10 期中前**不篩也不扣分**。
- **計分**：`score(profile, caregiver) -> (score, breakdown)`，純函式；總分 = α × 能力覆蓋率 ＋ (1 − α) × 風格契合度（α 來自 `profile`，題庫 D3）。`breakdown` 回傳每個分項，之後期中後加回饋時只要多加一項。
- 輸出 2～5 位；同分依 `exp_band` 高者優先，再依 `caregiver_id` 小者優先。
- 不足 2 位：有幾位顯示幾位，並回傳設定檔中的機構聯絡方式。
- 推薦是快照：建立後只有 `status`、`invited_at` 會變。寫入 `algo_version`。

### 6.3 算法規格（11/6 前）

在 `_bmad-output/initiative-joycare/` 新增 `algorithm-recommendation-v1.md`，寫清楚：能力覆蓋率公式（M／H／N 權重、`can`／`expert` 的分值，題庫建議可以做 0.6、擅長 1.0）、風格契合度公式（兩端選項 1–3 取差距）、α 的對照（D3：1→0.7、2→0.5、3→0.3）、`breakdown` 的 JSON 形狀、計算範例。文件 C 會引用它。

### 6.4 驗收條件

- `tests/unit/test_scoring.py`：每個硬篩各有「通過」「被排除」的案例；同分排序；α 不同時排名改變；不足 2 位的回傳。
- 整合測試：用 seed 資料產生推薦，回傳 2～5 位、`breakdown` 完整。

---

## 7. 範圍界線：這些不是你的工作

| 工作 | 負責 |
| --- | --- |
| JWT、`get_current_user`、登入註冊、照服員表單、個管師帳號管理 | 成員1（M1） |
| 問卷定義、`build_profile`、`caregiver_visible_answers` 白名單、題庫 v2 | 成員2（M2） |
| 邀請、媒合、預約單、場次、取消、打卡、班表 | 成員4（M4；班表與打卡的分工可能調整，以組長通知為準） |
| 行事曆、前端 | 成員5 |
| 回饋、示警、服務項目維護、測試總負責 | 成員6 |

你建好資料表後，其他人要改資料表結構，**一律請你產生 migration**（AD-17）；別人提交 migration 前要先 rebase 到最新 head。

---

## 8. 注意事項（常見陷阱）

- 程式碼放在 OneDrive 以外的英文路徑；`DATABASE_URL` 指向不同步的資料夾（AD-18）。
- 用標準 CPython 3.14，不要用 `3.14t`。
- 讀寫檔案一律 `encoding="utf-8"`（Windows 預設 cp950）。
- `GET` 路由絕對不能寫入資料。
- domain 不得讀系統時鐘：與時間有關的函式由呼叫者傳入 `now`（AD-1）。
- 不要在 Repository 裡 commit，也不要寫跨表商業判斷。
- 不要寫 JSON SQL 查詢；時段與標籤比對在 domain 用 Python 算。
- 錯誤碼只能用 AD-11 目錄裡的；需要新代碼先告訴組長，由組長更新架構。
- 不要修改 `decisions-2026-10-29.md`、`architecture-joycare.md`、`question-bank-v1.md`；發現規則有問題或做不到，回報組長。
- 每完成一個任務，在 `docs/G-AI使用紀錄表.xlsx` 加一列：用了哪個 skill、關鍵 prompt、**你人工修改了什麼、為什麼**（文件 G 佔專案 30%）。

---

## 9. 用 Claude Code ＋ BMAD 的做法

每個任務開一個新對話。範例（任務 1）：

```text
/bmad-build
請依 _bmad-output/initiative-joycare/handoff-member3.md 的「任務 1：FastAPI 後端骨架」實作。
規則以 architecture-joycare.md 為準（特別是 AD-1、AD-2、AD-11、AD-13、AD-20）。
先只產出 plan，列出要新增與修改的檔案、每個檔案的職責、測試案例，不要寫程式。我確認後再繼續。
```

- 看完 plan、確認沒問題才回覆「繼續」。
- 完成後自己跑 `pytest`、啟動 uvicorn 實際打一次 API。
- 發 PR 前先跑 `/bmad-code-review`，把發現的問題修掉或在 PR 說明。
- 任務 2 建議先請 Claude 依第 4.2 節產生「models 修改計畫」，確認欄位後再改 models、再產生 migration。

---

## 10. 完成定義（每個任務都要符合）

- [ ] 驗收條件全部通過
- [ ] `pytest` 全部通過
- [ ] `bmad-code-review` 已跑，問題已處理或在 PR 說明
- [ ] 相關說明文件已更新（`backend/doc/`）
- [ ] G 紀錄表已新增一列
- [ ] PR 已發，標題格式 `[M3][任務 n] 簡述`

---

## 11. 需要你回覆組長的事

1. 本機有沒有還沒 push 的進度？
2. 四個截止日期可不可行？哪個有困難？
3. 第 4.2 節標「建議」的欄位，你的選擇。
4. 服務項目初始清單（與成員6 確認後）。
5. 邀請流程的介面（與成員4 對齊後）。
