# UO.GlobalChatActiveChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ChatManager.CurrentChannelNameと読みます。

## 正確な構文

```text
UO.GlobalChatActiveChannel() -> Any
```

## パラメーター

引数はありません。

## 戻り値

String - CurrentChannelName、またはチャネルが選択されていない場合は空の行。

## 動作

- ChatManager.CurrentChannelNameと読みます。空行 - 名前もエラーコードもありません。チャンネル自体は入力されません。
- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

ChatManager.CurrentChannelNameと読みます。

ChatManager.CurrentChannelNameと読みます。空行 - 名前もエラーコードもありません。チャンネル自体は入力されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GlobalChatActiveChannel

ChatManager.CurrentChannelNameと読みます。空行 - 名前もエラーコードもありません。チャンネル自体は入力されません。

String - CurrentChannelName、またはチャネルが選択されていない場合は空の行。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GlobalChatActiveChannel`.

現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。


## 使用例

### 直接電話

```vb
# 直接電話
#
# ChatManager.CurrentChannelNameと読みます。
#
# String - CurrentChannelName、またはチャネルが選択されていない場合は空の行。

Sub Main()
    # ChatManager.CurrentChannelNameと読みます。

    # ChatManager.CurrentChannelNameと読みます。
    UO.Print(UO.GlobalChatActiveChannel())
End Sub
```

**パラメーターと実行の説明:**

- ChatManager.CurrentChannelNameと読みます。

### 明示的なオプション

```vb
# 明示的なオプション
#
# ChatManager.CurrentChannelNameと読みます。
#
# String - CurrentChannelName、またはチャネルが選択されていない場合は空の行。

Sub Main()
    # ChatManager.CurrentChannelNameと読みます。空行 - 名前もエラーコードもありません。への入り口
    # チャネル自体は実行されません。

    # ChatManager.CurrentChannelNameと読みます。空行 - 名前もエラーコードもありません。チャンネル自体は入力されません。
    Dim channel = UO.GlobalChatActiveChannel()
    If Len(channel) > 0 Then
        UO.Print(channel)
    End If
End Sub
```

**パラメーターと実行の説明:**

- ChatManager.CurrentChannelNameと読みます。空行 - 名前もエラーコードもありません。チャンネル自体は入力されません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# ChatManager.CurrentChannelNameと読みます。
#
# String - CurrentChannelName、またはチャネルが選択されていない場合は空の行。

Sub Main()
    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。別々の
    # 測定値ではさまざまな状態がわかります。

    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。
    Dim before = UO.GlobalChatActiveChannel()
    UO.Wait(500)
    Dim after = UO.GlobalChatActiveChannel()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**パラメーターと実行の説明:**

- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

---

[ru](API-UO-GlobalChatActiveChannel) · [en](API-UO-GlobalChatActiveChannel-en) · [uk](API-UO-GlobalChatActiveChannel-uk) · [de](API-UO-GlobalChatActiveChannel-de) · [fr](API-UO-GlobalChatActiveChannel-fr) · [it](API-UO-GlobalChatActiveChannel-it) · [es](API-UO-GlobalChatActiveChannel-es) · [zh-tw](API-UO-GlobalChatActiveChannel-zh-tw) · [ja](API-UO-GlobalChatActiveChannel-ja) · [ko](API-UO-GlobalChatActiveChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
