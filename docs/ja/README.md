# 2FA テーマテンプレート

<!-- README_LANGUAGE_NAV_START -->

[English](../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · **[日本語](README.md)** · [한국어](../ko/README.md) ·
[Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (Brasil)](../pt-BR/README.md) · [Italiano](../it/README.md) ·
[Русский](../ru/README.md) · [Türkçe](../tr/README.md) · [Bahasa Indonesia](../id/README.md) · [Tiếng Việt](../vi/README.md) · [ไทย](../th/README.md)

<!-- README_LANGUAGE_NAV_END -->

[2FA](https://github.com/wuzf/2fa) 2.0.0 以降のフロントエンド全体を作り替えるテーマ v2 (`themeApiVersion: 2`, `kind: "app"`, SDK API 1) のひな形です。そのままインストールでき、アカウントのグループ表示と一覧表示、検索、並べ替え、サービスの絞り込み、現在と次のコードのコピー、カウントダウン、HOTP カウンターとエラー処理、アカウント別メニュー、**管理** ページ、状態表示、バージョンとプロジェクトへのリンク、15 言語、ライト・ダーク表示、キーボード操作に対応しています。外観は変更しやすいようシンプルにしています。

## 1. 必要なもの

- [Node.js](https://nodejs.org/) 20 以降
- [git](https://git-scm.com/)

## 2. 自分のリポジトリを作る

GitHub で **Use this template → Create a new repository** を選ぶか、次のようにクローンします。

```sh
git clone https://github.com/wuzf/2fa-theme-template my-2fa-theme
cd my-2fa-theme
```

`LICENSE` の `Copyright (c) 2026 2FA Theme Contributors` にある著作権者名を自分の名前に変更します。

## 3. 依存パッケージをインストールする

```sh
npm ci
```

## 4. 開発用プレビューを開く

```sh
npm run dev
```

<http://127.0.0.1:4201> を開きます。ポートが使用中なら `PORT=4300 npm run dev` で起動します。開発環境はサンプルアカウントと模擬時計を使い、呼び出しを記録するだけでコピーや保存は行いません。本体の文言は英語のみです。レイアウトを調整したら手順 10 で実際の環境を確認してください。

上部のリンクでダーク表示、中国語、コンパクト表示に切り替えられます。読み込み中、空の一覧、読み込み失敗、ログアウト、ログイン未確認、オフラインで同期待ち、アカウント非表示、HOTP 未確認も試せます。URL に `?state=offline&scheme=dark&lang=zh-CN` などを追加しても構いません。

## 5. ファイル構成と編集箇所

| パス                    | 役割                                                                                                |
| ----------------------- | --------------------------------------------------------------------------------------------------- |
| `theme.config.js`       | **まずここから。** ID、名前、バージョン、作者、説明、スタイルファイル、設定を定義するマニフェスト。 |
| `src/theme.js`          | ページ構成、アカウントカード、状態表示、イベント。`Customise:` が編集の目印。                       |
| `src/menu.js`           | **管理** ページのグループ、各グループの本体機能と表示順。                                           |
| `src/i18n.js`           | テーマの文言 15 言語分と本体の翻訳キー、英語の代替文。                                              |
| `src/hostAppearance.js` | 本体のダイアログ、メニュー、通知の色、角丸、フォント。`tokens.css` と合わせます。                   |
| `src/styles/tokens.css` | ライト・ダーク別の色、フォント、余白の変数。                                                        |
| `src/styles/theme.css`  | レイアウトとコンポーネントのスタイル。                                                              |
| `dev/`                  | 開発用プレビュー。パッケージには含まれません。                                                      |
| `scripts/`              | ビルド、開発サーバー、本体での検証、テスト用のスクリプト。                                          |
| `tests/`                | テスト。                                                                                            |

1. `theme.config.js` の `id`, `name`, `author`, `description` を変更し、`version` は `0.1.0` から始めます。`id` はテーマの系列を示すので公開後は変更しません。
2. `src/theme.js` の `#/theme/my-2fa-theme/` を `#/theme/<id>/` に変更し、`package.json` の `name` も更新します。
3. `src/styles/tokens.css` + `src/hostAppearance.js` の配色を揃えます。テストで両者を比較します。
4. クラスの接頭辞 `tpl-` を変更する場合は JS、CSS、テストを一緒に変更します。

## 6. テーマの検証と動作に必要なルール

- **コードを独自に計算しないでください。** スナップショットの `otp.current` / `otp.next` だけを表示します。コピー時は同じクリック内で `await` を挟まず `sdk.otp.readCopyTarget()` → `sdk.otp.copy()` の順に呼びます。チケットはそのまま返し、キャッシュ、複製、自作はしません。
- 追加、編集、削除、入出力、設定、ログイン・ログアウトには `sdk.host.open()` で本体のダイアログを開きます。`/api/` を直接呼び出さないでください。
- **HOTP の自動再試行は禁止です。** 結果不明や確認待ちの場合は状態を表示し、ユーザーに **カウンターの状態を確認** (`sdk.otp.reconcile()`) を押してもらいます。
- 依存ファイルはすべて同梱します。CDN や外部のフォント、画像、CSS、JS は使えません。許可されるのは JS, CSS, JSON, PNG, JPEG, WebP, GIF, WOFF2 と `licenses/` 内の TXT のみです。HTML、SVG、ソースマップは含めません。
- 公開後は全ファイルを閲覧できます。鍵、トークン、個人情報は含めないでください。
- 本体のダイアログに影響しないようスタイルは `.tpl-theme` 内に限定します。`:hover` は `@media (hover: hover)` 内だけに書き、`@media (hover: none)` 内に同じセレクターの `:active` を用意します。`[hidden] { display: none !important }` と見やすい `:focus-visible` を維持します。
- テーマの文言は全 15 言語で用意し、本体の機能名は `sdk.i18n.t(key)` で取得します。
- v2 の設定ラベルは言語別に切り替えられない単一の文字列です。`"信息密度 / Density"` のように中国語と英語を併記します。
- ルートは `#/theme/<id>/...` のみです。Service Worker の登録、キャッシュの消去、`location.reload()` は避け、再読み込みには `sdk.lifecycle.requestReload()` を使います。
- ログイン未確認時とログアウト時はそれぞれ適切なログイン手段を表示します。実際の状態をサンプルデータで代用しません。

## 7. テスト

```sh
npm test
```

`npm test` は `tests/` の各ファイルを順番に別プロセスで実行します。上限は各 512 MB、180 秒です。`node --test tests/` で一括実行すると、DOM 要素の比較に失敗した際に Node が happy-dom のオブジェクトグラフ全体を出力し、メモリを使い切るおそれがあります。同じ制限でファイル名を絞り込めます。

```sh
npm test -- menu-order
```

単体で実行するときもメモリ上限を指定します。

```sh
node --max-old-space-size=512 --test tests/menu-order.test.js
```

DOM 要素の比較には `assert.ok(a === b)` を使い、`assert.equal(a, b)` は避けます。`HOST_ROOT` が未設定なら本体が必要なテストはスキップされます（手順 9）。書式の確認は `npm run format:check`、整形は `npm run format` です。

## 8. ビルド

```sh
npm run build
```

パッケージ、チェックサム、マニフェストの順に `dist/2fa-theme.zip`, `dist/2fa-theme.zip.sha256`, `dist/2fa-theme.json` が生成されます。実際のバイト列からファイル一覧、サイズ、SHA-256 を求めるため、同じソースからは同じ ZIP ができます。`src/` はすべて同梱されます。フォントや画像は `assets/`、ライセンスは `licenses/` に置きます。`LICENSE` は `licenses/LICENSE.txt` として収録されます。

## 9. 本体プロジェクトで検証する

テンプレートと同じ親ディレクトリに 2FA をクローンし、依存パッケージをインストールします。

```sh
git clone https://github.com/wuzf/2fa ../2fa
npm ci --prefix ../2fa
```

本体のインポーターでパッケージを検証し、本体のスクリプトに接続してテストします。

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

`test:host` が成功するとテーマ ID と `packageId`（内容のハッシュ）が表示されます。

## 10. 自分の環境にインポートして確認する

検証後に自分の 2FA で **外観とテーマ → テーマをインポート** を開き、`dist/2fa-theme.zip` を選びます。インストール後にサンプルデータでプレビューし（5 分間有効）、**外観を適用** を押して以下を確認します。

- 幅 320 / 390 / 768 / 1440、ライト・ダーク表示、長い名前、複数の言語。
- グループ表示と一覧表示、すべての並べ替え、検索、サービスの絞り込み。
- 現在と次のコードのコピー、HOTP のコピーとカウンター確認。
- アカウントメニューと **管理** の全項目、キーボード操作、ダイアログを閉じた後のフォーカス復帰。
- 編集の保存、オフライン時の同期待ち表示、ログアウトと再ログイン。
- 問題があれば `https://your-domain/?safeMode=1` で一時的にテーマを無効にできます。

## 11. 公開方法

- **独自カタログ**を使う場合は、公開 GitHub リポジトリの `main` 直下に `catalog.json`、`themes/<id>/2fa-theme.zip` にパッケージを置きます。公式カタログの `npm run catalog` で索引を作れます。ユーザーは **外観とテーマ → テーマカタログ** に `owner/repository` を追加してインストールできます。
- **公式コミュニティカタログ**に載せるには [wuzf/2fa-theme-mytheme](https://github.com/wuzf/2fa-theme-mytheme) の `CONTRIBUTING.md` に従い、`2fa-theme.zip`, `theme.json`, `LICENSE` を `themes/<id>/` に置いて PR を送ります。

## 12. テーマの更新

`id` は変えず、`theme.config.js` の `version` を上げます（SemVer, `0.1.0` → `0.2.0`）。再ビルド後に再インポートするかカタログのパッケージを更新します。同じ ID のパッケージは旧版を置き換えます。設定を引き継げるよう `key` と型を維持してください。`capabilities` を追加すると自動更新が停止します。

## 13. 参考資料

- [THEME_APP_SDK.md](https://github.com/wuzf/2fa/blob/main/docs/THEME_APP_SDK.md) ではマウント、パッケージ形式、SDK のスナップショットとメソッド、本体の機能、公開前の確認事項を説明しています。
- [THEMES.md](https://github.com/wuzf/2fa/blob/main/docs/THEMES.md) ではインストール、カタログ、自動更新、セーフモードを説明しています。

## ライセンス

テンプレートは [MIT](../../LICENSE) ライセンスです。`LICENSE` の著作権者を自分の名前に変更し、第三者のフォントや画像などのライセンスは `licenses/` に収めてください。
