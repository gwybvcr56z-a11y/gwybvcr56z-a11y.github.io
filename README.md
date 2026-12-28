# つくってみた日記（作品置き場サイト）

自作のゲーム・アプリをまとめて公開するサイトです。
URL：https://gwybvcr56z-a11y.github.io/

各作品は別のリポジトリに置き、このサイトから案内します。
例：まちづくり → リポジトリ `Machi` → https://gwybvcr56z-a11y.github.io/Machi/

## 入っているもの
- index.html … トップページ（作品一覧と日記）
- 404.html … 存在しないURLを開いたときのページ
- sitemap.xml / robots.txt … Google検索に見つけてもらうためのファイル
- og-image.png … SNSでURLを貼ったときに出る画像
- favicon.png / icon-192.png / apple-touch-icon.png … アイコン
- .nojekyll … GitHub Pages用（そのまま置いておく）

## 作品を追加するとき
1. 作品用のリポジトリを作って GitHub Pages を有効にする（例：`https://gwybvcr56z-a11y.github.io/作品名/`）
2. index.html の「まちづくり」の `<section>` をまねて、名前・説明・リンク・画像を書き換えた `<section>` を足す
3. sitemap.xml に作品のURLを1行追加する
4. 「日ごとの版」（`<ol class="log">`）の一番上に `<li>` を1つ足す（N日目・日付・版・追加したもの・コメント・その日の版へのリンク）

## Google検索に載せる
1. Google Search Console（https://search.google.com/search-console）を開く
2. 「URLプレフィックス」に `https://gwybvcr56z-a11y.github.io/` を入れる
3. 確認方法で「HTMLタグ」を選び、表示された `<meta name="google-site-verification" ...>` を index.html の `<head>` に貼って公開し、「確認」を押す
4. 左メニューの「サイトマップ」に `sitemap.xml` と入力して送信する
