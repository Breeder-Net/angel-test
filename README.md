# 高中單字閱讀測驗網站

靜態網站，無需 build。部署到 Cloudflare Pages 後，使用者用瀏覽器開網址、登入即可使用。
已完成記號與複習單字依帳號分開，存在使用者裝置的瀏覽器本機（localStorage）。

## 檔案
- `index.html`：網站主頁（閱讀測驗、工具列、複習單字、登入）
- `accounts.js`：登入帳號名單，直接編輯這裡新增帳號或改密碼

## 上線步驟（帳號持有人自己操作，不需把密碼給任何人）
1. GitHub 建立一個 private repo，把 `index.html`、`accounts.js`、`README.md` 放進 repo 根目錄並 push。
2. Cloudflare 後台 → Workers & Pages → Create → Pages → Connect to Git，選這個 repo 並授權。
3. 部署設定：Framework preset 選 None；Build command 留空；Build output directory 填 `/`（根目錄）。
4. Save and Deploy，完成後會得到 `https://<專案名>.pages.dev` 網址。
5. 用瀏覽器開網址，以範例帳號 demo / demo123 登入測試；確認正常後，把 `accounts.js` 改成正式帳號名單再 push 一次。
6. 把網址給使用者；iPad Safari 可用「加入主畫面」做桌面圖示。

## 之後更新
- 改內容或帳號：編輯檔案 → commit → push，Cloudflare 自動重新部署，網址不變。
- 使用者本機記錄不受部署影響（除非清除瀏覽器資料或換裝置）。
