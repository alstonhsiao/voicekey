# Agent 治理細則

> 本檔收納 Hub（`../AGENTS.md`）「文件維護規則」章節外移的細則。
> 文件修改權限表屬高風險規則，仍留在 Hub，未外移。

## troubleshooting 升格規則

本專案的 troubleshooting 檔為 `../voicekey/TROUBLESHOOTING-xcode.md`。

- 完整事故經過一律寫進 `voicekey/TROUBLESHOOTING-xcode.md`（追加新條目，附日期）。
- 符合下列任一條件時「升格」：同類坑第二次發生、或屬高風險事故。
  升格 = 在 Hub 對應規則後追加一行反例 + troubleshooting 條目編號。
- 未升格的教訓留在 troubleshooting 檔即可，不要把 Hub 當事故簿。

## 路徑檢查與瘦身協議

- 路徑檢查：例行維護時，逐一驗證 Hub 與各 INDEX.md 中提到的檔案路徑
  是否存在；失效路徑立即修正，無法確定則標 NEED_REVIEW。
- 瘦身觸發：troubleshooting 檔超過約 600 行、或「建議歸檔」標註累積
  5 條以上時，agent 主動列提名表 | 條目 | 建議 | 理由 | 給使用者裁決。
- 瘦身執行：獲准條目由 agent 搬移至 docs/archive/（搬移不刪除）。
- 瘦身判準：區分「場景過時」（可歸檔）與「教訓仍通用」（保留，甚至升格），
  提名表逐條說明屬於哪種。
