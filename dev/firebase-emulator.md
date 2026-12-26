# Firebase のエミュレーターが使う Java の導入

## 目的

Firestore などの Firebase のエミュレーターが使う Java を、Mac に入れる。

## 始める前に必要なもの

- macOS の Mac。コマンドは Apple Silicon の Mac を前提にする。Intel Mac では `/opt/homebrew` が `/usr/local` に変わる
- Homebrew
- 入力する値
  - `{{Java のバージョン}}`: アプリのリポジトリの手順書で確認する

## 注意書き

- コマンドがエラーを表示したら、エラーの内容に従って原因を直し、同じコマンドを実行し直す

## 手順

1. Java を入れる。

   ```sh
   brew install openjdk@{{Java のバージョン}}
   ```

   - 想定結果: エラーが表示されずに終わる
2. Java のバージョンを確かめる。

   ```sh
   /opt/homebrew/opt/openjdk@{{Java のバージョン}}/bin/java -version
   ```

   - 想定結果: `openjdk version "{{Java のバージョン}}` で始まる行が表示される
