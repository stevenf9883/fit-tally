# 運動計數器

自訂運動項目的計數器。可以記次數或計時、設每日目標、看最近 7 天紀錄，完成目標時有鼓勵訊息。

- 純靜態網頁，不需要伺服器或資料庫
- 資料只存在每個使用者自己的瀏覽器（localStorage），不會上傳
- 可以加到手機主畫面，沒有網路也能打開

## 檔案

| 檔案 | 用途 |
|---|---|
| `index.html` | 整個頁面 |
| `manifest.webmanifest` | 加到主畫面時的名稱和圖示 |
| `sw.js` | 讓頁面沒網路也能打開 |
| `icons/` | 主畫面和瀏覽器分頁的圖示 |
| `.nojekyll` | 告訴 GitHub Pages 直接提供檔案，不做額外處理 |

## 放到 GitHub Pages

1. 在 GitHub 建立一個新的 repository（公開）。
2. 把這個資料夾裡的所有檔案上傳到 repository 的最上層，包括 `.nojekyll` 和 `icons` 資料夾。
3. 到 repository 的 **Settings → Pages**。
4. 在 **Build and deployment** 的 Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
5. 等一兩分鐘，頁面上方會出現網址，格式是 `https://你的帳號.github.io/repository名稱/`。

## 更新頁面

改好 `index.html` 後重新上傳即可。使用者下次有網路時打開，就會自動拿到新版。
如果改了圖示或 `manifest.webmanifest`，請把 `sw.js` 第一行的 `exercise-counter-v1` 改成 `v2`、`v3`……，讓舊的快取被換掉。

## 注意

- 每個網址的資料是分開的。換網址（例如改 repository 名稱）後，使用者原本的紀錄不會跟過去，需要先「下載備份檔」，到新網址再「從檔案還原」。
- 使用者清除瀏覽器資料、換手機或換瀏覽器，紀錄就不在了，請提醒他們定期下載備份。
