# UO.GlobalChatLeaveChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

グローバル チャット チャネルからの退出を要求します。

## 正確な構文

```text
UO.GlobalChatLeaveChannel() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- GlobalChatLeave は Send_ChatLeaveChannelCommand を送信します。ローカル チャネル名は、チャット データが処理された後に変更されます。
- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

グローバル チャット チャネルからの退出を要求します。

GlobalChatLeave は Send_ChatLeaveChannelCommand を送信します。ローカル チャネル名は、チャット データが処理された後に変更されます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GlobalChatLeave

GlobalChatLeave は Send_ChatLeaveChannelCommand を送信します。ローカル チャネル名は、チャット データが処理された後に変更されます。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GlobalChatLeave`.

例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# グローバル チャット チャネルからの退出を要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # グローバル チャット チャネルからの退出を要求します。

    # グローバル チャット チャネルからの退出を要求します。
    UO.GlobalChatLeaveChannel()
End Sub
```

**パラメーターと実行の説明:**

- グローバル チャット チャネルからの退出を要求します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# グローバル チャット チャネルからの退出を要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # GlobalChatLeave は Send_ChatLeaveChannelCommand を送信します。ローカルチャンネル名は次の後に変更されます。
    # チャットデータを処理しています。

    # GlobalChatLeave は Send_ChatLeaveChannelCommand を送信します。ローカル チャネル名は、チャット データが処理された後に変更されます。
    UO.Print(UO.GlobalChatActiveChannel())
    UO.GlobalChatLeaveChannel()
End Sub
```

**パラメーターと実行の説明:**

- GlobalChatLeave は Send_ChatLeaveChannelCommand を送信します。ローカル チャネル名は、チャット データが処理された後に変更されます。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# グローバル チャット チャネルからの退出を要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止の終了はリクエストが完了したことを証明するものではありません
    # サーバー。

    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。
    UO.GlobalChatLeaveChannel()
    UO.Wait(500)
    UO.Print(UO.GlobalChatActiveChannel())
End Sub
```

**パラメーターと実行の説明:**

- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

---

[ru](API-UO-GlobalChatLeaveChannel) · [en](API-UO-GlobalChatLeaveChannel-en) · [uk](API-UO-GlobalChatLeaveChannel-uk) · [de](API-UO-GlobalChatLeaveChannel-de) · [fr](API-UO-GlobalChatLeaveChannel-fr) · [it](API-UO-GlobalChatLeaveChannel-it) · [es](API-UO-GlobalChatLeaveChannel-es) · [zh-tw](API-UO-GlobalChatLeaveChannel-zh-tw) · [ja](API-UO-GlobalChatLeaveChannel-ja) · [ko](API-UO-GlobalChatLeaveChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
