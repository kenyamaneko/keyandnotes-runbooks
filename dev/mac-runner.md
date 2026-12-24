# CI 用の Mac ランナーの登録

## 目的

シナリオテストやビルドなど、Mac で実行する GitHub Actions のジョブを、開発する Mac の自前のランナーで実行できるようにする。ランナーはリポジトリごとに登録する。

## 始める前に必要なもの

- Apple Silicon の Mac
- 登録先の GitHub のリポジトリの管理者の権限
- Android のジョブを実行する場合は、[Android の開発環境の準備](android.md) の「JDK と Android SDK の導入」を終えてある
- 入力する値
  - `{{オーナー名}}` と `{{リポジトリ名}}`：登録先のリポジトリのページの URL で確認する
  - `{{ランナーのフォルダ名}}` と `{{ランナー名}}`：自分で決める
  - `{{ランナーのバージョン}}`：[actions/runner の最新のリリース](https://github.com/actions/runner/releases/latest) で確認する
  - `{{登録トークン}}`：「New self-hosted runner」の画面の、登録のコマンドで確認する
  - `{{ホームフォルダの場所}}`：`echo "$HOME"` で確認する

## 注意書き

- コマンドがエラーを表示したら、エラーの内容に従って原因を直し、同じコマンドを実行し直す
- ランナーの登録で、同じ名前のランナーを置き換えるかを尋ねられた場合は、`N` を入力して別の名前を入力する。置き換えると、元のランナーのラベルは消える
- ワークフローは、ラベル `kenyamaneko-mac` でこの Mac のランナーを指定する

## 手順

1. ブラウザで GitHub のリポジトリ `{{オーナー名}}/{{リポジトリ名}}` のページを開く。
   - 想定結果: リポジトリの画面が表示される
2. 「Settings」を押す。
   - 想定結果: リポジトリの設定の画面が表示される
3. 左のメニューの「Actions」を押す。
   - 想定結果: 「Actions」の下に「Runners」が表示される
4. 「Runners」を押す。
   - 想定結果: ランナーの一覧が表示される
5. 「New self-hosted runner」を押す。
   - 想定結果: 「Select the operating system image and architecture」と、登録のためのコマンドが表示される
6. 「Runner image」で「macOS」を選ぶ。
   - 想定結果: macOS 向けのコマンドが表示される
7. 「Architecture」で「ARM64」を選ぶ。
   - 想定結果: Apple Silicon の Mac 向けのコマンドが表示される
8. ターミナルで、ランナーのフォルダを作る。置き換える値は、ホームフォルダに無いフォルダ名を自分で決める。
   ```bash
   mkdir ~/{{ランナーのフォルダ名}}
   ```
   - 想定結果: 何も表示されない
9. ランナーのフォルダに移動する。フォルダ名は、作ったときに決めた値にする。
   ```bash
   cd ~/{{ランナーのフォルダ名}}
   ```
   - 想定結果: 何も表示されない
10. ランナーをダウンロードする。バージョンは [actions/runner の最新のリリース](https://github.com/actions/runner/releases/latest) で確認する。
    ```bash
    curl -O -L https://github.com/actions/runner/releases/download/v{{ランナーのバージョン}}/actions-runner-osx-arm64-{{ランナーのバージョン}}.tar.gz
    ```
    - 想定結果: エラーが表示されずに終わる
11. ダウンロードしたファイルを展開する。バージョンは、ダウンロードで指定した値にする。
    ```bash
    tar xzf ./actions-runner-osx-arm64-{{ランナーのバージョン}}.tar.gz
    ```
    - 想定結果: 何も表示されず、フォルダに `config.sh` ができる
12. ランナーを登録する。登録トークンは、手順 5 の画面に表示される登録のコマンドの `--token` の後の値である。トークンは 1 時間で使えなくなる。ランナー名は、手順 4 で開いた一覧に無い名前を自分で決める。
    ```bash
    ./config.sh --url https://github.com/{{オーナー名}}/{{リポジトリ名}} --token {{登録トークン}} \
      --name {{ランナー名}} --labels kenyamaneko-mac
    ```
    - 想定結果: `√ Connected to GitHub` が表示され、設定の問いが表示される
13. `Enter the name of the runner group` で始まる問いが表示された場合は、何も入力せずに return キーを押す。
    - 想定結果: `√ Runner successfully added` が表示される
14. `Enter name of work folder:` の問いに、何も入力せずに return キーを押す。
    - 想定結果: `√ Settings Saved.` が表示される
15. ランナーを常駐のサービスとして入れる。
    ```bash
    ./svc.sh install
    ```
    - 想定結果: 最後に `svc install complete` が表示される
16. Android のジョブを実行する場合は、ランナーの環境変数の設定ファイルを開く。
    ```bash
    open -e .env
    ```
    - 想定結果: テキストエディットにファイルが開く
17. Android のジョブを実行する場合は、Java の場所と Android SDK の場所を指定する環境変数の行を、次のとおりにする。行が無ければ追加する。置き換える値は、`echo "$HOME"` で確認する。
    ```bash
    JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home
    ANDROID_HOME={{ホームフォルダの場所}}/Library/Android/sdk
    ```
    - 想定結果: 2 つの行が 1 つずつ表示される
18. Android のジョブを実行する場合は、command キーと S キーを押して保存する。
    - 想定結果: エラーが表示されずに保存が終わる
19. Android のジョブを実行する場合は、ランナーのコマンドの検索パスの設定ファイルを開く。登録のスクリプトは、実行したときのコマンドの検索パスをこのファイルに書く。
    ```bash
    open -e .path
    ```
    - 想定結果: テキストエディットにコロンで区切った場所の一覧が表示される
20. Android のジョブを実行する場合で、一覧に `openjdk@21` を含む場所があるときは、その場所と直後のコロンを削除する。Android のビルドは JDK 17 を要求する。
    - 想定結果: `openjdk@21` を含む場所が無い
21. Android のジョブを実行する場合は、command キーと S キーを押して保存する。
    - 想定結果: エラーが表示されずに保存が終わる
22. サービスの設定にコマンドの検索パスを足す。サービスの登録で作る設定には、コマンドの検索パスが無い。
    ```bash
    plutil -insert EnvironmentVariables.PATH -string "$HOME/.local/bin:/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:$HOME/Library/Android/sdk/platform-tools:$HOME/Library/Android/sdk/emulator" "$(cat .service)"
    ```
    - 想定結果: 何も表示されない
23. サービスの設定に、ランナーの通信で IPv6 を使わない環境変数を足す。
    ```bash
    plutil -insert EnvironmentVariables.DOTNET_SYSTEM_NET_DISABLEIPV6 -string 1 "$(cat .service)"
    ```
    - 想定結果: 何も表示されない
24. サービスの設定を確かめる。
    ```bash
    plutil -p "$(cat .service)"
    ```
    - 想定結果: `"EnvironmentVariables"` の中に `"PATH"` と `"DOTNET_SYSTEM_NET_DISABLEIPV6" => "1"` がある
25. サービスを起動する。
    ```bash
    ./svc.sh start
    ```
    - 想定結果: `Started:` の次の行が、数字のプロセス番号で始まる
26. ブラウザで「Runners」の画面を再読み込みする。
    - 想定結果: 登録したランナーの状態が「Idle」になる
