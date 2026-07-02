
# 🍛 カレー手帖 — GitHub Pages で公開する手順

東京・神奈川のインドカレー店を記録するWebアプリです。
ビルド不要、このフォルダの中身をそのままアップロードするだけで動きます。

## 公開手順(5分ほど)

1. GitHub にログインし、右上の「＋」→「New repository」で新しいリポジトリを作る
   - Repository name: 好きな名前(例: `curry-techo`)
   - Public を選択(GitHub Pages の無料公開に必要)
   - 「Create repository」をクリック
2. 「uploading an existing file」リンク(または Add file → Upload files)から、
   このフォルダの中身をぜんぶドラッグ&ドロップしてアップロードする
   - index.html / manifest.webmanifest / icon-512.png / icon-192.png / icon-180.png
   - ※ フォルダごとではなく「中身のファイル」を直接アップロードしてください
3. 「Commit changes」をクリック
4. リポジトリの Settings → 左メニューの Pages を開く
   - Source: 「Deploy from a branch」
   - Branch: 「main」/「/(root)」を選んで Save
5. 1〜2分待つと、ページ上部に公開URLが表示されます
   - `https://あなたのユーザー名.github.io/リポジトリ名/`

## スマホのホーム画面に追加

- iPhone: Safari で公開URLを開く → 共有ボタン → 「ホーム画面に追加」
- Android: Chrome で公開URLを開く → メニュー(⋮) → 「ホーム画面に追加」

アイコン付きの全画面アプリとして起動します。

## データについて(だいじ)

- 記録は「その端末のブラウザ」に保存されます(localStorage)。
  サーバーには何も送信されません。
- そのため、PCとスマホでデータは自動では共有されません。
  端末をまたぐときは、アプリ内の「💾 バックアップ → 書き出す」でJSONファイルを保存し、
  もう一方の端末で「読み込む」してください。
- ブラウザのデータ消去(履歴やサイトデータの全削除)をすると記録も消えるので、
  ときどき「書き出す」でバックアップしておくのがおすすめです。

## カスタマイズ

すべて index.html 1ファイルに入っています。
カレーの種類は `CURRIES`、味タグは `TASTE_TAGS`、色は `C` を編集すると変えられます。
