# UO.Disconnect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

中斷目前或已安裝的用戶端傳輸並準備重新連線的腳本。

## 完整語法

```text
UO.Disconnect() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。

## 行為

- 如果自動reconnect關閉，則BeginScriptControlledDisconnect為後續UO.Connect儲存呼叫worker。管理器會話接收 RequestDisconnect。
- 獨立客戶端呼叫 Socket.Disconnect 和 PrepareForReconnect。啟用全域時，reconnect 明確安排已儲存的場景轉換。 LoginScene 清零 popup 並返回 Main。
- 返回Unit並不報告重連的結果。單獨讀取連線狀態；自動 reconnect 設定可以啟動新條目。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

中斷目前或已安裝的用戶端傳輸並準備重新連線的腳本。此階段稱為`DisconnectClient`。如果自動 reconnect 關閉，BeginScriptControlledDisconnect 會儲存呼叫的 worker 供以後的 UO.Connect 使用。管理器會話接收 RequestDisconnect。獨立客戶端呼叫Socket.Disconnect和PrepareForReconnect。啟用全域時，reconnect 明確安排已儲存的場景轉換。 LoginScene 清零 popup 並返回 Main。返回Unit不報告重連結果。單獨讀取連線狀態；自動 reconnect 設定可以啟動新條目。

```csharp
case "disconnect": bridge.DisconnectClient(); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. DisconnectClient

`DisconnectClient` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段呼叫`BeginScriptControlledDisconnect`、`PrepareForReconnect`。

```csharp
public void DisconnectClient() => Invoke(() =>
        {
            // With AR enabled, let the automatic disconnect pause resume on
            // login. With AR disabled, this worker must reach its own Connect.
            if (!(_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect))
                _manager.BeginScriptControlledDisconnect(_scriptKey);
            if (_world.SessionControl is { } session)
            {
                session.RequestDisconnect();
                _manager.PrepareForReconnect();
                return;
            }
            LoginScene loginScene = Client.Game.GetScene<LoginScene>();

            // Disconnect also cancels any active or in-flight transport.
            NetClient.Socket.Disconnect();
            _manager.PrepareForReconnect();

            // Socket.Disconnect detaches its callback, so it does not trigger
            // GameScene's normal connection-loss handler. Schedule the same
            // preserving transition explicitly when automatic reconnect is on.
            // With AR off, keep the worker alive for a later UO.Connect call.
            if (Settings.GlobalSettings.Reconnect)
                Client.Game?.GetScene<GameScene>()?.RequestReconnectPreservingYoko();
            if (loginScene != null)
            {
                loginScene.Reconnect = Settings.GlobalSettings.Reconnect;
                loginScene.PopupMessage = null;
                loginScene.CurrentLoginStep = LoginSteps.Main;
            }
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `DisconnectClient`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 停用會話

```vb
# 停用會話
#
# 中斷目前或已安裝的用戶端傳輸並準備重新連線的腳本。
#
# Unit - 沒有回傳值。

SUB Main()
    # 該命令取消活動的和已安裝的傳輸。

    # 該命令取消活動的和已安裝的傳輸。
    UO.Disconnect()
END SUB
```

**參數與執行說明:**

- 該命令取消活動的和已安裝的傳輸。

### 明確重新連接

```vb
# 明確重新連接
#
# 中斷目前或已安裝的用戶端傳輸並準備重新連線的腳本。
#
# Unit - 沒有回傳值。

SUB Main()
    # 當AR關閉時，worker的來電者可以撥打Connect本人。

    # 當AR關閉時，worker的來電者可以撥打Connect本人。
    UO.Disconnect()
    WAIT(1000)
    UO.Connect()
END SUB
```

**參數與執行說明:**

- 當AR關閉時，worker的來電者可以撥打Connect本人。

### 僅斷開已連線的會話

```vb
# 僅斷開已連線的會話
#
# 中斷目前或已安裝的用戶端傳輸並準備重新連線的腳本。
#
# Unit - 沒有回傳值。

SUB Main()
    # 此條件使用目前會話的本機標誌。

    # 此條件使用目前會話的本機標誌。
    IF UO.Connected THEN
        UO.Disconnect()
    END IF
END SUB
```

**參數與執行說明:**

- 此條件使用目前會話的本機標誌。

---

[ru](API-UO-Disconnect) · [en](API-UO-Disconnect-en) · [uk](API-UO-Disconnect-uk) · [de](API-UO-Disconnect-de) · [fr](API-UO-Disconnect-fr) · [it](API-UO-Disconnect-it) · [es](API-UO-Disconnect-es) · [zh-tw](API-UO-Disconnect-zh-tw) · [ja](API-UO-Disconnect-ja) · [ko](API-UO-Disconnect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
