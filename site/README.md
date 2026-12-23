# テンプレート集の案内LP

収録テンプレートとは別の、パッケージを紹介するWebページです。ソースはこの `site/` フォルダに置きます。

- 編集: `index.html`（文章・構成）、`styles.css`（見た目）。
- 収録カード・件数: ルートの `templates.json` からビルド時に生成します。
- ビルド: リポジトリのルートで `npm run build:site`。
- ローカル確認: `npm run dev:site`。ブラウザで `http://localhost:4175/`。
- Vercel: リポジトリのルートを選択。`vercel.json` の設定で `site/dist` を公開します。
- 登録案内: 無料利用の条件（LINE公式とメルマガの登録）は `docs/REGISTER.md` と `LICENSE` に記載。案内ページのURLを変えるときは、LICENSE（各テンプレート内も同じ文面）・README・案内LP・テストを一緒に更新してください。

申し込み・決済・会員管理・追跡機能は含みません。フォームはありません。収録画像をデザインイメージとして再利用しています。
