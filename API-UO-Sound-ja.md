# UO.Sound

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントリソースからIDによるサウンドを再生します。

## 正確な構文

```text
UO.Sound(soundId:Any) -> Unit
```

## パラメーター

- `soundId` — Integer ID サウンド リソース UO; WAV や duration へのパスではありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteLegacyManualAlias は bridge.PlaySound を呼び出し、RequireGameView("PlaySound").Audio.PlaySound(sound) がゲーム スレッドで実行されます。
- audio でグラフィックス ウィンドウが開いている必要があります。 GUI 欠落エラーにより通話が終了する場合があります。この Unit コマンドは再生結果を返しません。ローカル ファイルの場合は、PlayWav を使用します。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

クライアントリソースからIDによるサウンドを再生します。

ExecuteLegacyManualAlias は bridge.PlaySound を呼び出し、RequireGameView("PlaySound").Audio.PlaySound(sound) がゲーム スレッドで実行されます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. PlaySound

ExecuteLegacyManualAlias は bridge.PlaySound を呼び出し、RequireGameView("PlaySound").Audio.PlaySound(sound) がゲーム スレッドで実行されます。

audio でグラフィックス ウィンドウが開いている必要があります。 GUI 欠落エラーにより通話が終了する場合があります。この Unit コマンドは再生結果を返しません。ローカル ファイルの場合は、PlayWav を使用します。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `PlaySound`.

#### 3. RequireGameView

audio でグラフィックス ウィンドウが開いている必要があります。 GUI 欠落エラーにより通話が終了する場合があります。この Unit コマンドは再生結果を返しません。ローカル ファイルの場合は、PlayWav を使用します。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `RequireGameView`.

audio でグラフィックス ウィンドウが開いている必要があります。 GUI 欠落エラーにより通話が終了する場合があります。この Unit コマンドは再生結果を返しません。ローカル ファイルの場合は、PlayWav を使用します。


## 使用例

### 直接電話

```vb
# 直接電話
#
# クライアントリソースからIDによるサウンドを再生します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # クライアントリソースからIDによるサウンドを再生します。

    # クライアントリソースからIDによるサウンドを再生します。
    UO.Sound(0x0040)
End Sub
```

**パラメーターと実行の説明:**

- クライアントリソースからIDによるサウンドを再生します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# クライアントリソースからIDによるサウンドを再生します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ExecuteLegacyManualAlias は bridge.PlaySound を呼び出します。
    # RequireGameView("PlaySound").Audio.PlaySound(sound)はゲームスレッド上で実行されます。

    # ExecuteLegacyManualAlias は bridge.PlaySound を呼び出し、RequireGameView("PlaySound").Audio.PlaySound(sound) がゲーム スレッドで実行されます。
    Dim soundId = 0x0040
    UO.Sound(soundId)
End Sub
```

**パラメーターと実行の説明:**

- ExecuteLegacyManualAlias は bridge.PlaySound を呼び出し、RequireGameView("PlaySound").Audio.PlaySound(sound) がゲーム スレッドで実行されます。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# クライアントリソースからIDによるサウンドを再生します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # audio でグラフィックス ウィンドウが開いている必要があります。 GUI 欠落エラーにより通話が終了する場合があります。
    # この Unit コマンドは再生結果を返しません。ローカルファイルの使用の場合
    # PlayWav.

    # audio でグラフィックス ウィンドウが開いている必要があります。 GUI 欠落エラーにより通話が終了する場合があります。この Unit コマンドは再生結果を返しません。ローカル ファイルの場合は、PlayWav を使用します。
    UO.Sound(0x0040)
    UO.Wait(250)
    UO.Print("Sound request made")
End Sub
```

**パラメーターと実行の説明:**

- audio でグラフィックス ウィンドウが開いている必要があります。 GUI 欠落エラーにより通話が終了する場合があります。この Unit コマンドは再生結果を返しません。ローカル ファイルの場合は、PlayWav を使用します。

---

[ru](API-UO-Sound) · [en](API-UO-Sound-en) · [uk](API-UO-Sound-uk) · [de](API-UO-Sound-de) · [fr](API-UO-Sound-fr) · [it](API-UO-Sound-it) · [es](API-UO-Sound-es) · [zh-tw](API-UO-Sound-zh-tw) · [ja](API-UO-Sound-ja) · [ko](API-UO-Sound-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
