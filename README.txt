SceneCraft Comic Panel Maker — Vertical Japanese / Standalone HTML

起動:
  index.html をダブルクリックして開いてください。

画像読み込み:
  最初のアップロード領域そのものがネイティブの <input type="file"> です。
  JavaScript から input.click() を呼ばないため、Safari のファイル選択制限を回避します。
  選択した画像は FileReader で data URL として読み込みます。サーバーへのアップロードはありません。

ネット接続:
  不要です。React/JS/CSS は index.html 内に同梱済みです。
