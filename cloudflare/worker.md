# wrangler の認証と Worker のシークレットの登録

## 目的

`wrangler` が Cloudflare を操作できるようにし、Worker のシークレットを登録して、登録できたことを確かめる。

## 始める前に必要なもの

- Cloudflare のアカウント
- Node.js と、乱数の鍵を登録するときは `openssl`
- アプリのリポジトリをクローンしてあり、`wrangler` を使うフォルダの依存パッケージを入れてある
- 入力する値
  - `{{wrangler のフォルダ}}`、`{{wrangler の設定ファイル}}`、`{{環境}}`、`{{シークレット名}}`: アプリのリポジトリの手順書で確認する。フォルダとファイルは、リポジトリのルートから見た場所である
  - `{{API トークン}}`: [Cloudflare の API トークンの発行](../services/cloudflare-api-token.md) の「API トークンの発行」で発行する。権限は、アプリのリポジトリの手順書で確認する
  - `{{アカウント ID}}`: [Cloudflare の API トークンの発行](../services/cloudflare-api-token.md) の「アカウント ID の確認」で確認する
  - `{{シークレットの値}}`: アプリのリポジトリの手順書が定める取得元で確認する

## 注意書き

- コマンドは、リポジトリのルートで実行する
- 環境変数は、設定したターミナルでだけ有効である。環境変数を使うコマンドは、同じターミナルで実行する
- 想定結果にならないときは、表示されたエラーの内容に従って原因を直し、同じ操作をやり直す

## wrangler のログイン

1. Cloudflare にログインするコマンドを実行する。

   ```sh
   npx --prefix {{wrangler のフォルダ}} wrangler login
   ```

   - 想定結果: ブラウザが開く
2. ブラウザに表示された画面の指示に従って、Wrangler にアカウントへのアクセスを許可する。
   - 想定結果: ターミナルに「Successfully logged in.」と表示される

## wrangler の環境変数の設定

API トークンで `wrangler` を操作するときに行う。

1. 環境変数に、API トークンを設定する。

   ```sh
   export CLOUDFLARE_API_TOKEN={{API トークン}}
   ```

   - 想定結果: 何も表示されない
2. 環境変数に、アカウントの ID を設定する。

   ```sh
   export CLOUDFLARE_ACCOUNT_ID={{アカウント ID}}
   ```

   - 想定結果: 何も表示されない

## 乱数の鍵の登録

1. 乱数を作って、シークレットに登録する。

   ```sh
   openssl rand -base64 32 | npx --prefix {{wrangler のフォルダ}} wrangler secret put {{シークレット名}} --env {{環境}} --config {{wrangler の設定ファイル}}
   ```

   - 想定結果: 「Success! Uploaded secret {{シークレット名}}」と表示される。Worker がまだ無いときは、その前に「Creating new Worker」で始まる行も表示される

## 値の登録

シークレットごとに繰り返す。

1. シークレットを登録するコマンドを実行する。

   ```sh
   npx --prefix {{wrangler のフォルダ}} wrangler secret put {{シークレット名}} --env {{環境}} --config {{wrangler の設定ファイル}}
   ```

   - 想定結果: 「Enter a secret value:」と表示される
2. `{{シークレットの値}}` を入力して Enter キーを押す。
   - 想定結果: 「Success! Uploaded secret {{シークレット名}}」と表示される

## 登録の確認

1. 登録したシークレットの名前を確かめる。

   ```sh
   npx --prefix {{wrangler のフォルダ}} wrangler secret list --env {{環境}} --config {{wrangler の設定ファイル}}
   ```

   - 想定結果: 登録したシークレットの名前がすべて表示される
