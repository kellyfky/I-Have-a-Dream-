# I Have a Dream｜走進1963・中英互動教室

以Martin Luther King Jr.的演講與課本第1–14段為核心的3D英語學習教材。中文協助理解歷史與課文，英文保留為閱讀、發音、聽力、口說與寫作的學習內容。沒有中文朗讀功能，畫面不顯示程度分級標籤。

**首頁是根目錄的 `index.html`。** 可直接放在GitHub Pages的儲存庫根目錄，也可用附帶的GitHub Actions自動檢查及部署。函式庫、材質、照片與圖示已附上，正常使用不必先下載依賴。

## 本機開啟

Windows使用者可雙擊 `Start-Dream.cmd`。啟動檔會尋找已安裝的Node.js或電腦既有的Codex Node環境；使用時請保持伺服器視窗開啟。

也可使用Node.js 22以上，在這個README所在的資料夾執行：

```sh
npm start
```

若電腦只有Node而沒有npm，可直接執行：

```sh
node serve.mjs
```

然後開啟 <http://127.0.0.1:4173/>。請透過HTTP伺服器使用；直接雙擊HTML所產生的 `file://` 網址無法提供完整的模組與PWA功能。

## 教材內容

| 單元 | 學習內容 |
| --- | --- |
| 探索 | 六個3D地點、歷史背景、英文口說架構、人物對話、風力與日照調整、可移動標語牌與聲音儀表 |
| 課本文章 | 第1–14段全部原文，依六組呈現，共21個文字段落；完整中文翻譯、中英對照、中文閱讀與八個英語導讀 |
| 情境演講 | 八幕情境涵蓋課本中的19段演講節錄，包含歷史處境、文字導讀、原文譯文、修辭解釋、理解題及英文跟讀 |
| 影片 | 指定的[YouTube影片](https://www.youtube.com/watch?v=uaMA80xGsDc)，搭配觀看前、中、後任務 |
| 字詞 | 28個字詞與片語、英文定義、音標、搭配詞、例句與翻譯、個人字詞庫 |
| PRACTICE | 八題閱讀與聽力、四題句子重組、五組核心句型及一組可選延伸、60–90個英文字引導寫作 |
| 小故事 | 六篇MLK中文故事、八則演講小知識、真實史料照片與來源連結 |

情境演講以「當時的人正在面對什麼」「為什麼在此刻說出這段話」帶讀，並連動聽眾、講臺與地理全景鏡頭。中文導讀以文字呈現；音訊控制只提供英文發音、英文課文／演講節錄朗讀及英語跟讀。

課本原文與完整中文譯文均保留，原教材本來的省略仍保留；這份教材不是整篇演說的完整逐字稿。英語導讀、角色對話、例句與情境活動為教學創作。

## RWD與操作

- 桌面：拖曳旋轉、滾輪縮放、右鍵平移；使用側邊教學面板。
- 手機：單指旋轉、雙指縮放；教材抽屜可收合或放大閱讀。
- 橫向手機：短螢幕改為側邊面板，保留場景與正文空間。
- 「全景」回到總覽；「放大閱讀」提供長文閱讀介面，桌面中英雙欄、手機上下對照。
- 教學分頁支援鍵盤左右方向鍵及Home／End。支援減少動態偏好，場景也可手動暫停。
- 放大閱讀與切到背景時暫停3D渲染，減少長文學習時的裝置負擔。
- 可列印目前的教學內容。若要印課文，請先切換課本文章並按「全部展開」。

`responsive.css` 集中管理RWD、觸控尺寸、手機安全邊界、橫向版面與列印規則，詳細斷點見 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)。

## PWA安裝與離線學習

包含 `manifest.webmanifest`、Service Worker、版本快取、離線回復頁，以及192px、512px、maskable及Apple Touch圖示。

1. 首次在線上開啟網站，讓課文、程式與3D素材下載完成。
2. 點選頁首「安裝與離線學習」，確認「離線教材已就緒」。約需7MB空間，實際大小與資源數以介面為準。
3. 若瀏覽器提供提示，按「安裝教材」；也可使用瀏覽器的安裝選單。iPhone／iPad可從Safari分享選單加入主畫面。
4. 新版下載後會出現「更新教材，重新載入」。按下後才套用新版本，已儲存的進度與草稿會保留。

| 功能 | 離線情況 |
| --- | --- |
| 課本、中文譯文、情境演講與練習 | 資源儲存完成後可用 |
| 3D建築、人群、材質與光照 | 資源儲存完成後可用 |
| 字詞庫、進度與寫作 | 儲存在目前瀏覽器，可使用及匯出 |
| 英文發音與朗讀 | 依裝置是否提供可離線的英文語音而定 |
| YouTube影片、外部史料 | 需要網路，不納入離線下載 |

PWA安裝需HTTPS，或在 `localhost`／`127.0.0.1` 開發環境使用，詳見 [MDN安裝條件](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable)。安裝入口依瀏覽器而異。離線能力需先完整儲存資源，且瀏覽器仍保留快取；第一次在無網路時開啟網址無法取得教材。

新版快取完整下載後才可啟用；下載失敗會保留既有版本。快取依網站作用路徑隔離，只清理這個專案的舊版資料。機制參考 [MDN Service Worker說明](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API/Using_Service_Workers)。

## 上傳GitHub及發布Pages

### 建議方式：GitHub Actions

1. 建立GitHub儲存庫，例如 `i-have-a-dream`。
2. 上傳解壓縮後的**專案內容**。儲存庫第一層應直接看到 `index.html`、`README.md`、`manifest.webmanifest`、`assets/`、`vendor/`、`icons/` 等。
3. 一併加入 `.github/workflows/pages.yml`、`.nojekyll`、`.gitignore` 與 `.gitattributes`，不要只上傳ZIP或首頁。
4. 在 **Settings → Pages → Build and deployment → Source** 選擇 **GitHub Actions**。
5. 推送到 `main` 或 `master`，或在Actions頁面手動執行 **Check and deploy classroom**。
6. 工作流程會產生發布檔、檢查教材、執行離線測試，最後部署到Pages。完成後使用Pages頁面或部署工作輸出的實際網址。

專案採相對路徑，支援 `https://帳號.github.io/儲存庫名稱/` 的子目錄形式，不必修改程式網址。流程只發布 `dist/` 中的網站，不發布測試與維護腳本。部署方式參考 [GitHub Pages官方文件](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)。

若使用Git指令，可在專案資料夾依自己的儲存庫位址執行：

```sh
git init
git add .
git commit -m "Add Dream English classroom"
git branch -M main
git remote add origin https://github.com/YOUR_NAME/YOUR_REPO.git
git push -u origin main
```

請將 `YOUR_NAME` 與 `YOUR_REPO` 換成自己的資料。

### 替代方式：從分支根目錄發布

若使用 **Deploy from a branch**，請選擇網站所在分支的 **/(root)**。根目錄本身已完整可用，並附上預先產生的離線清單。日後修改教材，先執行下方建置與檢查，再一起上傳更新檔案。

## 修改、建置與檢查

編輯根目錄檔案後執行：

```sh
npm run build
npm run check
npm test
```

無npm時也能執行相同步驟：

```sh
node scripts/build.mjs
node scripts/check.mjs
node scripts/build.mjs --check
node --test tests/pwa.test.mjs
```

- `build`：按公開檔案內容產生版本雜湊與 `precache-manifest.js`，並複製網站到 `dist/`。
- `check`：檢查JS語法、引用資源、完整翻譯、演講節錄覆蓋、影片與PWA設定，確認離線清單與原始檔一致。
- `test`：六項測試涵蓋GitHub子路徑、課本／3D資源離線讀取、外部影片不被攔截、離線回復頁、失敗更新保留舊版、快取隔離與資源缺少時的狀態。

請提交更新後的 `precache-manifest.js`，不要手動修改版本號。`dist/` 是產出檔，已由 `.gitignore` 排除；根目錄才是可維護的來源。

已執行的內容、離線及手機版面確認詳見 [docs/VERIFICATION.md](docs/VERIFICATION.md)。

可用子路徑模擬GitHub Pages：

```sh
node serve.mjs --port 4174 --base /english-dream/
```

開啟 <http://127.0.0.1:4174/english-dream/>。

## 檔案架構

```text
index.html                       首頁
styles.css / responsive.css       視覺設計與RWD
app.js / pwa.js                   教材互動、語音、進度、安裝及離線
manifest.webmanifest              PWA設定
service-worker.js                 離線快取及更新
precache-manifest.js              自動產生的版本與資源清單
offline.html                      離線回復頁
source-text.json                  完整英文課文
coursebook.js / speech.js         中英對照與八幕情境演講
content.js / lesson-data.js       字詞、練習、句型與導讀
chinese-ui.js / chinese-views.js  中文輔助介面
facts.js / stories.js / video.js  小知識、故事與影片
scene.js / fidelity.js            Three.js場景與模型
assets/ / vendor/ / icons/        素材、函式庫與PWA圖示
scripts/ / tests/                 建置、檢查、工具與離線測試
.github/workflows/pages.yml      Pages部署流程
serve.mjs / Start-Dream.cmd       本機啟動
package.json                     指令設定，無npm依賴
docs/ARCHITECTURE.md              完整架構與維護說明
```

## 技術、史料與資料保存

- 使用Three.js r170、OrbitControls、Reflector、Tone.js 15.1.22及GSAP 3.12.5，固定版本存於 `vendor/`；字型採本機／系統備援，無執行時CDN依賴。
- 材質與日光環境為Poly Haven CC0通用資源；1963年照片由Warren K. Leffler拍攝，美國國會圖書館編號LC-DIG-ds-04417，公有領域。出處及第三方授權見 `assets/CREDITS.txt` 與 `vendor/`。
- 場景保留林肯紀念堂在西、倒影池居中、華盛頓紀念碑在東的相對地理關係。人物、植栽、配置、聲音桌與鏡頭為教學近似重建，不是精確歷史測繪。餐桌、綠洲與山谷等修辭另以文字解釋。
- 英文朗讀由瀏覽器合成，非金恩本人錄音；沒有麥克風錄音。Tone.js聲景也是教學合成音訊。
- 字詞庫、草稿與30項學習足跡存於localStorage，不傳送到伺服器。清除瀏覽器資料或更換裝置後不會自動同步，可下載學習紀錄保留。
- 歷史來源包含美國國家公園管理局、美國國家檔案館及史丹佛金恩研究所，網站及各故事均附連結。寫作提示不是正式文法評分。
