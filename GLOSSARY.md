# lottery-board 詞彙表

這份詞彙表收公開結果頁上看得到的概念，以及頁面內嵌資料的欄位名稱。資料由 Factory-OT 的抽獎模組產生，概念沿用 Factory-OT 詞彙表「抽獎」一節的定義，差異寫在各條裡。

術語寫法是「中文術語（識別字）」。識別字是內嵌資料（`index.html` 裡的 `const D`）的欄位名稱，或 Factory-OT 發布腳本、board-html route 裡的變數名稱，只為了從文件對回程式。

## 頁面

**公開結果頁**：
抽獎結果的免登入靜態網頁，就是這個 repo 的 `index.html`（新版發布方式是 `event-<活動編號>/index.html`）。內容由 Factory-OT 的 board-html route 產生，資料內嵌在頁面裡，不呼叫 API。
_Avoid_: 看板（Factory-OT 的「看板」是 Factory-OT 網站上的 `/lottery/events/<活動編號>/board` 頁，跟這一頁是兩個不同的頁面）

**活動編號**（`EVENT_ID`）：
Factory-OT 裡一場抽獎活動的編號。發布腳本用它決定這場活動的頁面放在哪個資料夾。

**活動資料夾**（`EVENT_DIR`）：
一場活動的頁面所在的資料夾，名稱是 `event-<活動編號>`，例如 `event-1`。同一個 repo 可以同時放好幾場活動，互不覆蓋。根目錄的 `index.html` 是改成這種放法之前留下的舊頁面。

**發布腳本**（`publish-board.sh`）：
Factory-OT 的 `tools/publish-board.sh`。抓 board-html 的輸出寫進這個 repo，內容有變才 commit 並 push 到 `main`。

## 抽獎結果

**抽獎活動**：
一場抽獎，例如 2026 Khmer New Year。頁面標題是活動名稱（`eventName`），副標是活動日期（`eventDate`，只顯示日期部分）。照 Factory-OT 的「抽獎活動」（lottery event）用。

**獎項**（`prizeGroups`）：
一個獎的等級和數量，頁面上一張卡片。照 Factory-OT 的「獎項」（lottery prize）用；頁面上的排列順序照 Factory-OT 的排序欄位由大到小。

**獎項等級**（`tier`）：
獎項的名稱，例如頭獎、貳獎、拾獎，是卡片的標題，也是品項序號的前綴。

**金額**（`price`）、**獎品名稱**（`name`）：
金額顯示在卡片右上角，前面加 `$`。獎品名稱（例如 CASH $1000）在內嵌資料裡有，但頁面沒有顯示。

**數量**（`qty`）、**已抽出**（`awarded`）：
數量是這個獎項總共要發出幾份，已抽出是目前列在得主清單裡的筆數。卡片上顯示成「已抽出／數量」。

**得主**（`winners`）：
一個獎項底下已經發出的獎品清單，每一筆是品項序號加工號。只列 Factory-OT 抽獎紀錄結果是「已領取」（awarded）的那些；待簽收、未到場、已撤銷的不會出現在公開頁。

**品項序號**（`serialNo`）：
每一份實際發出的獎品的編號，格式是「獎項等級-三位流水號」，例如「頭獎-001」。就是 Factory-OT「獎品品項」（lottery prize item）的序號。

**工號**（`employeeId`）：
照公司層的定義用。公開頁用它識別得主，也是搜尋框比對的值；搜尋要完全相同才算找到，前導零要照打。公開頁不顯示姓名，只靠工號。

**總品項數**（`totalItems`）、**總發出數**（`totalAwarded`）、**進度**（`pct`）：
總品項數是這場活動所有獎品品項的數量，總發出數是結果為「已領取」的抽獎紀錄筆數，進度是兩者相除後的整數百分比。三個值顯示在標題下方的進度條。

**最後活動時間**（`latestDrawAt`）：
頁尾「Last activity」顯示的時間，是這場活動最後一筆抽獎紀錄的登記時間，不是頁面產生的時間；沒有任何紀錄時改用活動日期。資料沒變，頁面就一個字都不變，發布腳本也就不會 push。

---
🤖 claude-opus-5-5 · effort: xhigh · 2026-12-10
