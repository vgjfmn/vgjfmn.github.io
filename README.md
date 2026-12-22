# GitHub Pages 網站：上傳步驟

## 1. 只剩 2 個地方要等以後再填

信箱 vgjfmn@gmail.com 與開發者名稱 kelvenblue 已經填好。

| 佔位字 | 在哪個檔案 | 何時填 |
| --- | --- | --- |
| `pub-0000000000000000` | app-ads.txt | 申請 AdMob 帳號後，換成你的發布商 ID |
| `ADDRESS` | index.html 的「業者資訊」 | 要在歐盟上架時填地址；不上歐盟可以先不管 |

## 2. 建立 repo

1. GitHub 新建一個 **公開** repo，名稱必須是 `vgjfmn.github.io`（例如帳號 abc → `abc.github.io`）。
   一定要用這個名稱：app-ads.txt 必須放在網域根目錄，只有這種「使用者網站」才做得到。
2. 把這個資料夾裡的所有檔案（含 `.nojekyll`）上傳到 repo 根目錄。
3. repo → Settings → Pages → Source 選 `Deploy from a branch`，分支 `main`、資料夾 `/ (root)`。
4. 約 1～2 分鐘後網站上線。

## 3. 各 App 網址（填到商店後台）

| App | 支援網址 | 隱私權政策 |
| --- | --- | --- |
| 我命由我 OwnFate | https://vgjfmn.github.io/ownfate/ | https://vgjfmn.github.io/ownfate/privacy.html |
| 多功能計算機 | https://vgjfmn.github.io/huecalc/ | …/huecalc/privacy.html |
| 日曆記事 | https://vgjfmn.github.io/daynote/ | …/daynote/privacy.html |
| 資料夾整理 | https://vgjfmn.github.io/folders/ | …/folders/privacy.html |
| 美食景點收藏 | https://vgjfmn.github.io/spots/ | …/spots/privacy.html |
| 隨心漫步 RoamPace | https://vgjfmn.github.io/roampace/ | …/roampace/privacy.html（另有 terms.html） |

我命由我另有使用條款：https://vgjfmn.github.io/ownfate/terms.html

商店後台的「開發者網站」都填 `https://vgjfmn.github.io`（不要加子路徑），AdMob 才找得到 app-ads.txt。

## 4. 其他 4 款 App 的隱私權政策是依假設寫的

計算機、日曆記事、資料夾整理、美食景點收藏的權限與第三方服務（AdMob、RevenueCat）是我依 App 類型推定的。
App 實際做好後，請把用到的權限告訴我再核對一次；特別是美食景點收藏，若擷取連結內容改由伺服器或 AI 處理，政策要改寫。
