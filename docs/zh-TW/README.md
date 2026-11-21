# 2FA 主題範本

<!-- README_LANGUAGE_NAV_START -->

[English](../../README.md) · [简体中文](../zh-CN/README.md) · **[繁體中文](README.md)** · [日本語](../ja/README.md) · [한국어](../ko/README.md) ·
[Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (Brasil)](../pt-BR/README.md) · [Italiano](../it/README.md) ·
[Русский](../ru/README.md) · [Türkçe](../tr/README.md) · [Bahasa Indonesia](../id/README.md) · [Tiếng Việt](../vi/README.md) · [ไทย](../th/README.md)

<!-- README_LANGUAGE_NAV_END -->

這份範本可用來開發 [2FA](https://github.com/wuzf/2fa) 的**完整前端主題** v2 (`themeApiVersion: 2`, `kind: "app"`, SDK API 1)，適用於 2FA 2.0.0 以上版本。範本本身就能安裝，支援帳戶清單分組或平鋪、搜尋、排序、服務篩選、複製目前與下一組驗證碼、倒數計時、HOTP 計數器與異常處理、帳戶選單、**管理** 頁面、狀態提示、版本與專案連結、15 種語言、淺色與深色模式及鍵盤操作。簡潔的外觀方便你設計自己的風格。

## 1. 準備工作

- [Node.js](https://nodejs.org/) 20 或更新版本
- [git](https://git-scm.com/)

## 2. 建立自己的儲存庫

在 GitHub 開啟範本並選擇 **Use this template → Create a new repository**，也可以直接複製儲存庫。

```sh
git clone https://github.com/wuzf/2fa-theme-template my-2fa-theme
cd my-2fa-theme
```

將 `LICENSE` 中 `Copyright (c) 2026 2FA Theme Contributors` 的著作權人改成自己的名字。

## 3. 安裝相依套件

```sh
npm ci
```

## 4. 開啟開發預覽環境

```sh
npm run dev
```

開啟 <http://127.0.0.1:4201>。若連接埠已被占用，改用 `PORT=4300 npm run dev`。此環境使用**模擬資料**、範例帳戶及模擬時鐘，只記錄呼叫，不會真的複製或儲存。主程式文字僅有英文。調整好版面後，務必依第 10 步實測。

頁首連結可切換深色、中文、精簡模式，並模擬載入中、清單空白、讀取失敗、已登出、登入未確認、離線且有待同步變更、隱藏帳戶及 HOTP 待核對等狀態。也可以在網址後加上 `?state=offline&scheme=dark&lang=zh-CN`。

## 5. 專案結構與修改位置

| 路徑                    | 用途                                                                         |
| ----------------------- | ---------------------------------------------------------------------------- |
| `theme.config.js`       | **從這裡開始。** 主題資訊清單包含 ID、名稱、版本、作者、簡介、樣式檔與設定。 |
| `src/theme.js`          | 頁面結構、帳戶卡片、狀態提示與事件。`Customise:` 標示建議修改處。            |
| `src/menu.js`           | **管理** 頁面的分組、主程式功能與順序。                                      |
| `src/i18n.js`           | 主題的 15 種語言文字、主程式文字鍵與備用英文。                               |
| `src/hostAppearance.js` | 主程式對話框、選單和提示的顏色、圓角及字型，與 `tokens.css` 保持一致。       |
| `src/styles/tokens.css` | 淺色與深色各一組顏色、字型及間距變數。                                       |
| `src/styles/theme.css`  | 版面與元件樣式。                                                             |
| `dev/`                  | 開發預覽環境，不會打包。                                                     |
| `scripts/`              | 建置、開發伺服器、主程式驗證及測試指令碼。                                   |
| `tests/`                | 測試。                                                                       |

1. 在 `theme.config.js` 修改 `id`, `name`, `author`, `description`，`version` 從 `0.1.0` 開始。`id` 識別整個主題系列，發布後請勿更改。
2. 在 `src/theme.js` 將 `#/theme/my-2fa-theme/` 改成 `#/theme/<id>/`，並修改 `package.json` 的 `name`。
3. 同步調整 `src/styles/tokens.css` + `src/hostAppearance.js` 的配色。測試會比對兩者。
4. 如需替換類別前綴 `tpl-`，請同步修改 JS、CSS 與測試。

## 6. 避免主題遭拒或運作異常

- **請勿自行計算驗證碼。** 只顯示快照中的 `otp.current` / `otp.next`。複製時須在同一次點擊中依序呼叫 `sdk.otp.readCopyTarget()` → `sdk.otp.copy()`，中間不可使用 `await`。票證須原樣傳回，不可快取、複製或自行組合。
- 新增、編輯、刪除、匯入匯出、設定與登入登出均以 `sdk.host.open()` 開啟主程式對話框。請勿直接呼叫 `/api/`。
- **HOTP 不可自動重試。** 結果不明或待核對時顯示狀態，讓使用者點選 **核對計數器狀態** (`sdk.otp.reconcile()`)。
- 相依資源全部打包，不可載入 CDN、遠端字型、圖片、CSS 或 JS。只允許 JS, CSS, JSON, PNG, JPEG, WebP, GIF, WOFF2 及 `licenses/` 下的 TXT。不可包含 HTML、SVG 或原始碼對應檔。
- **套件內容公開。** 發布後所有檔案均可讀取，請勿放入金鑰、權杖或個人資料。
- 樣式限定在 `.tpl-theme` 內，避免影響主程式對話框。`:hover` 僅可寫在 `@media (hover: hover)` 中，並在 `@media (hover: none)` 為同一選擇器搭配 `:active`。保留 `[hidden] { display: none !important }` 與清楚可見的 `:focus-visible`。
- 主題文字須提供全部 15 種語言。主程式功能名稱使用 `sdk.i18n.t(key)`。
- v2 的每個設定標籤只接受一個字串，無法依語言切換。請採用 `"信息密度 / Density"` 這類中英對照文字。
- 只用 `#/theme/<id>/...` 路由。不要註冊 Service Worker、清除快取或呼叫 `location.reload()`。需要重新載入時使用 `sdk.lifecycle.requestReload()`。
- 登入未確認及已登出時須顯示對應登入入口，不得以範例資料模擬真實狀態。

## 7. 測試

```sh
npm test
```

`npm test` 依序在獨立程序中執行 `tests/` 的各檔案，每個程序上限為 512 MB 和 180 秒。請勿直接用 `node --test tests/` 執行整個目錄。DOM 元素比對失敗時，Node 會印出 happy-dom 的完整物件圖，迅速耗盡記憶體。可依檔名篩選並沿用相同限制。

```sh
npm test -- menu-order
```

單獨執行一個檔案時請保留記憶體上限。

```sh
node --max-old-space-size=512 --test tests/menu-order.test.js
```

DOM 元素比對請用 `assert.ok(a === b)`，避免 `assert.equal(a, b)`。未設定 `HOST_ROOT` 時會略過需要主專案的測試（第 9 步）。用 `npm run format:check` 檢查格式，`npm run format` 自動排版。

## 8. 建置

```sh
npm run build
```

產物依序為主題包、校驗碼與資訊清單（`dist/2fa-theme.zip`, `dist/2fa-theme.zip.sha256`, `dist/2fa-theme.json`）。建置時按實際位元組列出檔案、大小和 SHA-256。相同來源會產生相同 ZIP。`src/` 全部打包，字型與圖片放在 `assets/`，授權條款放在 `licenses/`。`LICENSE` 會打包為 `licenses/LICENSE.txt`。

## 9. 使用主專案驗證

在範本旁複製 2FA 主專案並安裝相依套件。

```sh
git clone https://github.com/wuzf/2fa ../2fa
npm ci --prefix ../2fa
```

用主程式的匯入器檢查套件，並連接實際的主程式指令碼執行測試。

```sh
HOST_ROOT=../2fa npm run test:host
HOST_ROOT=../2fa npm test
```

Windows PowerShell

```powershell
$env:HOST_ROOT = '../2fa'
npm run test:host
npm test
```

`test:host` 通過時會顯示主題 ID 和 `packageId`（套件內容雜湊值）。

## 10. 匯入自己的執行個體實測

檢查通過後，在自己的 2FA 執行個體開啟 **外觀與主題 → 匯入主題**，選取 `dist/2fa-theme.zip`。安裝後先預覽（範例資料，授權 5 分鐘），確認後點選 **套用外觀**，再逐項檢查。

- 320 / 390 / 768 / 1440 像素寬度、淺色和深色、長名稱及多種語言。
- 分組、平鋪、各種排序、搜尋與服務篩選。
- 複製目前與下一組驗證碼，複製 HOTP 碼並核對計數器。
- 帳戶選單和 **管理** 頁面的每個入口、鍵盤操作、關閉對話框後焦點回到原處。
- 儲存編輯、離線後的待同步提示、登出及重新登入。
- 如遇問題，開啟 `https://your-domain/?safeMode=1` 可暫時停用主題。

## 11. 發布

- **自建目錄。** 在公開 GitHub 儲存庫的 `main` 根目錄放置 `catalog.json`，套件放在 `themes/<id>/2fa-theme.zip`。可沿用官方目錄的 `npm run catalog` 產生索引。使用者在 **外觀與主題 → 主題目錄** 新增 `owner/repository` 後即可安裝。
- **官方社群目錄。** 依 [wuzf/2fa-theme-mytheme](https://github.com/wuzf/2fa-theme-mytheme) 的 `CONTRIBUTING.md` 提交 PR，將 `2fa-theme.zip`, `theme.json`, `LICENSE` 放在 `themes/<id>/`。

## 12. 更新主題

保留 `id`，提高 `theme.config.js` 中的 `version`（SemVer, `0.1.0` → `0.2.0`），重新建置後再次匯入或更新目錄中的套件。相同 ID 的新套件會取代已安裝的版本。盡量保持設定的 `key` 與型別以保留使用者設定。新增 `capabilities` 會停用該主題的自動更新。

## 13. 完整參考資料

- [THEME_APP_SDK.md](https://github.com/wuzf/2fa/blob/main/docs/THEME_APP_SDK.md) 說明掛載介面、套件格式、SDK API 1 快照與方法、主程式入口及發布前檢查清單。
- [THEMES.md](https://github.com/wuzf/2fa/blob/main/docs/THEMES.md) 說明安裝、主題目錄、自動更新與安全模式。

## 授權

範本採用 [MIT](../../LICENSE) 授權。請將 `LICENSE` 的著作權人改成自己的名字。第三方字型、圖片等素材的授權條款請放在 `licenses/`。
