# UO.Resend

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

世界を再同期するリクエストを送信します。

## 正確な構文

```text
UO.Resend() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Resync はゲーム ストリームで NetClient.Socket.Send_Resync を送信します。これは更新リクエストであり、再接続やデータ受信の確認ではありません。
- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

世界を再同期するリクエストを送信します。

Resync はゲーム ストリームで NetClient.Socket.Send_Resync を送信します。これは更新リクエストであり、再接続やデータ受信の確認ではありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. Resync

Resync はゲーム ストリームで NetClient.Socket.Send_Resync を送信します。これは更新リクエストであり、再接続やデータ受信の確認ではありません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Resync`.

例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 世界を再同期するリクエストを送信します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 世界を再同期するリクエストを送信します。

    # 世界を再同期するリクエストを送信します。
    UO.Resend()
End Sub
```

**パラメーターと実行の説明:**

- 世界を再同期するリクエストを送信します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 世界を再同期するリクエストを送信します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Resync はゲーム ストリームで NetClient.Socket.Send_Resync を送信します。これは更新リクエストではなく、
    # 再接続してもデータの受信確認に失敗する。

    # Resync はゲーム ストリームで NetClient.Socket.Send_Resync を送信します。これは更新リクエストであり、再接続やデータ受信の確認ではありません。
    If UO.IsOnline() Then
        UO.Resend()
    End If
End Sub
```

**パラメーターと実行の説明:**

- Resync はゲーム ストリームで NetClient.Socket.Send_Resync を送信します。これは更新リクエストであり、再接続やデータ受信の確認ではありません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 世界を再同期するリクエストを送信します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止の終了はリクエストが完了したことを証明するものではありません
    # サーバー。

    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。
    UO.Resend()
    UO.Wait(500)
    UO.Print(UO.GetX())
End Sub
```

**パラメーターと実行の説明:**

- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

---

[ru](API-UO-Resend) · [en](API-UO-Resend-en) · [uk](API-UO-Resend-uk) · [de](API-UO-Resend-de) · [fr](API-UO-Resend-fr) · [it](API-UO-Resend-it) · [es](API-UO-Resend-es) · [zh-tw](API-UO-Resend-zh-tw) · [ja](API-UO-Resend-ja) · [ko](API-UO-Resend-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
