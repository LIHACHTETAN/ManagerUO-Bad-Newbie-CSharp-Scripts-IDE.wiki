# UO.GlobalChatChannelsList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。

## 正確な構文

```text
UO.GlobalChatChannelsList() -> Any
```

## パラメーター

引数はありません。

## 戻り値

名前順に並べ替えられたチャンネル名の Array 行。空のローカル テーブルは空の配列を生成します。

## 動作

- Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。このリストはクライアントに認識されており、サーバーが更新されるまで完成しない可能性があります。
- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。

Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。このリストはクライアントに認識されており、サーバーが更新されるまで完成しない可能性があります。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GlobalChatChannels

Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。このリストはクライアントに認識されており、サーバーが更新されるまで完成しない可能性があります。

名前順に並べ替えられたチャンネル名の Array 行。空のローカル テーブルは空の配列を生成します。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GlobalChatChannels`.

現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。


## 使用例

### 直接電話

```vb
# 直接電話
#
# Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。
#
# 名前順に並べ替えられたチャンネル名の Array 行。空のローカル テーブルは空のテーブルを生成します。
# 配列。

Sub Main()
    # Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。

    # Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。
    Dim channels = UO.GlobalChatChannelsList()
    UO.Print(UO.GetArrayLength(channels))
End Sub
```

**パラメーターと実行の説明:**

- Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。
#
# 名前順に並べ替えられたチャンネル名の Array 行。空のローカル テーブルは空のテーブルを生成します。
# 配列。

Sub Main()
    # Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。リストはクライアントに知られており、
    # サーバーが更新されるまで完了しない可能性があります。

    # Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。このリストはクライアントに認識されており、サーバーが更新されるまで完成しない可能性があります。
    Dim channels = UO.GlobalChatChannelsList()
    If UO.GetArrayLength(channels) > 0 Then
        UO.Print(channels[0])
    End If
End Sub
```

**パラメーターと実行の説明:**

- Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。このリストはクライアントに認識されており、サーバーが更新されるまで完成しない可能性があります。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。
#
# 名前順に並べ替えられたチャンネル名の Array 行。空のローカル テーブルは空のテーブルを生成します。
# 配列。

Sub Main()
    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。別々の
    # 測定値ではさまざまな状態がわかります。

    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。
    Dim before = UO.GlobalChatChannelsList()
    UO.Wait(500)
    Dim after = UO.GlobalChatChannelsList()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**パラメーターと実行の説明:**

- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

---

[ru](API-UO-GlobalChatChannelsList) · [en](API-UO-GlobalChatChannelsList-en) · [uk](API-UO-GlobalChatChannelsList-uk) · [de](API-UO-GlobalChatChannelsList-de) · [fr](API-UO-GlobalChatChannelsList-fr) · [it](API-UO-GlobalChatChannelsList-it) · [es](API-UO-GlobalChatChannelsList-es) · [zh-tw](API-UO-GlobalChatChannelsList-zh-tw) · [ja](API-UO-GlobalChatChannelsList-ja) · [ko](API-UO-GlobalChatChannelsList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
