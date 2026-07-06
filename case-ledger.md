# Case Ledger（MTM §7 硬 gate）

| 日期 | Task | 分級 | 一次過? | 幻覺數 | 欄位抓到/漏掉什麼 | Escalation 價值 |
|---|---|---|---|---|---|---|
| 2026-07-06 | class-wall MVP＋Pages 部署 | T3 | 部署段 3 次往返（PAT 權限漏設、Chrome 全程斷線、api.github.com 被沙箱擋） | 0（phase 6 audit CLEAN，無 phantom code） | `preconditions.verified_by` 抓到 P2 沙箱不可驗 → 改由使用者實測閉合，避免 promise-PASS；`E4` 誠實留 PARTIAL 交 audit | 高：Plan 三問（目的/表狀態/推送方式）直接省掉建表與部署的盲試；repo 中途由使用者改指定 `Summer-`，因 escalate 早、零 rollback 成本 |
