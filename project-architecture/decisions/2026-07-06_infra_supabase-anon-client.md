# ADR: 純前端單檔 + Supabase anon client（CDN 版）

日期：2026-07-06 ｜ 狀態：accepted ｜ 層級：infra

## 決定
不架任何後端，index.html 直接用 `@supabase/supabase-js@2`（jsDelivr CDN, UMD）以 anon key 連 Supabase REST。

## 理由 / trade-off
- ✅ 最簡：一個檔案即完整 App，符合課堂練習與 GitHub Pages 靜態部署。
- ✅ anon key 本來就設計為可公開；安全交給 RLS。
- ⚠️ 代價：無法在前端隱藏金鑰以外的能力控制——RLS 若設成全開，任何人可寫入（使用者已知情拍板，課堂用途可接受）。
- ⚠️ 無 realtime 訂閱（刻意不做，降低範圍）；送出後以重新 select 更新。

## 拍板
使用者於 Plan 階段確認：表已建好、anon 可讀寫；目的為練習完整流程。
