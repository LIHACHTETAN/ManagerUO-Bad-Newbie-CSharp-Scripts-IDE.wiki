[Українська](Settings-and-Profiles) · [Русский](RU-Settings-and-Profiles) · [English](EN-Settings-and-Profiles) · [Deutsch](DE-Settings-and-Profiles) · [Français](FR-Settings-and-Profiles) · [Italiano](IT-Settings-and-Profiles) · [Español](ES-Settings-and-Profiles) · [繁體中文](ZH-TW-Settings-and-Profiles) · [日本語](JA-Settings-and-Profiles) · [한국어](KO-Settings-and-Profiles)

# 設定とプロファイル


## 保存領域

一部のパラメータはインストールに対してグローバルであり、一部はキャラクター プロファイルに保存されます。

### キャラクタープロフィール

- 選択されたAutoLoad-ファイル;
- オブジェクトのローカル署名。
- ほとんどのゲームインターフェイス設定。
- 特定のキャラクターのレイアウトとパラメーター。

### グローバル設定

- 制限 FPS および関連する一般的な設置パラメータ。
- プロファイルを切り替えるときに保存する必要がある設定。

## 適用する

設定ページの**適用**は次のとおりです。

1. フィールドとチェックボックスの現在の状態を読み取ります。
2. 設定をアクティブなクライアントに適用します。
3. それらを正しいプロフィール領域に書き留めてください。
4. 再度ページを開いたときにチェックボックスをリセットしないでください。

## 重要な修正

- 実験的フラグは適用後に保存されます。
- FPS は再起動後に自然に 60 に戻りません。
- クリック自動移動を無効にすると、すでにスケジュールされた継続が停止します。
- 標準の UO ホットキーを無効にしても、カスタム割り当ては削除されません。
- Auto Open Doors は特定の serial ドアを使用し、繰り返しのリクエストを制限します。

## バックアップ

更新する前に、設定ディレクトリと独自のスクリプトをコピーしてください。プロファイルをクリアせずに投稿しないでください。プロファイルには、キャラクター名、サーバー アドレス、パス、カスタム マクロが含まれている可能性があります。

[ホーム](JA-Home) · [C#](JA-CSharp-Language-Manual) ​​· [IDE](JA-CSharp-IDE) · [API](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes)

<!-- MANAGER-PORTABLE -->
<a name="manager-data"></a>
## マネージャー：削除とローカルデータ

プロファイルのカードで削除を選ぶか、グループを選んで削除します。確認画面には対象名が表示されます。グループの削除では所属プロファイルも削除され、スクリプトファイルはディスクに残ります。

先に稼働中のセッションを停止してください。稼働中のプロファイルや所属グループは削除できません。確認を取り消すとデータは維持されます。

既定の Game Manager フォルダーは Manager の隣にあり、設定、レイアウト、WebView2 データと新しい認証情報を保存します。Credentials のパスワードは Windows DPAPI で暗号化されます。別の Windows ユーザーやコンピューターでは再入力が必要です。以前の Windows Credential Manager の記録は置き換えるまで読み取れます。

[コマンドのモードとオフライン IDE](JA-Command-Modes-and-Offline-IDE)
