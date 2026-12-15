# JoyCare 開發指南（業務模組實作用）

> 更新日期：2026-10-28｜對象：負責實作業務模組的組員，以及組員交給 AI 的上下文
>
> 用法：開工前把這份文件、`backend/doc/Database.md`、`backend/doc/Joycare_backend_usage.md` 一起交給 AI，再用第 10 節的提示詞範本描述要做的模組。
>
> 標示「**暫定**」的項目是這份文件提出的預設，還沒有經過團隊確認；確認後改掉「暫定」字樣。
>
> 閱讀順序（人與 AI 相同）：第 2 節（業務流程與模組）→ 第 3 節（怎麼跑起來）→ 第 4 節（物件導向設計原則，**人不看**）→ 第 5、6 節（後端共用骨架與規範）→ 第 7 節（要做的模組）→ 第 8 節（前端）。
>
> 第 4 節是設計原則與慣例，目的是讓不同人（或 AI）各自寫的模組能直接組合在一起。每條原則都附理由；遇到文件沒涵蓋的情況，依理由判斷，偏離慣例時在 PR 說明即可。

---

## 1. 專案現況

| 部分 | 已完成 | 尚未開始 |
| --- | --- | --- |
| 資料庫 | 9 張表的 ORM、Alembic 遷移、seed、字典代碼（`app/domain/`） | — |
| 後端 API | 無 | FastAPI 進入點、JWT、共用依賴、錯誤格式、6 個業務模組 |
| 後端商業規則 | `slots.py` 的 `expand_groups`、`overlaps`、`any_overlap` | `build_profile()`、`scoring`、`booking_state` |
| 測試 | — | `tests/` 目錄、`conftest.py`、架構檢查測試（4.6，建議） |
| 前端 | 骨架：登入流程、路由守衛、角色選單、axios 共用設定、狀態對照、兩個共用元件、三個角色各一個 HomeView | 登入串接真 API（目前是假資料）、所有業務頁面 |
| 前端業務頁 | `family/CalendarView.vue`（行事曆，呼叫的 API 後端還沒做） | 其他全部 |

**結論：** 資料庫層可以直接用；後端從 Controller 到 Service 全部要從頭寫。第 5 節的共用骨架要**先由一個人做完並合併**，各模組才開始，否則每個人（每個 AI）會各自發明一套認證與錯誤格式。

---

## 2. 系統概觀

### 2.1 角色

| 代碼 | 角色 | 登入後首頁 | 註冊方式 |
| --- | --- | --- | --- |
| `family` | 家屬 | `/family` | 註冊 API |
| `caregiver` | 照服員 | `/caregiver` | 註冊 API |
| `case_manager` | 個管師 | `/manager` | 只由 seed 建立 |

### 2.2 業務主流程

```text
家屬註冊 → 建立被照顧者 → 填需求評估問卷 → 評估完成時產生 profile 並建立推薦（最多 3 位）
→ 家屬選一位建立預約（pending）→ 照服員接受（confirmed）或婉拒（rejected）
→ 照服員開始服務（in_progress）→ 雙方在行事曆記錄照護／就醫／用藥事件
→ 結束（ended）→ 家屬填回饋 → 同照服員同類別未結案問題達 3 則時標記，進入個管師待辦
```

照服員另一條線：註冊 → 填照服員問卷（能力、風格、條件、時段、地區）→ 個管師人工審核證照（`is_verified`）。

**流程與模組對照**（端點除行事曆外都是**暫定**）：

| # | 步驟 | 角色 | 端點 | 資料變化 | 模組 |
| --- | --- | --- | --- | --- | --- |
| 1 | 註冊 | 公開 | `POST /auth/register` | `users` 新增 | 1 |
| 2 | 建立被照顧者 | family | `POST /recipients` | `care_recipients` 新增 | 1 |
| 3 | 開始評估 | family | `POST /recipients/{id}/assessments` | `assessments` 新增，`status=in_progress` | 2 |
| 4 | 逐題存檔 | family | `PATCH /assessments/{id}/answers` | 更新 `answers` | 2 |
| 5 | 完成評估 | family | `POST /assessments/{id}/complete` | 寫入 `profile`、`summary`、完成狀態；**同一個交易**建立最多 3 筆 `recommendations`（`recommended`） | 2 → 3 |
| 6 | 看推薦 | family | `GET /assessments/{id}/recommendations` | 唯讀 | 3 |
| 7 | 建立預約 | family | `POST /bookings` | `bookings` 新增 `pending`；推薦改 `selected` | 4 → 3 |
| 8 | 接受／婉拒 | caregiver | `POST /bookings/{id}/accept`、`/reject` | `confirmed`／`rejected`；婉拒時推薦改 `not_selected` | 4 → 3 |
| 9 | 開始服務 | caregiver | `POST /bookings/{id}/start` | `in_progress` | 4 |
| 10 | 記錄事件 | family、caregiver | `POST /bookings/{id}/events` | `schedule_events` 新增 | 5 |
| 11 | 結束服務 | family、caregiver | `POST /bookings/{id}/end` | `ended` | 4 |
| 12 | 填回饋 | family | `POST /bookings/{id}/feedback` | `feedbacks` 新增；同類別未結案達 3 則時設 `is_flagged` | 6 |
| 13 | 處理待辦 | case_manager | `PATCH /feedbacks/{id}` | `handled_status` | 6 |
| — | 填照服員問卷 | caregiver | `PUT /caregivers/me/profile` | `caregiver_profiles` 更新 | 1 |
| — | 審核證照 | case_manager | `PATCH /caregivers/{id}/verify` | `is_verified` | 1 |

**預約狀態機**（轉換表實作在 `domain/booking_state.py`，見 4.5）：

```mermaid
stateDiagram-v2
    [*] --> pending: 家屬建立預約
    pending --> confirmed: accept（照服員）
    pending --> rejected: reject（照服員）
    pending --> cancelled: cancel（家屬）
    confirmed --> in_progress: start（照服員）
    in_progress --> ended: end（家屬或照服員）
    rejected --> [*]
    cancelled --> [*]
    ended --> [*]
```

### 2.3 模組與資料表擁有權

每張表只有一個 Service 可以寫入（AD-15）。其他模組要改這張表，呼叫擁有者 Service 的方法，並傳入同一個 Session。

| # | 模組 | 擁有的資料表 | Service | 前端主要使用者 |
| --- | --- | --- | --- | --- |
| 0 | 認證（共用骨架） | 讀 `users` | — | 全部 |
| 1 | 帳號 | `users`、`care_recipients`、`caregiver_profiles` | `AccountService` | 全部 |
| 2 | 評估 | `questions`、`assessments` | `AssessmentService` | 家屬 |
| 3 | 推薦 | `recommendations` | `RecommendationService` | 家屬 |
| 4 | 預約 | `bookings` | `BookingService` | 家屬、照服員 |
| 5 | 行事曆 | `schedule_events` | `CalendarService` | 家屬、照服員；個管師唯讀 |
| 6 | 回饋 | `feedbacks` | `FeedbackService` | 家屬、個管師 |

跨模組呼叫（只列寫入）：

| 呼叫者 | 呼叫 | 時機 |
| --- | --- | --- |
| `AssessmentService` | `RecommendationService.create_for_assessment(session, assessment)` | 評估完成的同一個交易內 |
| `BookingService` | `RecommendationService.mark_selected(session, rec_id)` | 建立預約 |
| `BookingService` | `RecommendationService.mark_not_selected(session, rec_id)` | 照服員婉拒 |
| `BookingService` | `RecommendationService.mark_recommended(session, rec_id)` | 家屬取消（**待決定**：見第 11 節 #12） |

方法名稱是**暫定**，由擁有者模組決定後更新此表。

### 2.4 交易邊界範例：完成評估

```mermaid
sequenceDiagram
    participant F as 前端
    participant A as api/assessments
    participant AS as AssessmentService
    participant D as domain/build_profile
    participant RS as RecommendationService
    participant DB as SQLite
    F->>A: POST /assessments/{id}/complete
    A->>AS: complete(user, id)
    AS->>DB: WriteSession（BEGIN IMMEDIATE）
    AS->>D: build_profile(answers)
    D-->>AS: profile
    AS->>RS: create_for_assessment(session, assessment)
    RS->>DB: 新增 recommendations（flush，不 commit）
    AS->>DB: commit（整段唯一一次）
    AS-->>A: AssessmentOut
    A-->>F: 200
```

被呼叫的 `RecommendationService` 不開 Session、不 commit；任何一步失敗，整個交易一起回復，不會出現「評估完成但沒有推薦」。

---

## 3. 技術棧與執行

| 部分 | 技術 | 位置 |
| --- | --- | --- |
| 前端 | Vue 3.5（`<script setup>`）、Vite 8、Vue Router 5、Pinia 4、Element Plus 2（zh-tw）、axios；測試 Vitest；檢查 oxlint + ESLint + Prettier；Node `^22.18` 或 `>=24.12` | `frontend/` |
| 後端 | Python 3.11、FastAPI（**尚未加入 requirements**）、SQLAlchemy 2.x、Alembic、pwdlib（argon2） | `backend/` |
| 資料庫 | SQLite，WAL 模式，檔案 `backend/joycare.db` | — |

```bash
# 後端（所有指令在 backend/ 內執行，資料庫路徑是相對路徑）
cd backend
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
alembic upgrade head
python -m app.seed
uvicorn app.main:app --reload --port 8000   # app/main.py 由第 5 節建立
pytest                                      # tests/ 由第 5 節建立

# 前端
cd frontend
npm install
npm run dev        # Vite 把 /api 代理到 http://localhost:8000
npm run lint        # 帶 --fix，會直接改檔案，執行後看 git diff
npm run format
npm run test:unit -- --run   # 預設是 watch 模式，加 --run 只跑一次
```

Seed 帳號（密碼都是 `password123`）：`manager@joycare.test`、`family1@joycare.test`、`family2@joycare.test`、`caregiver1@joycare.test`～`caregiver5@joycare.test`。各帳號的資料特色見 `Joycare_backend_usage.md`「Seed 帳號與資料」。

---

## 4. 物件導向設計原則與架構

這個專案重視物件導向軟體工程：每個類別有單一責任、依賴抽象而不是具體實作、行為可以被替換並單獨測試。模組由不同的人（或 AI）各自開發，所以先約定「誰可以依賴誰」，再用 SOLID 與少數設計模式說明「在每一層怎麼寫」。實作時請用這些原則做設計判斷，完成後簡短說明每個類別的責任與依賴對象（見第 10 節）。

### 4.1 分層與依賴方向

箭頭是依賴方向（上層 import 下層）。原則：**依賴只往下，不反向、不跨層**。理由：下層不知道上層存在，才能單獨測試與替換。

```mermaid
flowchart TB
    FE["前端 Vue<br/>views → api/*.js → client.js"]
    API["api/（Controller）<br/>解析請求、角色檢查"]
    SCH["schemas/<br/>Pydantic 請求與回應"]
    SVC["services/（Service）<br/>交易邊界、擁有權、流程"]
    REPO["repositories/<br/>select、add、flush"]
    DOM["domain/<br/>純函式：狀態機、計分、字典"]
    MOD["models/（ORM）"]
    CORE["core/<br/>設定、Database、JWT、錯誤、依賴"]
    DB[("SQLite")]
    FE -->|"HTTP /api/v1"| API
    API --> SCH
    API --> SVC
    SVC --> SCH
    SVC --> REPO
    SVC --> DOM
    SVC --> CORE
    SCH --> DOM
    REPO --> MOD
    MOD --> DB
```

| 層 | 做 | 避免 |
| --- | --- | --- |
| `api/` | 解析請求、Pydantic 驗證、`require_roles`、呼叫 Service、回傳 schema | 開 Session、查資料庫、寫商業規則；避免 import `sqlalchemy`、`app.models`、`app.repositories` |
| `schemas/` | 請求與回應模型、欄位驗證（呼叫 domain 的 `is_valid_*`） | 查資料庫；避免 import `sqlalchemy`、`app.models`、`app.repositories`、`app.services`、`app.api` |
| `services/` | 開 Read/WriteSession、擁有權檢查、串流程、呼叫 domain 與 repository、**唯一可以 commit 的地方** | 組 SQL；避免 import `fastapi`、`app.api` |
| `repositories/` | `select(...)`、`session.add`、`session.flush` | `commit`、商業判斷；避免 import `fastapi`、`app.services`、`app.schemas`、`app.api` |
| `domain/` | 純函式與不可變資料：狀態機、計分、`build_profile`、字典與驗證 | 避免 import `sqlalchemy`、`fastapi`、`pydantic`、`app.models`、`app.core`、任何上層 |
| `models/` | ORM 對應 | 業務方法；避免 import 上層 |
| `core/` | 設定、`Database`、JWT、`AppError`、FastAPI 依賴 | 業務規則 |

另外：建議用**絕對 import**（`from app.xxx import ...`），分層才容易檢查。

### 4.2 OOP 準則

這個專案的 OOP 做法是「**類別用在有狀態的協作者（Service、Repository），規則用在無狀態的純函式（domain）**」。具體：

| 準則 | 規則 |
| --- | --- |
| 封裝 | 狀態變更只能經過 domain 的轉換函式（`next_status()`）。不可在 Service 直接寫 `booking.status = "confirmed"`。 |
| 資料與行為分離（刻意取捨） | ORM 模型只描述資料，**不加業務方法**；商業規則放 `domain/` 純函式。代價是模型偏貧血，好處是規則不連資料庫就能單元測試。 |
| 組合優於繼承 | 不建立 `BaseService`、`BaseRepository<T>` 這類繼承鏈。共用邏輯寫成函式，需要時由建構子注入。繼承只用於：`Exception` 子類、Pydantic model、`StrEnum`、`Protocol`。 |
| 不可變值物件 | domain 的輸入輸出用 `@dataclass(frozen=True)` 或唯讀 dict 快照（例如 `profile`），**不把 ORM 物件傳進 domain**；Service 負責轉換。 |
| 多型靠介面 | 需要替換的行為用 `Protocol` 或函式型別（`Callable`）表達，不用 `isinstance`／字串比對做分支。 |
| 型別標註 | 所有公開函式與方法都標參數與回傳型別。 |
| 命名 | 類別用名詞（`BookingService`），方法用動詞片語描述使用案例（`reject`、`create_for_assessment`），狀態與角色用 `StrEnum` 成員，不寫字串字面值。 |

### 4.3 SOLID 在本專案的規則

這些規則的共同理由是降低耦合、讓行為可替換、讓測試不需要資料庫。遇到文件沒寫的情況，用同一組理由判斷（見 4.7）。

| 原則 | 規則 | 本專案對應 |
| --- | --- | --- |
| **S** 單一職責 | 一個 Service 只擁有一組資料表（2.3）；Service 的每個公開方法對應一個使用案例；方法超過約 40 行就把規則抽成 domain 函式或私有方法；Controller 只處理 HTTP | 2.3 擁有權表、4.1 分層表 |
| **O** 開放封閉 | 擴充靠「加資料」，不靠「改既有的分支」：新增狀態轉換 → 改 `_TRANSITIONS` 表；新增硬篩條件 → 加進 `HARD_FILTERS`；新增字典代碼 → 改 `domain/` 字典檔；既有函式不新增 `if/elif` 分支來處理新案例 | `booking_state.py`、`hard_filters.py` |
| **L** 里氏替換 | 任何實作某個 `Protocol` 的物件（真的 Service、測試用 Fake）都遵守同一份契約：相同參數與回傳型別、相同的例外類型。硬篩函式一律回 `bool` 且無副作用；計分函式一律回 0.0～1.0 | `RecommendationStatusPort`、`HardFilter` |
| **I** 介面隔離 | 跨模組只依賴「用到的那幾個方法」的 `Protocol`，不依賴整個 Service；Pydantic schema 分 `Create`／`Update`／`Out`，不共用一個大模型 | `RecommendationStatusPort` 只列 `mark_*` 方法 |
| **D** 依賴反轉 | Service 透過建構子取得 `Database` 與其他 Service；不在方法內 `Database(...)`，也不 import 全域 `db`。組裝只發生在 `api/` 的 provider 函式；domain 不依賴任何外層，外層依賴 domain。測試用 `app.dependency_overrides` 或直接傳 Fake | `BookingService.__init__`、`get_booking_service()` |

常見違規與修正：

| 違規寫法 | 修正 |
| --- | --- |
| Controller 內 `session.query(...)` | 移到 Repository，由 Service 呼叫 |
| Service 內一長串 `if status == "pending" and action == "accept": ...` | 呼叫 domain 的 `next_status()` 查表 |
| Service 方法內 `db = Database(url)` | 建構子注入 |
| `booking.status = "confirmed"` | `booking.status = next_status(...).value`，列舉用 `BookingStatus` |
| `BookingService` 直接 `session.add(Recommendation(...))` | 呼叫 `RecommendationService` 的方法（AD-15） |
| `class BaseService` 放共用 CRUD 讓所有 Service 繼承 | 共用邏輯寫成函式，需要時注入 |
| Repository 內 `session.commit()` | 只有 Service commit |
| 回傳 ORM 物件給 FastAPI | 在 Service 內 `Schema.model_validate(orm)` 後回傳 schema |
| `async def` 端點裡呼叫同步的 SQLAlchemy | 端點寫成 `def`（見 6.7） |

### 4.4 允許的設計模式

模式是為了讓規則落在固定的位置，**不為了用模式而用模式**。下表以外的模式（Singleton、Abstract Factory、Observer／事件匯流排、通用 Repository 基底類別）在這個規模通常是過度設計；真的需要時可以用，請在 PR 說明理由。目前唯一的全域單例是 `core/deps.py` 裡的 `Database`。

| 模式 | 本專案的對應 | 位置 |
| --- | --- | --- |
| Service Layer | 每個模組一個 Service，公開方法 = 使用案例 | `services/` |
| Repository | 把查詢集中在一個類別，Service 不寫 `select` | `repositories/` |
| Unit of Work | `WriteSession`／`ReadSession` 就是工作單元：整段流程一個交易，由 Service commit | `core/database.py` |
| Strategy | 一組可替換的規則函式放在 tuple／list：硬篩條件、計分項目 | `domain/hard_filters.py`、`domain/scoring.py` |
| State（資料驅動） | 狀態轉換表 `(狀態, 動作) → 新狀態`。只有 5 個轉換、各狀態沒有不同行為，所以用表，不為每個狀態建一個類別 | `domain/booking_state.py` |
| Dependency Injection | 建構子注入；`Depends` 的 provider 函式負責組裝 | `services/`、`api/` |
| Factory（provider） | `get_xxx_service()` 組裝 Service 與其協作者 | `api/*.py` |
| DTO | Pydantic schema 是 API 與 Service 之間唯一的資料格式 | `schemas/` |

Strategy 的寫法（已實際執行過）：

```python
"""硬篩條件（Strategy）：每個條件是一個函式，HARD_FILTERS 是策略集合。

domain 不 import ORM，Service 先把 ORM 轉成 CaregiverView 再傳進來。
以下只示範 3 個條件，實際清單依問卷 v1 的硬篩規則。
"""

from collections.abc import Callable, Mapping
from dataclasses import dataclass

Profile = Mapping  # 形狀見 Database.md 3.5


@dataclass(frozen=True)
class CaregiverView:
    id: int
    service_types: frozenset[str]
    service_areas: frozenset[str]
    skills: Mapping[str, Mapping]  # {"T01": {"level": "can"}, ...}


HardFilter = Callable[[Profile, CaregiverView], bool]


def service_type_matches(profile: Profile, cg: CaregiverView) -> bool:
    return profile["filters"]["service_type"] in cg.service_types


def area_matches(profile: Profile, cg: CaregiverView) -> bool:
    return profile["filters"]["area"] in cg.service_areas


def must_have_skills(profile: Profile, cg: CaregiverView) -> bool:
    """需求等級 M 的標籤，照服員必須有勾（can 或 expert）。"""
    return all(code in cg.skills for code, level in profile["need"].items() if level == "M")


# 新增條件：寫一個函式，加進這個 tuple。eligible() 不用改。
HARD_FILTERS: tuple[HardFilter, ...] = (service_type_matches, area_matches, must_have_skills)


def eligible(
    profile: Profile, cg: CaregiverView, filters: tuple[HardFilter, ...] = HARD_FILTERS
) -> bool:
    return all(f(profile, cg) for f in filters)
```

### 4.5 參考實作：預約模組的垂直切片

一個模組由下面幾個檔案組成，所有模組照同一個形狀寫。以「照服員婉拒預約」為例。

> 驗證狀態：`domain/booking_state.py`、`core/errors.py` 已實際執行並通過單元測試；`repositories/`、`schemas/`、`services/` 在替身模型（欄位 `id`、`rec_id`、`caregiver_id`、`status`）上跑過；`api/` 是示意。列舉成員名稱已對照 `enums.py`；實際欄位名稱與 `bookings.caregiver_id` 指的是哪個 id，以 `app/models/` 與 `Database.md` 為準。

**類別與依賴關係**（箭頭是「使用」，空心三角是「實作介面」）：

```mermaid
classDiagram
    class BookingController {
        reject_booking()
    }
    class BookingService {
        -Database _db
        -RecommendationStatusPort _recs
        +reject(caregiver_id, booking_id) BookingOut
    }
    class RecommendationStatusPort {
        <<Protocol>>
        +mark_selected(session, rec_id)
        +mark_not_selected(session, rec_id)
    }
    class RecommendationService
    class BookingRepository {
        +get(booking_id)
        +list_active_by_caregiver(caregiver_id)
        +add(booking)
    }
    class booking_state {
        <<domain 純函式>>
        +next_status(current, action)
        +ACTIVE_STATUSES
    }
    class AppError
    BookingController ..> BookingService : 使用
    BookingService --> RecommendationStatusPort : 依賴介面
    RecommendationService ..|> RecommendationStatusPort : 實作
    BookingService ..> BookingRepository : 建立並使用
    BookingService ..> booking_state : 呼叫
    BookingService ..> AppError : 拋出
```

`BookingService` 只認得 `RecommendationStatusPort`，不認得 `RecommendationService`；組裝在 `BookingController` 所在檔案的 provider 函式。

**domain：狀態機（純函式，無外部依賴）**

```python
"""預約狀態機。純函式，不依賴 SQLAlchemy、FastAPI、app.core。"""

from enum import StrEnum

from app.domain.enums import BookingStatus as S


class BookingAction(StrEnum):
    ACCEPT = "accept"
    REJECT = "reject"
    CANCEL = "cancel"
    START = "start"
    END = "end"


class InvalidTransition(Exception):
    """目前狀態不允許這個動作。由 Service 轉成 AppError(409)。"""

    def __init__(self, status: S, action: BookingAction) -> None:
        super().__init__(f"status={status.value} 不能執行 action={action.value}")
        self.status = status
        self.action = action


# 資料驅動的轉換表：新增或調整轉換只改這張表，不改 next_status()。
_TRANSITIONS: dict[tuple[S, BookingAction], S] = {
    (S.PENDING, BookingAction.ACCEPT): S.CONFIRMED,
    (S.PENDING, BookingAction.REJECT): S.REJECTED,
    (S.PENDING, BookingAction.CANCEL): S.CANCELLED,
    (S.CONFIRMED, BookingAction.START): S.IN_PROGRESS,
    (S.IN_PROGRESS, BookingAction.END): S.ENDED,
}

# 仍佔用照服員時段的狀態，衝突檢查與「同一份評估只能有一筆有效預約」都用它。
ACTIVE_STATUSES = frozenset({S.PENDING, S.CONFIRMED, S.IN_PROGRESS})


def next_status(current: S, action: BookingAction) -> S:
    try:
        return _TRANSITIONS[(current, action)]
    except KeyError:
        raise InvalidTransition(current, action) from None
```

**domain 單元測試（不碰資料庫）**

```python
import pytest

from app.domain.booking_state import (
    ACTIVE_STATUSES,
    BookingAction,
    InvalidTransition,
    next_status,
)
from app.domain.enums import BookingStatus as S


@pytest.mark.parametrize(
    ("current", "action", "expected"),
    [
        (S.PENDING, BookingAction.ACCEPT, S.CONFIRMED),
        (S.PENDING, BookingAction.REJECT, S.REJECTED),
        (S.PENDING, BookingAction.CANCEL, S.CANCELLED),
        (S.CONFIRMED, BookingAction.START, S.IN_PROGRESS),
        (S.IN_PROGRESS, BookingAction.END, S.ENDED),
    ],
)
def test_legal_transitions(current, action, expected):
    assert next_status(current, action) is expected


@pytest.mark.parametrize("terminal", [S.REJECTED, S.CANCELLED, S.ENDED])
@pytest.mark.parametrize("action", list(BookingAction))
def test_terminal_states_have_no_exit(terminal, action):
    with pytest.raises(InvalidTransition):
        next_status(terminal, action)


def test_cannot_skip_confirmed():
    with pytest.raises(InvalidTransition):
        next_status(S.PENDING, BookingAction.START)


def test_active_statuses():
    assert ACTIVE_STATUSES == {S.PENDING, S.CONFIRMED, S.IN_PROGRESS}
```

**core：錯誤型別與轉換**

```python
"""應用層錯誤。Service 拋 AppError，由 exception handler 轉成 HTTP 回應。"""

from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse


class AppError(Exception):
    def __init__(self, status_code: int, detail: str, code: str = "ERROR") -> None:
        super().__init__(detail)
        self.status_code = status_code
        self.detail = detail  # 給使用者看的中文訊息
        self.code = code  # 給程式判斷用的穩定代碼，例如 BOOKING_CONFLICT


def register_error_handlers(app: FastAPI) -> None:
    @app.exception_handler(AppError)
    async def handle_app_error(_: Request, exc: AppError) -> JSONResponse:
        return JSONResponse(
            status_code=exc.status_code,
            content={"detail": exc.detail, "code": exc.code},
        )
```

**repositories：只做查詢與 add/flush**

```python
from collections.abc import Sequence

from sqlalchemy import select
from sqlalchemy.orm import Session

from app.domain.booking_state import ACTIVE_STATUSES
from app.models import Booking


class BookingRepository:
    """只做查詢與 add/flush。不 commit，不做商業判斷。"""

    def __init__(self, session: Session) -> None:
        self._s = session

    def get(self, booking_id: int) -> Booking | None:
        return self._s.get(Booking, booking_id)

    def list_active_by_caregiver(self, caregiver_id: int) -> Sequence[Booking]:
        stmt = select(Booking).where(
            Booking.caregiver_id == caregiver_id,
            Booking.status.in_([s.value for s in ACTIVE_STATUSES]),
        )
        return self._s.scalars(stmt).all()

    def add(self, booking: Booking) -> None:
        self._s.add(booking)
        self._s.flush()
```

**schemas：回應模型**

```python
from pydantic import BaseModel, ConfigDict

from app.domain.enums import BookingStatus


class BookingOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    rec_id: int
    caregiver_id: int
    status: BookingStatus
```

**services：交易邊界、擁有權、流程**

```python
from typing import Protocol

from sqlalchemy.orm import Session

from app.core.database import Database
from app.core.errors import AppError
from app.domain.booking_state import BookingAction, InvalidTransition, next_status
from app.domain.enums import BookingStatus
from app.models import Booking
from app.repositories.booking_repo import BookingRepository
from app.schemas.booking import BookingOut


class RecommendationStatusPort(Protocol):
    """BookingService 需要 RecommendationService 提供的方法（只列用到的）。
    測試時傳入 Fake；上線時傳入真正的 RecommendationService。"""

    def mark_selected(self, session: Session, rec_id: int) -> None: ...

    def mark_not_selected(self, session: Session, rec_id: int) -> None: ...


class BookingService:
    def __init__(self, db: Database, recommendations: RecommendationStatusPort) -> None:
        self._db = db  # 由 api/ 的 provider 注入，不在這裡建立
        self._recs = recommendations

    def reject(self, caregiver_id: int, booking_id: int) -> BookingOut:
        # 檢查與寫入在同一個 WriteSession；commit 只在這裡。
        with self._db.WriteSession() as session:
            booking = self._load_owned(session, caregiver_id, booking_id)
            booking.status = self._next(booking, BookingAction.REJECT)
            self._recs.mark_not_selected(session, booking.rec_id)  # 同一個 session，不 commit
            out = BookingOut.model_validate(booking)  # 在 session 內轉成 schema
            session.commit()
            return out

    @staticmethod
    def _load_owned(session: Session, caregiver_id: int, booking_id: int) -> Booking:
        booking = BookingRepository(session).get(booking_id)
        # 不是自己的資料也回 404，避免洩漏存在與否
        if booking is None or booking.caregiver_id != caregiver_id:
            raise AppError(404, "找不到這筆預約", "BOOKING_NOT_FOUND")
        return booking

    @staticmethod
    def _next(booking: Booking, action: BookingAction) -> str:
        try:
            return next_status(BookingStatus(booking.status), action).value
        except InvalidTransition as exc:
            raise AppError(409, "目前的預約狀態無法執行此操作", "BOOKING_INVALID_TRANSITION") from exc
```

**api：Controller 與組裝（示意）**

```python
# app/api/bookings.py
from fastapi import APIRouter, Depends

from app.core.deps import CurrentUser, get_db, require_roles
from app.domain.enums import UserRole
from app.schemas.booking import BookingOut
from app.services.booking_service import BookingService
from app.services.recommendation_service import RecommendationService

router = APIRouter(prefix="/bookings", tags=["bookings"])


def get_booking_service() -> BookingService:
    """組裝點：只有這裡知道 BookingService 依賴哪個具體實作。"""
    db = get_db()
    return BookingService(db, RecommendationService(db))


@router.post("/{booking_id}/reject", response_model=BookingOut)
def reject_booking(  # 注意是 def，不是 async def（見 6.7）
    booking_id: int,
    user: CurrentUser = Depends(require_roles(UserRole.CAREGIVER)),
    service: BookingService = Depends(get_booking_service),
) -> BookingOut:
    return service.reject(user.id, booking_id)
```

這個切片展示的規則：

- 檢查（擁有權、狀態）與寫入在同一個 `WriteSession` 內，commit 只有一次，在 Service。
- 找不到與「不是自己的」都回 404；非法狀態轉換回 409，`code` 是穩定的程式碼。
- 跨模組只透過 `RecommendationStatusPort`（窄介面）；測試時傳 Fake，不需要真的推薦模組。
- 回傳前在 session 內轉成 `BookingOut`，避免 session 關閉後存取 ORM 物件。
- domain 拋 `InvalidTransition`，由 Service 轉成 `AppError`——domain 不知道 HTTP 與 `app.core` 的存在。

### 4.6 架構檢查測試（建議採用）

可以把 4.1 的規則寫成測試，放在 `tests/test_architecture.py`，讓 `pytest` 順便檢查。違反分層、在非 Service 層 commit、使用相對 import 時會失敗並列出檔案與行號（已用故意違規的檔案驗證過）。這個測試是輔助工具，團隊不想用可以直接刪掉，不影響其他部分。

```python
"""架構守門測試：違反分層規則就讓測試失敗。規則見 dev-guide 第 4.1 節。"""

import ast
from collections.abc import Iterator
from pathlib import Path

import pytest

APP = Path(__file__).resolve().parents[1] / "app"

# 每一層不可 import 的模組前綴
FORBIDDEN_IMPORTS: dict[str, tuple[str, ...]] = {
    "domain": (
        "sqlalchemy", "fastapi", "pydantic",
        "app.models", "app.core", "app.repositories",
        "app.services", "app.schemas", "app.api",
    ),
    "models": ("fastapi", "app.repositories", "app.services", "app.schemas", "app.api"),
    "repositories": ("fastapi", "app.services", "app.schemas", "app.api"),
    "services": ("fastapi", "app.api"),
    "schemas": ("sqlalchemy", "app.models", "app.repositories", "app.services", "app.api"),
    "api": ("sqlalchemy", "app.models", "app.repositories"),
}

# 只有 services/ 可以 commit
NO_COMMIT_LAYERS = ("api", "repositories", "domain", "models", "schemas")


def _py_files(layer: str) -> list[Path]:
    folder = APP / layer
    return sorted(folder.rglob("*.py")) if folder.is_dir() else []


def _imported_modules(path: Path) -> Iterator[str]:
    tree = ast.parse(path.read_text(encoding="utf-8"))
    for node in ast.walk(tree):
        if isinstance(node, ast.Import):
            for alias in node.names:
                yield alias.name
        elif isinstance(node, ast.ImportFrom) and node.module and node.level == 0:
            yield node.module
            for alias in node.names:  # from app import models
                yield f"{node.module}.{alias.name}"


def _hit(module: str, prefixes: tuple[str, ...]) -> bool:
    return any(module == p or module.startswith(p + ".") for p in prefixes)


def test_layer_imports() -> None:
    violations = [
        f"{path.relative_to(APP)} imports {module}"
        for layer, prefixes in FORBIDDEN_IMPORTS.items()
        for path in _py_files(layer)
        for module in _imported_modules(path)
        if _hit(module, prefixes)
    ]
    assert not violations, "違反分層規則：\n" + "\n".join(sorted(set(violations)))


def test_only_services_commit() -> None:
    violations = []
    for layer in NO_COMMIT_LAYERS:
        for path in _py_files(layer):
            for node in ast.walk(ast.parse(path.read_text(encoding="utf-8"))):
                if (
                    isinstance(node, ast.Call)
                    and isinstance(node.func, ast.Attribute)
                    and node.func.attr == "commit"
                ):
                    violations.append(f"{path.relative_to(APP)}:{node.lineno} 呼叫 commit()")
    assert not violations, "只有 services/ 可以 commit：\n" + "\n".join(violations)


@pytest.mark.parametrize("layer", sorted(FORBIDDEN_IMPORTS))
def test_relative_imports_not_used(layer: str) -> None:
    """一律用絕對 import（from app.xxx import ...），檢查才抓得到。"""
    bad = [
        str(path.relative_to(APP))
        for path in _py_files(layer)
        for node in ast.walk(ast.parse(path.read_text(encoding="utf-8")))
        if isinstance(node, ast.ImportFrom) and node.level > 0
    ]
    assert not bad, f"{layer}/ 使用了相對 import：{bad}"
```

新增層（資料夾）時，把它加進 `FORBIDDEN_IMPORTS`。

### 4.7 文件沒涵蓋時的判斷方式

1. **這段程式改動的原因是什麼？** HTTP 格式變 → `api/`、`schemas/`；流程或權限變 → `services/`；業務規則變 → `domain/`；查詢變 → `repositories/`。不同原因的程式不要寫在同一個函式或類別。
2. **它需要被替換或單獨測試嗎？** 是 → 抽成函式或 `Protocol`，由建構子傳入。
3. **新增一種情況，是「加資料」還是「改分支」？** 能用「加一列表格、加一個函式到清單」處理的，不要改既有的 `if/elif`。
4. **誰擁有這張表？** 不是自己的，就呼叫擁有者 Service 的方法；方法還不存在，寫出需要的簽章（`Protocol`）。
5. 兩種做法都合理：選較簡單的，並在 PR 說明假設。

---

## 5. 後端共用骨架（必須最先完成）

以下檔案目前**不存在**。由一個人完成並合併後，其他模組才開始。

### 5.1 要新增的檔案

```text
backend/app/
  main.py          FastAPI app；register_error_handlers(app)；掛載所有 router，前綴 /api/v1
  core/
    config.py      DATABASE_URL、JWT_SECRET、JWT_EXPIRE_MINUTES（讀環境變數）
    deps.py        Database 單例、get_db()、CurrentUser、get_current_user()、require_roles(*roles)
    errors.py      AppError 與 register_error_handlers()（內容見 4.5）
    jwt.py         create_access_token()、decode_access_token()
  api/__init__.py
  api/auth.py      POST /auth/login
  services/__init__.py
  repositories/__init__.py
  schemas/__init__.py
backend/tests/
  conftest.py      暫存 SQLite、TestClient、登入 helper
  test_architecture.py   （建議）內容見 4.6
```

`requirements.txt` 要加入：`fastapi`、`uvicorn[standard]`、`pydantic`、JWT 函式庫（如 `pyjwt`）、測試用 `pytest`、`httpx`。

### 5.2 認證（**暫定**，前端 `api/auth.js` 已依此格式寫好假資料）

```http
POST /api/v1/auth/login
Content-Type: application/json

{"email": "family1@joycare.test", "password": "password123"}
```

```json
200 {"access_token": "<JWT>", "token_type": "bearer", "role": "family", "name": "張家屬"}
401 {"detail": "帳號或密碼錯誤", "code": "AUTH_INVALID_CREDENTIALS"}
```

- JWT payload 至少含 `sub`（user_id）、`role`、`exp`。
- `get_current_user()` 每次請求都查資料庫的 `users.is_active`；停用帳號回 401，讓已發出的 token 立即失效（Database.md 3.1）。
- 密碼驗證用 `app.core.security.verify_password`，不可字串比對。
- `get_current_user()` 回傳 `CurrentUser`（**暫定**：`@dataclass(frozen=True)`，欄位 `id`、`role`），不回 ORM 物件，避免 session 關閉後存取。
- 前端收到 401 會自動登出並導回登入頁（`frontend/src/api/client.js`）。

### 5.3 Session 依賴

`Database` 只能建立一次（模組層級單例），不要每個請求 new 一個。

```python
# core/deps.py（示意）
db = Database(settings.DATABASE_URL)

def get_db() -> Database:
    return db
```

Service 自己決定用 `db.ReadSession()` 或 `db.WriteSession()`，因為只有 Service 知道這個流程會不會寫入。**不要**在依賴裡直接 yield 一個 Session 給 Controller。

### 5.4 錯誤格式（**暫定**）

前端 `client.js` 讀 `response.data.detail`：字串直接顯示；陣列（Pydantic 422）取每個元素的 `msg` 用「、」串接；其他型別（例如物件）只會顯示「發生錯誤（狀態碼）」。所以後端一律回：

```json
{"detail": "給使用者看的中文訊息", "code": "BOOKING_CONFLICT"}
```

`code` 是給程式判斷用的穩定代碼（大寫底線），前端目前不使用，之後要依錯誤種類分支時用它，不要比對中文訊息。Pydantic 422 保留 FastAPI 預設格式（`detail` 是陣列），不另外處理。

| 狀態碼 | 時機 |
| --- | --- |
| 400 | 請求格式正確但不合理（例：日期早於今天） |
| 401 | 未登入、token 無效或過期、帳號停用、登入帳密錯誤 |
| 403 | 已登入但角色不對，或不是這筆資料的擁有者 |
| 404 | 資料不存在（不是自己的資料也可以回 404，避免洩漏存在與否） |
| 409 | 狀態機非法轉換、預約衝突、重複建立（例：同一筆推薦已有預約） |
| 422 | Pydantic 驗證失敗、字典代碼不存在 |

Service 拋 `AppError(status_code, detail, code)`，由 `register_error_handlers()` 轉成上面的格式。Service 內不要 import FastAPI 的 `HTTPException`（架構測試會擋）。`IntegrityError`（UNIQUE、CHECK、外鍵）在 Service 內捕捉後轉成 409 或 422。

---

## 6. 後端實作規範（跨模組）

### 6.1 每個模組的檔案

檔名以模組名稱命名，以預約模組為例：

```text
app/api/bookings.py                    router = APIRouter(prefix="/bookings", tags=["bookings"])
app/schemas/booking.py                 Pydantic 請求與回應模型
app/services/booking_service.py        BookingService
app/repositories/booking_repo.py       查詢與 add/flush
app/domain/booking_state.py            狀態機（純函式）
tests/test_booking_*.py                domain 單元測試、API 測試
```

新資料夾都要有 `__init__.py`。在 `app/main.py` 用 `app.include_router(router, prefix="/api/v1")` 掛上。完整範例見 4.5。

### 6.2 交易

- 任何會寫入的流程整段用 `with db.WriteSession() as session:`（`BEGIN IMMEDIATE`），**檢查與寫入要在同一個 WriteSession 內**，最後 `session.commit()`。
- WriteSession 一開始就鎖住整個資料庫的寫入，鎖等待上限 5 秒。交易內不要呼叫外部服務或做耗時計算。
- 只讀的流程用 `ReadSession`。
- 跨模組呼叫：把同一個 `session` 傳給對方 Service 的方法；被呼叫的方法**不 commit**，由發起交易的 Service commit。

### 6.3 字典代碼

- 狀態、角色、性別等列舉一律用 `app/domain/enums.py` 的 `StrEnum`，不在程式裡寫字串字面值。資料庫欄位存字串值（VARCHAR），不用資料庫的 ENUM 型別（AD-16）；從資料庫讀出後用 `BookingStatus(row.status)` 轉回列舉。
- 標籤 `T01–T29`、風格 `S1–S5`、條件 `C01–C10`、時段（23 碼）、地區（`TYC/<區>`）、語言，寫入前用 `domain/` 的 `*_CODES` 或 `is_valid_*()` 驗證，不合法回 422。建議寫成 Pydantic validator 放在 `schemas/`。
- 時段衝突一律用 `slots.overlaps()` / `any_overlap()`，不要自己比字串（`LIVE_IN` 與所有時段衝突）。
- 地區用 `domain/areas.py`。`domain/districts.py` 是舊版（代碼沒有 `TYC/` 前綴），**不要使用**。

### 6.4 個資與擁有權

- 家屬只能存取自己 `family_user_id` 底下的被照顧者、評估、推薦、預約、事件、回饋。
- 照服員只能存取 `caregiver_id` 是自己的預約與其事件。
- `care_recipients.health_notes`：照服員只有在預約狀態為 `pending`、`confirmed`、`in_progress` 時可讀。
- 照服員端 API **不可回傳** `assessments.answers`，只能回傳條件與去識別摘要（AD-10）。
- 擁有權檢查放在 Service（需要查資料庫），角色檢查放在 Controller（`require_roles`）。

### 6.5 回應格式（**暫定**）

- 單筆回傳物件，列表直接回傳陣列（前端 `CalendarView.vue` 已依此寫）。需要分頁時再改成 `{items, total}`，並更新本節。
- 欄位名稱用資料庫的 snake_case，不轉 camelCase。
- 日期 `YYYY-MM-DD`；行事曆時間 `HH:MM`（台灣時間）；時間戳 ISO 8601 UTC。
- 代碼原樣回傳（`"pending"`、`"T15"`），中文由前端對照。
- Pydantic 回應模型設 `model_config = ConfigDict(from_attributes=True)`，不要直接回傳 ORM 物件。
- 不提供刪除的資料（帳號、題目）用 `is_active` 軟刪除，不開 DELETE 端點。

### 6.6 測試

- `domain/` 的純函式一定要有 pytest 單元測試（不碰資料庫）。
- Service 的跨模組依賴用 Fake 替換（見 4.5 的 `RecommendationStatusPort`）。
- API 測試用暫存的 SQLite 檔（不是 `:memory:`，因為讀寫是兩個 engine），每個測試跑 `alembic upgrade head` 或 `Base.metadata.create_all` 後灌最小資料。
- 預約衝突要有並行測試，參考 `backend/try_scripts/try_step4.py`。
- 若採用 `tests/test_architecture.py`，提交前要通過。

### 6.7 同步端點

SQLAlchemy 與 SQLite 驅動是同步的。端點一律寫成 `def`，FastAPI 會放進執行緒池執行；寫成 `async def` 並在裡面呼叫 Service，會阻塞整個事件迴圈。

---

## 7. 各模組規格

以下只列規則與端點草案。欄位定義看 `Database.md` 第三節，跨表規則看第五節。端點路徑除行事曆外都是**暫定**，由負責人確認後更新。每個模組的檔案組成與寫法照 4.5。

### 模組 1：帳號

| 方法 | 路徑 | 角色 | 說明 |
| --- | --- | --- | --- |
| POST | `/auth/register` | 公開 | 只接受 `role` 為 `family`、`caregiver` |
| GET | `/me` | 全部 | 目前使用者 |
| GET/POST | `/recipients` | family | 列出／新增自己的被照顧者 |
| GET/PATCH | `/recipients/{id}` | family | |
| GET/PUT | `/caregivers/me/profile` | caregiver | 照服員問卷資料 |
| GET | `/caregivers` | case_manager | 照服員列表 |
| PATCH | `/caregivers/{id}/verify` | case_manager | 設定 `is_verified` |
| PATCH | `/users/{id}/active` | case_manager | 停用／啟用 |

規則：email 重複回 409；`skills` 的 `expert` 最多 8 項且必須有 `years`；`style` 必須 S1–S5 都有、值 1–3；`conditions` 值為 `accept`／`depends`／`refuse`；`gender` 為 `F`／`M`；`district`、`service_areas` 用 `TYC/<區>`。驗證邏輯可參考 `seed.py` 的 `check_caregiver()`，正式版放 `schemas/` 的 validator 與 `domain/` 的驗證函式。

### 模組 2：評估

| 方法 | 路徑 | 角色 | 說明 |
| --- | --- | --- | --- |
| POST | `/recipients/{id}/assessments` | family | 開始新評估（重新評估也是新增，不覆寫） |
| GET | `/assessments/{id}` | family | 含目前 `answers`，用於中途離開後續填 |
| PATCH | `/assessments/{id}/answers` | family | 逐題存檔，`status` 須為 `in_progress` |
| POST | `/assessments/{id}/complete` | family | 產生 `profile`、`summary`，同交易建立推薦 |

規則：

- `build_profile(answers) -> profile` 放 `domain/build_profile.py`，純函式，輸出形狀見 Database.md 3.5。`profile` 只在 complete 時產生一次，之後不改。
- 時段答案用 `slots.expand_groups()` 展開。
- 題號與答案格式依問卷 v1（**問卷內容不在 repo 內，見第 11 節 #10**）。
- `questions` 資料表的去留未定；題目也可以寫成程式內的版本化規格。
- 流程與交易邊界見 2.4。

### 模組 3：推薦

| 方法 | 路徑 | 角色 | 說明 |
| --- | --- | --- | --- |
| GET | `/assessments/{id}/recommendations` | family | 依 `rank` 排序 |

規則：

- 只在評估完成的交易內建立（由 `AssessmentService` 呼叫），建立後只有 `status` 會變。
- 流程：載入所有 `is_active` 的照服員 → 轉成 `CaregiverView` → domain 內硬篩（服務型態、地區、時段、`need` 為 `M` 的能力、性別／語言 required、預算）→ 計分 → 取前 3 名寫入。
- 硬篩與計分各是一組可替換的函式（Strategy，見 4.4），放 `domain/hard_filters.py`、`domain/scoring.py`；`breakdown`、`algo_version`、`round` 一定要寫（模型沒有預設值，`round` 第一輪填 1）。
- 平均評價由 `feedbacks` join `bookings.caregiver_id` 計算，不存欄位；沒有回饋用中性值。
- 計分參數（權重、扣分、中性值）未定，見 Database.md 第七節最後一段。

### 模組 4：預約

| 方法 | 路徑 | 角色 | 說明 |
| --- | --- | --- | --- |
| POST | `/bookings` | family | body：`rec_id`、`start_date`、`end_date`、`time_slot`；`recipient_id`、`caregiver_id` 由推薦推導 |
| GET | `/bookings` | family、caregiver | 各自看自己的；可用 `status` 篩選 |
| GET | `/bookings/{id}` | family、caregiver | |
| POST | `/bookings/{id}/accept` | caregiver | pending → confirmed |
| POST | `/bookings/{id}/reject` | caregiver | pending → rejected |
| POST | `/bookings/{id}/cancel` | family | pending → cancelled |
| POST | `/bookings/{id}/start` | caregiver | confirmed → in_progress |
| POST | `/bookings/{id}/end` | family、caregiver | in_progress → ended |

規則（全部在同一個 WriteSession 內先檢查再寫入）：

- 狀態轉換用 `domain/booking_state.py`（4.5），非法轉換回 409。
- 同一份評估同時只能有一筆**有效**預約（`ACTIVE_STATUSES`：`pending`、`confirmed`、`in_progress`）。
- 同一照服員的有效預約，日期區間重疊且 `any_overlap(time_slot)` 為真者不可並存，回 409。
- `time_slot` 必須是照服員 `available_slots` 的子集。
- `pending` 不設逾期。
- 取消後同一筆推薦能否再預約，見第 11 節 #12（**待決定**）。

### 模組 5：行事曆（前端已完成家屬頁）

端點已由前端 `frontend/src/api/calendar.js` 決定：

| 方法 | 路徑 | 角色 | 說明 |
| --- | --- | --- | --- |
| GET | `/bookings/{booking_id}/events?from=&to=` | family、caregiver、case_manager | 回傳陣列 |
| POST | `/bookings/{booking_id}/events` | family、caregiver | body：`date`、`start_time`、`end_time`、`type`、`note` |
| PATCH | `/events/{event_id}` | family、caregiver | |
| DELETE | `/events/{event_id}` | family、caregiver | |

規則：預約須為 `confirmed` 或 `in_progress`；`date` 介於預約起訖；`end_time > start_time`；`type` 為 `care`／`medical`／`medication`；`created_by` 由 token 取得；個管師唯讀；不做通知。PATCH／DELETE 是否限建立者本人**待決定**。前端 `CalendarView.vue` 目前從網址 `?booking=<id>` 取得預約編號；預約頁完成後，從預約列表用 `router.push({ name: 'family-calendar', query: { booking: id } })` 連過來。

### 模組 6：回饋

| 方法    | 路徑                        | 角色           | 說明                               |
| ----- | ------------------------- | ------------ | -------------------------------- |
| POST  | `/bookings/{id}/feedback` | family       | 預約須為 `ended`；一筆預約一則              |
| GET   | `/feedbacks/flagged`      | case_manager | 已標記且 `handled_status != closed`  |
| PATCH | `/feedbacks/{id}`         | case_manager | 更新 `handled_status`、`handled_by` |

規則：同一交易內計算「同照服員、同 `issue_category`、未結案」的回饋數，達 3 時這組全部設 `is_flagged = True`（設定後不清除）；`issue_category` 為空表示沒有問題，不計入；`handled_status` 只能 `open → in_progress → closed`（狀態轉換同樣用查表，寫成 `domain/feedback_state.py`）。

---

## 8. 前端實作規範

### 8.1 目錄

```text
frontend/src/
  main.js       Pinia 先於 router 安裝（路由守衛才拿得到登入狀態）；Element Plus 使用 zh-tw
  App.vue、assets/main.css
  api/          client.js（共用設定）、auth.js、calendar.js；每個模組一個檔，例如 api/booking.js；只呼叫 client，不處理錯誤顯示
  views/
    LoginView.vue
    family/     家屬頁面（HomeView、CalendarView）
    caregiver/  照服員頁面（HomeView）
    manager/    個管師頁面（HomeView）
  components/   跨模組共用元件（StatusTag、LoadingBlock）
  constants/    status.js：代碼 → 中文與標籤顏色
  router/       index.js：路由、登入與角色檢查（meta 說明在檔案開頭註解）
  stores/       Pinia；目前只有 auth（token、role、isLoggedIn、logout）
  layouts/      MainLayout、AppHeader、AppSidebar
```

### 8.2 新增一個頁面

1. 在 `views/<角色>/` 新增 `XxxView.vue`。
2. 在 `router/index.js` 的 MainLayout `children` 加路由：

```js
{
  path: 'family/bookings',
  name: 'family-bookings',
  component: () => import('@/views/family/BookingsView.vue'),
  meta: { roles: ['family'], title: '我的預約', menu: true, order: 30 },
},
```

`menu: true` 的路由會自動出現在左側選單，不用改 `AppSidebar.vue`。`order` 決定順序，建議依模組編號 ×10。

3. 在 `api/` 新增或擴充對應檔案。

### 8.3 呼叫 API

```js
// api/booking.js
import client from './client'

export function listBookings(params = {}) {
  return client.get('/bookings', { params })
}
```

- `client` 的 `baseURL` 是 `/api/v1`，路徑不要再寫前綴。
- 回應攔截器已經取出 `response.data`，頁面拿到的就是後端 JSON，不要再寫 `.data`。
- 錯誤訊息已由攔截器用 `ElMessage` 顯示，頁面的 `catch` 只負責重設狀態，不要再顯示一次。
- 401 在已登入時自動處理（登出、提示、導回登入頁並帶 `redirect`）；未登入時的 401（例如登入帳密錯誤）不導頁，照一般錯誤顯示訊息。
- 請求逾時 15 秒。
- 錯誤訊息只讀 `detail`：字串直接顯示，陣列取各項 `msg`；其他型別只顯示「發生錯誤（狀態碼）」，所以後端 `detail` 必須是字串（5.4）。

### 8.4 頁面寫法

照 `views/family/CalendarView.vue` 的模式：

- `<script setup>`，Composition API。
- `loading` 與空資料用 `<LoadingBlock :loading :empty empty-text>` 包起來。
- 狀態顯示用 `<StatusTag :map="BOOKING_STATUS" :code="row.status" />`。
- 下拉選單選項用 `toOptions(MAP)`；表格或文字顯示用 `statusLabel(MAP, code)`（查不到就顯示原代碼）。
- 表單用 `el-form` + `rules`，送出前 `await formRef.value.validate().catch(() => false)`。
- 檔案開頭用一行註解說明這個頁面做什麼。
- UI 文字一律繁體中文。

### 8.5 代碼對照

- 新的代碼對照加在 `constants/status.js`，代碼必須與 `backend/app/domain/enums.py` 一致。目前有 `USER_ROLE`、`BOOKING_STATUS`、`ASSESSMENT_STATUS`、`RECOMMENDATION_STATUS`、`EVENT_TYPE`、`HANDLED_STATUS`、`ISSUE_CATEGORY`、`GENDER`、`GENDER_PREF`、`MOBILITY_LEVEL`；尚未涵蓋 `enums.py` 的 `ServiceType`、`NeedLevel`、`SkillLevel`、`SkillYears`、`ConditionResponse`，以及標籤、風格、條件、時段、地區、語言字典。已逐項核對 `status.js` 與 `enums.py`：除 `GENDER`（第 11 節 #1）外，代碼都一致。
- 能力標籤、風格、條件、時段、地區、語言的中文名稱目前只在後端 `app/domain/`。前端需要時有兩種做法，**待決定**：(a) 複製成 `constants/` 下的 JS 檔；(b) 後端提供 `GET /dictionaries` 一次回傳。建議 (b)，避免兩邊不同步。

### 8.6 Lint 與格式

提交前執行 `npm run lint`（oxlint + ESLint，**帶 `--fix`，會直接改檔案**，執行後看 `git diff`）與 `npm run format`（Prettier，只處理 `src/`）。`npm run test:unit` 預設是 watch 模式，一次性執行用 `npm run test:unit -- --run`。

---

## 9. 開發流程與協作

### 9.1 新增一個後端功能的順序

由內而外，每一步都可以單獨測試：

1. 讀第 7 節該模組的規則與 `Database.md` 相關章節；列出要新增的端點與會寫入的資料表。
2. **domain**：把規則寫成純函式（狀態轉換、計分、驗證），先寫單元測試。
3. **schemas**：請求與回應模型，字典代碼用 validator 驗證。
4. **repositories**：需要的查詢與 `add`。
5. **services**：串流程。開 Session、擁有權檢查、呼叫 domain、跨模組呼叫、`AppError`、commit。
6. **api**：Controller 與 provider，在 `main.py` 掛 router。
7. **API 測試**：正常路徑、權限（錯誤角色、別人的資料）、非法狀態、衝突。
8. **前端**：`api/*.js` → `views/` → `router/index.js` → 必要時 `constants/status.js`。
9. 本機跑 `pytest`、`npm run lint`、`npm run test:unit`，再開 PR。

### 9.2 PR 自查清單

- [ ] `pytest` 全過（若有採用，包含 `test_architecture.py`）
- [ ] 新增的 domain 函式有單元測試
- [ ] 寫入只發生在自己擁有的資料表；改別人的表是呼叫對方 Service
- [ ] commit 只在 Service，整個流程一個 `WriteSession`，檢查與寫入在同一個交易內
- [ ] 沒有狀態、角色、代碼的字串字面值；狀態變更經過 domain 轉換函式
- [ ] 錯誤都是 `AppError`，回應為 `{detail, code}`
- [ ] 回傳 Pydantic schema，不回 ORM 物件；照服員端沒有 `answers`
- [ ] 端點是 `def`，不是 `async def`
- [ ] 沒有修改 `app/models/` 與 `alembic/`（需要時先通知遷移維護者）
- [ ] 前端 `npm run lint`、`npm run format`；UI 文字為繁體中文
- [ ] PR 說明列出做了哪些「暫定」或「待決定」的假設，並已更新本文件

### 9.3 協作規則

- 改資料表：先改 `app/models/`，通知遷移維護者（目前是成員 3）產生遷移檔，不要自己 `alembic revision`。
- 新增模型檔要在 `app/models/__init__.py` 匯入。
- 改到別人模組擁有的表：在對方 Service 新增方法，並請對方 review。
- 決定了本文件標「暫定」或「待決定」的項目，直接改這份文件並在 PR 說明。
- 不 commit：`.venv/`、`joycare.db*`、`__pycache__/`、`node_modules/`（已在 `.gitignore`）。

---

## 10. 交給 AI 的提示詞範本

```text
你在 JoyCare 專案中實作「模組 4：預約」的後端與前端。

必讀文件（已附上）：
- docs/dev-guide.md（開發規範；第 4 節是物件導向設計原則）
- backend/doc/Database.md（資料表、跨表規則、狀態機）
- backend/doc/Joycare_backend_usage.md（Session 用法、字典代碼）

要做的事：
1. 後端：app/domain/booking_state.py、app/repositories/booking_repo.py、
   app/services/booking_service.py、app/schemas/booking.py、app/api/bookings.py，
   並在 app/main.py 掛上 router。
2. 依 dev-guide.md 第 7 節「模組 4」的端點與規則實作；檔案形狀照 4.5 的垂直切片。
3. domain 與衝突檢查要有 pytest 測試；跨模組依賴用 Fake 測試。
4. 前端：views/family/BookingsView.vue、views/caregiver/BookingsView.vue、api/booking.js，
   並在 router/index.js 加路由。
5. 完成後用 3～5 行說明：每個類別的責任、它依賴誰（介面或具體實作）、為什麼這樣切分。

限制：
- 依 dev-guide.md 第 4 節的物件導向原則設計：分層依賴方向、SOLID、優先使用 4.4 列出的設計模式；
  需要偏離時說明理由。若專案有 tests/test_architecture.py，完成後執行 pytest 確認通過。
- 不可修改 app/models/ 與 alembic/；需要改資料表時先停下來告訴我。
- 只能寫入 bookings；改 recommendations.status 要呼叫 RecommendationService 的方法，
  若該方法還不存在，列出你需要的方法簽章（寫成 Protocol），不要自己寫入 recommendations。
- 不可自創錯誤格式、認證方式或回應包裝，照 dev-guide.md 第 5、6 節。
- 遇到文件標「待決定」的規則，選一個做法並在最後列出你的假設。
```

---

## 11. 已知不一致與缺漏

開工前要處理，或至少知道：

| # | 問題 | 位置 | 建議 |
| --- | --- | --- | --- |
| 1 | 前端性別代碼是 `male`／`female`，後端是 `F`／`M` | `frontend/src/constants/status.js` 的 `GENDER` | 改成 `F`、`M` |
| 2 | `requirements.txt` 沒有 FastAPI、uvicorn、Pydantic、JWT、pytest | `backend/requirements.txt` | 第 5 節的骨架一起加 |
| 3 | `domain/districts.py` 仍存在，代碼沒有 `TYC/` 前綴，與 `areas.py` 重複 | `backend/app/domain/districts.py` | 刪除 |
| 4 | `intro` 長度：模型與遷移是 `String(50)`，Database.md 寫 `VARCHAR(150)` | `models/account.py`、Database.md 3.3 | 決定一個值，改另一邊 |
| 5 | `recommendations.round`、`breakdown` 模型沒有 `default`，Database.md 寫預設 `1`、`{}` | `models/recommendation.py` | 補 `default` 或改文件 |
| 6 | `app/__Init__.py` 大寫 I，在大小寫敏感的檔案系統（Linux、Docker）上不是 `__init__.py` | `backend/app/` | `git mv` 改名 |
| 7 | README 的後端文件連結檔名錯誤（`joycare-backend-usage.md`） | 根目錄 `README.md` | 改成 `backend/doc/Joycare_backend_usage.md` |
| 8 | 舊遷移檔 `3c9af0e37d9d_initial_schema.py` 在工作目錄已刪除但未 commit；若別人留著，會出現兩個 head | `backend/alembic/versions/` | commit 這個刪除 |
| 9 | 登入是假資料，只接受 `test@example.com` / `123456`，且固定回傳 `role: 'family'`，無法測試照服員與個管師登入 | `frontend/src/api/auth.js` | 後端登入完成後換回檔案內註解的實作（`client.post('/auth/login', { email, password })`，與 5.2 的格式一致） |
| 10 | Database.md 引用的「系統決策統整文件 v0.1」（AD-1～AD-18、B-6、Q1～Q11）與「問卷 v1」不在 repo 內，AI 無法讀到 | — | 放進 `docs/`，或把模組需要的部分摘進本文件 |
| 11 | 錯誤格式：先前決議是 `{"detail": {"code", "message"}}`，但前端 `client.js` 只處理 `detail` 為字串或陣列 | 5.4、`frontend/src/api/client.js`、Database.md | 本文件採 `{"detail": "<中文訊息>", "code": "<代碼>"}`（**暫定**，前端不用改）；團隊確認後同步 Database.md |
| 12 | `bookings.rec_id` 是 UNIQUE，但家屬取消後推薦被改回 `recommended`；同一推薦再預約會 `IntegrityError` | `models/booking.py`、Database.md 第七節 | 二選一：(a) 取消時推薦改 `not_selected`（簡單，家屬少一位可選）；(b) 把 UNIQUE 改成只對有效狀態成立的 partial unique index。由預約模組負責人與資料庫維護者決定 |
| 13 | 只有 `pending` 能取消；`confirmed` 之後家屬沒有取消路徑 | 模組 4 | **待決定**是否允許，並定義對推薦與行事曆的影響 |
| 14 | `tests/` 目錄、`conftest.py`、`pytest` 設定尚未建立 | `backend/` | 第 5 節骨架一起建，並視需要放入 `test_architecture.py`（4.6） |