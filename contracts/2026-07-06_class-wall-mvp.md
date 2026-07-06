# MTM Contract: class-wall MVP — 課堂留言牆單頁 App＋部署

## status
stage=6-verify | blast_radius=T3（命中可觀察觸發：公開上架；不自降） | blocked_on=[] |
unverified_preconditions=[] | open_escalations=[]

## intent
使用者打開網頁，輸入留言按「送出」後，留言以「Summer：內容」出現在列表最上方；重新整理後留言仍在（真的存進 Supabase）。

## affected_layers
- 改：screen（index.html，新建）
- 改：deploy（GitHub repo + Pages，新建）
- 不動：entity / schema / migration（messages 表由使用者建，程式不碰結構）
- 不動：env·secrets（anon key 依設計放前端；PAT 不落檔）
- 不動：service / endpoint / cron / cache（皆不存在）

## preconditions
- P1 資料夾已掛載（GoogleDrive/123）　verified_by: request_cowork_directory 回傳成功（本 session）
- P2 messages 表存在且 RLS 允許 anon select+insert　verified_by: 2026-07-06 公開網址實測（使用者操作＋截圖）：insert「測試123」成功、select 顯示含他人（JUDY 11:30）之既有留言 → **CLOSED**
- P3 GitHub fine-grained PAT　verified_by: 使用者提供後 push 成功（remote main=7457e3a，git ls-remote 實測）→ **CLOSED**

## schema_assumptions
- A1 表有 `name` text、`content` text 欄　source: 使用者需求原文「insert {name, content}」
- A2 表有 `created_at` 預設欄（排序依賴）　source: phase 5 實測截圖顯示每則留言帶時間戳（7/6 上午11:36 等）→ **CONFIRMED**
- A3 anon key 未過期　source: JWT payload exp=2098814279（2036 年）→ 有效

## cross_module_contract
- emit：前端 → PostgREST `POST /rest/v1/messages`（body: {name, content}）
- listen：前端 ← `GET /rest/v1/messages?select=*&order=created_at.desc`
- 我假設別人做：Supabase 端 RLS 放行 anon 兩條路徑；CORS 由 Supabase 全開（含 file:// 的 null origin）
- 別人假設我做：無（無其他消費者）

## expected_outcome
- E1 開頁載入既有留言，新到舊
  verifiable_by: 公開網址開頁觀察列表
  observed_result: PASS — 截圖：測試123（11:36）排在 JUDY（11:30）之上，新到舊成立
- E2 輸入文字按送出 → insert 成功，列表自動重載且新留言在最上
  verifiable_by: 實際送一則測試留言，看畫面
  observed_result: PASS — 使用者於公開網址送出「測試123」，立即出現於列表頂端（截圖）
- E3 重新整理後留言仍在
  verifiable_by: reload 後仍見該留言
  observed_result: PASS — 使用者依驗證步驟 reload 後回報截圖；且更早留言（JUDY）跨 session 仍在，持久化成立
- E4 負路徑：空白輸入不送出；API 錯誤時畫面顯示錯誤訊息（不是靜默失敗）
  verifiable_by: 空白按送出觀察；錯誤路徑以程式碼審視
  observed_result: PARTIAL — 程式碼層有擋（trim 後空字串 return；error.message 顯示於 #status）；未做實機斷網測試 → 帶進 phase 6 audit 檢視
- E5 Pages 公開網址可開且功能同本機
  verifiable_by: 開公開網址實測
  observed_result: PASS — https://summer0807-prog.github.io/Summer-/ web_fetch 取得頁面（本 session）＋使用者實際操作成功
  備註：Chrome 擴充功能全程連不上，E1–E3 的觀察者為使用者本人（截圖為證），非 agent 直接觀測

## confidence
overall: high（P2/A2 已由實測閉合）。殘留低信心子題：E4 錯誤路徑僅程式碼審視、未實機演練 → 交 phase 6 audit。

## escalation
等 user 拍板：無（Plan 已閉合三個 fork）。
立刻停下回報：P2 實測失敗（表不存在/RLS 擋）→ 給 SQL 請使用者執行；PAT 權限不足；Pages 開通失敗。

## grounding
- MTM v0.7 CORE（https://nicemeetapp.com/mtm/，本 session 讀取）
- 使用者需求原文（名字常數、UI 規格、insert/select 行為、CDN、部署）
- Plan 問答（目的=練習流程；表已建好；PAT 部署）
- ADR ×2（infra / deploy）

## rollback_plan
- code：git revert / 刪除 class-wall 資料夾（綠地，無既有系統受影響）
- schema：不適用（程式不動 schema）
- env：PAT 用後即棄；若外洩疑慮，使用者於 GitHub 撤銷即可

## test_plan
- local：Chrome 開 file:// 頁面，E1–E4 實測（=本專案的「本機預覽」）
- staging：無（靜態頁無 staging）
- prod：Pages 公開網址跑 E5
