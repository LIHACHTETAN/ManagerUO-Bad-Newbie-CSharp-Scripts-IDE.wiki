# インストールと初回起動

<!-- LOCALIZED-NAVIGATION:START -->
**ナビゲーション:**
- [ガイド](Manual-JA)
- [インストール](JA-Installation)
- [Bad Newbie](JA-Bad-Newbie)
- [Basic Runtime と IDE](JA-Basic)
- [AutoLoad とマクロ](JA-AutoLoad)
- [API マニュアル](JA-API-Manual)
- [完全な Runtime API](Runtime-API-Manual)
- [ビルドとテスト](JA-Build-and-Testing)
- [トラブルシューティング](JA-Troubleshooting)
- [言語](Languages)

**Age of Power:**
- [概要](JA-Age-of-Power)
- [サーバーコマンド](JA-Age-of-Power-Console-Commands)
- [クエスト](JA-Age-of-Power-Quests)
- [クラフト](JA-Age-of-Power-Crafting)
- [リソース](JA-Age-of-Power-Resources)
- [アイテムカタログ](JA-Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->

## 必要な環境とデータ

- Windows x64；
- 完全に展開した配布アーカイブ；
- 正規に入手した Ultima Online のゲームデータ；
- 利用するゲームサーバーのアドレス、ポート、有効なアカウント。

実行用クライアントは Windows x64 NativeAOT アプリケーションです。通常の起動に .NET SDK は必要ありません。.NET SDK や Node.js が必要なのは、ソースからビルドする場合です。

## パッケージを選ぶ

| ディレクトリ | 内容 |
| --- | --- |
| `client` | Bad Newbie、Basic Runtime、Basic IDE、API Manual を含むフルクライアント |
| `client-without-yoko` | Bad Newbie のみで、Basic を含まないクライアント |
| `project` | フル版ソースコード |
| `project-without-yoko` | Basic を含まないソースコード |
| `open-font-pack` | 任意で追加できるオープンライセンスフォント |
| `verification` | ビルド、テスト、パッケージ検証資料 |

2 種類のクライアントを同じフォルダーへ混ぜないでください。古いアーカイブの IDE、Runtime、実行ファイルを新しいクライアントへ上書きすることも避けてください。

## インストール手順

1. アーカイブを、新しい書き込み可能なフォルダーへ展開します。
2. フル機能を使う場合は `client`、Basic が不要なら `client-without-yoko` を開きます。
3. `ClassicUO.exe` を実行します。
4. 求められた場合は、サーバーと互換性のある正規の Ultima Online データフォルダーを指定します。
5. サーバー、ポート、アカウント、キャラクタープロファイルを設定します。
6. ログイン後に Options を開き、Bad Newbie の変更を **Apply** で保存します。

クライアントは、現在の Windows ユーザーが書き込める場所に置いてください。保護されたシステムフォルダーでは、プロファイル、FPS、AutoLoad 選択などを保存できない場合があります。

## ダウンロードの検証

配布物に `.sha256.txt` が付属する場合は、ZIP の SHA-256 を比較します：

```powershell
Get-FileHash .\ClassicUO-BadNewbie-BasicIDE.zip -Algorithm SHA256
```

計算結果は、同じ配布物に添付された値と完全に一致する必要があります。出所不明またはハッシュ不一致のアーカイブは使用しないでください。

## フル版で Basic を初めて使う

1. **Options → Basic IDE** を開きます。
2. 現在のキャラクター用 AutoLoad ファイルを選びます。
3. **Apply** を押します。
4. Basic IDE を開き、スクリプトを新規作成または開きます。
5. `SUB Main()` と `END SUB` があることを確認します。
6. **Run Current Script**、**Start Script (`SUB Main`) / Run Without Debugging**、または **Start Debugging** を使います。

IDE の新規無名ファイルは Save で `Autoload\Scripts` に保存されます。ディスクから開いたファイルは元のパスへ保存されます。

## 更新前のバックアップ

更新前に、次のユーザーデータをバックアップしてください：

- キャラクタープロファイルと設定；
- 自分で作成した `Autoload` 直下のファイル；
- `Autoload\Scripts`；
- `Fonts` に追加した `.ttf`／`.otf`；
- パスワードなどの秘密情報を除いた必要なカスタムデータ。

新しい配布物は別の空フォルダーへ展開し、必要な個人データだけを移す方法を推奨します。古いコンポーネントの混在による API Manual の空表示、状態同期エラー、ショートカット異常を防げます。

[次へ：Bad Newbie](JA-Bad-Newbie)

<!-- LOCALIZED-NAVIGATION:START -->
**ナビゲーション:**
- [ガイド](Manual-JA)
- [インストール](JA-Installation)
- [Bad Newbie](JA-Bad-Newbie)
- [Basic Runtime と IDE](JA-Basic)
- [AutoLoad とマクロ](JA-AutoLoad)
- [API マニュアル](JA-API-Manual)
- [完全な Runtime API](Runtime-API-Manual)
- [ビルドとテスト](JA-Build-and-Testing)
- [トラブルシューティング](JA-Troubleshooting)
- [言語](Languages)

**Age of Power:**
- [概要](JA-Age-of-Power)
- [サーバーコマンド](JA-Age-of-Power-Console-Commands)
- [クエスト](JA-Age-of-Power-Quests)
- [クラフト](JA-Age-of-Power-Crafting)
- [リソース](JA-Age-of-Power-Resources)
- [アイテムカタログ](JA-Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->
