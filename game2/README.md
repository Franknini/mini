# 怪客食堂(PWA 版)

## 放到 GitHub Pages
1. 在 GitHub 建立一個新的 repository(例如 `guai-ke-shitang`),設為 Public。
2. 把這個資料夾裡的**所有檔案**上傳到 repository 的根目錄(包含 `icons` 資料夾和 `.nojekyll`)。
   網頁上傳:Add file → Upload files,直接把整個資料夾內容拖進去,按 Commit。
3. 到 Settings → Pages → Build and deployment,Source 選 **Deploy from a branch**,Branch 選 `main`、資料夾選 `/ (root)`,按 Save。
4. 約一分鐘後,網址會是 `https://你的帳號.github.io/repository名稱/`,把這個網址給玩家。

## 玩家怎麼安裝
- Android Chrome:開網址後,到遊戲「設定」按「安裝到桌面」,或用瀏覽器選單的「安裝應用程式」。
- iPhone Safari:按「分享」→「加入主畫面」(iPhone 需要用 Safari)。
- 電腦 Chrome / Edge:網址列右邊的安裝圖示。

第一次需要連網下載,之後離線也能玩;進度存在玩家自己的手機裡。

## 之後更新遊戲
換掉 `index.html` 後,把 `sw.js` 第 2 行的 `gkst-v1` 改成 `gkst-v2`(之後 v3、v4…),玩家下次開啟就會更新。

## 換 App 圖示
把你的圖示存成 PNG,覆蓋 `icons/` 裡同名檔案:`icon-192.png`(192×192)、`icon-512.png`(512×512)、`maskable-512.png`(512×512,主體放在中間 60% 內)、`apple-touch-icon.png`(180×180)。
