# ADR-0001: 抽獎結果放在 GitHub Pages 的單檔靜態頁，資料內嵌、不呼叫 API

2026-04 Factory-OT 加入抽獎模組時，設計目標之一是「結果即時公開：免登入的靜態頁面供全廠員工手機查閱」。決定的做法是：Factory-OT 把一場活動的結果產生成一個自帶資料的 HTML 檔（抽獎結果以 JSON 內嵌，工號搜尋是純前端 JavaScript），推到一個 GitHub repo，由 GitHub Pages 發布成公開網址；這個 repo 就是那個發布用的 repo，2026-04-10 第一次發布。設計文件寫的理由是：GitHub Pages 免費、穩定、免登入；靜態檔案不暴露系統 API。代價有三個：主機必須能對外連到 github.com 並管理推送用的金鑰，連不出去時要改成手動匯出 HTML 再上傳；GitHub Pages 發布有幾分鐘延遲，所以這一頁定位為「事後公布」，抽獎現場不靠它；頁面放在公司外的公開網站上，看得到的內容必須限縮（見 ADR-0002）。

**否決的做法**：
- 讓員工直接開 Factory-OT 系統內的結果頁：要登入，而且頁面含姓名、簽名狀態等內部資訊，不適合全廠員工用手機查。
- 公開頁向 Factory-OT 呼叫 API 取資料：會把系統 API 暴露給公司外的訪客，所以改成資料內嵌、單一檔案。
- 掛在 Factory-OT-Procedures repo 的 `gh-pages` 分支：設計文件把「獨立 repo 還是 `gh-pages` 分支」列為待決問題，最後用了獨立 repo。待補：選獨立 repo 的理由沒有留下紀錄。

**來源**：Factory-OT `openspec/changes/archive/2026-04-17-lottery-module/design.md` 的 Goals 與 Decisions「5. 結果公開（GitHub Pages）」、Risks「GitHub Pages 延遲」「GitHub Pages 網路與安全」、Open Questions 第 1 條；Factory-OT commit 123642ba（2026-04-10，static HTML board generator + GitHub Pages publish script）；本 repo commit 2794fa6（2026-04-10，Initial board publish）

---
🤖 claude-opus-5-5 · effort: xhigh · 2026-12-10
