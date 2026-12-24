# Sentry の設定とクラッシュの対応

## 目的

アプリのクラッシュを Sentry で確認できるようにし、クラッシュを検知したときに対応する。あわせて、ストアの申告に書く Sentry の回答を示す。

## 始める前に必要なもの

- Sentry の組織 `key-and-notes` にサインインできるアカウント
- アプリのリポジトリのクローン
- クラッシュに対応する場合は、アプリの GitHub のリポジトリへの書き込みの権限と、サインイン済みの `gh` コマンド (2.90.0 で確認)

入力する値:

| 値 | 確認する場所 |
|---|---|
| `{{Sentry のプロジェクト名}}`、`{{Sentry のチーム}}` | Sentry の「Projects」の画面。新しく作る場合は名前を自分で決める |
| `{{トークンの名前}}` | 用途が分かる名前を自分で決める |
| `{{Sentry の組織のトークン}}` | 「認証トークンの発行」でコピーする値 |
| `{{アプリのリポジトリのフォルダの場所}}` | クローンした先 |
| `{{バンドル ID}}`、`{{バージョン番号}}`、`{{ビルド番号}}` | アプリのリポジトリの手順書 |
| `{{不具合の件名}}`、`{{不具合の内容}}`、`{{機能の名前}}`、`{{修正の要約}}` | 確かめた不具合と修正をもとに自分で書く |

## 注意書き

- 画面の表示が想定結果と違う場合は、操作を中止し、表示を控えて原因を調べる
- コマンドがエラーを表示したら、エラーの内容に従って原因を直し、同じコマンドを実行し直す
- Sentry の設定ファイルに書く認証トークンは、コミットしない
- Sentry のトークンの値は、作った直後の一度だけ表示される。控えられなかった場合は、新しく作る
- 段階的な公開を止めても、配信済みの端末は元に戻せない

## Sentry の組織を開く

以降の Sentry の操作は、この状態から始める。

1. ブラウザで [Sentry](https://sentry.io) にサインインする。
   - 想定結果: Sentry の画面が表示される
2. 組織 `key-and-notes` を開く。
   - 想定結果: 組織の画面が表示される

## プロジェクトの作成

アプリのプロジェクトがすでにある場合は行わない。

1. 「Projects」を開く。
   - 想定結果: プロジェクトの一覧が表示される
2. 「Create Project」を押す ([Sentry の英語の説明](https://docs.sentry.io/product/sentry-basics/integrate-frontend/create-new-project/))。
   - 想定結果: プロジェクトを作る画面が表示される
3. 「Choose your platform」で、アプリの作りに合うプラットフォームを選ぶ。
   - 想定結果: 選んだプラットフォームが選ばれた状態になる
4. 「Set your alert frequency」で、通知の条件を選ぶ。
   - 想定結果: 選んだ条件が選ばれた状態になる
5. 「Project name」に `{{Sentry のプロジェクト名}}` を入力する。
   - 想定結果: 入力した値が表示される
6. 「Team」で `{{Sentry のチーム}}` を選ぶ。
   - 想定結果: 選んだチームが表示される
7. 「Create Project」を押す。
   - 想定結果: 作ったプロジェクトの設定の案内が表示される

## 認証トークンの発行

iOS のビルドと、提出する Android のビルドは、ソースマップを Sentry へアップロードする。アップロードには、組織の認証トークンを使う。

1. 「Settings」の「Developer Settings」の「Organization Tokens」を開く ([Sentry の説明](https://docs.sentry.io/account/auth-tokens/))。
   - 想定結果: 組織のトークンの一覧が表示される
2. 「Create New Token」を押す。
   - 想定結果: 「Create New Organization Token」の画面が表示される
3. 「Name」に `{{トークンの名前}}` を入力する。置き換える値は、用途が分かる名前を自分で決める。
   - 想定結果: 入力した名前が表示される
4. 「Create Token」を押す。
   - 想定結果: 作ったトークンの値が表示される
5. 表示されたトークンの値をコピーする。
   - 想定結果: 値がクリップボードに入る

## Sentry の設定ファイル

アップロードに使う設定を、iOS と Android のフォルダの Sentry の設定ファイルに置く。iOS のビルドでは、アーカイブを作ると、iOS の設定ファイルの認証トークンでソースマップがアップロードされる。

1. ターミナルで、アプリのリポジトリのフォルダに移動する。
   ```bash
   cd {{アプリのリポジトリのフォルダの場所}}
   ```
   - 想定結果: 何も表示されない
2. iOS の設定ファイルを作る。
   ```bash
   touch ios/sentry.properties
   ```
   - 想定結果: 何も表示されない
3. iOS の設定ファイルを開く。
   ```bash
   open -e ios/sentry.properties
   ```
   - 想定結果: テキストエディットにファイルが開く
4. ファイルに次の内容を書く。認証トークンは、「認証トークンの発行」でコピーした値にする。
   ```properties
   defaults.url=https://sentry.io/
   defaults.org=key-and-notes
   defaults.project={{Sentry のプロジェクト名}}
   auth.token={{Sentry の組織のトークン}}
   ```
   - 想定結果: 4 行が表示される
5. command キーと S キーを押して保存する。
   - 想定結果: エラーが表示されずに保存が終わる
6. iOS の設定ファイルを、Android のフォルダへコピーする。
   ```bash
   cp ios/sentry.properties android/sentry.properties
   ```
   - 想定結果: 何も表示されない
7. 2 つの設定ファイルが Git の管理の対象でないことを確かめる。
   ```bash
   git status --short ios/sentry.properties android/sentry.properties
   ```
   - 想定結果: 何も表示されない

## 提出しない検証のためのアーカイブ (iOS)

捨てるビルドのソースマップを Sentry に残さないために、ソースマップのアップロードを無効にして Xcode を開く。開いた後は、[TestFlight の配布と App Store の審査への提出](../app-store/release.md)の「アーカイブの作成とアップロード」を行う。

1. Xcode のメニュー「Xcode」の「Quit Xcode」を選ぶ。
   - 想定結果: Xcode が終了する
2. ターミナルで、ソースマップのアップロードを無効にして、アプリの Xcode のワークスペースを開く。
   ```bash
   open --env SENTRY_DISABLE_AUTO_UPLOAD=true -a Xcode {{アプリのリポジトリのフォルダの場所}}/ios/{{ワークスペースの名前}}.xcworkspace
   ```
   - 想定結果: Xcode にワークスペースが開く

## クラッシュの確認

公開と公開の割合の引き上げの後 1 週間は毎日、その後は週に 1 回行う。「Sentry の組織を開く」の後に行う。

1. 「Issues」を開く。
   - 想定結果: Issue の一覧が表示される
2. プロジェクトを `{{Sentry のプロジェクト名}}` に絞り込む。
   - 想定結果: 選んだプロジェクトの Issue だけが表示される
3. 検索欄に次を入力する。置き換える値は、確かめるリリースのバンドル ID、バージョン番号、ビルド番号である。ビルド番号は、同じバージョンを複数回提出したときの区別に使う。
   ```text
   is:unresolved firstRelease:{{バンドル ID}}@{{バージョン番号}}+{{ビルド番号}}
   ```
   - 想定結果: 入力した値が表示される
4. return キーを押す。
   - 想定結果: そのリリースで初めて起きた Issue の一覧が表示される。無ければ一覧は空になる

## クラッシュへの対応

新しいリリースに起因するクラッシュを検知したら行う。

1. 段階的な公開の途中なら、iOS は一時停止、Android は中止する。iOS は [App Store の公開後の運用](../app-store/after-release.md)の「段階的公開の一時停止」、Android は [Google Play の公開後の運用](../google-play/after-release.md)の「段階的な公開の中止」を行う。
   - 想定結果: 新しいユーザーへの配信が止まる
2. ターミナルで、アプリのリポジトリのフォルダに移動する。
   ```bash
   cd {{アプリのリポジトリのフォルダの場所}}
   ```
   - 想定結果: 何も表示されない
3. GitHub の Issue を作る。件名と内容は、確かめた不具合を日本語で自分で書く。
   ```bash
   gh issue create --title "{{不具合の件名}}" --body "{{不具合の内容}}"
   ```
   - 想定結果: 作った Issue の URL が表示される
4. [変更の Pull Request とマージ](../github/pull-request.md)の「作業用のブランチの作成」を行う。
   - 想定結果: 修正のブランチに切り替わる
5. 不具合を修正する。
   - 想定結果: 修正したファイルが保存されている
6. アプリのリポジトリの手順書に従って、テストを実行する。
   - 想定結果: テストがすべて成功する
7. [変更の Pull Request とマージ](../github/pull-request.md)の「変更のコミット」を行う。コミットメッセージは `fix({{機能の名前}}): {{修正の要約}}する` にする。
   - 想定結果: コミットしたファイルの数が表示される
8. [変更の Pull Request とマージ](../github/pull-request.md)の「Pull Request の作成とマージ」を行う。
   - 想定結果: Pull Request がマージ済みになる
9. アプリのリポジトリの手順書に従って PATCH のバージョンを上げ、[TestFlight の配布と App Store の審査への提出](../app-store/release.md)と [Google Play のリリース](../google-play/release.md)の手順でリリースする。影響が大きい iOS の不具合の場合は、審査に提出するときに、「Save」を押す前に、バージョンの画面の「App Review Information」の「Notes」に不具合の内容を書く。
   - 想定結果: 修正したバージョンがストアに提出される
10. 影響が大きい iOS の不具合の場合は、[App Store の公開後の運用](../app-store/after-release.md)の「優先審査の依頼」を行う。
    - 想定結果: 優先審査のリクエストが Apple に送られている

## ストアの申告の回答

申告の画面の操作と、複数の SDK の回答の合わせ方は、[App Store の初回の設定](../app-store/initial-setup.md)の「プライバシーの回答 (初回のみ)」と、[Google Play の初回の設定](../google-play/initial-setup.md)の「データ セーフティ」に従う。

### App Store のプライバシー

| データの種類 | 利用目的 | ユーザーに紐付け | トラッキング |
|---|---|---|---|
| Crash Data | Analytics、App Functionality | No | No |
| Performance Data | Analytics、App Functionality | No | No |
| Other Diagnostic Data | Analytics、App Functionality | No | No |

データの種類と紐付けは、SDK の宣言 (`ios/Pods` の中の `PrivacyInfo.xcprivacy`) で確認する。利用目的は、[Sentry の英語の説明](https://docs.sentry.io/security-legal-pii/security/mobile-privacy/)に合わせる。Sentry に送る情報を追加している場合は、その種類も申告する。

### Google Play のデータ セーフティ

| データの種類 | 収集 | 共有 | 一時的な処理 | 必須か任意か | 収集の目的 |
|---|---|---|---|---|---|
| 「アプリの情報、パフォーマンス」の「クラッシュログ」 | する | しない | しない | 必須 | アプリの機能、分析 |
| 「アプリの情報、パフォーマンス」の「診断情報」 | する | しない | しない | 必須 | アプリの機能、分析 |

転送時の暗号化は「はい」を選ぶ。

収集の目的は、[Sentry の英語の説明](https://docs.sentry.io/security-legal-pii/security/mobile-privacy/)が Apple 向けに挙げる目的に合わせる。
