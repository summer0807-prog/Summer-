# ADR: GitHub Pages 部署（public repo `class-wall`）

日期：2026-07-06 ｜ 狀態：accepted ｜ 層級：deploy

## 決定
推上 GitHub public repo `class-wall`，以 GitHub Pages（main branch, root）發佈；使用者提供 fine-grained PAT 由 agent 代為建 repo、push、開 Pages。

## 理由 / trade-off
- ✅ 免費、零設定的靜態託管，拿到公開網址。
- ⚠️ 免費版 Pages 要求 repo public → 程式碼（含 anon key）公開。anon key 可公開屬正常設計，但 RLS 全開 + 網址公開 = 任何人可寫入牆上（已於 Plan 拍板接受）。
- ⚠️ PAT 屬敏感憑證：只在部署當下使用，**不寫入任何檔案、不進 git**，用完即棄。

## 拍板
使用者於 Plan 階段選「給我 Fine-grained PAT」。
