# Cloudflare の API トークンの発行

## 目的

Terraform、デプロイ、アプリの実行が Cloudflare を操作するための API トークンを発行する。

## 始める前に必要なもの

- Cloudflare のアカウント
- R2 の API トークンを特定のバケットに限るときは、対象のバケットを作ってある
- 入力する値
  - `{{トークン名}}`、`{{権限グループ}}`、`{{権限}}`、`{{有効期限}}`: アプリのリポジトリの手順書で確認する
  - `{{R2 の権限}}`、`{{バケット名}}`: アプリのリポジトリの手順書で確認する

## 注意書き

- トークンと「Secret Access Key」は、作成した直後の画面でしか表示されない
- トークンを用途や環境ごとに分けるかは、アプリのリポジトリの手順書に従う
- 有効期限が切れると、そのトークンを使う処理が失敗する。期限が過ぎる前に発行し直す
- 画面の言葉は、英語の表示のものである
- 想定結果にならないときは、画面が表示するエラーの内容に従って原因を直し、同じ操作をやり直す

## API トークンの発行

1. Cloudflare のダッシュボードで、「User settings」の「API credentials」の「API tokens」を開く。
   - 想定結果: 「API tokens」の画面が開く
2. 「Create token」を押す。
   - 想定結果: 「Create token」の画面が開く
3. 「Token name」に `{{トークン名}}` を入力する。
   - 想定結果: 「Token name」が `{{トークン名}}` になっている
4. 「Policies」の「Start from scratch」を押す。
   - 想定結果: 「Start with an Account policy」「Start with a Zone policy」「Start with a User policy」が表示される
5. 「Start with an Account policy」を選ぶ。
   - 想定結果: 「Edit Account policy」が表示される
6. 「Include」の対象に、対象のアカウントを選ぶ。
   - 想定結果: 選んだアカウントだけが対象になっている
7. 「Search for permission groups...」に `{{権限グループ}}` を入力する。
   - 想定結果: 「{{権限グループ}}」の権限が表示される
8. 「{{権限グループ}}」の「{{権限}}」にチェックを入れる。権限グループが複数あるときは、手順 7 と 8 を権限グループごとに繰り返す。
   - 想定結果: 「{{権限グループ}}」の「{{権限}}」にチェックが入っている
9. 「Token expiration」に「{{有効期限}}」を選ぶ。
   - 想定結果: 「{{有効期限}}」が選ばれている
10. 「Continue to summary」を押す。
    - 想定結果: 「Permission policies」に、選んだ権限だけが表示される
11. 「Create Token」を押す。
    - 想定結果: 「{{トークン名}} API token was successfully created」と、API トークンが表示される

## R2 の API トークンの発行

S3 互換の API で R2 を操作する「Access Key ID」と「Secret Access Key」を発行する。

### R2 を有効にしていないとき

アカウントで 1 回だけ行う。「Add R2 subscription to my account」を押す契約の操作は、取り消せない。

1. Cloudflare のダッシュボードで、「Storage & databases」の「R2 Object Storage」を開く。
   - 想定結果: 「Get started with R2」の画面が開く
2. 「Add R2 subscription to my account」を押す。
   - 想定結果: 契約の確認の画面が開き、そのあと、バケットを作る「Create bucket」のボタンがある画面になる

### 発行

1. Cloudflare のダッシュボードで、「R2 Object Storage」の「Overview」を開く。
   - 想定結果: 「Account Details」が表示される
2. 「Account Details」の「API Tokens」の横の「Manage」を押す。
   - 想定結果: 「API Tokens」の画面が開く
3. 「Account API Tokens」の「Create Account API token」を押す。
   - 想定結果: 「Create Account API Token」の画面が開く
4. 「Token name」に `{{トークン名}}` を入力する。
   - 想定結果: 「Token name」が `{{トークン名}}` になっている
5. 「Permissions」に「{{R2 の権限}}」を選ぶ。
   - 想定結果: 「{{R2 の権限}}」が選ばれている
6. 権限が「Object Read & Write」か「Object Read only」のときは、「Specify bucket(s)」に「Apply to specific buckets only」を選ぶ。
   - 想定結果: バケットを選ぶ入力欄が表示される
7. 手順 6 の入力欄が表示されたときは、その入力欄で、`{{バケット名}}` を選ぶ。
   - 想定結果: 選んだバケットが `{{バケット名}}` だけになっている
8. 「Create Account API Token」を押す。
   - 想定結果: 「Access Key ID」と「Secret Access Key」が表示される

## アカウント ID の確認

1. Cloudflare のダッシュボードで、「Workers & Pages」を開く。
   - 想定結果: 「Account Details」に「Account ID」が表示される
2. 「Account ID」の横のコピーボタンを押す。
   - 想定結果: アカウント ID がコピーされる

## 発行し直し

1. 「API トークンの発行」か「R2 の API トークンの発行」の手順で、同じ権限の新しいトークンを作る。
   - 想定結果: 新しいトークンが表示される
2. 古いトークンを登録していた場所 (シークレット、環境変数) を、新しい値に置き換える。場所は、アプリのリポジトリの手順書で確認する (例: [GitHub の変数とシークレットの登録](../github/actions-settings.md))。
   - 想定結果: 新しいトークンを使う処理が成功する
