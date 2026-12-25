# 整理計畫
最後檢查日期：2026-11-13

> 依 `CLAUDE.md` 檢查 `index.html`（911 行，所有 CSS 與 JS 都寫在同一個檔案內）。
> 一次只做一項；完成後打勾，寫下完成日期與驗證方式。

## 穩定與資安

- [x] #1【風險：低】自訂「其他假」名稱未跳脫就放進 HTML
  - 完成：2026-11-13。4 處改用 `esc()`；以含 `<img onerror>` 的名稱實測，修正前會執行、修正後只顯示文字；8 張截圖與基準一致。
  - 檔案：index.html 第 571、687、709、715 行
  - 問題：「其他假」名稱來自雲端同步的 `data.json`，在假別畫筆（571）、年度畫筆（687）、年度格子 `title`（709）、年度統計列標題（715）直接字串串接進 `innerHTML`，沒有經過 `esc()`。名稱若含 `<`、`"` 會破版，最壞情況可插入程式碼並讀取 localStorage 裡的 GitHub Token。
  - 做法：上述 4 處改用 `esc()` 包住名稱（`l.n`、`t.n`、`YT.find(...).n`、`frow` 的 `lab`、`ABBR[...]`）。
  - 驗證：設定裡把其他假名稱改成 `<b>測</b>` → 畫筆、年度表顯示原文字而非粗體；TEST_CHECKLIST「其他假名稱」「其他假顏色」

- [x] #2【風險：低】唯讀載入失敗時完全沒有提示
  - 完成：2026-11-13。`pullPublic` 非 404 失敗與斷網改為 `console.error`＋同步燈變紅並顯示原因；實測 200／404／500／斷網四種情況，8 張截圖與基準一致。
  - 檔案：index.html 第 902–903 行（`pullPublic`）
  - 問題：`if(!r.ok)return;` 與空的 `catch(e){}` 會吞掉錯誤，沒有 Token 的裝置載入失敗時，同步燈與訊息都不會變，使用者以為看到的是最新班表。
  - 做法：非 404 的失敗與例外改為 `console.error` 並 `setSync('唯讀載入失敗…', true)`；404（雲端尚無資料）維持不提示。
  - 驗證：斷網後開啟 GitHub Pages 網址 → 同步燈變紅並顯示原因；TEST_CHECKLIST「唯讀載入」「同步燈」

- [x] #3【風險：低】GitHub API 回應讀取沒有防缺欄位
  - 完成：2026-11-13。`pull`／`push` 改用 `?.`／`??` 讀取並新增 `reportBadResponse`，格式錯誤顯示「回應格式不正確」、斷網才顯示「連不到 GitHub」；實測 5 種異常回應與三裝置同步，截圖與基準一致。
  - 檔案：index.html 第 866、880 行（`pull`、`push`）
  - 問題：直接讀 `j.sha`、`j.content`、`j.content.sha`，回應格式不符時會被外層 catch 接住，卻顯示錯誤的「連不到 GitHub」。
  - 做法：改用 `j?.sha`、`j?.content?.sha ?? null`，缺欄位時顯示「GitHub 回應格式不正確」並 `console.error`。
  - 驗證：TEST_CHECKLIST「設定 Token」「上傳」「兩台裝置」

- [x] #4【風險：低】其餘空的 `catch {}`（localStorage 讀寫）
  - 完成：2026-11-13。新增 `readStorage`／`writeStorage`／`removeStorage`，7 處改用；失敗時 `console.warn`，寫入失敗時提示一次。實測正常記憶與禁止儲存兩種情況，截圖與基準一致。
  - 檔案：index.html 第 511、536、636、691、854、888、890 行
  - 問題：localStorage 被瀏覽器封鎖或空間不足時完全沒有紀錄，違反「禁止空的 catch」。
  - 做法：新增一個 `readStorage` / `writeStorage` 小工具，失敗時 `console.warn`，七處改用它；畫面行為不變。
  - 驗證：無痕視窗開啟頁面 → 可正常操作、Console 只有警告沒有錯誤；TEST_CHECKLIST「開啟頁面」「手機註記欄切換」

## 設計變數（tokens）

- [x] #5【風險：低】寫死的色碼移到 CSS 變數
  - 完成：2026-11-13。新增 `--shadow-tab`、`--shadow-panel`、`--scrim`、`--on-light-ink`、`--other-preset-1～7`；CSS 5 處、JS 2 處改用變數，變數定義以外的色碼為 0。淺色／深色實測數值不變，截圖與基準一致。
  - 檔案：index.html CSS 第 82、137、214、216、254 行；JS 第 780、784 行
  - 問題：陰影 `rgb(0 0 0 / …)`、彈窗遮罩色、其他假預設色、文字對比色寫死在規則與程式裡。
  - 做法：在 `:root` 新增 `--shadow-*`、`--scrim`、`--other-presets` 等變數，規則改用變數；JS 預設色改從常數讀取。外觀不變。
  - 驗證：淺色與深色模式各截圖比對；TEST_CHECKLIST「深色模式」「其他假顏色」

- [x] #6【風險：中】抽出 `css/tokens.css`
  - 完成：2026-11-13。三段設計變數（54 個）搬到 `css/tokens.css`，`<head>` 以 `<link>` 引用；系統深色、手動深色、手動淺色在 375／1280 改前改後截圖相同，其他假預設色仍讀得到，基準截圖一致。
  - 檔案：index.html、新增 css/tokens.css
  - 問題：所有設計變數（約 50 個，含深色模式三個區塊）寫在 index.html 的 `<style>` 內。
  - 做法：把 `:root` 與兩個深色模式區塊搬到 `css/tokens.css`，index.html 以 `<link>` 引用。依賴 #5。
  - 驗證：淺色、深色、手動切換主題三種狀態截圖與搬移前一致；TEST_CHECKLIST「深色模式」

## HTML

- [x] #7【風險：低】頁面沒有 `<h1>`
  - 完成：2026-11-13。`<main>` 開頭新增視覺隱藏的 `<h1>勤休輪值簿</h1>` 與 `.visually-hidden` 樣式；標題順序為 H1→H2，截圖與基準一致。
  - 檔案：index.html
  - 問題：移除標題列後整頁沒有 `<h1>`，標題從 `<h2>` 開始。
  - 做法：新增視覺隱藏（只給螢幕閱讀器）的 `<h1>勤休輪值簿</h1>`，畫面不變。
  - 驗證：畫面無變化；用瀏覽器無障礙檢查或螢幕閱讀器確認有 h1

- [x] #8【風險：低】表單欄位只有 `aria-label`、沒有 `<label>`
  - 完成：2026-11-13。表頭姓名、輪序選單、註記欄切換、三欄註記格、自訂顏色改用視覺隱藏的 `<label for>`（取代 `aria-label`）；全頁沒有 label 的欄位為 0，輸入與手機切換正常，截圖與基準一致。
  - 檔案：index.html 第 586（表頭姓名）、587（輪序選單）、589（註記欄切換）、596（註記格）、791（自訂顏色）行
  - 問題：動態產生的輸入欄位只靠 `aria-label`，不符合「表單欄位必須有對應的 `<label>`」。
  - 做法：改用視覺隱藏的 `<label for>`，畫面不變。
  - 驗證：TEST_CHECKLIST「人員姓名」「勤務註記」「手機註記欄切換」「鍵盤操作」

- [x] #9【風險：低】inline `style="..."`（12 處）
  - 完成：2026-11-13。固定樣式改為 class（`.roster-main`、`.panel__section`、`.fill-months`、`.view-year`、`.val--over`、`.dot--ok`、`.opreview__abbr`）；進度條與色票等動態值改由 JS 設定。順帶刪除從未生效的 `#opsHome{display:contents}` 以維持原畫面。inline style 屬性為 0，截圖與基準一致。
  - 檔案：index.html 第 366、391、395、399、404、412、427、725、726、790、792、842 行
  - 問題：版面容器、本月起輸入框、同步燈點、年度統計顏色等使用 inline style。
  - 做法：逐一改成 class，樣式移到 `<style>`。依賴 #5。
  - 驗證：375px 與 1280px 截圖比對；TEST_CHECKLIST「工具帶」「應休天數」「同步燈」

## CSS

- [x] #10【風險：中】`!important`（10 處）
  - 完成：2026-11-13。9 處改為提高選擇器權重或直接移除；僅保留 `<head>` 重設中的 `[hidden]{display:none!important}`（讓 `hidden` 屬性一定能隱藏元素，屬必要例外，待使用者確認）。截圖與基準一致。
  - 檔案：index.html CSS 第 11、65、168、174、247、298、305、330、331、335 行
  - 問題：用來蓋過 inline style 與高優先權規則，例如設定頁隱藏班表、休假格底色、註記欄 padding。
  - 做法：完成 #9 後逐一評估，能用調整選擇器或 class 解決的就移除；確實需要的列出來問使用者。依賴 #9。
  - 驗證：TEST_CHECKLIST「手機版面」全部、「設定」頁開關

- [x] #11【風險：中】用 `#id` 寫樣式（20 處）與巢狀超過 3 層（5 處）
  - 完成：2026-11-13。新增 BEM class（`tools--roster`、`tools--year`、`brushbar__group--shift／leave／year`、`panel__section--ops`、`view-roster`），CSS 改用 class（id 保留給 JS）；`#id` 選擇器與超過 3 層的選擇器皆為 0。截圖、鎖定切換、手機固定工具列測試皆正常。
  - 檔案：index.html CSS 第 99、198–212、273、291、298、305、326 行（#id）；第 159、206、262、333 行（巢狀）
  - 問題：`#rtools`、`#lbrushes`、`#opsBar` 等以 id 寫樣式；`.roster tfoot tr:first-child th` 等選擇器過深。
  - 做法：改成 BEM class（例如 `.toolbar--roster`、`.brushbar__group--leave`），一次處理一個區塊。
  - 驗證：375px、1280px、編輯／鎖定兩種狀態截圖比對；TEST_CHECKLIST「工具帶」「固定列」

## JavaScript

- [x] #12【風險：低】`var onSaved`
  - 完成：2026-11-13。改為 `let`（宣告位置已在所有使用之前）；`var` 為 0，三裝置同步測試與截圖皆正常。
  - 檔案：index.html 第 451 行
  - 問題：唯一的 `var`；因為宣告在 `save()` 之後才被同步模組賦值才用 var。
  - 做法：改成 `let`，並確認宣告位置在所有使用之前。
  - 驗證：TEST_CHECKLIST「上傳」「設定 Token」

- [x] #13【風險：中】同步狀態用訊息文字反推、多個旗標表示同一件事
  - 完成：2026-11-13。新增 `SYNC_STATUS`（idle／loading／success／error／readonly）與單一 `syncStatus`，17 處 `setSync` 改為明確傳入狀態，同步燈 CSS 改用新狀態名；移除 `pushing`（`pushT` 為上傳排程計時器，保留）。錯誤訊息改用 `.hint--error`。同步、異常回應、唯讀、上傳失敗重試期間不被覆蓋等測試皆通過，截圖一致。
  - 檔案：index.html 第 824、826–830、871–882 行
  - 問題：同步燈狀態是用正規表示式比對中文訊息（「已同步」「同步中」）判斷；上傳狀態同時用 `pushing`、`pushT` 兩個變數表示。
  - 做法：新增單一 `syncStatus`（`'idle' | 'loading' | 'success' | 'error'`，另加唯讀），狀態字串集中為常數；訊息只負責顯示。
  - 驗證：TEST_CHECKLIST「雲端同步」全部

- [x] #14【風險：中】`renderYear`、`renderRoster` 過於密集
  - 完成：2026-11-13。拆成 `buildRosterHead`／`buildDayRow`／`buildShiftCell`／`buildRosterFoot` 與 `buildYearHead`／`buildYearBody`／`buildYearCell`／`buildYearFoot`／`renderYearStats` 等小函式（最長 16 行）。6 個月班表與 2 個年度的 HTML 快照拆分前後一字不差；截圖、同步、鎖定測試皆通過。
  - 檔案：index.html 第 579（renderRoster，約 2,200 字元）、694（renderYear，約 2,800 字元）行
  - 問題：行數雖不到 40 行，但每行塞滿多個敘述，換行排版後明顯超過 40 行，難以修改。
  - 做法：各拆成表頭、表身、表尾、統計等小函式，輸出的 HTML 完全相同。
  - 驗證：拆分前後兩個畫面的 `innerHTML` 字串比對一致；TEST_CHECKLIST「月班表」「年度休假」

- [ ] #15【風險：高】JS 拆檔並改用 ES Modules（需拆成多次）
  - 狀態：2026-11-13 使用者決定暫緩，之後要做時再確認。
  - 檔案：index.html → js/main.js、js/api.js、js/utils.js、js/constants.js（逐步）
  - 問題：約 460 行 JS 寫在單一 inline `<script>`（IIFE）內，違反「單檔不超過 200 行」「fetch 集中在 api.js」「使用 ES Modules」。
  - 做法：依序拆成小項，每次一個檔案：(a) 純函式到 utils.js（日期、`esc`、base64）(b) 常數到 constants.js（班別、假別、國定假日、儲存鍵名）(c) GitHub 讀寫到 api.js (d) 其餘到 main.js。執行時再細分。
  - 注意：改成 module 後無法用 `file://` 直接開啟，需用本機伺服器或 GitHub Pages 預覽。
  - 驗證：每一小步都跑 TEST_CHECKLIST 全部項目

## 結構

- [x] #16【風險：高】圖示放在根目錄，與目錄結構不符
  - 完成：2026-11-13（使用者已確認）。4 個 PNG 以 `git mv` 移到 `assets/icons/`，更新 index.html 2 個 `<link>` 與 manifest 2 個 `src`（manifest 本身留在根目錄）。以本機伺服器模擬 `/duty-roster/` 路徑，網頁圖示、manifest 與其圖示皆 200；截圖一致。
  - 檔案：apple-touch-icon.png、favicon-32.png、icon-192.png、icon-512.png、manifest.webmanifest、index.html
  - 問題：圖示應放在 `assets/`。
  - 做法：搬到 `assets/icons/`；受影響路徑：index.html 的 2 個 `<link>`、manifest.webmanifest 的 2 個 `src`。動手前先列出確認。
  - 驗證：TEST_CHECKLIST「網頁圖示」；GitHub Pages 上 Console 沒有 404

- [x] #17【風險：高】CSS 拆成 base.css、components.css
  - 完成：2026-11-13（使用者已確認）。`<head>` 重設樣式與全站基礎（box-sizing、body、表單、焦點、`.wrap`）移到 `css/base.css`，其餘元件與斷點移到 `css/components.css`，依原順序以 `<link>` 載入；index.html 不再有 `<style>`（909→663 行）。淺色 8 張、三種主題 6 張截圖改前改後皆相同，本機伺服器確認 3 個 CSS 皆 200，同步／鎖定／固定工具列測試通過。
  - 檔案：index.html、新增 css/base.css、css/components.css
  - 問題：約 350 行 CSS 寫在 index.html 內。
  - 做法：完成 #6、#10、#11 後再進行，一次搬一個區塊。
  - 驗證：375px、768px、1280px 截圖比對；TEST_CHECKLIST 全部

## 檢查中新發現

- [x] #18【風險：低】唯讀模式載入失敗時沒有「重試」按鈕
  - 不處理：2026-11-13 使用者決定不加按鈕，維持每分鐘及切回頁面時自動重試。
  - 檔案：index.html（`renderSync`、`pullPublic`）
  - 問題：規則要求錯誤畫面要有重試按鈕；目前未設定 Token 的裝置載入失敗時只會顯示訊息，要等 60 秒自動重試或切回頁面。
  - 做法：未設定 Token 時，在雲端同步區塊加一顆「重新載入」按鈕呼叫 `pullPublic`（會新增一顆按鈕，動手前先確認外觀）。
  - 驗證：斷網開啟頁面 → 恢復網路後按「重新載入」→ 同步燈恢復「唯讀」；TEST_CHECKLIST「唯讀載入」

- [x] #19【風險：低】`<title>`、`<meta>`、字型 `<link>` 寫在 `<body>` 裡
  - 完成：2026-11-13。5 行移到 `<head>`；依使用者決定保留 `claude:viewport-fit-sides`。分頁標題、字型載入正常，截圖一致。（主要 `<style>` 仍在 `<body>`，由 #17 拆檔一併處理）
  - 檔案：index.html 第 15–19 行
  - 問題：`<title>勤休輪值簿</title>`、`<meta name="claude:viewport-fit-sides">`、Google 字型的兩個 `preconnect` 與樣式表 `<link>` 位於 `<body>` 開頭，不符合 HTML 規範（瀏覽器目前能容錯）。`<meta name="claude:viewport-fit-sides">` 是 Claude 預覽頁專用，GitHub Pages 用不到。
  - 做法：把這幾行移到 `<head>`；`claude:viewport-fit-sides` 先問使用者要不要刪除。
  - 驗證：375／1280 截圖與基準一致；瀏覽器分頁標題仍為「勤休輪值簿」；字型正常載入

- [x] #20【風險：低】刪除已經沒用到的 CSS 規則
  - 完成：2026-11-15（使用者已確認）。刪除 13 條：`.top`、`.top .wrap`（含手機版）、`.brand`、`.brand h1`（含手機版）、`.brand .yr`、`.note`、`.note b`、`.linkbtn`、`.legend`、`.legend input`、`.kbd`（`.bad` 先前已不存在）。components.css 296→287 行；淺色 8 張與三種主題 6 張截圖皆相同。
  - 檔案：css/components.css
  - 問題：舊功能移除後留下的樣式仍在：舊標題列 `.top`、`.top .wrap`（含手機版一條）、`.brand`、`.brand h1`、`.brand .yr`；示範資料提示 `.note`、`.note b`、`.linkbtn`；以及 `.kbd`、`.legend`、`.bad`。HTML 與 JS 都沒有使用。
  - 做法：逐條確認未使用後刪除（約 13 條），動手前列出清單給使用者確認。
  - 驗證：375／1280 截圖與三種主題截圖與基準一致

## 精簡程式碼（2026-11-29 使用者要求，選擇「安全精簡」）

> 原則：功能與版面完全不變、程式一樣好讀（不刪說明註解、不做壓縮）。一次做一項，每項都跑截圖比對與相關功能測試。
> 現況：index.html 約 64 KB（其中 JS 約 53 KB）、CSS 約 30 KB、sw.js 約 4 KB，合計約 99 KB。
> 逐行檢查與樣式覆蓋掃描後，可安全省下約 5～6 KB（約 5～7%）。程式本身已很精簡，剩下的大多是必要功能與資料（國定假日表、示範資料、同步）。

- [x] #21【風險：低】刪除確定沒用到的程式（約省 1.6 KB）
  - 完成：2026-11-29。刪除 tokens.css 手動深色整段並簡化系統深色條件（3592→2604 bytes）、`.pill .n／.ok／.bad` 三條、`updStats` 的值班計數、`CODES／CM` 的 `d` 欄位；合計約省 1.4 KB。驗證：淺色 375／1280 八張、深色 375／768／1280 十二張截圖與改前一致；淺色 768 有 2～3 張 150～230 像素差異，改回原程式比對也一樣，屬於基準圖本身的雜訊；Console 無錯誤。
  - 檔案：css/tokens.css、css/components.css、index.html
  - 問題：
    - tokens.css 的 `:root[data-theme="dark"]` 整段深色顏色與上面系統深色那段完全重複；網站沒有手動切換深色的開關，這段永遠不會用到（媒體查詢裡的 `:not([data-theme="light"])` 條件也一併拿掉）。
    - components.css 的 `.pill .n`、`.pill.ok`、`.pill.bad` 三條規則：舊統計膠囊留下的，現在只剩同步設定用 `.pill` 本身。
    - JS：`updStats` 裡計算了「值班次數」`fd` 但沒有顯示；`CODES`／`CM` 的 `d` 欄位只寫不讀。
  - 驗證：375／1280 淺色與深色截圖與基準一致；Console 無錯誤

- [x] #22【風險：中】復原、清空本月共用「每月資料清單」（約省 0.7 KB，也能避免日後漏改）
  - 完成：2026-11-29（實際省 0.2 KB）。新增 `MONTH_DATA` 清單與 `restoreUndo()`，快照、復原、清空本月都照清單處理；清空時仍保留空的本月班表（重新整理後停在本月，與原本相同）。驗證：在 11 月放入班表、勤務、雜務 1／2、框線、其他假臨時名稱後，清空本月→復原、改輪序選單（跨 4 個月）→復原、Excel 貼上→復原，存檔資料與操作前完全相同；清空後重新整理仍停在本月；截圖一致，Console 無錯誤。
  - 檔案：index.html（`snap`、`toast` 裡的復原、`clearBtn`）
  - 問題：班表、三個註記欄、框線、其他假名稱這 6 種「每月資料」，在快照、復原、清空本月三處各寫一次；先前加入其他假名稱時就得改三個地方。
  - 做法：定義一份 `MONTH_DATA` 清單，三處都照清單處理。
  - 驗證：依輪序填入→復原、改輪序選單→復原、清空本月→復原、貼上→復原，班表／註記／框線／其他假名稱都正確還原；TEST_CHECKLIST 相關項目

- [x] #23【風險：低】畫筆按鈕共用一個建立函式（約省 0.8 KB）
  - 完成：2026-11-29。抽出 `makeBrush()`、`leaveSwatch()`、`clearBrushes()`、`pickBrush()`，四組畫筆共用；實際省 0.25 KB（新增的共用函式與說明註解抵掉一部分）。驗證：鎖定、編輯中、選各種班別／假別／框線、框線畫一格、鎖定時標一格後放開、年度畫筆、其他假改名、鍵盤 Enter 選取等 20 種狀態，畫筆按鈕結構與改前逐字相同；淺色 375／1280、深色與淺色 375／768／1280 截圖一致（偶發的零星文字雜訊重跑後消失）；Console 無錯誤。
  - 檔案：index.html（`renderBrushes`、`renderYBrushes`）
  - 問題：班別、假別、框線、年度畫筆四段各自建立按鈕，寫法幾乎相同；假別與年度畫筆的色塊樣板也重複。
  - 做法：抽出 `makeBrush()` 與 `leaveSwatch()`。
  - 驗證：四種畫筆外觀與選取狀態截圖一致；點選、鍵盤操作正常；鎖定時框線只標一格

- [x] #24【風險：中】每月巢狀資料的讀寫共用小工具（約省 0.4 KB）
  - 完成：2026-12-25。抽出 `monthOf()`、`monthFor()`、`setPersonDay()`，班表、框線、其他假名稱、註記、當班五種每月資料共用。
  - 檔案：index.html（`getC`／`setC`、`getF`／`setF`、`getOL`／`setOL`、註記寫入）
  - 問題：四組都在做「找到這個月→這個人→這一天」的讀寫，各寫一次。
  - 做法：抽出共用的 `readCell(bucket,…)`、`writeCell(bucket,…)`。
  - 驗證：畫班表、框線、其他假臨時名稱、註記輸入、同步上傳下載皆正常

- [x] #25【風險：低】HTML 重複的圖示改由程式產生（約省 0.8 KB）
  - 完成：2026-12-25。三顆選單按鈕、兩個編輯中橫幅的圖示改由程式填入同一份。
  - 檔案：index.html
  - 問題：三顆頁面選單按鈕、兩個「編輯中」橫幅各自內嵌一模一樣的 SVG 圖示。
  - 做法：HTML 只留空的標記，啟動時由程式填入同一份圖示。
  - 驗證：375／1280 截圖一致；選單開合與鍵盤操作正常

- [ ] #26【風險：中】CSS 合併重複或被覆蓋的宣告（預估 1～2 KB，需逐條確認）
  - 檔案：css/components.css
  - 問題：部分規則在桌機與手機區塊重複宣告相同的值，或宣告後立刻被後面的規則覆蓋。
  - 做法：逐條比對，只合併確定結果相同的；動手前列出清單。
  - 驗證：375、768、1280 淺色與深色截圖與基準一致

- [x] #27【風險：低】2026-12-25 再次精簡（使用者要求）
  - 完成：2026-12-25。連同 #24、#25 一起做：刪除沒用到的 `#rsum` 元素、`.sum` 樣式、`--font-display` 變數；其他假基本設定 `OTHER_BASE` 併入 `OTHER_TYPES`；`DUTY` 改用清單產生；`localMe` 改用 `readStorage`。合計 108,176 → 107,064 bytes（約省 1.1 KB）。
  - 驗證：電腦與手機各跑一輪操作（畫班、清除、其他假、紅黑框、當班、註記、其他假改名、清空本月、復原、換月、重新整理、選單、年度統計）共 31 個狀態，存檔資料與畫面結構和改前逐字相同（只多了橫幅上的 `data-js` 標記）；8 張截圖與基準一致；Console 無錯誤。
  - 掃描結果：JS 沒有只定義不使用的名稱；CSS 的 class 與顏色變數都有用到。剩下可做的只有 #26（合併重複的 CSS 宣告）。
