# UO.HelpRequest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

サーバーのヘルプ メニューを要求します。

## 正確な構文

```text
UO.HelpRequest() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteClientApiCompatibility は HelpRequest を呼び出し、Invoke を介して GameActions.RequestHelp を送信します。メニューの内容はサーバーによって決定されます。
- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

サーバーのヘルプ メニューを要求します。

ExecuteClientApiCompatibility は HelpRequest を呼び出し、Invoke を介して GameActions.RequestHelp を送信します。メニューの内容はサーバーによって決定されます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. HelpRequest

ExecuteClientApiCompatibility は HelpRequest を呼び出し、Invoke を介して GameActions.RequestHelp を送信します。メニューの内容はサーバーによって決定されます。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `HelpRequest`.

例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# サーバーのヘルプ メニューを要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # サーバーのヘルプ メニューを要求します。

    # サーバーのヘルプ メニューを要求します。
    UO.HelpRequest()
End Sub
```

**パラメーターと実行の説明:**

- サーバーのヘルプ メニューを要求します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# サーバーのヘルプ メニューを要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ExecuteClientApiCompatibility は HelpRequest を呼び出し、Invoke 経由で送信します。
    # GameActions.RequestHelp。メニューの内容はサーバーによって決定されます。

    # ExecuteClientApiCompatibility は HelpRequest を呼び出し、Invoke を介して GameActions.RequestHelp を送信します。メニューの内容はサーバーによって決定されます。
    If UO.IsOnline() Then
        UO.HelpRequest()
    End If
End Sub
```

**パラメーターと実行の説明:**

- ExecuteClientApiCompatibility は HelpRequest を呼び出し、Invoke を介して GameActions.RequestHelp を送信します。メニューの内容はサーバーによって決定されます。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# サーバーのヘルプ メニューを要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止の終了はリクエストが完了したことを証明するものではありません
    # サーバー。

    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。
    If UO.IsOnline() Then
        UO.HelpRequest()
        UO.Print("Help requested")
    End If
End Sub
```

**パラメーターと実行の説明:**

- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

---

[ru](API-UO-HelpRequest) · [en](API-UO-HelpRequest-en) · [uk](API-UO-HelpRequest-uk) · [de](API-UO-HelpRequest-de) · [fr](API-UO-HelpRequest-fr) · [it](API-UO-HelpRequest-it) · [es](API-UO-HelpRequest-es) · [zh-tw](API-UO-HelpRequest-zh-tw) · [ja](API-UO-HelpRequest-ja) · [ko](API-UO-HelpRequest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
