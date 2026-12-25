# Kaggle の API トークンとコンペの参加

## 目的

アプリが Kaggle の API を呼ぶための API トークンを発行する。コンペのデータを API で取得できるようにし、コンペの投稿の通知を受ける。

## 始める前に必要なもの

- [Kaggle](https://www.kaggle.com/) のアカウント
- 入力する値
  - `{{コンペのスラッグ}}`: コンペのページの URL の `competitions/` の後の文字列 (例: `https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques` なら `house-prices-advanced-regression-techniques`)

## 注意書き

- API トークンは、シークレットとして扱う
- 「Legacy API Credentials」の `kaggle.json` は、API トークンと別の認証情報である。API トークンを使うアプリには、「API トークンの発行」で得た値を使う ([公式の説明](https://github.com/Kaggle/kaggle-cli/blob/main/docs/README.md))
- 画面の言葉は、英語の表示のものである
- 想定結果にならないときは、画面が表示するエラーの内容に従って原因を直し、同じ操作をやり直す

## API トークンの発行

1. [Kaggle の API の設定の画面](https://www.kaggle.com/settings/api) を開いて、サインインする。
   - 想定結果: 「API」の欄に「Generate New Token」ボタンが表示される
2. 「Generate New Token」を押す。
   - 想定結果: `KGAT_` で始まるトークンか、入力や確認を求める画面が表示される
3. 入力や確認を求める画面が表示されたときは、画面に従って作成を確定する。
   - 想定結果: `KGAT_` で始まるトークンが表示される
4. トークンをコピーする。
   - 想定結果: `KGAT_` で始まる値がコピーされる

トークンの登録先は、アプリのリポジトリの手順書で確認する (例: [Secret Manager への値の登録](../google-cloud/secrets.md))。

## コンペのルールへの同意

コンペごとに行う。API でコンペのデータを取得し、提出するには、コンペへの参加とルールへの同意が要る ([公式の説明](https://github.com/Kaggle/kaggle-cli/blob/main/docs/tutorials.md))。同意していないと、`403 Forbidden` になる。

1. `https://www.kaggle.com/competitions/{{コンペのスラッグ}}/rules` を開いて、サインインする。
   - 想定結果: コンペのルールが表示される
2. ルールを読み、ルールに同意する。
   - 想定結果: コンペに参加した状態になる

## Discussion の通知を受ける

コンペの Discussion の新しい投稿を、メールで受け取る。

1. `https://www.kaggle.com/competitions/{{コンペのスラッグ}}/discussion` を開く。
   - 想定結果: Discussion の一覧が表示される
2. 「Follow」を有効にする。
   - 想定結果: 「Follow」が有効になる
