# kenun-kanri（除排雪管理システム）

GPS運転日報・デジタコ・作業日報・支給計算・配布資料をまとめた、除排雪／土木業務の管理アプリ。
将来的に Salesforce で管理している日報・デジタコ・手当をこちらへ移していく中心システム。

- アプリ本体：`index.html`（単一HTML＋バニラJS＋SheetJS）
- データ：Googleスプレッドシート＋GAS（Webアプリ）
- 配信：GitHub Pages

## URL・接続情報
- 公開URL（GitHub Pages）：`https://kenun-ikeda.github.io/kenun-kanri/`
- データ（スプレッドシート）：https://docs.google.com/spreadsheets/d/1_inF5aUSK3LvJ3WIAM545kqYyOtJ7_vzV7t9YW4i0T4/edit
- GAS Web App：`https://script.google.com/macros/s/AKfycbxNBJTyPBCu4amoTX9elH1kE7iLe4-FyrTK9BwoVvEiquYcIb9xXD49NpoQ70WxQPD3/exec`
- トークン（合言葉）：`kenun-haisetsu-2026`（`index.html` と `Code.gs` の双方に設定）

## アプリの更新手順
1. `index.html` を差し替えてコミット（GitHubのWeb上でアップロード or 編集）。
2. 数十秒で Pages に反映。URLは変わらない。

## GAS（Code.gs）の更新手順
1. スプレッドシート → 拡張機能 → Apps Script を開く。
2. `Code.gs` の中身を貼り替えて保存。
3. 構造を変えた時は関数 `setup` を1回実行（タブ作成・初期投入。既存データは作り直される）。
4. デプロイ → デプロイを管理 → 鉛筆（編集）→ バージョン「新バージョン」→ デプロイ（URLは不変）。

## スプレッドシートのタブ（12枚）
- マスタ：従業員／会社／機械／単価／職種／土木現場／出動パターン／個人契約
- 記録：作業日報／デジタコ／稼働ログ／日報集計
- 1行目＝見出し、2行目以降＝データ。日付・時刻は文字列で保存（型変換によるズレ防止）。

## データの保存方式
- マスタ・稼働ログ：全体を保存（全置換）。
- 作業日報：追加分を追記（append）。
- 日報集計：その日の分だけ置換（replaceWhere）。
- デジタコ：その月の分だけ置換（replaceWhere, prefix）。

## セキュリティ注意
- `index.html` 内にGASのURL・トークンが含まれる。GitHub Pagesの公開URLを知る人はスプレッドシートを読み書きできる（プロトタイプの割り切り）。
- 本番で絞る場合は、GAS側を「Googleアカウント＋許可メール」方式に変更する。

## 将来の拡張メモ
- 日報入力フォーム（土木日報入力の全項目）／Salesforce土木日報手当表の取込・反映。
- 配布資料をダミー→実データ（GPS集計＋作業日報＋デジタコ＋支給計算）へ全面接続。
- 規模拡大・同時編集・権限が必要になれば Railway＋データベースへ（読み書き層の差し替えで移行可）。
