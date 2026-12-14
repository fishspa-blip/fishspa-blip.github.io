# 高中生小論文：圖書館資源探索島 × Big6 AI 導航

單一 HTML 互動學習頁面，透過 GitHub Pages 發布。

- 入口檔案：`index.html`
- 外部資源皆由 CDN 載入（Tailwind CSS、Google Fonts、Font Awesome、Marked.js、Firebase SDK）
- AI 問答採用「使用者自行填入 Gemini API key」：key 只保存在使用者瀏覽器的 localStorage，不寫入程式碼與公開 repo。
- 雲端同步（Firestore 匿名驗證）程式已內建：將 Firebase Console 的 firebaseConfig 貼入 index.html 的 EMBEDDED_FIREBASE_CONFIG 即可啟用，安全規則見 firestore.rules；未設定時自動以本機工作階段紀錄模式運作。
