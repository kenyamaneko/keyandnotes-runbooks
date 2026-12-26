# iOS のシミュレータと実機の準備

## 目的

テストで使う共有のシミュレータを用意し、残った複製を削除する。実機の iPhone のデベロッパモードを有効にする。

## 始める前に必要なもの

- macOS の Mac と Xcode (26.4.1 で確認)
- デベロッパモードを有効にする場合は、iPhone と、Mac につなぐケーブル
- 入力する値
  - `{{プロセス ID}}` と `{{UDID}}`：シミュレータの一覧の、複製の行で確認する

## 注意書き

- コマンドがエラーを表示したら、エラーの内容に従って原因を直し、同じコマンドを実行し直す
- 共有のシミュレータは、複数のアプリで使うため、作り直したり設定を変えたりしない
- テストは共有のシミュレータの複製を使う。共有のシミュレータそのものは起動しない
- シミュレータの削除は取り消せない

## 共有のシミュレータの作成

Mac ごとに一度だけ行う。

1. ターミナルで、シミュレータの一覧を表示する。
   ```bash
   xcrun simctl list devices
   ```
   - 想定結果: シミュレータの名前の一覧が表示される
2. 一覧に `iPhone_17e_iOS_26.4` が無い場合は、作る。
   ```bash
   xcrun simctl create "iPhone_17e_iOS_26.4" com.apple.CoreSimulator.SimDeviceType.iPhone-17e com.apple.CoreSimulator.SimRuntime.iOS-26-4
   ```
   - 想定結果: UDID が 1 行表示される
3. 一覧に `iPhone_SE_(3rd_generation)_iOS_26.4` が無い場合は、作る。
   ```bash
   xcrun simctl create "iPhone_SE_(3rd_generation)_iOS_26.4" com.apple.CoreSimulator.SimDeviceType.iPhone-SE-3rd-generation com.apple.CoreSimulator.SimRuntime.iOS-26-4
   ```
   - 想定結果: UDID が 1 行表示される
4. 一覧に `iPhone_17_Pro_Max_iOS_26.4` が無い場合は、作る。
   ```bash
   xcrun simctl create "iPhone_17_Pro_Max_iOS_26.4" com.apple.CoreSimulator.SimDeviceType.iPhone-17-Pro-Max com.apple.CoreSimulator.SimRuntime.iOS-26-4
   ```
   - 想定結果: UDID が 1 行表示される
5. 共有のシミュレータがそろい、停止していることを確かめる。
   ```bash
   xcrun simctl list devices available | grep '_iOS_26.4 '
   ```
   - 想定結果: `iPhone_17e_iOS_26.4`・`iPhone_SE_(3rd_generation)_iOS_26.4`・`iPhone_17_Pro_Max_iOS_26.4` の行が表示され、どの行も終わりが `(Shutdown)` になっている。`(Booted)` の行は、ほかの作業が使っている

## 残ったシミュレータの複製の削除

テストは、共有のシミュレータを実行ごとに複製して使い、終わると削除する。実行が強制終了されると複製が残る。複製の名前は、末尾が `_clone_{{プロセス ID}}` か `-test-{{プロセス ID}}` である。複製が複数ある場合は、複製ごとに手順 2 から手順 4 を行う。

1. ターミナルで、残った複製を探す。
   ```bash
   xcrun simctl list devices | grep -E '(_clone_|-test-)[0-9]+ '
   ```
   - 想定結果: 何も表示されない場合は、残った複製が無いため、手順 2 から手順 5 を行わない。行が表示された場合は、名前の末尾の番号がプロセス ID、名前の後の括弧の中が UDID である
2. 複製が表示された場合は、複製を作ったプロセスが無いことを確かめる。
   ```bash
   ps -p {{プロセス ID}}
   ```
   - 想定結果: ヘッダーの行だけが表示される。プロセスが表示された場合は、実行中のテストの複製のため、削除しない
3. 手順 2 でプロセスが無かった複製を停止する。
   ```bash
   xcrun simctl shutdown {{UDID}}
   ```
   - 想定結果: 何も表示されない。複製が停止済みで停止が失敗した場合も、次の手順へ進む
4. 手順 3 の複製を削除する。
   ```bash
   xcrun simctl delete {{UDID}}
   ```
   - 想定結果: 何も表示されない
5. 残った複製が無いことを確かめる。
   ```bash
   xcrun simctl list devices | grep -E '(_clone_|-test-)[0-9]+ '
   ```
   - 想定結果: 実行中のテストの複製のほかは、何も表示されない

## 実機のデベロッパモード

1. iPhone を Mac にケーブルでつなぐ。
   - 想定結果: 初めてつなぐ場合は、iPhone にこのコンピュータを信頼するかを尋ねる画面が表示される
2. 信頼するかを尋ねる画面が表示された場合は、「信頼」を押す。
   - 想定結果: パスコードの入力の画面が表示される
3. パスコードの入力を求められた場合は、入力する。
   - 想定結果: 確認の画面が閉じる
4. ターミナルで、Xcode を開く。
   ```bash
   open -a Xcode
   ```
   - 想定結果: Xcode が起動する
5. iPhone の「設定」の「プライバシーとセキュリティ」の「デベロッパモード」を開く。
   - 想定結果: 「デベロッパモード」の切り替えが表示される。オンの場合は、手順 6 から手順 10 を行わない
6. 「デベロッパモード」をオンにする。
   - 想定結果: 再起動を求める画面が表示される
7. 「再起動」を押す。
   - 想定結果: iPhone が再起動し、ロック画面が表示される
8. 上にスワイプしてロックを解除する。
   - 想定結果: デベロッパモードを有効にするかの確認が表示される
9. 確認の画面で、「有効にする」を押す。
   - 想定結果: パスコードの入力の画面が表示される
10. パスコードを入力する。
    - 想定結果: 「デベロッパモード」がオンになる

## Xcode のワークスペースを開く

`{{ワークスペースの場所}}` は、アプリのリポジトリの手順書で確認する。

1. ターミナルで、ワークスペースを開く。

   ```bash
   open {{ワークスペースの場所}}
   ```

   - 想定結果: Xcode にワークスペースが開く

## Xcode への Apple Account の追加

Apple Account が Xcode に無いときに行う。

1. Xcode のメニュー「Xcode」の「Settings」の「Apple Accounts」を開く。
   - 想定結果: Apple Account の一覧が表示される。使う Apple Account が一覧にあるときは、残りの手順を行わない
2. 「Add Apple Account」を押す。
   - 想定結果: サインインの画面が表示される
3. サインインする。
   - 想定結果: 一覧に Apple Account が表示される
