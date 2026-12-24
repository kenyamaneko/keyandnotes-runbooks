# Slack のアプリの作成

## 目的

通知やコマンドに使う Slack のアプリを作り、Incoming Webhook の URL、Bot Token、署名シークレットを得る。

## 始める前に必要なもの

- Slack のワークスペースの管理者の権限
- 入力する値。次の値は、アプリのリポジトリの手順書で確認する
  - `{{アプリ名}}`、`{{ワークスペース名}}`
  - `{{スコープ}}`: Bot Token に付けるスコープ (例: コマンドを使うアプリは `commands`、メッセージを送るアプリは `chat:write`)
  - `{{コマンド名}}`、`{{説明}}`、`{{コマンドの Request URL}}`、`{{Interactivity の Request URL}}`
  - `{{チャンネル名}}`: 通知を投稿するチャンネル

## 注意書き

- 画面の言葉は、英語の表示のものである
- Bot Token、署名シークレット、Webhook の URL は、シークレットとして扱う
- Webhook をプライベート チャンネルに追加するときは、先にそのチャンネルに参加する
- モーダルが表示されないときは、Bot Token を登録してあることと、Interactivity の Request URL を確かめる
- 想定結果にならないときは、画面が表示するエラーの内容に従って原因を直し、同じ操作をやり直す

必要な節だけを、上から順に行う。どの節の手順も、[Slack API のアプリの一覧](https://api.slack.com/apps) で、対象のアプリの設定の画面を開いてから行う。Request URL がデプロイの後に分かるアプリでは、先に仮の URL を入れ、デプロイの後に「Request URL の更新と再インストール」を行う。

## アプリの作成

画面の流れは [公式の説明](https://docs.slack.dev/app-management/quickstart-app-settings) による。

1. [Slack API のアプリの一覧](https://api.slack.com/apps) で、「Create New App」を押す。
   - 想定結果: 作り方を選ぶ画面が表示される
2. 「Pick features」を選ぶ。
   - 想定結果: 「Pick features」が選ばれている
3. 「Continue」を押す。
   - 想定結果: アプリ名とワークスペースの入力欄が表示される
4. アプリ名に `{{アプリ名}}` を入力する。
   - 想定結果: 入力した値が表示される
5. ワークスペースに `{{ワークスペース名}}` を選ぶ。
   - 想定結果: 選んだワークスペースが表示される
6. 「Continue」を押す。確認の画面になるまで繰り返す。
   - 想定結果: 確認の画面が表示される
7. 「Create」を押す。
   - 想定結果: 作ったアプリの設定の画面か、確認のダイアログが表示される
8. 確認のダイアログが表示されたときは、「Create Anyway」を押す。
   - 想定結果: 作ったアプリの設定の画面が表示される

## スラッシュコマンドの追加

コマンドごとに行う。

1. 左の一覧の「Slash Commands」を開く。
   - 想定結果: 「Create New Command」ボタンが表示される
2. 「Create New Command」を押す。
   - 想定結果: コマンドの入力欄が表示される
3. 「Command」に `{{コマンド名}}` を入力する。
   - 想定結果: 入力した値が表示される
4. 「Request URL」に `{{コマンドの Request URL}}` を入力する。
   - 想定結果: 入力した値が表示される
5. 「Short Description」に `{{説明}}` を入力する。
   - 想定結果: 入力した値が表示される
6. 保存する。
   - 想定結果: コマンドの一覧に `{{コマンド名}}` が表示される

## Interactivity の有効化

ボタンやモーダルの操作をアプリで受けるときに行う。

1. 左の一覧の「Interactivity & Shortcuts」を開く。
   - 想定結果: 「Interactivity」の切り替えが表示される
2. 「Interactivity」をオンにする。
   - 想定結果: 「Request URL」の入力欄が表示される
3. 「Request URL」に `{{Interactivity の Request URL}}` を入力する。
   - 想定結果: 入力した値が表示される
4. 変更を保存する。
   - 想定結果: 保存した「Request URL」が表示される

## スコープの追加とインストール (Bot Token)

1. 左の一覧の「OAuth & Permissions」を開く。
   - 想定結果: 「Scopes」の欄がある画面が表示される
2. 「Bot Token Scopes」の「Add an OAuth Scope」を押す。
   - 想定結果: スコープの候補が表示される
3. `{{スコープ}}` を選ぶ。スコープが複数あるときは、手順 2 と 3 を繰り返す。
   - 想定結果: 「Bot Token Scopes」に選んだスコープが表示される
4. 画面の上部の「Install to Workspace」を押す。
   - 想定結果: 権限の確認の画面が表示される
5. 「Allow」を押す。
   - 想定結果: 「OAuth Tokens」に `xoxb-` で始まる Bot Token が表示される
6. Bot Token をコピーする。
   - 想定結果: `xoxb-` で始まる値がコピーされる

## 署名シークレットの確認

Slack からのリクエストをアプリで受けるときに行う。

1. 左の一覧の「Basic Information」を開く。
   - 想定結果: 「App Credentials」の欄が表示される
2. 「Signing Secret」の値を表示して、コピーする。
   - 想定結果: 署名シークレットがコピーされる

## Incoming Webhook の作成

1. 左の一覧の「Incoming Webhooks」を開く。
   - 想定結果: 「Activate Incoming Webhooks」の切り替えが表示される
2. 「Activate Incoming Webhooks」をオンにする。
   - 想定結果: 「Add New Webhook to Workspace」ボタンが表示される
3. 「Add New Webhook to Workspace」を押す。
   - 想定結果: チャンネルを選ぶ画面が表示される
4. `{{チャンネル名}}` を選ぶ。
   - 想定結果: 選んだチャンネルが表示される
5. 「Authorize」を押す。
   - 想定結果: 「Webhook URLs for Your Workspace」に、`https://hooks.slack.com/services/` で始まる URL が表示される
6. Webhook の URL をコピーする。
   - 想定結果: URL がコピーされる

## Request URL の更新と再インストール

コマンドを使わないアプリは手順 1 から 3 を、Interactivity を使わないアプリは手順 4 から 6 を行わない。

1. 左の一覧の「Slash Commands」を開き、書き換えるコマンドの編集の画面を開く。
   - 想定結果: コマンドの入力欄が表示される
2. 「Request URL」を、デプロイした URL に書き換える。
   - 想定結果: 入力した URL が表示される
3. 保存する。コマンドが複数あるときは、手順 1 から 3 を繰り返す。
   - 想定結果: コマンドの「Request URL」が、デプロイした URL になっている
4. 左の一覧の「Interactivity & Shortcuts」を開く。
   - 想定結果: 「Request URL」の入力欄が表示される
5. 「Request URL」を、デプロイした URL に書き換える。
   - 想定結果: 入力した URL が表示される
6. 変更を保存する。
   - 想定結果: 「Request URL」が、デプロイした URL になっている
7. 左の一覧の「Install App」を開く。
   - 想定結果: 「Reinstall to Workspace」が表示される
8. 「Reinstall to Workspace」を押す。スコープを追加した後も行う。
   - 想定結果: 権限の確認の画面が表示される
9. 権限を承認する。
   - 想定結果: インストールが完了し、Bot Token が表示される

得た値の登録先は、アプリのリポジトリの手順書で確認する (例: [Secret Manager への値の登録](../google-cloud/secrets.md))。
