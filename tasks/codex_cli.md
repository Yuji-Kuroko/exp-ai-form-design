# 基本ルール

* ユーザーから指示があるときのみ、ファイル検索を行う。
* ファイル読み書きは、ユーザーから指定されたファイル、およびこのタスクで指定されたファイルのみ行うこと。

## タスク内容

docs/codex_cli/index.html にサンプルフォームを作成する。

### 要件

* cssなど含め、単一ファイルであること。
  * ライブラリを使う場合はライブラリのCDNを使う。
* サンプルである。
* 日本人向けのフォームである。
* フォーム属性
  * username
  * password
  * address
  * phone_number
* submit先: 自分自身のページ。GETで渡し、確認画面をレンダリングする。
  * 確認画面をレンダリングしたあと、「送信」ボタンを表示する。
  * この「送信」ボタンは `href="#"` のダミーで良い。
* コーディング段取り
  * 1. まず、このファイルに設計資料として追記する
  * 2. コーディングする
* フォームのデザイン: 一番イケてるライブラリを採用し、ベストプラクティスに従うこと。

## 設計

目的: 日本人向けのサンプル登録フォームを単一HTMLで提供し、GET送信後は同一ページで確認画面を描画する。

採用ライブラリ/方針
- Tailwind CSS (CDN) + daisyUI (CDN) を採用し、モダンでアクセシブルなUIを簡潔に実装。
- 単一ファイル構成: HTML内に必要なメタ・スクリプトを記述し、外部はCDNのみ。

ページ構成
- フォーム画面と確認画面の2ビューを同一HTML内に用意。
  - 初期表示はフォーム画面。
  - `method="GET"` で自身 (`action=""`) に送信。
  - 送信後、URLのクエリパラメータを元に確認画面を表示。
- 確認画面には「送信」ボタンを表示（`href="#"` のダミー）。

フォーム仕様（name属性は固定）
- `username`:
  - type=text, `required`, `autocomplete="username"`, `autocapitalize="off"`。
  - プレースホルダ例: 山田太郎, y-taro など。
- `password`:
  - type=password, `required`, `autocomplete="current-password"`。
  - 確認画面では値は表示せず、マスク（●●●●）のみ。
- `address`:
  - textarea（日本語長文を想定）, `required`, `autocomplete="street-address"`。
- `phone_number`:
  - type=tel, `required`, `autocomplete="tel"`, `inputmode="tel"`。
  - 日本の電話番号想定のゆるい `pattern` を適用し、例: `090-1234-5678` をプレースホルダに。

バリデーション/アクセシビリティ
- すべて `label` と `id` を対応付け、`aria-describedby` で補助説明と連携。
- HTML5の`required`/`pattern`に依存し、追加JSバリデーションは行わない（サンプルのため）。
- モバイル最適化（`meta viewport`、大きめのタップターゲット、`inputmode`）。

実装詳細
- JSで`URLSearchParams`を参照し、クエリがある場合のみ確認画面に切替。
- 値の反映は `textContent` を使用しXSSを回避。
- パスワードは出力せず、固定のマスクを表示。
- 「戻る」は必須要件ではないため設置せず（必要なら `./` へのリンクで再編集可能）。

注意（サンプル上の割り切り）
- `GET`でパスワードを送るのは本番では推奨されない。本サンプル要件に従い実装するが、実運用では`POST`とTLSを必須とする。

ファイル出力
- `docs/codex_cli/index.html` に単一HTMLとして実装。
