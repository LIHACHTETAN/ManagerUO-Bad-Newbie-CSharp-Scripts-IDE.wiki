# UO.GlobalChatJoinChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

グローバル チャット チャネルへの参加を要求します。

## 正確な構文

```text
UO.GlobalChatJoinChannel(ChName:Any) -> Unit
```

## パラメーター

- `ChName` — ToString 経由でテキストメッセージを送信します。送信済みとして保存されます。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- 渡されたチャネル名を使用して Send_ChatJoinCommand を送信します。チャネルの存在と入る許可はサーバーによって決定されます。ローカルのアクティブなチャネルの名前は個別に読み取られます。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

グローバル チャット チャネルへの参加を要求します。

渡されたチャネル名を使用して Send_ChatJoinCommand を送信します。チャネルの存在と入る許可はサーバーによって決定されます。ローカルのアクティブなチャネルの名前は個別に読み取られます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GlobalChatJoin

渡されたチャネル名を使用して Send_ChatJoinCommand を送信します。チャネルの存在と入る許可はサーバーによって決定されます。ローカルのアクティブなチャネルの名前は個別に読み取られます。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GlobalChatJoin`.

Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# グローバル チャット チャネルへの参加を要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # グローバル チャット チャネルへの参加を要求します。

    # グローバル チャット チャネルへの参加を要求します。
    UO.GlobalChatJoinChannel("General")
End Sub
```

**パラメーターと実行の説明:**

- グローバル チャット チャネルへの参加を要求します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# グローバル チャット チャネルへの参加を要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 渡されたチャネル名を使用して Send_ChatJoinCommand を送信します。 チャネルの可用性とエントリの許可
    # サーバーを定義します。ローカルのアクティブなチャネルの名前は個別に読み取られます。

    # 渡されたチャネル名を使用して Send_ChatJoinCommand を送信します。チャネルの存在と入る許可はサーバーによって決定されます。ローカルのアクティブなチャネルの名前は個別に読み取られます。
    Dim message = "General"
    If UO.IsOnline() Then
        UO.GlobalChatJoinChannel(message)
    End If
End Sub
```

**パラメーターと実行の説明:**

- 渡されたチャネル名を使用して Send_ChatJoinCommand を送信します。チャネルの存在と入る許可はサーバーによって決定されます。ローカルのアクティブなチャネルの名前は個別に読み取られます。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# グローバル チャット チャネルへの参加を要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。組み込みの待機
    # 確認はありません。

    # Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。
    SendText("General")
End Sub

Sub SendText(message)
    # この例では、API ではなく、空の行をスキップします。
    If Len(message) > 0 Then
        UO.GlobalChatJoinChannel(message)
    End If
End Sub
```

**パラメーターと実行の説明:**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

---

[ru](API-UO-GlobalChatJoinChannel) · [en](API-UO-GlobalChatJoinChannel-en) · [uk](API-UO-GlobalChatJoinChannel-uk) · [de](API-UO-GlobalChatJoinChannel-de) · [fr](API-UO-GlobalChatJoinChannel-fr) · [it](API-UO-GlobalChatJoinChannel-it) · [es](API-UO-GlobalChatJoinChannel-es) · [zh-tw](API-UO-GlobalChatJoinChannel-zh-tw) · [ja](API-UO-GlobalChatJoinChannel-ja) · [ko](API-UO-GlobalChatJoinChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
