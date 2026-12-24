# プライバシーポリシーの更新と公開

## 目的

keyandnotes.com のプライバシーポリシーを更新して公開し、ストアの申告を合わせる。ポリシーは、`keyandnotes-web` リポジトリから Firebase Hosting で配信する。

次のいずれかを変更したら、ポリシーの本文とストアの申告を併せて更新する。

- データを外部に送信する SDK (AdMob・Sentry・RevenueCat など) の追加・削除・設定の変更
- 収集する項目や送信する条件の変更
- 対象アプリの追加・削除
- 問い合わせ先・運営者の名義の変更
- AdMob の publisher ID の変更 (app-ads.txt も [AdMob](../sdk/admob.md) に従って更新する)

ポリシーの URL `https://keyandnotes.com/privacy/#{{アプリの節の名前}}` は、ストア掲載のプライバシーポリシー URL、データ セーフティのデータ削除用 URL、アプリの設定画面のリンク先に使う。

`public/app-ads.txt` を書き換えた場合も、「作業用のブランチの作成」と「公開」の手順で公開する。

## 始める前に必要なもの

- `keyandnotes-web` リポジトリをクローンしてある
- Node.js 22.23.4 以上と npm
- サインイン済みの GitHub CLI (`gh`)
- 変更を扱う `keyandnotes-web` の GitHub の Issue
- 入力する値
  - `{{改定の要約}}`：変えた内容を日本語で自分で書く
  - `{{アプリの本文のファイル名}}` と `{{アプリの節の名前}}`：`keyandnotes-web` の `src/pages/privacy.astro` で確認する

## 注意書き

- コマンドがエラーを表示したら、エラーの内容に従って原因を直し、同じコマンドを実行し直す
- Pull Requestを main にマージすると、サイトが本番に公開される

## 作業用のブランチの作成

1. `keyandnotes-web` リポジトリで、[変更の Pull Request とマージ](../github/pull-request.md)の「作業用のブランチの作成」を行う。
   - 想定結果: 作業用のブランチに切り替わる
2. 依存パッケージを入れる。
   ```bash
   npm ci
   ```
   - 想定結果: エラーなしで終わり、`node_modules` フォルダがある

## 本文の書き換え

アプリの本文を変える場合に行う。

1. アプリのプライバシーポリシーのファイルを開く。
   ```bash
   open -e src/components/{{アプリの本文のファイル名}}
   ```
   - 想定結果: テキストエディットにページの内容が表示される
2. 本文と改定日を書き換える。
   - 想定結果: 新しい本文と改定日が表示される
3. command キーと S キーを押して保存する。
   - 想定結果: エラーが表示されずに保存が終わる

## 公開

1. サイトをビルドする。
   ```bash
   npm run build
   ```
   - 想定結果: `Complete!` を含む行が表示される
2. [変更の Pull Request とマージ](../github/pull-request.md)の「変更のコミット」を行う。変更したファイルの場所は `src/components public/app-ads.txt`、コミットメッセージは `docs(privacy): {{改定の要約}}する` にする。
   - 想定結果: コミットしたファイルの数が表示される
3. [変更の Pull Request とマージ](../github/pull-request.md)の「Pull Request の作成とマージ」を行う。マージするとサイトが本番にデプロイされる。
   - 想定結果: Pull Request がマージ済みになる
4. ポリシーを変えた場合は、ブラウザで `https://keyandnotes.com/privacy/#{{アプリの節の名前}}` を開く。デプロイが終わるまで数分かかることがある。
   - 想定結果: 新しい本文と改定日が表示される

## ストアの申告の更新

ストアの申告は、次の手順書に従って合わせる。

- [App Store の初回の設定](../app-store/initial-setup.md) の「プライバシーの回答の更新」
- [Google Play の初回の設定](../google-play/initial-setup.md) の「データ セーフティの更新」
