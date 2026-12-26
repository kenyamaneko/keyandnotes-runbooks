# Google Apps Script のスクリプトの定期実行

## 目的

Google Apps Script のプロジェクトを作り、Google Cloud のプロジェクトと結び付けて、スクリプトを時間のトリガーで定期的に実行する。

## 始める前に必要なもの

- スクリプトを実行する Google アカウント
- 結び付ける Google Cloud のプロジェクトがあり、そのプロジェクトのオーナーである ([Google Cloud のプロジェクトの準備](../google-cloud/project.md))
- `gcloud` にログインしている ([Google Cloud のプロジェクトの準備](../google-cloud/project.md) の「gcloud のログインと ADC」)
- 入力する値。次の値は、アプリのリポジトリの手順書で確認する
  - `{{プロジェクト ID}}`、`{{アプリ名}}`
  - `{{スクリプトのファイル}}`: リポジトリのルートから見た、スクリプトの場所
  - `{{プロパティ名}}`、`{{プロパティの値}}`: スクリプトが読むスクリプト プロパティ
  - `{{OAuth のスコープ}}`: スクリプトが使うすべてのスコープ
  - `{{関数名}}`: 定期的に実行する関数
  - `{{時間帯}}`: 実行する時間帯
  - `{{メールアドレス}}`: 自分のメールアドレス

## 注意書き

- ターミナルのコマンドは、クローンしたリポジトリのルートで実行する
- `appsscript.json` の `oauthScopes` には、スクリプトが使うすべてのスコープを書く
- 画面の言葉は、英語の表示のものである
- 想定結果にならないときは、画面が表示するエラーの内容に従って原因を直し、同じ操作をやり直す

## プロジェクトの作成

1. [Apps Script](https://script.google.com/) を開いて、サインインする。
   - 想定結果: プロジェクトの一覧が表示される
2. 「New project」を押す。
   - 想定結果: エディタが開く

## OAuth の同意画面の設定

結び付ける Google Cloud のプロジェクトに、同意画面が無いときに行う。画面の流れは [公式の説明](https://developers.google.com/workspace/guides/configure-oauth-consent) による。

1. [Google Auth Platform の「Branding」](https://console.cloud.google.com/auth/branding) を開いて、プロジェクト `{{プロジェクト ID}}` を選ぶ。
   - 想定結果: 「Branding」の画面か、「Get Started」ボタンが表示される。アプリ名などの設定が表示されるときは、この節の残りの手順を行わない
2. 「Get Started」を押す。
   - 想定結果: 「App Information」の欄が表示される
3. アプリ名に `{{アプリ名}}` を入力する。
   - 想定結果: 入力した値が表示される
4. 「User support email」に `{{メールアドレス}}` を選ぶ。
   - 想定結果: 選んだメールアドレスが表示される
5. 「Next」を押す。
   - 想定結果: 「Audience」の欄が表示される
6. 「External」を選ぶ。
   - 想定結果: 「External」が選ばれている
7. 「Next」を押す。
   - 想定結果: 「Contact Information」の欄が表示される
8. 「Email address」に `{{メールアドレス}}` を入力する。
   - 想定結果: 入力した値が表示される
9. 「Next」を押す。
   - 想定結果: 「Finish」の欄が表示される
10. 「I agree to the Google API Services: User Data Policy」の内容を確かめて、チェックを入れる。
    - 想定結果: チェックが入る
11. 「Continue」を押す。
    - 想定結果: 「Create」ボタンが表示される
12. 「Create」を押す。
    - 想定結果: 作成した旨の表示が出る

## テストユーザーの追加

同意画面の公開ステータスが「Testing」の間は、テストユーザーに登録したアカウントだけがスクリプトを承認できる。

1. [Google Auth Platform の「Audience」](https://console.cloud.google.com/auth/audience) を開いて、プロジェクト `{{プロジェクト ID}}` を選ぶ。
   - 想定結果: 「Test users」の欄が表示される
2. 「Test users」の「Add users」を押す。
   - 想定結果: メールアドレスの入力欄が表示される
3. `{{メールアドレス}}` を入力する。
   - 想定結果: 入力した値が表示される
4. 「Save」を押す。
   - 想定結果: 「Test users」の一覧に表示される

## Google Cloud のプロジェクトの結び付け

先に「OAuth の同意画面の設定」と「テストユーザーの追加」を行う。

1. ターミナルで、プロジェクト番号を表示する。

   ```sh
   gcloud projects describe {{プロジェクト ID}} --format='value(projectNumber)'
   ```

   - 想定結果: 数字が表示される
2. Apps Script のプロジェクトを開き、左の「Project Settings」を開く。
   - 想定結果: プロジェクトの設定の画面が表示される
3. 「Google Cloud Project」の「Change project」を押す。
   - 想定結果: プロジェクト番号の入力欄が表示される
4. 手順 1 のプロジェクト番号を入力する。
   - 想定結果: 入力した値が表示される
5. 「Set project」を押す。
   - 想定結果: プロジェクトの設定の画面に、入力したプロジェクト番号が表示される

## スクリプトの配置

1. ターミナルで、スクリプトの内容をクリップボードにコピーする。

   ```sh
   pbcopy < {{スクリプトのファイル}}
   ```

   - 想定結果: 何も表示されない
2. Apps Script のプロジェクトを開き、左の「Editor」を開く。
   - 想定結果: エディタが表示される
3. エディタの内容を、command キーと A キーを押してすべて選択する。
   - 想定結果: エディタの内容がすべて選ばれる
4. command キーと V キーを押して貼り付ける。
   - 想定結果: スクリプトの内容が表示される
5. 上部の「Save」を押す。
   - 想定結果: 未保存の表示が消える

## スクリプト プロパティの追加

プロパティごとに行う ([公式の説明](https://developers.google.com/apps-script/guides/properties))。

1. 左の「Project Settings」を開く。
   - 想定結果: 「Script Properties」の欄が表示される
2. プロパティが 1 つも無いときは「Add script property」を押す。あるときは「Edit script properties」を押してから「Add script property」を押す。
   - 想定結果: 「Property」と「Value」の入力欄が表示される
3. 「Property」に `{{プロパティ名}}` を入力する。
   - 想定結果: 入力した値が表示される
4. 「Value」に `{{プロパティの値}}` を入力する。
   - 想定結果: 入力した値が表示される
5. 「Save script properties」を押す。
   - 想定結果: 追加したプロパティが一覧に表示される

## OAuth のスコープの指定

画面の流れは [公式の説明](https://developers.google.com/apps-script/concepts/scopes) による。

1. 左の「Project Settings」を開く。
   - 想定結果: プロジェクトの設定の画面が表示される
2. 「Show "appsscript.json" manifest file in editor」にチェックを入れる。
   - 想定結果: チェックが入る
3. 左の「Editor」を開く。
   - 想定結果: ファイルの一覧に `appsscript.json` が表示される
4. `appsscript.json` を開く。
   - 想定結果: ファイルの内容が表示される
5. `oauthScopes` の配列を、`{{OAuth のスコープ}}` にする。`oauthScopes` が無いときは追加する。
   - 想定結果: 配列に、指定したスコープが並ぶ
6. 上部の「Save」を押す。
   - 想定結果: エラーが表示されずに保存が終わる

## 時間のトリガーの追加

画面の流れは [公式の説明](https://developers.google.com/apps-script/guides/triggers/installable) による。

1. 左の「Triggers」を開く。
   - 想定結果: トリガーの一覧が表示される
2. 右下の「Add Trigger」を押す。
   - 想定結果: トリガーの設定の画面が表示される
3. 実行する関数に `{{関数名}}` を選ぶ。
   - 想定結果: 選んだ関数が表示される
4. 時間をもとに、毎日 `{{時間帯}}` に実行する設定にする。
   - 想定結果: 選んだ内容が表示される
5. 「Save」を押す。
   - 想定結果: トリガーの一覧に、追加したトリガーが表示される。権限の確認の画面が表示されたときは、実行するアカウントで内容を確かめて許可すると表示される
