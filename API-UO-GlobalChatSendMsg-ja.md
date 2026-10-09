# UO.GlobalChatSendMsg

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

グローバル チャットにメッセージを送信します。

## 正確な構文

```text
UO.GlobalChatSendMsg(MsgText:Any) -> Unit
```

## パラメーター

- `MsgText` — ToString 経由でテキストメッセージを送信します。送信済みとして保存されます。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- 送信テキストとともに Send_ChatMessageCommand を送信します。チャネルはクライアント/サーバーのチャット状態を使用します。チーム自体がチャンネルを選択するわけではありません。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

グローバル チャットにメッセージを送信します。

送信テキストとともに Send_ChatMessageCommand を送信します。チャネルはクライアント/サーバーのチャット状態を使用します。チーム自体がチャンネルを選択するわけではありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GlobalChatSend

送信テキストとともに Send_ChatMessageCommand を送信します。チャネルはクライアント/サーバーのチャット状態を使用します。チーム自体がチャンネルを選択するわけではありません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GlobalChatSend`.

Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# グローバル チャットにメッセージを送信します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # グローバル チャットにメッセージを送信します。

    # グローバル チャットにメッセージを送信します。
    UO.GlobalChatSendMsg("Hello")
End Sub
```

**パラメーターと実行の説明:**

- グローバル チャットにメッセージを送信します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# グローバル チャットにメッセージを送信します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 送信テキストとともに Send_ChatMessageCommand を送信します。チャネルはチャット状態を使用します
    # クライアント/サーバー。チーム自体がチャンネルを選択するわけではありません。

    # 送信テキストとともに Send_ChatMessageCommand を送信します。チャネルはクライアント/サーバーのチャット状態を使用します。チーム自体がチャンネルを選択するわけではありません。
    Dim message = "Hello"
    If UO.IsOnline() Then
        UO.GlobalChatSendMsg(message)
    End If
End Sub
```

**パラメーターと実行の説明:**

- 送信テキストとともに Send_ChatMessageCommand を送信します。チャネルはクライアント/サーバーのチャット状態を使用します。チーム自体がチャンネルを選択するわけではありません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# グローバル チャットにメッセージを送信します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。組み込みの待機
    # 確認はありません。

    # Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。
    SendText("Hello")
End Sub

Sub SendText(message)
    # この例では、API ではなく、空の行をスキップします。
    If Len(message) > 0 Then
        UO.GlobalChatSendMsg(message)
    End If
End Sub
```

**パラメーターと実行の説明:**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

---

[ru](API-UO-GlobalChatSendMsg) · [en](API-UO-GlobalChatSendMsg-en) · [uk](API-UO-GlobalChatSendMsg-uk) · [de](API-UO-GlobalChatSendMsg-de) · [fr](API-UO-GlobalChatSendMsg-fr) · [it](API-UO-GlobalChatSendMsg-it) · [es](API-UO-GlobalChatSendMsg-es) · [zh-tw](API-UO-GlobalChatSendMsg-zh-tw) · [ja](API-UO-GlobalChatSendMsg-ja) · [ko](API-UO-GlobalChatSendMsg-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
