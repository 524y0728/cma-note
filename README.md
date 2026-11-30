# CMA Part1 演習ノート（Webアプリ版）

iPadのホーム画面から全画面で開ける学習アプリです。オフラインでも使えます。

## 公開のしかた（GitHub Pages）

1. GitHubにログインし、右上の「＋」→「New repository」を選ぶ。
2. Repository name に `cma-note` などの名前を入れ、Public のまま「Create repository」を押す。
3. 「uploading an existing file」を押し、このフォルダのファイル（10個）をすべて選んでアップロードし、「Commit changes」を押す。
4. リポジトリの「Settings」→「Pages」を開き、Branch を `main`、フォルダを `/ (root)` にして「Save」を押す。
5. 1〜2分待つと `https://（ユーザー名）.github.io/cma-note/` で開けるようになる。

## iPadに入れる

1. iPadのSafariで上のアドレスを開く。
2. 共有ボタン →「ホーム画面に追加」。
3. ホーム画面の「CMA演習」から起動し、問題集とテキストのPDFを一度だけ選ぶ。

## 大事なこと

- PDF・正誤の記録・マーカーは、iPadの中（このアプリ）だけに保存されます。PDFはどこにもアップロードされません。
- ときどき「一覧」→「バックアップを保存」で記録をファイルに残してください。
- このアプリ本体（このフォルダのファイル）は公開されます。PDFは含まれていませんが、問題とテキストのページ番号、テキストの節の見出しは含まれています。
- ファイルを更新したときは、`sw.js` の `cma-note-v1` の数字を上げてからアップロードすると、iPad側にも反映されます。
