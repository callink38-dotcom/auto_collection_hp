# シミュレーター表示スクリーンショット

`index.html`（事業内容ページ）と `zaiko.html`（在庫車両一覧ページ）を、代表的な3つの画面幅で表示した際のスクリーンショットです。ローカルWebサーバー経由でヘッドレスChromeが撮影しています。

## 撮影条件

| デバイス | 解像度 | DPR | 想定端末 |
| --- | --- | --- | --- |
| desktop | 1440 × 900 | 1x | ノートPC / デスクトップ |
| tablet  | 768 × 1024 | 2x | iPad 縦向き |
| mobile  | 390 × 844  | 3x | iPhone 12/13/14 |

※ `mobile` / `tablet` 画像は縮小しています（縮小後の幅は mobile=600px, tablet=900px, desktop=1440px）。

## ファイル一覧

`<ページ>_<デバイス>_<種別>.<拡張子>` の命名です。

- `*_viewport.png` : ページを開いた瞬間の画面（ファーストビュー、PNG）
- `*_full.jpg`     : ページ全体を縦にスクロールした状態（フルページ、JPEG）

### index.html（事業内容ページ）

| デバイス | ファーストビュー | フルページ |
| --- | --- | --- |
| desktop | `index_desktop_viewport.png` | `index_desktop_full.jpg` |
| tablet  | `index_tablet_viewport.png`  | `index_tablet_full.jpg`  |
| mobile  | `index_mobile_viewport.png`  | `index_mobile_full.jpg`  |

### zaiko.html（在庫車両一覧ページ）

| デバイス | ファーストビュー | フルページ |
| --- | --- | --- |
| desktop | `zaiko_desktop_viewport.png` | `zaiko_desktop_full.jpg` |
| tablet  | `zaiko_tablet_viewport.png`  | `zaiko_tablet_full.jpg`  |
| mobile  | `zaiko_mobile_viewport.png`  | `zaiko_mobile_full.jpg`  |

## 再撮影の手順

1. リポジトリ直下で簡易サーバーを起動： `python3 -m http.server 8765`
2. Chrome (Headless) または Puppeteer で `http://127.0.0.1:8765/index.html` / `zaiko.html` を各画面幅で表示・キャプチャ
