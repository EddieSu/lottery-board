# lottery-board

SHEICO 抽獎活動的公開結果頁。抽獎結束後，員工不用登入，用手機打開網址、輸入自己的工號，就能查到自己有沒有中獎、中的是哪一個獎。

## 這是什麼

這個 repo 只放靜態網頁，沒有程式。頁面由 Factory-OT 的抽獎模組產生，Factory-OT 那邊的發布腳本把最新的頁面推進這個 repo，GitHub Pages 再把它發布成公開網頁。

頁面是單一 HTML 檔，抽獎結果以 JSON 內嵌在檔案裡，打開時不呼叫任何 API。畫面上有：

- 活動名稱與活動日期。
- 進度條：這場活動總共要發出幾份獎品、已經發出幾份、百分比。
- 每個獎項一張卡片：獎項等級（頭獎、貳獎……）、金額、「已抽出／數量」，以及每位得主的品項序號與工號。
- 依工號搜尋的輸入框：輸入完整的工號，符合的那一筆會標成綠底；找不到時顯示 Not found。

公開頁只顯示工號，不顯示員工姓名，原因見 `docs/adr/0002-show-employee-id-only.md`。

## 誰在用

- 全廠員工：抽獎結束後查自己的結果。
- 負責抽獎活動的行政人員：在 Factory-OT 登記得主，頁面由發布腳本自動更新，不必自己上傳。

## 跑在哪裡

- 公開網址：https://eddiesu.github.io/lottery-board/ （Factory-OT 的 `app/.env.example` 裡 `NEXT_PUBLIC_LOTTERY_BOARD_URL` 的值）。GitHub Pages 從 `main` 分支發布。
- 目前根目錄的 `index.html` 是 2026 Khmer New Year（活動日期 2026-04-11）的結果，最後一次更新是 2026-05-02。
- Factory-OT 在 2026-05-02 把發布方式改成每場活動一個資料夾：`event-<活動編號>/index.html`，網址是 `https://eddiesu.github.io/lottery-board/event-<活動編號>/`。repo 裡目前還沒有這種資料夾，也就是新版發布腳本還沒推過。

## 頁面怎麼產生、怎麼更新

1. Factory-OT 提供 `GET /api/lottery/events/<活動編號>/board-html`，免登入，回傳整頁 HTML。只有進行中（`active`）或已完成（`completed`）的活動可以匯出。程式在 Factory-OT 的 `app/src/app/api/lottery/events/[id]/board-html/route.ts`。
2. Factory-OT 的 `tools/publish-board.sh <活動編號> EddieSu/lottery-board` 抓這份 HTML 寫進這個 repo，內容有變才 commit 並 push 到 `main`，內容沒變就跳過。腳本設計成由 Factory-OT 的 PROD 主機用 cron 定時執行，每場活動排一行。
3. GitHub Pages 從 `main` 重新發布，會有幾分鐘的延遲，所以這一頁定位為「事後公布」，抽獎現場不靠它。

這個 repo 的歷史幾乎全是機器人帳號 SHEICO Bot 的 commit（2026-04-10 到 2026-05-02，大約每分鐘一筆，共三萬多筆）。那是舊版頁面的頁尾印的是產生時間、每次內容都不同造成的，2026-05-02 修掉了，原因見 `docs/adr/0004-timestamp-from-data.md`。

待補：Factory-OT PROD 主機上的發布排程目前是否還在執行。

## 本機怎麼看、怎麼測

沒有建置步驟，也沒有自動化測試。用瀏覽器直接開 `index.html`，看到的就是線上的樣子；在搜尋框輸入頁面上任一個工號，確認那一筆會標成綠底。

要改版面、欄位或搜尋行為，改 Factory-OT 的 board-html route，並在 Factory-OT 測試。不要直接改這裡的 HTML，下一次發布會整份覆寫。

## 其他文件

- `CLAUDE.md`：給 agent 的規則（不要手改頁面、repo 是公開的）。
- `GLOSSARY.md`：頁面上的概念與內嵌資料的欄位名稱。
- `docs/adr/`：為什麼用 GitHub Pages、為什麼只放工號、為什麼每場活動一個資料夾、為什麼頁尾用資料裡的時間。
- `CHANGELOG.md`：版本紀錄。
- `STATUS.md`：現況快照。

---
🤖 claude-opus-5-5 · effort: xhigh · 2026-12-10
