# 💬 class-wall — 課堂留言牆

單檔靜態網頁 App：輸入留言 → 寫入 Supabase `messages` 表 → 列表新到舊顯示「名字：留言」。

- 打開方式：直接雙擊 `index.html`，或部署到 GitHub Pages。
- 名字常數：`index.html` 內的 `NAME`（目前為 `Summer`）。
- 後端：Supabase（anon key 在前端屬正常設計，權限由 RLS 控管）。
- 開發方法論：MTM v0.7（見 `project-architecture/` 與 `contracts/`）。
