# 抽獎結果公開頁（lottery-board）概要

## 系統概要

### 摘要

lottery-board 是公司抽獎活動的公開結果頁。抽獎結束後，員工不用登入，用手機打開網址、輸入自己的工號，就能查到自己有沒有中獎、中的是哪一個獎。

這個 repo 只放靜態網頁，沒有自己的程式。頁面由 Factory-OT 的抽獎模組產生，經發布腳本推進來，再由 GitHub Pages 發布。頁面只顯示工號，不顯示任何形式的姓名。

### 為什麼做

2026-04 Factory-OT 加入抽獎模組時，設計目標之一是「結果公開：免登入的靜態頁面供全廠員工手機查閱」。Factory-OT 系統內的結果頁要登入，而且含姓名、簽收狀態等內部資訊，不適合給全廠員工用手機看；讓公開頁向 Factory-OT 呼叫 API 又會把系統介面暴露給公司外的訪客。所以改成把一場活動的結果產生成一個自帶資料的 HTML 檔，放到 GitHub Pages 發布。2026-04-10 第一次發布，目前線上是 2026 Khmer New Year（2026-04-11）的結果。

### 範圍

| 做的事 | 說明 |
|---|---|
| 公開抽獎結果 | 每個獎項一張卡片，列出獎項等級、金額、「已抽出／數量」與每位得主的品項序號與工號 |
| 顯示進度 | 標題下方的進度條顯示這場活動總共要發幾份獎品、已經發出幾份與百分比 |
| 依工號查詢 | 輸入完整工號，符合的那一筆標成綠底；找不到顯示 Not found |

| 不做的事 | 說明 |
|---|---|
| 顯示姓名 | 連遮罩過的姓名也不放，見 ADR-0002 |
| 列出未到場、待簽收、已撤銷的紀錄 | 只列結果是「已領取」的得主 |
| 抽獎現場的即時顯示 | GitHub Pages 發布有幾分鐘延遲，這一頁定位為事後公布 |
| 在這裡改版面或資料 | 頁面每次發布都整份覆寫，要改就改 Factory-OT 產生頁面的程式 |

### 角色與利害關係人

| 角色 | 是誰 | 跟系統的關係 |
|---|---|---|
| 員工 | 全廠員工 | 抽獎結束後打開網址、輸入工號查自己的結果 |
| 行政人員 | 負責抽獎活動的人 | 在 Factory-OT 登記得主；頁面由發布腳本自動更新，不必自己上傳 |
| IT 維運 | 資訊管理處 | 管理 Factory-OT 上的發布排程與推送用的金鑰 |
| Factory-OT | 公司的工廠營運系統 | 產生頁面內容並推進這個 repo |

來源：`README.md`、`CLAUDE.md`、`GLOSSARY.md`、`CHANGELOG.md`、`docs/adr/0001-static-page-on-github-pages.md`、`docs/adr/0002-show-employee-id-only.md`、`index.html`

## 系統全貌

### 摘要

整個系統由三段組成：Factory-OT 的抽獎模組提供一個免登入的介面，輸出整頁 HTML；Factory-OT 的發布腳本定時抓這份 HTML，內容有變才推進這個 repo 的 main 分支；GitHub Pages 再把 main 發布成公開網址。

這個 repo 本身只是存放與發布頁面的地方，抽獎資料一律以 Factory-OT 為準。

### 系統組成

```mermaid
flowchart LR
    subgraph FOT["Factory-OT"]
        LOT["抽獎模組<br/>登記得主"]
        API["整頁 HTML 輸出介面<br/>免登入"]
        PUB["發布腳本<br/>每場活動排一行定時執行"]
    end
    subgraph GH["GitHub"]
        REPO["lottery-board repo<br/>main 分支"]
        PAGES["GitHub Pages<br/>公開網址"]
    end
    EMP["員工的手機瀏覽器"]

    LOT --> API
    PUB -->|"抓 HTML"| API
    PUB -->|"內容有變才 commit 並 push"| REPO
    REPO -->|"幾分鐘內重新發布"| PAGES
    EMP -->|"打開網址、輸入工號"| PAGES
```

| 組成 | 用途 |
|---|---|
| 整頁 HTML 輸出介面 | Factory-OT 的 board-html 介面，免登入，回傳一場活動的整頁 HTML；只有進行中或已完成的活動可以匯出 |
| 發布腳本 | Factory-OT 的 `tools/publish-board.sh`，抓 HTML 寫進這個 repo，內容有變才 commit 並 push 到 main；設計成由 Factory-OT 的正式環境主機定時執行，每場活動一行 |
| 公開結果頁 | 單一 HTML 檔，抽獎結果以 JSON 內嵌，工號搜尋是瀏覽器裡的 JavaScript，打開時不呼叫任何 API |
| 活動資料夾 | 2026-05-02 起每場活動寫到 `event-<活動編號>/index.html`；根目錄的 `index.html` 是舊做法留下的 2026 Khmer New Year 結果 |

### 往來的外部系統

| 外部系統 | 方向 | 交換什麼 | 頻率 |
|---|---|---|---|
| Factory-OT | 被寫入 | 發布腳本把整頁 HTML 推進 main 分支 | 依排程；內容沒變就不推 |
| GitHub Pages | 發布 | 從 main 分支發布成公開網址 | 每次 push 後幾分鐘內 |

來源：`README.md`、`CLAUDE.md`、`GLOSSARY.md`、`docs/adr/0001-static-page-on-github-pages.md`、`docs/adr/0003-one-folder-per-event.md`、`docs/adr/0004-timestamp-from-data.md`、`index.html`

## 作業流程

### 摘要

行政人員在 Factory-OT 登記得主後，發布腳本依排程抓最新的頁面，有變更才推進 repo，GitHub Pages 幾分鐘後更新公開網址。員工打開網址、輸入工號，就能看到自己那一筆被標成綠底。

活動結束、資料不再變動時，頁面內容一字不變，發布腳本會自動跳過，不再產生新的 commit。

### 流程一：員工查自己的結果

```mermaid
flowchart LR
    A["用手機打開公開網址"] --> B["看各獎項的得主清單"]
    B --> C["在搜尋框輸入完整工號"]
    C --> D{"有符合的得主？"}
    D -->|"有"| E["那一筆標成綠底"]
    D -->|"沒有"| F["顯示 Not found"]
```

| 步驟 | 做什麼 | 說明 |
|---|---|---|
| 1 | 打開網址 | 不用登入；每場活動有自己的網址（`event-<活動編號>/`） |
| 2 | 看結果 | 標題是活動名稱與日期，下方是進度條，再下面每個獎項一張卡片 |
| 3 | 輸入工號 | 要跟紀錄完全相同才算符合，前導零要照打 |
| 4 | 看比對結果 | 符合的那一筆標成綠底；整頁都沒有時顯示 Not found |

### 流程二：行政人員登記得主、頁面自動更新

```mermaid
flowchart TD
    A["行政人員在 Factory-OT 登記得主"] --> B["發布腳本依排程執行"]
    B --> C["抓這場活動的整頁 HTML"]
    C --> D{"跟 repo 裡的頁面一樣？"}
    D -->|"一樣"| E["跳過，不 commit"]
    D -->|"不同"| F["commit 並 push 到 main"]
    F --> G["GitHub Pages 幾分鐘後更新公開網址"]
```

| 步驟 | 誰做 | 做什麼 | 說明 |
|---|---|---|---|
| 1 | 行政人員 | 在 Factory-OT 登記得主、補登、撤銷或重抽 | 只有結果是「已領取」的紀錄會出現在公開頁 |
| 2 | 發布腳本 | 依排程抓這場活動的整頁 HTML | 活動要是進行中或已完成才能匯出 |
| 3 | 發布腳本 | 比對內容，有變才 commit 並 push | 頁尾顯示的是活動最後一次有動作的時間，資料沒變時頁面一字不變，所以不會重複推送 |
| 4 | GitHub Pages | 從 main 重新發布 | 有幾分鐘延遲，抽獎現場不靠這一頁 |

### 流程三：IT 維運

```mermaid
flowchart LR
    A["新活動要公開"] --> B["在 Factory-OT 主機排一行發布排程"]
    B --> C["確認公開網址已更新"]
    C --> D["活動結束後視需要移除排程"]
```

| 步驟 | 做什麼 | 說明 |
|---|---|---|
| 1 | 排程 | 每場活動在 Factory-OT 的正式環境主機排一行定時執行的發布腳本 |
| 2 | 驗證 | 用瀏覽器打開網址，在搜尋框輸入頁面上的一個工號，確認那一筆標成綠底 |
| 3 | 收尾 | 活動結束後內容不再變動，腳本會自動跳過；排程要不要移除，來源文件沒有規定 |

待補：Factory-OT 正式環境主機上的發布排程目前是否還在執行、活動結束後的排程怎麼處理。

來源：`README.md`、`CLAUDE.md`、`GLOSSARY.md`、`CHANGELOG.md`、`docs/adr/0003-one-folder-per-event.md`、`docs/adr/0004-timestamp-from-data.md`、`index.html`

## 資料

沒有資料庫。每一頁的資料以 JSON 內嵌在 HTML 裡，內容是一場活動的快照：活動名稱與日期、每個獎項的等級、獎品名稱、金額、數量、已抽出數，以及每位得主的品項序號與工號，另外有總品項數、總發出數與進度百分比。品項序號的格式是「獎項等級-三位流水號」，例如「頭獎-001」。內嵌資料沒有任何姓名欄位，不論看畫面、原始碼或內嵌的 JSON 都找不到。各欄位的意思見 `GLOSSARY.md`。

來源：`GLOSSARY.md`、`index.html`、`docs/adr/0002-show-employee-id-only.md`

## 非功能需求

### 登入與權限

頁面免登入，任何人拿到網址都打得開，repo 本身也是公開的。因此頁面只放工號，不放姓名，也不列未到場的紀錄。寫入 repo 的只有 Factory-OT 的發布腳本，用 Factory-OT 主機上的推送金鑰；這裡的文件也不寫員工姓名、密碼、權杖、內網主機名稱與內部網址。

### 稽核紀錄

沒有獨立的稽核紀錄。每次發布都是一筆 git commit，git 歷史就是頁面變動的紀錄。2026-04-10 到 2026-05-02 有三萬多筆機器人 commit，是舊版頁尾印產生時間造成的，之後已修正。

### 備份

頁面的每個版本都留在 git 歷史裡。抽獎資料的正本在 Factory-OT，頁面隨時可以重新產生。

### 效能與容量

頁面是單一靜態檔案（目前約 13 KB），打開時不呼叫 API，手機也能直接載入。GitHub Pages 從 push 到更新有幾分鐘延遲。

### 多語系與時區

頁面標記為繁體中文，獎項等級是中文，搜尋框提示、Not found、頁尾的 Last activity 等字樣是英文。活動日期只顯示日期部分。

待補：頁面要不要提供高棉文或英文版，來源文件沒有提到。

來源：`README.md`、`CLAUDE.md`、`index.html`、`docs/adr/0001-static-page-on-github-pages.md`、`docs/adr/0002-show-employee-id-only.md`、`docs/adr/0004-timestamp-from-data.md`

## 環境與部署

### 執行環境

| 項目 | 內容 |
|---|---|
| 公開網址 | https://eddiesu.github.io/lottery-board/ ，每場活動另有 `event-<活動編號>/` 子網址 |
| 發布 | GitHub Pages，從 `main` 分支發布 |
| 建置 | 沒有建置步驟，也沒有自動化測試 |
| 產生頁面的程式 | 在 Factory-OT repo，不在這裡 |

### 怎麼部署

部署就是發布腳本 push 到 `main`，不經 PR。這個 repo 只能另外加文件類的檔案，不要動發布腳本寫的頁面、不要改寫 `main` 的歷史，否則發布腳本下一次拉取會失敗。GitHub Pages 用 Jekyll 建置，Markdown 裡出現 Liquid 樣板語法會讓建置失敗、頁面停止更新。驗證方式是用瀏覽器開頁面，輸入一個工號確認標成綠底。

### 待補與尚未決定的事項

- repo 裡還沒有任何 `event-*` 資料夾，新版發布腳本還沒推過；根目錄網址會一直顯示 2026 Khmer New Year 的結果。
- Factory-OT 的發布排程目前是否還在執行。
- Factory-OT 前台原本連到這一頁的按鈕與下載鈕，2026-12-10 在 Factory-OT 的 dev 分支已找不到，拿掉的時間與原因待補。

來源：`README.md`、`CLAUDE.md`、`STATUS.md`、`docs/adr/0001-static-page-on-github-pages.md`、`docs/adr/0003-one-folder-per-event.md`

---
🤖 claude-opus-5-5 · effort: xhigh · 2026-12-10
