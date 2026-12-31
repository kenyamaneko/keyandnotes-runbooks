# Stripe のシークレットキー

## 目的

アプリの backend が Stripe の API を呼ぶためのシークレットキーを得る。

## 始める前に必要なもの

- シークレットキーを作れる権限の Stripe のアカウント
- 本番環境のキーを作るときは、本番環境を使う申し込みが済んでいる
- 入力する値
  - `{{キーの名前}}`: 自分で決める。アプリのリポジトリの手順書が定めているときは、その値を使う

## 注意書き

- シークレットキーは、シークレットとして扱う
- 本番環境のキーは、作成した直後にしか表示されない。紛失したときは、新しいキーを作る
- 画面の言葉は、英語の表示のものである ([公式の説明](https://docs.stripe.com/keys))
- 想定結果にならないときは、画面が表示するエラーの内容に従って原因を直し、同じ操作をやり直す

## サンドボックスのキーの確認

1. ブラウザで `https://dashboard.stripe.com/test/apikeys` を開く。
   - 想定結果: 「API keys」の画面が表示され、画面の上部に「Sandbox」と表示される
2. 「Secret key」の行の「Key secret」の列にある、コピーのアイコンを押す。
   - 想定結果: `sk_test_` で始まる値がコピーされる

## 本番環境のキーの作成

1. ブラウザで `https://dashboard.stripe.com/apikeys` を開く。
   - 想定結果: 「API keys」の画面が表示される
2. 「Create secret key」を押す。
   - 想定結果: 「Choose how you'll use this key」の画面が表示される
3. 「Building your own integration」を選ぶ。
   - 想定結果: 「Building your own integration」が選ばれている
4. 「Continue」を押す。
   - 想定結果: 「Assign permissions to your key」の画面が表示される
5. 「Full access – except sensitive operations」を選ぶ。アプリのリポジトリの手順書が別の権限を定めているときは、その権限を選ぶ。
   - 想定結果: 選んだ権限が選ばれている
6. 「Continue」を押す。
   - 想定結果: 「Name and review your key」の画面が表示される
7. 「Name」に `{{キーの名前}}` を入力する。
   - 想定結果: 入力した名前が表示される
8. 「Create key」を押す。
   - 想定結果: `sk_live_` で始まる値が表示される
9. キーをコピーする。
   - 想定結果: `sk_live_` で始まる値がコピーされる

キーの登録先は、アプリのリポジトリの手順書で確認する (例: [Secret Manager への値の登録](../google-cloud/secrets.md))。
