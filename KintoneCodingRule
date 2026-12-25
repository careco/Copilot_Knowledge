# Kintoneコーディング規約

## ファイル一覧（随時更新予定）

- 各ファイル先頭の数値(000, 999など)はファイル読み込み順を意味する
  - 数値は固定

| File                      | Role                                                                                              |
| ------------------------- | ------------------------------------------------------------------------------------------------- |
| 010_disp.js               | フィールド表示関連の処理　<br> その他の処理中で表示関連を行いたい場合はこのファイルへの記載は不要 |
| 050_dropdown.js           | kucのドロップダウン表示関連の処理                                                                 |
| 200_search.js             | 検索に関連する処理                                                                                |
| 300_list.js               | レコード一覧に関連する処理                                                                        |
| 400_forms.js              | 各種フィールドに関連する処理                                                                      |
| 800_mail.js               | メール送信関連する処理                                                                            |
| 810_send_mail_curumeru.js | クルメルAPIを使用したメール送信処理                                                               |
| 999_events.js             | 全てのイベントハンドラの処理                                                                      |

## 🛠 基本スタイル

- ファイル先頭は必ず JSDoc 形式のコメントで、ファイル名とアプリ名を記載
  ```js
  /**
   * 000_inclued.js
   */
  ```
- **4スペース**のインデント。タブ禁止。
- 文末には **セミコロン**を付ける。
- `use strict`; は必要なファイルの先頭に記述。
- `999_events.js`には、**アプリ上で使用するすべてのKintoneイベントハンドラ**を記載する。
  同一イベントハンドラを複数ファイルに書き込むと実行順が制御できなくなる。
- その他のファイルでは、イベントハンドラや同ファイル内で使用する関数、定数のみを記載する。

## 📌 変数／定数

- 再代入なし → `const`
- 再代入あり → `let`
- 定数は **大文字＋アンダースコア** (`APP_ID_MAIL_DB`)
- 変数/関数名は **camelCase** (`sendCuruMail`)
- 配列やオブジェクトは初期化時に空リテラル (`let selected_value = [];`)

## 🧩 関数

- すべて **アロー関数**で定義
  ```js
  const dispInit = (record) => { … }
  ```
- 非同期処理は `async`/`await` を採用、
  必要なら `.then().catch()` を併用してエラーハンドリング。
- 引数は常に括弧で囲む。
- ヘルパー関数はファイル内先頭にまとめる。

## 📐 命名規則

| 種類       | 例                 |
| ---------- | ------------------ |
| 関数・変数 | `setBiztelView`    |
| 定数       | `APP_ID_DROP_LIST` |

- 日本語のフィールド名はそのまま使用 (`事業地ID`, `メール本文`)。

## 📎 コメント・ドキュメント

- 処理の目的は **1 行コメント** (`//`) で記述
- 関数内部で重要な分岐や外部API呼び出しには説明

## 🧠 Kintone API / UI ルール

- `kintone.api()` 実行後、必要な値を取得したら関数を閉じる。
  深くネストすると可読性が落ち、エラーハンドリングがどの処理が分からなくなる。
  ```js
    await kintone.api(kintone.api.url('/k/v1/records', true), 'GET', {
        'app': APP_ID_MAIL_DB,
        'fields': mail_to_list,
        'query': `事業地ID = ${record.事業地ID_取得.value}`,
    }).then(function (respRecords) {
        mailinfo = respRecords.records[0];
    }).catch(function (error) {
        console.log(error);
    });
  ```
- `await`は必須
- フィールド表示制御は `kintone.app.record.setFieldShown()` を利用
- スペース要素は `kintone.app.record.getSpaceElement('xxx').appendChild(...)`
- イベント登録は似た種類で配列でまとめる：  
  ```js
  kintone.events.on([
    'app.record.create.show',
    'app.record.edit.show',
    ], function(event){…});
  ```

### TIPS
[kintone JavaScript API ](https://cybozu.dev/ja/kintone/docs/js-api/)
[Promiseや各種Kintone特有の操作が使用できるイベントハンドラ](https://cybozu.dev/ja/id/073cb99467614b140b2a9c42/#record-list-events)

## 📦 UIコンポーネント

- Kucの部品は共通オプション順序で生成  
  `label`, `requiredIcon`, `items`, `visible`, `disabled` …
- 値操作には `event.detail.value` や `.value` への直接代入
- `addEventListener('change', …)` で値変更を検知

## 📈 文字列・テンプレート

- **テンプレート文字列**を使用
  `` `事業地ID = ${id} limit 1` ``
- 改行含む出力は `[].join('\n')`で行う
- [エラーメッセージを改行するためのCSS](source\0_共通\css\error_message.css)
