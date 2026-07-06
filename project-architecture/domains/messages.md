# Domain: messages

## 資料模型（Supabase 表 `messages`，由使用者在 Dashboard 建立）
| 欄位 | 型別 | 說明 |
|---|---|---|
| id | bigint/uuid | 主鍵（Supabase 預設） |
| name | text | 發文者名字，前端固定送 NAME 常數 |
| content | text | 留言內容 |
| created_at | timestamptz | `UNKNOWN: 使用者建表時是否保留預設欄位，待 phase 5 實測確認`；排序依賴它 |

## Ownership
- 表結構與 RLS：**使用者**（Supabase Dashboard），本專案程式不做 migration。
- 讀寫路徑：前端 supabase-js → PostgREST。寫入 = `insert({name, content})`；讀取 = `select('*').order('created_at', desc)`。

## 邊界
- 前端不刪、不改既有留言（無 update/delete 路徑）。
- 任何持有網址者都可讀寫（課堂用途，已由使用者拍板）。
