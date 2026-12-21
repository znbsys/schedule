# schedule

帝塚山学院 中2の時間割ページ。

- 公開ページ：https://znbsys.github.io/schedule/
- `index.html` だけで動く、単一ファイルの静的ページ。外部から読み込むのは Google Fonts のみ。

## 公開方法（GitHub Pages）

1. このリポジトリを `main` ブランチに push する。
2. GitHub の Settings → Pages → Build and deployment の Source で **GitHub Actions** を選ぶ。
3. `main` への push で自動デプロイされる。公開 URL は https://znbsys.github.io/schedule/ 。

## ファイル

- `index.html` — 時間割ページ本体
- `.nojekyll` — Jekyll を無効化し、静的ファイルをそのまま配信するための空ファイル
- `.github/workflows/pages.yml` — GitHub Actions による Pages デプロイ設定

## 開発

1. `index.html` を編集する。
2. `main` ブランチに push する。
3. GitHub Actions による Pages デプロイが完了する。公開 URL は https://znbsys.github.io/schedule/ 。
