# SnapMark 統合マニュアル

**作成日**: 2026-02-01  
**参照**: 00_docs/01_specs（01_requreiments.md, 02_specifications.md）、.cursorrules 運用・記録ルール

---

## 1. スタイル・デザイン

### デザインコンセプト

- **カラー＆マテリアル**: ダークグレー（#1e1e1e）背景、透過とぼかし（backdrop-filter: blur）を用いたグラスモーフィズムを基調とする。
- **一貫性**: 角丸 8px〜12px、わずかなドロップシャドウ、ホバー時の滑らかな発光エフェクトを共通化する。

### CSS 変数（frontend/src/index.css）

| 変数 | 値 | 用途 |
|------|-----|------|
| --bg-primary | #1e1e1e | アプリ全体背景 |
| --bg-secondary | #2d2d2d | サブ背景 |
| --text-primary | #ffffff | メインテキスト |
| --text-muted | rgba(255,255,255,0.85) | サブテキスト |
| --border-glass | rgba(255,255,255,0.12〜0.15) | グラス境界 |
| --accent | #6BBF56 | アクセント（ボタン等） |
| --radius-sm | 6px | 小角丸 |
| --radius-md | 8px | 中角丸 |
| --radius-lg | 12px | 大角丸（フォーム・カード） |
| --glass-bg | rgba(255,255,255,0.06) | グラス背景 |
| --glass-border | 上記 | グラス境界 |
| --glass-blur | 12px | backdrop-filter blur |
| --shadow-sm / --shadow-md / --shadow-lg | 0 ... | ドロップシャドウ |
| --hover-glow | 0 0 0 1px ... | ホバー発光 |

### カラーパレット（付箋・UI）

| 用途 | 値 | 備考 |
|------|-----|------|
| 背景（アプリ） | #1e1e1e | 実装準拠 |
| アクセント | #6BBF56 | ログイン・新規ボタン |
| 付箋デフォルト | #e6e2d0 | クリーム色（グラスモーフィズム準拠） |
| ボーダー・境界 | var(--glass-border) | 半透明白 |

### 角丸・影・グラスモーフィズム

- **角丸**: 付箋・ボタン・検索バーは `--radius-md`（8px）または `--radius-lg`（12px）。ログインフォームは 12px。
- **ドロップシャドウ**: 付箋は `shadow-md`（var(--shadow-md)）。フォーカス時は `shadow-lg` で深化。
- **グラスモーフィズム**: `.glass-panel` で `background` + `backdrop-filter: blur` + `border`。`.glass-panel-hover:hover` でホバー発光。
- **ボタン・入力**: `.btn-glow:hover` でホバー時の滑らかな発光を適用。

### フォントサイズ（本文は text-base 一貫）

| サイズ | 数値 | 用途 |
|--------|------|------|
| 小 | 12px | ラベル・フッター |
| 中 | 16px | 本文（デフォルト） |
| 大 | 20px | 見出し・付箋タイトル |

※ フォントサイズ変更 UI は UI 刷新により非表示。API 上は fontSize を保持するがフロントでは変更しない。

### アイコン・ツールチップ

- **アイコン**: Remixicon（ri-* クラス名）を frontend/index.html の CDN で読み込み、IconButton では `icon` に文字列（例: `ri-add-line`）を渡して `<i className={icon} />` で描画。テスト用など Lucide も利用可能。
- **ツールチップ**: アイコンボタンには `title` または同等でホバー時に機能名を表示する。aria-label を必ず付与する。

### HTML/CSS 規約

- **インデント**: 2 スペース。
- **class 命名**: ケバブケース（小文字・ハイフン）。Google Style Guide 準拠。
- **Tailwind**: 上記変数は `var(--*)` または Tailwind の任意ユーティリティで参照する。

### 付箋の視覚仕様

- ドラッグハンドル: 付箋上部のバー。本文と操作を分ける。
- フォーカス時: 枠線の強調とドロップシャドウの深化で非アクティブと区別。
- オートセーブ: フッター等に「保存中...」「保存済み」を控えめに表示。

---

## 2. 開発環境

### 実装済み機能概要（2026-02 時点）

- **認証**: Firebase Auth（Auth のみ）・ログイン/ログアウト UI・401 時ログイン画面遷移（UC-01）
- **API クライアント**: Bearer 付与・auth/sync・notes CRUD（API-01〜05）
- **付箋一覧**: GET /api/notes で取得・キャンバス上に付箋表示（RQ-09）
- **付箋 1 枚**: ドラッグ・リサイズ（react-rnd）・テキスト編集・Markdown 表示・色・ピン・表示モード・新規作成・削除・アーカイブ（RQ-01〜08, RQ-16, RQ-21）
- **楽観的更新（ED-CON-01）**: 移動・リサイズ・内容・色・表示モード・削除・最前面・新規は即時ローカル反映し、API は非同期送信。409/ネットワークエラー時のみ refetch＋トースト（ED-CON-05, NG-06）
- **一覧・アーカイブモード（RQ-09, RQ-15）**: ヘッダーで「キャンバス / 一覧 / アーカイブ」を切り替え。検索・ショートカット（Ctrl+N, Ctrl+F）対応。
- **ピン留め・アーカイブ UI（RQ-16, RQ-15）**: NoteCard のピン/アーカイブボタンで PATCH 送信。ピン留め時はドラッグ無効。
- **入力中 Debounce 自動保存（RQ-02）**: 編集エリアで 1000ms 無操作で onContentChange。Blur/Esc 時は即時保存。
- **付箋単位エラーリカバリ（ED-CON-02）**: 保存失敗時、該当付箋に「未保存」と再試行ボタンを表示。
- **デザイン**: frontend/src/index.css で --bg-primary、--glass-bg/--glass-border/--glass-blur、角丸 8〜12px、.glass-panel/.btn-glow。付箋デフォルト 400x300。

### 前提条件

- **Node.js**: 16.0 以上（推奨: 18 LTS 以上）
- **Firebase CLI**: 8.14.0 以上（`npm install -g firebase-tools`）
- **Java**: Firebase Emulator 用に JDK 11 以上（Emulator 利用時のみ）
- **npm**: Node に同梱

### リポジトリのクローンと依存関係

```bash
git clone <repository-url>
cd SnapMark
```

backend / frontend / shared の順にインストールする。1 回につき 1 コマンド実行（.cursorrules 準拠）。

```bash
cd backend
npm install
cd ../frontend
npm install
cd ../shared
npm install
cd ..
```

※ shared は型定義のみ。backend / frontend からは path alias または workspace で参照する。

### Firebase エミュレータの起動

開発・テストでは Firestore と Auth をローカルエミュレータで動作させる。

- **設定**: ルートの `firebase.json` に emulators（firestore: 8080, auth: 9099）が定義されている。
- **起動**（1 コマンド）:

  ```bash
  npx firebase emulators:start --only firestore,auth
  ```

- **環境変数**: バックエンドのテスト・起動時に Firestore に接続する場合は、エミュレータを指すよう以下を設定する。
  - `FIRESTORE_EMULATOR_HOST=127.0.0.1:8080`
  - （Auth トークン検証をエミュレータで行う場合）`FIREBASE_AUTH_EMULATOR_HOST=127.0.0.1:9099`

エミュレータ UI は既定で http://127.0.0.1:4000/ で開く。

### 開発環境でのログイン方法

開発時は **Firebase Auth エミュレータ** を使い、メール/パスワードでログインする。エミュレータには初期ユーザーはいないため、**事前にエミュレータ UI でユーザーを 1 件作成**してからアプリのログイン画面で同じメール/パスワードを入力する。

1. エミュレータを起動する（上記）。
2. フロントエンドでエミュレータに接続する: `frontend/.env` または `frontend/.env.local` に `VITE_USE_AUTH_EMULATOR=true` を設定。起動時に `$env:VITE_USE_AUTH_EMULATOR="true"`（PowerShell）等で指定しても可。
3. Auth エミュレータ UI（http://127.0.0.1:4000/）で **Authentication** → **Users** → **Add user** でメール/パスワードを 1 件登録。
4. バックエンド起動時に `FIREBASE_AUTH_EMULATOR_HOST=127.0.0.1:9099` を設定（PowerShell は `$env:FIREBASE_AUTH_EMULATOR_HOST="127.0.0.1:9099"`）。
5. フロント開発サーバー（例: http://localhost:5173）で、手順 3 で登録したメール/パスワードでログインする。

### バックエンドの起動・テスト

- **起動**（1 コマンド）:

  ```bash
  cd backend
  npm start
  ```

  （`ts-node src/index.ts` でポート 3000 で待ち受け。）

- **テスト**（1 コマンド）:

  ```bash
  cd backend
  set FIRESTORE_EMULATOR_HOST=127.0.0.1:8080
  set NODE_ENV=test
  npm test
  ```

  ※ テスト実行時は Firestore エミュレータが起動していること。`NODE_ENV=test` のときは認証スタブ（X-User-Id ヘッダ）が有効になる。

※ コマンドは 1 回につき 1 つまで。`&&` や `||` による結合は行わない（.cursorrules）。

### フロントエンドの起動・ビルド

- **開発サーバー**（1 コマンド）:

  ```bash
  cd frontend
  npm run dev
  ```

- **ビルド**（1 コマンド）:

  ```bash
  cd frontend
  npm run build
  ```

  成果物は `frontend/dist/` に出力される。

### コーディング規約・TDD

- **プロジェクト共通**: ルートの .cursorrules
- **仕様の唯一の正**: 00_docs/01_specs/ 内の 01_requreiments.md、02_specifications.md
- **HTML/CSS**: Google Style Guide 準拠（インデント 2 スペース、class 優先、ケバブケース）
- **API**: エンドポイントは名詞の複数形。認証ヘッダー必須。エラーは `{ "error": { "code", "message" } }` 形式
- **TDD（PRC-03-01〜05）**: 失敗するテストを先に作成 → 最小限の実装 → リファクタリング後に全テスト通過確認。テストコードのない実装は禁止（NG-08）。

---

## 3. デプロイ・運用

### 本番用 Firebase プロジェクトと .firebaserc

1. [Firebase Console](https://console.firebase.google.com/) で新規プロジェクトを作成する。
2. プロジェクトルートの `.firebaserc` で、本番用プロジェクト ID を default に設定する。

   ```json
   {
     "projects": {
       "default": "your-production-project-id"
     }
   }
   ```

   ※ 公開リポジトリでプロジェクト ID を出したくない場合は、CI やデプロイ環境で上書きする運用とする。

### 環境変数

本番環境でバックエンドを動かす際に必要な主な変数:

| 変数名 | 説明 |
|--------|------|
| `GCLOUD_PROJECT` | Firebase プロジェクト ID（未設定時は .firebaserc の default に依存する実装の場合はそれに従う） |
| `PORT` | バックエンドの待ち受けポート（任意。未設定時は 3000 等の既定値） |
| サービスアカウント | Firebase Admin SDK を本番で使う場合、GOOGLE_APPLICATION_CREDENTIALS で JSON キーを指定するか、GCE/Cloud Run 等のメタデータで自動付与する |

※ `.env` やサービスアカウント JSON は **リポジトリに含めない**。.gitignore で除外すること。

### バックエンドのビルド・起動

1. 依存関係のインストール（1 コマンド）: `cd backend` → `npm install`
2. TypeScript のビルド（1 コマンド）: `cd backend` → `npx tsc`。出力は `backend/dist/` を想定。
3. 起動（1 コマンド）: `cd backend` → `node dist/backend/src/index.js`  
   ※ 本番では `NODE_ENV=production` を設定し、認証は ID トークン検証のみ（スタブ無効）とする。

### フロントエンドのビルドと静的ホスティング

1. ビルド（1 コマンド）: `cd frontend` → `npm install` → `npm run build`
2. 静的ファイルは `frontend/dist/` に出力される。Firebase Hosting にデプロイする例（1 コマンド）: リポジトリルートで `npx firebase deploy --only hosting`。※ `firebase.json` の `hosting.public` を `frontend/dist` に設定しておく。

その他、Cloud Run / Vercel / 任意の Web サーバーで `frontend/dist` を配信してもよい。

### 初回デプロイの流れ（Firebase + Cloud Run）

フロントエンドのビルドにはバックエンドの URL（`VITE_API_BASE_URL`）が必要なため、**バックエンドを先にデプロイし、得た Service URL を確定させてから**フロントエンドをビルド・デプロイする。

| 順序 | やること |
|------|----------|
| Step 1 | Firebase Console でプロジェクト作成・Auth / Firestore / Hosting を有効化・API キー等をメモ |
| 事前準備 | Firebase CLI インストール・`firebase login`・`firebase use --add`・必要なら `firebase init hosting`（public: `frontend/dist`） |
| Step 2 | バックエンドをビルド・Dockerfile 用意・`gcloud builds submit`・`gcloud run deploy`（環境変数 GCLOUD_PROJECT, CORS_ORIGIN, NODE_ENV を設定）→ **Service URL をメモ** |
| Step 3 | `frontend/.env.production` に Step 1 の Firebase 値と **Step 2 の Service URL（VITE_API_BASE_URL）** を設定 → `cd frontend && npm run build` → ルートで `firebase deploy --only hosting` → 表示 URL で動作確認 |

※ 初回デプロイの詳細手順（請求先リンク、Dockerfile 内容、Cloud Run の権限・トラブルシューティング等）は 00_docs/99_archive/manuals/003_first_deployment_guide.md を参照。

### Firestore / Auth の本番ルール・セキュリティ

- **Firestore**: 本番用の `firestore.rules` をデプロイ前に確認する。`firebase deploy --only firestore:rules` で反映。
- **インデックス**: `firestore.indexes.json` を編集した場合は `firebase deploy --only firestore:indexes` で反映。
- **Auth**: Firebase Console で認証プロバイダ（メール/パスワード等）を有効化し、本番ドメインを許可リストに追加する。
- **リポジトリに含めないもの**: `.env`、`.env.local`、`.env.*.local`、サービスアカウントの JSON キー、`*.pem` などの秘密鍵。.gitignore で確実に除外すること。
- **本番 API**: 必ず `Authorization: Bearer <ID_TOKEN>` を検証し、未認証・不正トークンは 401 を返すこと（ED-ARC-03, RQ-12）。

---

## 4. 参照リンク

| ドキュメント | パス |
|-------------|------|
| 要件定義 | 00_docs/01_specs/01_requreiments.md |
| 仕様書 | 00_docs/01_specs/02_specifications.md |
| 仕様差分（正本） | 00_docs/01_specs/03_diff_01.md |
| レポート要約 | 00_docs/05_reports/00_report.md |
| プロジェクトコンテキスト（AI 向け） | 00_docs/06_context/00_context.md |
