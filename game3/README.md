# 黑箱實驗室（PWA 版）

這個資料夾就是一個可以「安裝到手機」的網頁 App。把整個資料夾放到任何一個**網址**上就能用。

## 一、放到網路上（三選一，都免費）
- **GitHub Pages**：建立一個 repository，把這個資料夾裡的檔案全部上傳（手機瀏覽器也能用「Add file → Upload files」），到 Settings → Pages 選 main 分支。
- **Netlify**：到 app.netlify.com/drop，把整個資料夾拖進去（需要電腦或「電腦版網站」模式）。
- **Cloudflare Pages**：上傳資料夾即可。

放好後會得到像 `https://你的名稱.github.io/black-box-lab/` 的網址。**一定要是 https**。

## 二、安裝到手機
- **Android（Chrome）**：打開網址 → 右上角選單 → 「安裝應用程式」或「加到主畫面」。
- **iPhone（Safari）**：打開網址 → 分享按鈕 → 「加入主畫面」。

> iPhone 小提醒：沒有加到主畫面、直接用 Safari 玩的話，如果連續 7 天沒打開，Safari 可能會清掉網頁資料。**加到主畫面就不受影響**，建議一定要加。

## 三、更新遊戲、資料會不會不見？
不會。玩家的進度存在手機瀏覽器的 localStorage，和程式檔是分開的。你重新上傳新版 `index.html` 之後，手機下次連網打開就會自動換成新版，進度原封不動。
（版本更新時如果要改存檔格式，請在程式裡的 `REG` 那段依 `SCHEMA` 版本號「遷移」，不要刪資料。）

## 四、Google 登入雲端存檔（需要你自己設定 Firebase）
我在沙箱裡**沒辦法測試登入**（需要你的專案金鑰和你自己的網址），所以這段程式預設是關閉的，只有填入設定才會啟用。

1. 到 console.firebase.google.com 建立專案。
2. 專案設定 → 新增「網頁應用程式」，複製 `firebaseConfig`。
3. Authentication → 登入方式 → 啟用 **Google**；Authorized domains 加入你的網址（例如 `你的名稱.github.io`）。
4. Firestore Database → 建立資料庫，規則改成：
```
rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    match /saves/{uid} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```
5. 打開 `index.html`，找到 `const CLOUD_CFG=null;`，改成 `const CLOUD_CFG={apiKey:"...",authDomain:"...",projectId:"...",appId:"..."};`（把剛剛複製的設定貼進去）。
6. 重新上傳。之後設定頁的「登入 Google 帳號」就會啟用；登入後進度會自動同步，換手機登入同一個帳號就能繼續。

雲端會同步**所有用戶**的進度與設定（不含遊玩中的暫存進度）。兩邊都有改動時，每個用戶以「最後修改時間較新」的為準。

## 五、出錯回報
玩家在「設定 → 回報問題」可以把問題描述、版本、機型和最近的錯誤記錄分享給你（用手機的分享選單，例如傳到 LINE／Email）。
如果想改成**自動寄到你的信箱**，找到 `const REPORT_URL='',REPORT_MAIL='';`，把 `REPORT_MAIL` 填成你的信箱，或把 `REPORT_URL` 填成你自己的收件網址（會以 POST 送出 JSON）。

## 檔案說明
- `index.html`：整個遊戲（單一檔案，沒有外部資源）
- `manifest.webmanifest`：App 名稱與圖示
- `sw.js`：離線快取
- `icons/`：圖示
