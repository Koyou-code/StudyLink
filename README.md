# StudyLink

高校生向けの学習質問掲示板。質問の投稿、教科フィルター、キーワード検索、回答、役立ちリアクションに対応しています。初回起動時にはサンプル質問が表示されます。

## ローカルで起動

Python 3 があれば、プロジェクトフォルダーで実行します。

```sh
python3 -m http.server 4173
```

ブラウザーで `http://localhost:4173` を開きます。質問・回答は利用中のブラウザーの `localStorage` に保存されます。公開サイトでは閲覧者ごとに保存領域が分かれるため、複数の人で共通の投稿を使うには、共有データベースを接続してください。

## Azure Static Web Apps への公開

このフォルダーを GitHub リポジトリに登録し、Azure Portal から Static Web App を作成して GitHub リポジトリを接続します。ビルド設定は次のとおりです。

- Build Preset: Custom
- App location: `/`
- API location: 空欄
- Output location: 空欄

Azure が生成する GitHub Actions ワークフローを使って公開します。カスタムドメインを設定しない場合、公開後に Azure が `https://<app-name>.<region>.azurestaticapps.net` 形式の URL を割り当てます。

## ファイル

- `index.html`: 画面構成と投稿フォーム
- `styles.css`: レスポンシブデザイン
- `app.js`: 質問・回答・検索などのブラウザー側処理
- `staticwebapp.config.json`: Azure Static Web Apps のルーティングと応答ヘッダー設定


## 公開先

- Azure Static Web Apps: https://zealous-moss-03290e510.6.azurestaticapps.net
- GitHub: https://github.com/Koyou-code/StudyLink
- Azure のホスティングプラン: Free
