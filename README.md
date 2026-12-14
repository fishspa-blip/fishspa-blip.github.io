# 高中生小論文：圖書館資源探索島 × Big6 AI 導航

單一 HTML 互動學習頁面，透過 GitHub Pages 發布。

- 入口檔案：`index.html`
- 外部資源皆由 CDN 載入（Tailwind CSS、Google Fonts、Font Awesome、Marked.js、Firebase SDK）
- AI 問答採用「使用者自行填入 Gemini API key」：key 只保存在使用者瀏覽器的 localStorage，不寫入程式碼與公開 repo。
- Firebase 雲端設定未內含，頁面會以本機工作階段紀錄模式運作。
