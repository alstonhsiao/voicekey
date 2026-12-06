# AGENTS

> Governance Hub for this project. Read this file first in every new session.

## Mission
語音轉文字工具（Grok STT + Cerebras LLM，macOS 主力）。
**主力方案**：VoiceKey（`voicekey/`，原 approach-7 / WhisperVoice）— 原生 Swift/AppKit 版，已部署於本機 `/Applications`；測試以 `voicekey/test.sh` 為準。管線：錄音→Grok STT→Cerebras LLM→拼音詞彙→自動貼上。功能與前代 Python 版對等（OpenCC 層省略）。bundle id `com.alston.VoiceKey`；舊 WhisperVoice 資料（App Support 詞彙檔、keychain、session DB）首次啟動自動遷移。部署與驗證紀錄見 `docs/agent-progress.md`，未完成的部署後驗證見 `todo.md`。
**分發**：`./package.sh && ./make-distribution.sh` → `voicekey/dist/VoiceKey-macOS-YYYYMMDD.{zip,dmg}`。**zip/dmg 不進 git**（本機產物，跨機用 AirDrop/USB 傳）；說明文件進 git：`voicekey/dist/INSTALL-zh-TW.md`。
**歷史方案**：approach-3（Windows）與 approach-6（macOS Python）原始碼已於 2026-07-22 移除；設計、決策與踩坑摘要見 `docs/archive/approach-3-windows.md`、`docs/archive/approach-6-macos.md`。Git 歷史保留完整 source，目前不保留可直接執行的退路。
**架構**：Grok STT（第一層）→ Cerebras LLM（第二層修正）→ 拼音詞彙（第三層精修）。

## Always-On Rules
- **文件索引慣例**：僅專案根目錄可有 `README.md`；其餘資料夾以 `INDEX.md` 為路由索引（無內容需求可省略）。
- Keep this file concise: governance only; move details to spoke modules.
- Treat secrets and production credentials as strictly local and non-committable（`env.local` 永不進 git）。
- Prefer changes inside `voicekey/`。
- Prioritize high-risk constraints and validation steps before implementation.
- If requirement is unclear and risk is non-trivial, mark as `NEED_REVIEW` instead of guessing.
- **Repo 在 iCloud 目錄時**：`git status` / ahead-behind / `rev-list` 可能卡住；用 `git -c status.aheadBehind=false`，或在 `/tmp` 複本上 commit/push。

## Default Execution Flow
1. Read `AGENTS.md` (this file).
2. Open only the relevant spoke modules from the quick map.
3. For large directories, read their `INDEX.md` first, then drill down minimally.
4. After work, update `docs/agent-progress.md` and keep governance docs aligned.

## Quick Map
| Spoke | Path | When to Read |
|---|---|---|
| Docs Index | `docs/INDEX.md` | Agent 文件路由 — 讀此再鑽入 spoke。 |
| Context | `docs/agent-context.md` | Stack profile, key paths, current module overview. |
| Operations | `docs/agent-operations.md` | Non-negotiable rules, execution order, validation. |
| Progress | `docs/agent-progress.md` | Recent work, open TODOs. |
| TODO | `todo.md` | 中/低優先未完成項。 |
| VoiceKey 安裝/建置 | `voicekey/INDEX.md` | 簽章、build、本機安裝、分發入口；新 session 開工必讀。 |
| 跨機安裝 | `voicekey/dist/INSTALL-zh-TW.md` | 目標 Mac 無需 Xcode 的安裝步驟。 |
| Xcode 踩坑 | `voicekey/TROUBLESHOOTING-xcode.md` | 錄音/簽章/build/選單列確認解法。動到這些前必讀。 |
| 待真人/跨機 | `voicekey/ISSUES-xcode.md` | 需真人操作或跨機驗證項。 |
| Archived Plans | `docs/archive/INDEX.md` | 已完工施工藍圖（歷史參考）。 |
| 治理細則 | `docs/agent-governance.md` | troubleshooting 升格規則、路徑檢查與瘦身協議。 |

## Key Architecture Decisions
- **Grok STT 無 `prompt` 欄位**：用 `keyterm` 傳詞彙 hint；繁簡與修正交 Cerebras 第二層。
- **Cerebras fallback**：API 失敗降級回原始 STT，不崩潰。
- **VoiceKey 貼上**：NSPasteboard + CGEvent Cmd+V（需輔助使用授權）；Carbon 熱鍵免輸入監控。
- **簽章**：self-signed `VoiceKey Self-Signed`（`setup-signing-cert.sh`），避免 ad-hoc 每次 rebuild 掉輔助使用授權。未 notarize；跨機首次右鍵「開啟」。
- **config.local.json**：App Support deep merge，多機麥克風等本機覆蓋，不同步。
- **第三層拼音詞彙**：無聲調全拼音 + 同字數 fuzzy；mtime 熱重載；失敗降級原文。
- **DerivedData**：固定 `~/Library/Developer/VoiceKey-DD`（不可放 iCloud 同步的專案目錄內）。

## 派工與停損

1. 派工門檻：預估要讀超過 5 個檔案或 50KB、或需要掃整個目錄時，
   派 subagent，主對話只收結論；低於門檻自己做，不要為小事派工。
2. 派工三件套：每次派 subagent 必須寫明 (1) 目標與動機 (2) 驗收條件
   (3) 回報格式——只回結論 + 檔案:行號，長產物落檔傳路徑。
3. 停損線：同一子任務用同一種方法連錯兩次，停止重試；
   帶完整失敗軌跡（做了什麼、錯誤訊息、已排除什麼）回報使用者，
   不得換個小花樣試第三次。

- 正例（該派工）：追查「錄音→STT→LLM→貼上」管線某一段失效，需橫跨 `voicekey/VoiceKey/` 下 `Audio/`、`Core/`、`Providers/`、`Paste/` 多個 Swift 檔並對照 `voicekey/TROUBLESHOOTING-xcode.md` → 派 subagent 調查，主對話只收根因結論 + 檔案:行號。
- 反例（不該派工）：只修改 `voicekey/dist/INSTALL-zh-TW.md` 的一段安裝步驟，或調整 `scripts/test_cerebras.py` 一個參數 → 自己直接做。

## 文件維護規則

### 文件修改權限

修改任何治理文件前，先聲明該檔屬於哪一級。

| 級別 | 範圍 | 規則 |
| ---- | ---- | ---- |
| 🟢 可自行修改 | 各 INDEX.md 的檔案清單、快速地圖的路徑、README 使用說明 | 事實性內容，改完在回報中列出即可 |
| 🟡 改前必須先問使用者 | 高風險規則區（本檔 Always-On Rules、Key Architecture Decisions）、`docs/agent-operations.md` 的 Non-Negotiable Rules、`voicekey/VoiceKey/Resources/config.json`（模式與 prompt 定義，`NEED_REVIEW`：是否應納入三層詞彙檔） | 即使只是「精簡措辭」也要先問，不得擅自改寫或弱化 |
| 🔵 只准追加，不准自行刪改 | `voicekey/TROUBLESHOOTING-xcode.md` 既有條目、各文件的 NEED_REVIEW 標記 | 新教訓往後追加；認為某條過時，追加「建議歸檔」標註並提報，不得直接刪。經使用者明確核准後，由 agent 執行歸檔搬移 |

### troubleshooting 升格規則

事故完整經過寫進 `voicekey/TROUBLESHOOTING-xcode.md`，符合條件才升格到本檔；完整規則見 `docs/agent-governance.md`。

### 路徑檢查與瘦身協議

例行維護時驗證本檔與各 INDEX.md 的路徑，troubleshooting 檔過大時提名歸檔；完整協議見 `docs/agent-governance.md`。

## Escalation & Review
- `NEED_REVIEW`: conflicting specs, missing credentials, or potentially destructive changes.
- Keep historical details out of this hub; store them in spoke modules or archive.
