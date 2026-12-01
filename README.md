# 大字顯示 LargePrint

給**不用螢幕報讀軟體的低視力學生**：滑鼠指到哪一行字、打字打到哪一行，就在螢幕上方或下方用大字顯示那一行，並在原文上框起來。不用安裝 NVDA，也不用安裝其他東西。

> 目前是**測試版**，歡迎老師和學生試用、回報問題。

## 下載

到 [Releases](https://github.com/hurthuang/LargePrint/releases) 下載 `LargePrint-<版本>.zip`。

1. 解壓縮到桌面或「文件」資料夾。
2. 點兩下 `LargePrint` 資料夾裡的 `LargePrint.exe`。不用安裝，也不用系統管理員權限。
3. 第一次開時，Windows 可能跳出「Windows 已保護您的電腦」：按「其他資訊」→「仍要執行」。
4. 開了以後，工作列右下角的通知區會有一個黑底黃字「大」的圖示：按右鍵可以看選單、結束，點兩下開設定。

需要 Windows 10 或 11。

## 可以做什麼

- **滑鼠指讀**：滑鼠停在字上一下子，大字就顯示那一行；停在沒有字的地方，大字會收起來。
- **一行一行往下讀**：指到起點以後，用 Ctrl+Alt+PageDown 往下一行，原文會自動捲動，不用再動滑鼠。
- **打字時跟著游標**：打字時顯示游標所在的那一行並標出游標；用方向鍵、Tab 換到按鈕、清單項目、桌面圖示時，顯示它的名稱。
- **選字**：微軟注音（Windows 11 新版）叫出候選字時，大字顯示候選字，選到的反白。
- **組字放大**：記事本、LINE 這類讀不到組字中注音的程式，打注音時把組字那一塊畫面放大。
- **念出來**：預設不出聲，按 Ctrl+Alt+S 才從這裡一路念下去（用 Windows 內建的中文語音）。
- **注音**：大字可以加注音（破音字依詞判斷）。
- 字的大小、顏色、行距、字距、顯示在上方或下方、原文外框的顏色與粗細都可以調。

## 快速鍵（都是 Ctrl+Alt+）

| 按鍵 | 功能 |
|---|---|
| Z | 開關大字顯示 |
| S | 從這裡念下去；再按一次停止 |
| PageDown | 下一頁；最後一頁再按就是原文的下一行 |
| PageUp | 上一頁；第一頁再按就是原文的上一行 |
| = 或 - | 字放大、縮小 |
| P | 一次抓一行或一段 |
| O | 設定 |
| Q | 結束 |

## 可以用的程式

Edge、Chrome、Brave、Word、用 Edge 開的 PDF、記事本、LINE、Windows Terminal 都測過。其他程式要看它有沒有把文字提供給輔助科技，有些只抓得到按鈕、選單的名稱。

## 已知限制

- Windows Terminal 裡，組字中的注音看不到（選字和選好的字看得到）。
- 倉頡等其他輸入法的候選字還沒測過。
- 組字放大是把螢幕畫面放大，倍數越大越糊。
- 沒有數位簽章，第一次開會出現 Windows 的警告；少數防毒軟體可能誤判。

## 回報問題

請到 [Issues](https://github.com/hurthuang/LargePrint/issues) 回報，寫下用的是哪個程式、做了什麼、看到什麼。可以的話附上記錄檔 `%APPDATA%\LargePrintApp\app.log`（不會記下抓到的字）。

## 用 NVDA 的話

用 NVDA 的學生請改用 NVDA 附加元件版：[NVDA-largePrint](https://github.com/hurthuang/NVDA-largePrint)（也可以從 NVDA 附加元件商店安裝）。

## 原始碼與授權

這個 repo 只放下載檔與說明。程式碼跟 NVDA 附加元件共用大字顯示的部分，放在 [NVDA-largePrint 的 `app/` 資料夾](https://github.com/hurthuang/NVDA-largePrint/tree/standalone-app/app)（目前在 `standalone-app` 分支）。

授權：GPL v2（見 [LICENSE](LICENSE)）。注音字型是注音芫荽（OFL），破音字資料來自小麥注音（MIT）等，授權檔在下載檔的 `_internal\core\zhuyin` 裡。
