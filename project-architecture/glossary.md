# Glossary

- **留言（message）**：一筆 `{name, content}` 記錄，存於 Supabase `messages` 表。
- **牆（wall）**：index.html 下方的留言列表，新到舊。
- **NAME 常數**：程式內寫死的發文者名字，本專案為 `"Summer"`。
- **anon key**：Supabase 公開金鑰，可放前端；權限由 RLS 管。
- **RLS**：Row Level Security，Supabase 資料列權限，由使用者在 Dashboard 設定（本專案假設 anon 可 select + insert）。
