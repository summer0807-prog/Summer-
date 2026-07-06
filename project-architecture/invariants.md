# Invariants

1. **核心體驗（invariant 7 保護）**：送出留言必須真的 insert 進 Supabase `messages` 表、載入必須真的 select——不准 mock、不准佔位。
2. **單一檔案**：整個 App 就是一個 `index.html`（HTML+CSS+JS 同檔），不引入 build 工具、不拆檔。
3. **名字是常數**：`NAME = "Summer"` 寫死在程式裡；本頁沒有身分系統。
4. **排序**：留言列表恆為新到舊（`created_at` desc）。
5. **安全邊界**：前端只持有 anon key（設計上可公開）；資料存取權限完全由 Supabase RLS 決定，前端不自行實作權限邏輯。
6. **渲染安全**：留言內容一律以 textContent 寫入 DOM，不用 innerHTML 帶入使用者輸入（防 XSS）。
7. **部署形態**：純靜態，直接可被 GitHub Pages 與 file:// 開啟，無任何伺服器端程式。
