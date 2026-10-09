# UO.SetPauseScriptOnDisconnectStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

接続が失われたときにスクリプトが一時停止するルールを変更します。

## 正確な構文

```text
UO.SetPauseScriptOnDisconnectStatus(Value:Any) -> Unit
```

## パラメーター

- `Value` — 0 がオフになります。ゼロ以外の整数にはすべてが含まれます。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- SetPauseScriptOnDisconnectStatus は、_manager.PauseScriptsOnDisconnect = enabled != 0 を設定します。すでに実行中のスクリプトは、ここでは PauseResumeScript コマンドを受け取りません。
- クライアントの設定を変更します。この値は接続テストの結果ではなく、サーバーによる処理を確認するものではありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

接続が失われたときにスクリプトが一時停止するルールを変更します。

SetPauseScriptOnDisconnectStatus は、_manager.PauseScriptsOnDisconnect = enabled != 0 を設定します。すでに実行中のスクリプトは、ここでは PauseResumeScript コマンドを受け取りません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. SetPauseScriptOnDisconnectStatus

SetPauseScriptOnDisconnectStatus は、_manager.PauseScriptsOnDisconnect = enabled != 0 を設定します。すでに実行中のスクリプトは、ここでは PauseResumeScript コマンドを受け取りません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SetPauseScriptOnDisconnectStatus`.

クライアントの設定を変更します。この値は接続テストの結果ではなく、サーバーによる処理を確認するものではありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 接続が失われたときにスクリプトが一時停止するルールを変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 接続が失われたときにスクリプトが一時停止するルールを変更します。

    # 接続が失われたときにスクリプトが一時停止するルールを変更します。
    UO.SetPauseScriptOnDisconnectStatus(1)
End Sub
```

**パラメーターと実行の説明:**

- 接続が失われたときにスクリプトが一時停止するルールを変更します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 接続が失われたときにスクリプトが一時停止するルールを変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # SetPauseScriptOnDisconnectStatus は、_manager.PauseScriptsOnDisconnect = enabled != 0 を設定します。すでに
    # 実行中のスクリプトは、ここでは PauseResumeScript コマンドを受け取りません。

    # SetPauseScriptOnDisconnectStatus は、_manager.PauseScriptsOnDisconnect = enabled != 0 を設定します。すでに実行中のスクリプトは、ここでは PauseResumeScript コマンドを受け取りません。
    UO.SetPauseScriptOnDisconnectStatus(0)
End Sub
```

**パラメーターと実行の説明:**

- SetPauseScriptOnDisconnectStatus は、_manager.PauseScriptsOnDisconnect = enabled != 0 を設定します。すでに実行中のスクリプトは、ここでは PauseResumeScript コマンドを受け取りません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 接続が失われたときにスクリプトが一時停止するルールを変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # クライアントの設定を変更します。この値は接続テストの結果ではなく、
    # サーバーによる処理を確認します。

    # クライアントの設定を変更します。この値は接続テストの結果ではなく、サーバーによる処理を確認するものではありません。
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode は別の引数として渡されます
    UO.SetPauseScriptOnDisconnectStatus(mode)
End Sub
```

**パラメーターと実行の説明:**

- クライアントの設定を変更します。この値は接続テストの結果ではなく、サーバーによる処理を確認するものではありません。

---

[ru](API-UO-SetPauseScriptOnDisconnectStatus) · [en](API-UO-SetPauseScriptOnDisconnectStatus-en) · [uk](API-UO-SetPauseScriptOnDisconnectStatus-uk) · [de](API-UO-SetPauseScriptOnDisconnectStatus-de) · [fr](API-UO-SetPauseScriptOnDisconnectStatus-fr) · [it](API-UO-SetPauseScriptOnDisconnectStatus-it) · [es](API-UO-SetPauseScriptOnDisconnectStatus-es) · [zh-tw](API-UO-SetPauseScriptOnDisconnectStatus-zh-tw) · [ja](API-UO-SetPauseScriptOnDisconnectStatus-ja) · [ko](API-UO-SetPauseScriptOnDisconnectStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
