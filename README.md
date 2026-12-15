# 高中生小論文：圖書館資源探索島 × Big6 AI 導航

單一 HTML 互動學習頁面，透過 GitHub Pages 發布。

- 入口檔案：`index.html`
- 外部資源皆由 CDN 載入（Tailwind CSS、Google Fonts、Font Awesome、Marked.js、Firebase SDK）
- AI 問答由 Firebase AI Logic（Gemini Developer API + App Check）提供，學生免填 API key；頁面保留選填的自填 key 備援，key 只保存在使用者瀏覽器的 localStorage。
- 雲端同步已啟用：Firebase 專案 library-exploration-island（Firestore asia-east1、匿名驗證），firebaseConfig 已嵌入 index.html，安全規則見 firestore.rules；離線時自動以本機工作階段紀錄模式運作。
