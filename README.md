<p align="center">
  <img src="./favicon.svg" width="112" height="112" alt="鍵盤按鍵診斷工具圖示" />
</p>

<h1 align="center">鍵盤按鍵診斷工具</h1>

<p align="center">
  打開網頁、按一輪鍵盤，就知道哪顆鍵沒反應、哪顆鍵會連點。
</p>

<p align="center">
  <img src="https://img.shields.io/badge/%E5%85%8D%E5%AE%89%E8%A3%9D-%E9%96%8B%E5%95%9F%E5%8D%B3%E6%B8%AC-0071e3" alt="免安裝，開啟即測" />
  <img src="https://img.shields.io/badge/%E4%BD%88%E5%B1%80-Mac%20%2F%20Windows%20ANSI-1c1c1e" alt="Mac / Windows ANSI 佈局" />
  <img src="https://img.shields.io/badge/%E9%80%A3%E7%B7%9A-%E4%B8%8D%E4%B8%8A%E5%82%B3%E4%BB%BB%E4%BD%95%E8%B3%87%E6%96%99-34c759" alt="不上傳任何資料" />
  <img src="https://img.shields.io/badge/%E6%8A%80%E8%A1%93-%E5%96%AE%E4%B8%80%20HTML-1c1c1e" alt="單一 HTML" />
</p>

<p align="center">
  <a href="https://ivantw829.github.io/keyboard-test/"><b>線上使用</b></a>
  ・
  <a href="#使用方式">使用方式</a>
  ・
  <a href="#偵測原理">偵測原理</a>
</p>

<p align="center">
  <img src="./og-image.png" width="720" alt="鍵盤按鍵診斷工具畫面示意：按鍵右上角顯示按下次數，疑似連點的按鍵左上角出現橘色驚嘆號" />
</p>

---

鍵盤按鍵診斷工具是免費的線上鍵盤按鍵測試工具，整個程式就是一個 `index.html`，沒有後端、沒有外部套件，也不載入線上字型或 CDN。按下實體鍵盤時，畫面上對應的按鍵會即時累計次數，同一顆鍵在 80 毫秒內重複觸發會自動標成疑似連點，適合用在買二手鍵盤、維修後驗收，或是懷疑筆電某顆鍵怪怪的時候。

## 目錄

- [功能](#功能)
- [使用方式](#使用方式)
- [隱私設計](#隱私設計)
- [偵測原理](#偵測原理)
- [專案結構](#專案結構)
- [本地開發與部署](#本地開發與部署)

## 功能

### 按鍵測試

- 以實體按鍵位置判斷，不受 Shift、Caps Lock 或注音、倉頡等輸入法影響。
- 可以分辨左右兩側的 Shift、Ctrl、Alt（Option）與 Command（Win）鍵。
- 長按產生的自動重複輸入不會計入，只算真正的按下次數。
- 工具列即時顯示已測試的鍵數，以及疑似故障的鍵數。

### 故障判斷

- **連點偵測**：同一顆鍵兩次按下的間隔小於 80 毫秒，會自動加上橘色驚嘆號，滑鼠移上去可以看到實際間隔。
- **手動標記**：點擊畫面上的按鍵，可以把它標成故障（紅色驚嘆號），方便維修或驗收時記錄。
- 一鍵重設所有計數與標記。

### 介面

- Mac 與 Windows（ANSI）兩種佈局，第一次開啟時依作業系統自動選擇，之後會記住你的選擇。
- 深色、淺色、跟隨系統三種主題。
- 響應式版面，小螢幕上也能使用。

## 使用方式

開啟 <https://ivantw829.github.io/keyboard-test/> 即可使用，也可以把 `index.html` 下載下來，直接用瀏覽器打開，離線也能測。

1. 確認上方的佈局選單和你的鍵盤一致（Mac 或 Windows）。
2. 從左上角開始，把每一顆鍵都按一次。
3. 按完後看哪些鍵還是灰色的 `0`，那些就是沒有反應的鍵。
4. 出現橘色驚嘆號的鍵有連點問題，可以多按幾次確認。
5. 確定有問題的鍵，點一下畫面上的按鍵標成故障，拍照或截圖留存。

| 標示 | 意思 |
| :--- | :--- |
| 灰色數字 `0` | 還沒測到 |
| 綠色數字 | 已測試，數字是按下次數 |
| 橘色 `!` | 疑似連點（兩次按下間隔小於 80 毫秒） |
| 紅色 `!` | 手動標記為故障 |

> [!NOTE]
> Mac 佈局的 fn 鍵由鍵盤硬體處理，瀏覽器收不到，所以畫面上以半透明顯示、不計數。另外，部分按鍵組合會先被作業系統攔截（例如 Win 鍵組合、Mac 的媒體鍵與部分 ⌘ 快捷鍵），測試時請單獨按每一顆鍵。

## 隱私設計

- 按鍵紀錄只存在當下的分頁裡，重新整理或關閉頁面就清空，不會上傳到任何地方。
- `localStorage` 只存兩個設定值：佈局（`layout`）與主題（`theme`）。
- 頁面不載入任何外部腳本、字型或分析追蹤，打開後不會發出額外的網路請求。

## 偵測原理

工具監聽 `keydown` 與 `keyup`，用 [`KeyboardEvent.code`](https://developer.mozilla.org/docs/Web/API/KeyboardEvent/code) 對應實體按鍵，而不是用 `key`（輸入的字元），所以輸入法與大小寫狀態不會影響結果。另外處理了幾個瀏覽器與作業系統的特殊情況：

| 情況 | 處理方式 |
| :--- | :--- |
| 長按產生自動重複 | `e.repeat` 為真時不計數，也不列入連點判斷 |
| macOS 關閉 Caps Lock 時只送 `keyup` | 比對按下與放開時的 Caps Lock 狀態，漏掉 `keydown` 時由 `keyup` 補計 |
| Windows 的 PrintScreen 只送 `keyup` | 同上，只收到 `keyup` 的鍵也會計數 |
| Mac 按住 ⌘ 時其他鍵收不到 `keyup` | 放開 ⌘ 時，一併清除所有按下中的狀態 |
| 切換視窗時按鍵卡在按下狀態 | 視窗失去焦點時清除按下狀態 |
| 按空白鍵或 Enter 觸發到按鈕、展開 FAQ | 點擊工具列按鈕與 FAQ 標題後自動釋放焦點 |

連點門檻寫在 `index.html` 的 `CHATTER_MS` 常數（預設 `80`），想調整靈敏度可以直接改這個值。

## 專案結構

```text
index.html            整個工具（HTML、CSS、JavaScript 與 FAQ、結構化資料）
favicon.svg           網頁圖示
icon-192.png          PNG 圖示
apple-touch-icon.png  iOS 主畫面圖示
og-image.png          社群分享預覽圖（1200 × 630）
robots.txt            搜尋引擎爬取規則
sitemap.xml           網站地圖
```

## 本地開發與部署

不需要安裝任何套件，直接用瀏覽器開啟 `index.html` 就能開發與測試。如果想用本機伺服器預覽：

```bash
python3 -m http.server 8000
# 開啟 http://localhost:8000/
```

網站透過 GitHub Pages 從 `main` 分支的根目錄發布，推送到 `main` 後幾分鐘內會自動更新到 <https://ivantw829.github.io/keyboard-test/>。修改功能說明時，記得同步更新 `index.html` 裡的 `<meta name="description">`、FAQ 區塊與兩段 JSON-LD 結構化資料，讓搜尋結果和頁面內容一致。
