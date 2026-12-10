# ADR-0003: 每場抽獎活動一個資料夾 event-<活動編號>，不共用根目錄的 index.html

2026-04-10 第一版的發布腳本把每一場活動都寫到這個 repo 根目錄的 `index.html`。2026-05-02 Factory-OT 發現兩個問題：第二場活動一發布就會蓋掉第一場；Factory-OT 前台連到公開頁的按鈕也寫死根目錄網址、不帶活動編號，永遠指向「最後一次發布的那一場」。於是改成每場活動寫到自己的資料夾 `event-<活動編號>/index.html`，網址是 `https://eddiesu.github.io/lottery-board/event-<活動編號>/`；發布腳本改成每場活動各自一份工作目錄，兩行 cron 在同一分鐘執行也不會互相干擾。Factory-OT 的規格同步改成「路徑以活動 ID 命名，同一 repo 可同時放多個活動、互不覆蓋」。到 2026-12-10 為止，repo 裡還沒有任何 `event-*` 資料夾，根目錄的 `index.html` 是舊做法留下的 2026 Khmer New Year 結果。

**否決的做法**：
- 所有活動共用根目錄的 `index.html`（第一版的做法）：後發布的活動會蓋掉先前的結果。
- 依活動名稱取資料夾名（原始設計舉的例子是 `/2026-spring/`）：規格改成以活動編號命名。待補：沒有留下為什麼不用活動名稱的說明。

**來源**：Factory-OT commit 251ffa2b（2026-05-02，publish board per event id, drop hardcoded board URL）、f2fb95d7（2026-05-02，harden cron concurrency）；Factory-OT `tools/publish-board.sh` 開頭的註解；Factory-OT `openspec/specs/10-lottery-module.md` Requirement「GitHub Pages 發佈」；Factory-OT `openspec/changes/archive/2026-04-17-lottery-module/design.md` 決定 5（「每次活動一個資料夾（如 `/2026-spring/`）」）

---
🤖 claude-opus-5-5 · effort: xhigh · 2026-12-10
