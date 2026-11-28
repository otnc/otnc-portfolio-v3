# コードの構成

Astro 7 を SSR (`output: 'server'`) で動かし、Cloudflare Pages に置いています。adapter は [astro-adapter-cloudflare-pages](https://www.npmjs.com/package/astro-adapter-cloudflare-pages) です。

## ディレクトリ

```text
src/
├── pages/
│   ├── index.astro          トップ。部品を並べるだけ
│   ├── links.astro          相互リンクの一覧と、相互リンクする方への情報
│   ├── 404.astro            見つからないページ (montblank.fun と同じ形)
│   └── ca/index.astro       カタルーニャ語ページ (独立)
├── layouts/
│   └── NightLayout.astro    <head>、ヘッダー、トップ以外の Home ボタン、海の段の凸凹、砂浜のフッター、共通スクリプト
├── components/
│   ├── night/               夜の海の部品
│   │   ├── SiteHeader.astro     画面上部に固定するヘッダー。ロゴ (トップへ)、Links、そのページのセクションへ飛ぶメニュー
│   │   ├── Hero.astro           夜空、アイコン、名前、キャッチコピー
│   │   ├── Marquee.astro        流れるメッセージ
│   │   ├── AboutWindow.astro    自己紹介、アカウント (SNS)、支援
│   │   ├── WorksWindow.astro    作品 (GitHub pinned)
│   │   ├── BottleMail.astro     まろん｡への入口
│   │   ├── CrossLinksWindow.astro  /links への入口と、相互リンクする方への情報
│   │   ├── LinkingInfo.astro    相互リンクする方への情報 (名前、サイト名、URL とコピーボタン) とアイコン・バナー。トップと /links で使う
│   │   ├── Window.astro         ウィンドウ枠と開くアニメーション
│   │   ├── NightSky.astro / MoonReflection.astro / WaterGlints.astro
│   │   └── Shoreline.astro      波打ち際
│   ├── PixelIcon.astro      16x16 のドット絵アイコン
│   └── Octocat.astro        手を振る octocat
├── scripts/                 ブラウザで動くスクリプト
│   ├── night-shaders.ts     背景の波とアイコンのディザ (Paper Shaders)
│   ├── marquee.ts           バナーの複製、中央開始、等速ループ
│   ├── reveal.ts            ウィンドウを開く、画面外のアニメーション停止
│   ├── birthday-fireworks.ts 誕生日 (11月2日、日本時間) だけ上がるドット絵の花火
│   └── typewriter.ts        1文字ずつ打ち込む
├── data/
│   ├── profile.ts           名前、自己紹介、アカウント、支援、相互リンクなどの文言
│   ├── sections.ts          ヘッダーのメニューに出す、ページごとのセクションと id
│   └── pixel-icons.ts       ドット絵のデータ
├── lib/
│   ├── cross-link-image.ts  相互リンク先の画像の URL (書いていなければ相手のページの OGP 画像、なければ favicon)
│   ├── github.ts            pinned リポジトリと Website 欄の取得
│   └── pixel-path.ts        ドット絵をパスにまとめる
├── styles/
│   ├── night.css            色のトークン、文字、ボタン、ページの列、凸凹の線
│   └── pixelmplus.css       フォントの @font-face (生成物、git 管理外)
├── worker.ts                Pages の入口。別ドメインを otoneko.cat に転送
└── env.d.ts                 Pages の環境変数の型
public/
├── _routes.json             Worker を通すパス (静的ファイルは通さない)
├── avatar.png               アイコン
├── logo.png                 ロゴ (ヘッダー)。otnc/my-logos の otoneko/logo.png の余白を切り取ったもの
└── pixel/                   波、泡の線、カニ、貝殻などの SVG
fonts/pixelmplus/            フォントの元ファイルとライセンス
scripts/build-fonts.mjs      フォントのサブセット生成
scripts/build-images.mjs     サムネイル (OGP 画像)、相互リンク用バナー、favicon の生成
```

## よくある変更

### 文言を変える

`src/data/profile.ts` を直します。自己紹介、役割のタグ、使える言語、バナーのメッセージ、アカウント、支援、まろん｡の枠の文はすべてここにあります。

新しい文字 (特に漢字) を使うと、フォントの生成対象が変わります。`npm run dev` と `npm run build` は先にフォントを作り直すので、特別な作業はいりません。

### 相互リンクを足す

`src/data/profile.ts` の `crossLinks` に `{ author, url, image }` を足します。一覧は `/links` に出ます。相手が相互リンク用のバナーを用意していれば、`image` にその URL をそのまま書きます。`image` を省くと、ビルド時に `src/lib/cross-link-image.ts` が相手のページを取得し、`og:image` を優先し、なければ favicon (`icon`、`apple-touch-icon` の順) の画像の URL を使います。ページを取得できなければ画像なしで並べます。画像を出したくないときは `image: false` と書きます。画像の大きさは書かなくてよく、読み込んだときに横長 (幅が高さの1.5倍より大きい) ならバナー、そうでなければアイコンとして並べます。足す前に、相手のサイトの相互リンクのページなどで直リンクが禁止されていないかを確かめます。

### アカウントを足す

1. `src/data/pixel-icons.ts` に 16x16 のアイコンを足します。`rows` は16文字の行が16行で、`0` は透明、`1` 以降は `colors` の番号です。
2. `src/data/profile.ts` の `accounts` に `icon` 付きで足します。ヒーローと自己紹介のウィンドウの両方に出ます。

### ウィンドウ (セクション) を足す

1. `src/components/night/` に部品を作り、中身を `Window` で包みます。`class="window--left"` か `window--right` で左右に少しずらします。
2. 部品のスタイルはその `.astro` の `<style>` に書きます。
3. `src/pages/index.astro` の `<main>` に並べます。
4. `src/data/sections.ts` の `topSections` に `{ id, label }` を足し、`Window` に同じ `id` を渡します。ヘッダーのメニューに出て、`#id` で飛べるようになります。

### ドット絵のスプライトを足す

`public/pixel/` に `shape-rendering="crispEdges"` の SVG を置き、CSS で1ドット 3px になる大きさで表示します。たとえば 16x10 ドットなら 48x30px です。

### 色の境目に凸凹を付ける

`<span class="pixel-edge">` を境目に重ね、`--edge-color` に下側の色を指定します。形は `public/pixel/edge-a.svg` / `edge-b.svg` (塗り) と `edge-b-line.svg` (線だけ) です。上下逆にするときは `pixel-edge--down`、ゆっくり流すときは `pixel-edge--drift` を足します。

## 作品の取得

`src/lib/github.ts` がリクエストのたびに次を取得します。結果は Cloudflare に1時間キャッシュされます。

1. [pinned.berrysauce.dev](https://pinned.berrysauce.dev) から pinned リポジトリ (説明、言語、スター数)
2. GitHub REST API から各リポジトリの Website 欄 (`Link` に使う)

GitHub API は認証なしだと IP ごとに1時間60回までです。Pages の環境変数 `GITHUB_TOKEN` があれば認証付きで呼びます。取得に失敗した場合、Link は出さず、pinned そのものが取れないときは作品欄に案内を出します。
