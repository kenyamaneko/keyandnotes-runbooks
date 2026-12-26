# Android の開発環境の準備

## 目的

Apple Silicon の Mac で Android のアプリをビルドし、エミュレーターと実機で動かせるようにする。

## 始める前に必要なもの

- macOS の Mac。コマンドは Apple Silicon の Mac を前提にする。Intel Mac では `/opt/homebrew` が `/usr/local` に、`arm64-v8a` が `x86_64` に変わる
- Homebrew
- 実機で動かす場合は、Android の端末と、Mac につなぐ USB ケーブル
- 入力する値
  - `{{コンパイルに使う SDK のバージョン}}` と `{{ビルドツールのバージョン}}`：アプリのリポジトリの `android/build.gradle` で確認する。値が書かれていない場合は、アプリのリポジトリの手順書で確認する
  - `{{アプリのリポジトリの android フォルダの場所}}`：アプリのリポジトリをクローンした場所の `android` フォルダ
  - `{{AVD の名前}}`：`emulator -list-avds` の一覧で確認する。共有のエミュレーターは `Pixel_10a_API_36` である
  - 「リリースビルドの作成」の署名に使う `{{保管庫の ID}}`、`{{項目の ID}}`、`{{鍵のファイル名}}`、`{{鍵の別名}}`、`{{接頭辞}}`：アプリのリポジトリの手順書で確認する

## 注意書き

- コマンドがエラーを表示したら、エラーの内容に従って原因を直し、同じコマンドを実行し直す
- 共有のエミュレーター `Pixel_10a_API_36` は、複数のアプリで使うため、作り直したり設定を変えたりしない
- 共有のエミュレーターは、CI のシナリオテストやほかの作業でも使う。使われている間は始めない

## JDK と Android SDK の導入

Mac ごとに初回だけ行う。コンパイルに使う SDK のバージョンかビルドツールのバージョンが違うアプリを初めて扱うときは、手順 12 と手順 13 を行う。

1. ターミナルで、JDK 17 を導入する。
   ```bash
   brew install openjdk@17
   ```
   - 想定結果: エラーが表示されずに終わる
2. Android SDK のコマンドラインツールを導入する。
   ```bash
   brew install --cask android-commandlinetools
   ```
   - 想定結果: エラーが表示されずに終わる
3. シェルの設定ファイルが無ければ作る。
   ```bash
   touch ~/.zshrc
   ```
   - 想定結果: 何も表示されない
4. シェルの設定ファイルを開く。
   ```bash
   open -e ~/.zshrc
   ```
   - 想定結果: テキストエディットにファイルの内容が表示される
5. ファイルの末尾に、次の 3 行を追加する。`sdkmanager` も Java で動くため、以降の手順より先に設定する。
   ```bash
   export JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home
   export ANDROID_HOME="$HOME/Library/Android/sdk"
   export PATH="$PATH:$ANDROID_HOME/platform-tools:$ANDROID_HOME/emulator"
   ```
   - 想定結果: 追加した 3 行がファイルの末尾に表示される
6. command キーと S キーを押して保存する。
   - 想定結果: エラーが表示されずに保存が終わる
7. ターミナルの新しいウィンドウを開く。
   - 想定結果: 新しいウィンドウにプロンプトが表示される
8. JDK の場所が設定されたことを確かめる。
   ```bash
   echo "$JAVA_HOME"
   ```
   - 想定結果: `/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home` が表示される
9. SDK のライセンスの確認を始める。
   ```bash
   sdkmanager --sdk_root="$ANDROID_HOME" --licenses
   ```
   - 想定結果: 未同意のライセンスがあれば、確認するかを尋ねる `(y/N)?` の問いが表示される。無ければ `All SDK package licenses accepted` が表示される
10. 問いが表示された場合は、`y` を入力する。
    - 想定結果: 1 件目のライセンスが表示される
11. 同意するかを尋ねる問いが表示されるたびに、`y` を入力する。入力すると、表示されたライセンスに同意したことになる。
    - 想定結果: `All SDK package licenses accepted` が表示される
12. SDK のパッケージを導入する。SDK のプラットフォームとビルドツールのバージョンは、アプリのリポジトリの `android/build.gradle` の、コンパイルに使う SDK のバージョンとビルドツールのバージョンに合わせる。値が書かれていない場合は、アプリのリポジトリの手順書で確認する。
    ```bash
    sdkmanager --sdk_root="$ANDROID_HOME" \
      "cmdline-tools;latest" "cmdline-tools;24.0" "platform-tools" \
      "platforms;android-{{コンパイルに使う SDK のバージョン}}" "build-tools;{{ビルドツールのバージョン}}" \
      "emulator" "system-images;android-36;google_apis;arm64-v8a"
    ```
    - 想定結果: エラーが表示されずに終わる
13. 導入したパッケージを確かめる。
    ```bash
    sdkmanager --sdk_root="$ANDROID_HOME" --list_installed
    ```
    - 想定結果: 一覧に `cmdline-tools;latest`・`cmdline-tools;24.0`・`platform-tools`・`platforms;android-{{コンパイルに使う SDK のバージョン}}`・`build-tools;{{ビルドツールのバージョン}}`・`emulator`・`system-images;android-36;google_apis;arm64-v8a` がある

初回の Android のビルドは、NDK と CMake を自動で導入するため 10 分ほどかかる。

JDK 17 を Java の場所の環境変数で指す理由は次の 2 つである。

- **17 であること**：`@react-native/gradle-plugin` が 17 のツールチェーンを要求する。17 が見つからないと Gradle がツールチェーンを自動でダウンロードしようとし、foojay-resolver-convention 0.5.0 が Gradle 9 と非互換のため `NoSuchFieldError: JvmVendorSpec does not have member field 'IBM_SEMERU'` で失敗する
- **Java の場所の環境変数で指すこと**：Gradle の起動スクリプトは Gradle の本体を起動する前に自分で JVM を探すため、ユーザーの Gradle の設定ファイルにある Java の場所の指定では間に合わない。Homebrew の openjdk は、macOS が Java を探すフォルダに登録されないため、`/usr/libexec/java_home` からも見えない

## Gradle が使う JDK の確認

React Native のアプリで行う。

1. ターミナルで、アプリのリポジトリの Android のフォルダに移動する。先にアプリの依存パッケージを導入しておく。Gradle は、導入した依存にある React Native のプラグインを読むため、依存が無いとビルドできない。
   ```bash
   cd {{アプリのリポジトリの android フォルダの場所}}
   ```
   - 想定結果: 何も表示されない
2. Gradle が JDK 17 を見つけることを確かめる。
   ```bash
   ./gradlew -q javaToolchains
   ```
   - 想定結果: 一覧に `Language Version:   17` の行がある

## 共有のエミュレーターの作成

Mac ごとに一度だけ行う。画面の大きさは、最も多く使われると想定する Pixel 10a にする。Pixel 10a の機器の定義は、Android SDK の Command-line Tools 24.0 以降に含まれる。Homebrew がコマンドの検索パスに置く AVD の管理コマンドは自身の SDK の場所を見て、導入したシステムイメージを見つけられないため、SDK の中の AVD の管理コマンドを、場所を指定して実行する。

1. 共有のエミュレーターが、この Mac にあるかを確かめる。
   ```bash
   emulator -list-avds
   ```
   - 想定結果: AVD の名前の一覧が表示される。`Pixel_10a_API_36` がある場合は、手順 2 と手順 3 を行わない
2. `Pixel_10a_API_36` が無い場合は、AVD を作る。
   ```bash
   echo no | "$ANDROID_HOME/cmdline-tools/24.0/bin/avdmanager" create avd \
     -n Pixel_10a_API_36 -k "system-images;android-36;google_apis;arm64-v8a" -d pixel_10a &&
     echo "AVD の作成に成功した"
   ```
   - 想定結果: `AVD の作成に成功した` が表示される
3. 手順 2 を行った場合は、画面の大きさの設定を確かめる。
   ```bash
   grep -E '^hw\.lcd\.(width|height|density)=' ~/.android/avd/Pixel_10a_API_36.avd/config.ini
   ```
   - 想定結果: `hw.lcd.density=420`・`hw.lcd.height=2424`・`hw.lcd.width=1080` が表示される

## エミュレーターの起動

React Native のアプリを実行する場合は、Android の実行のコマンドより先に起動する。実行のコマンドもエミュレーターを起動するが、待ち時間が 30 秒で打ち切られ、起動に時間がかかると間に合わないためである。

1. ターミナルで、エミュレーターを起動する。置き換える値は、`emulator -list-avds` で確認する。
   ```bash
   emulator -avd {{AVD の名前}}
   ```
   - 想定結果: エミュレーターのウィンドウが開く

購入の確認に使う Google Play ストア入りのエミュレーターは、[Android の購入の確認](../purchase-check/android.md) の「エミュレーターの準備」で作る。

## 実機の開発者向けオプションと USB デバッグ

1. 端末の「設定」の「デバイス情報」で、「ビルド番号」を 7 回押す。端末によって「デバイス情報」の場所は違う。
   - 想定結果: 「開発者向けオプションが有効になりました」と表示される
2. 「設定」の「システム」の「開発者向けオプション」で、「USB デバッグ」をオンにする。
   - 想定結果: 「USB デバッグ」がオンになる
3. 端末を Mac に USB でつなぐ。
   - 想定結果: 端末に USB デバッグを許可するかを尋ねる画面が表示される
4. 端末の画面で「OK」を押す。
   - 想定結果: 確認の画面が閉じる
5. Mac のターミナルで、端末が認識されたことを確かめる。
   ```bash
   adb devices
   ```
   - 想定結果: `List of devices attached` の下に、端末のシリアル番号と `device` が表示される

## 1Password CLI の準備

Mac ごとに初回だけ行う。リリースビルドの署名の鍵とパスワードを、1Password から渡すために使う。

1. ターミナルで、1Password のアプリを導入する。
   ```bash
   brew install --cask 1password
   ```
   - 想定結果: エラーが表示されずに終わる
2. 1Password のアプリを開き、サインインする。
   - 想定結果: 項目の一覧が表示される
3. 1Password CLI を導入する。
   ```bash
   brew install --cask 1password-cli
   ```
   - 想定結果: エラーが表示されずに終わる
4. 1Password のアプリで command キーと `,` キーを押し、「開発者」の「1Password CLIと連携する」をオンにする。
   - 想定結果: 「1Password CLIと連携する」がオンになる
5. ターミナルで、CLI がアプリと連携できることを確かめる。承認の画面が表示されたら許可する。
   ```bash
   op vault list
   ```
   - 想定結果: 保管庫の ID と名前の一覧が表示される

## リリースビルドの作成

React Native のアプリのリリースビルドを手元で作る。先に、[Google Play の初回の設定](../google-play/initial-setup.md) の「リリースの署名の設定」を終えておく。`{{Android のフォルダの場所}}`、`{{Gradle のタスク}}`、`{{成果物のフォルダ}}` は、アプリのリポジトリの手順書で確認する (例: タスクは AAB なら `bundleRelease`、APK なら `assembleRelease`)。

1. ターミナルで、Android のフォルダに移動する。

   ```bash
   cd {{Android のフォルダの場所}}
   ```

   - 想定結果: 何も表示されない
2. ビルドする。このコマンドは、鍵のファイルを一時フォルダに取り出し、パスワードを環境変数で渡してビルドし、終わると鍵のファイルを削除する。1Password の承認の画面が表示されたら許可する。承認しないまま時間がたつと `authorization timeout` で失敗する。Sentry にソースマップをアップロードするアプリで、提出しない検証のためのビルドは、`op run` の前に `SENTRY_DISABLE_AUTO_UPLOAD=true ` を足す。

   ```bash
   (
     d=$(mktemp -d) || exit 1
     trap 'rm -f "$d/upload.keystore"; rmdir "$d"' EXIT
     op read --out-file "$d/upload.keystore" "op://{{保管庫の ID}}/{{項目の ID}}/{{鍵のファイル名}}" >/dev/null || exit 1
     ORG_GRADLE_PROJECT_{{接頭辞}}_UPLOAD_STORE_FILE="$d/upload.keystore" \
     ORG_GRADLE_PROJECT_{{接頭辞}}_UPLOAD_KEY_ALIAS="{{鍵の別名}}" \
     ORG_GRADLE_PROJECT_{{接頭辞}}_UPLOAD_STORE_PASSWORD="op://{{保管庫の ID}}/{{項目の ID}}/password" \
     ORG_GRADLE_PROJECT_{{接頭辞}}_UPLOAD_KEY_PASSWORD="op://{{保管庫の ID}}/{{項目の ID}}/password" \
     op run -- ./gradlew {{Gradle のタスク}} --no-daemon
   )
   ```

   - 想定結果: `BUILD SUCCESSFUL` が表示される
3. 成果物ができたことを確かめる。

   ```bash
   ls {{成果物のフォルダ}}
   ```

   - 想定結果: AAB か APK のファイルが表示される
