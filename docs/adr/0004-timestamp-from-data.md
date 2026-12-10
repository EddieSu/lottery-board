# ADR-0004: 頁尾時間取資料裡最後一筆抽獎的時間，內容沒變就不推

舊版頁尾印的是「Generated: 頁面產生的時間」。發布腳本每次執行都會抓到一份新的 HTML，即使沒有任何人抽獎，也只差這一行時間，所以 git 永遠判定有變更，每次都 commit 並 push；活動結束後也一樣，會一直推下去。這個 repo 從 2026-04-10 到 2026-05-02 因此累積了三萬多筆機器人 commit，大約每分鐘一筆，內容只差頁尾時間。2026-05-02 Factory-OT 改成用資料本身的時間：頁尾改叫「Last activity」，顯示這場活動最後一筆抽獎紀錄的登記時間，沒有紀錄時用活動日期。這樣抽獎進行中有新得主時頁面才會變、才會推；沒有新動作或活動已結束時，頁面一個字都不變，發布腳本會跳過，不再 push。事後補登、撤銷或重抽也會讓時間往後走，頁面照樣會更新。代價是頁尾不再告訴讀者「這一頁是什麼時候產生的」，只告訴他「活動最後一次有動作是什麼時候」。

**否決的做法**：頁尾印頁面產生的時間（舊做法）。每次發布內容都不同，git 永遠有變更，活動結束後仍會無止盡地推送沒有意義的 commit。

**來源**：Factory-OT commit fa85395a（2026-05-02，derive board-html timestamp from data, stop noisy re-publishes）；Factory-OT `app/src/app/api/lottery/events/[id]/board-html/route.ts` 計算 `latestDrawAt` 前的註解；本 repo 2026-04-10 到 2026-05-02 的 SHEICO Bot commit 紀錄，以及最後一筆 commit 131731a 把頁尾從「Generated」改成「Last activity」

---
🤖 claude-opus-5-5 · effort: xhigh · 2026-12-10
