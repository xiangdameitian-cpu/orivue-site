# ORIVUE 公式サイト

ブランド「ORIVUE（オリビュー）」のホームページです。
シンプルな静的HTMLで作られており、特別なビルド作業は不要です。

- **公開先**: Cloudflare Pages
- **ソース管理**: GitHub
- **構成**: 1ページ完結（`index.html` に HTML / CSS / JS をすべて内包）

## ファイル構成

| ファイル | 役割 |
| --- | --- |
| `index.html` | サイト本体（トップページ） |
| `404.html` | 存在しないURLにアクセスされたときのページ |
| `robots.txt` | 検索エンジン向け設定 |
| `images/` | 商品写真などの画像を入れるフォルダ |
| `.gitignore` | Git管理から除外するファイル設定 |

## よくある編集

`index.html` をテキストエディタで開いて編集します。

### Amazonストアのリンクを変更する
ファイル内の `https://www.amazon.co.jp/s?k=ORIVUE` を、実際のAmazonストアフロントURLに置き換えてください（複数箇所あります）。

### 電話番号を変更する
`050-8893-5315` を検索して置き換えてください。

### 商品写真を載せる
1. 写真を `images/` フォルダに入れる（例: `images/product1.jpg`）
2. `index.html` の該当箇所に `<img src="images/product1.jpg" alt="商品名" />` を追加する

## ローカルでの確認方法

`index.html` をダブルクリックしてブラウザで開くだけで確認できます。

## 公開（デプロイ）について

GitHubの `main` ブランチに変更をプッシュすると、Cloudflare Pages が自動的に再公開します。

```bash
git add .
git commit -m "サイトを更新"
git push
```

数十秒〜1分ほどで本番サイトに反映されます。
