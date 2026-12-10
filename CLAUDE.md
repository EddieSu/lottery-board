# lottery-board

> 分流：公司

SHEICO 抽獎活動的公開結果頁，由 Factory-OT 的抽獎模組產生、自動推上來，GitHub Pages 從 `main` 發布。背景見 `README.md`。

## OpenProject

目前沒有對應的 OpenProject 專案。

## 這個 repo 的規則

- **不要手改頁面**：`index.html` 與 `event-<活動編號>/index.html` 都是 Factory-OT 的 `tools/publish-board.sh` 整份寫入的，手改的內容下一次發布就會被蓋掉。要改版面、欄位或搜尋行為，改 Factory-OT 的 `app/src/app/api/lottery/events/[id]/board-html/route.ts`。
- **發布腳本直接 push 到 `main`**：它先 `git pull origin main` 再 commit，不經 PR。這裡只加文件類的檔案，不要動它寫的檔案或改寫 `main` 的歷史，否則它下一次 pull 會失敗。
- **這個 repo 是 public，Markdown 也會被 GitHub Pages 轉成公開網頁**：文件裡不寫員工姓名、密碼、權杖，也不寫內網主機名稱與內部網址。
- **Markdown 裡不要出現兩個左大括號連在一起，或左大括號接百分號**：GitHub Pages 用 Jekyll 建置，這兩種寫法會被當成 Liquid 樣板語法，建置失敗時頁面就停止更新。
- **驗證**：沒有建置與自動化測試。用瀏覽器開 `index.html`，在搜尋框輸入頁面上的一個工號，確認那一筆標成綠底。
