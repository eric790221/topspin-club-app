# Topspin Club PWA（iPhone 試用版）
- 全部檔案放在同一個資料夾，用 **HTTPS** 網址公開（例如 GitHub Pages、Netlify、Cloudflare Pages）。iOS 只有 HTTPS 才會啟用離線（service worker）。
- iPhone 用 Safari 打開網址 → 分享 → 加入主畫面（見 install-iphone-zh.png）。
- 直達某個畫面：`?role=coach&tab=students`、`?role=academy`、`?lang=en`。
- 原始碼：../pwa-src（`node build.mjs` 重新產生 index.html、sw.js、manifest）。
