# UO.Connect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求連線或重新連線目前客戶端會話。

## 完整語法

```text
UO.Connect() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。

## 行為

- 在管理員會話中，呼叫 SessionControl.RequestConnect。在獨立客戶端中，活動/準備連線保持不變。
- 對於 GameScene，它計劃保存重新連接，以便在 Update 期間不會更改 scene。在LoginScene中，使用目前帳戶和已儲存的密碼，開啟Reconnect並呼叫Connect，即使自動reconnect關閉，也會記得shard/character。
- 團隊並沒有等待進入這個世界。如果進一步的操作需要連接，請在單獨等待後檢查 UO.Connected。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

請求連線或重新連線目前客戶端會話。此階段稱為`ConnectClient`。在管理員會話中，呼叫 SessionControl.RequestConnect。在獨立客戶端中，活動/準備連線保持不變。對於 GameScene，它計劃保存重新連接，以便在 Update 期間不會更改 scene。在LoginScene中，即使reconnect自動關閉，它也使用目前帳戶和已儲存的密碼，開啟Reconnect並呼叫Connect，並儲存shard/character。團隊並沒有等待進入這個世界。如果進一步的操作需要連接，請在單獨等待後檢查 UO.Connected。

```csharp
case "connect": bridge.ConnectClient(); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. ConnectClient

`ConnectClient` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void ConnectClient() => Invoke(() =>
        {
            if (_world.SessionControl is { } session)
            {
                session.RequestConnect();
                return;
            }
            if (NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting)
                return;

            LoginScene loginScene = Client.Game.GetScene<LoginScene>();

            if (loginScene == null)
            {
                GameScene gameScene = Client.Game.GetScene<GameScene>();
                if (gameScene != null)
                {
                    // This API normally runs from YokoScripts.Update inside
                    // GameScene.Update. Replacing the scene reentrantly would
                    // clear the world underneath the remainder of that frame.
                    gameScene.RequestReconnectPreservingYoko();
                    return;
                }

                loginScene = new LoginScene(_world);
                Client.Game.SetScene(loginScene);
            }

            string account = !string.IsNullOrEmpty(LoginScene.Account)
                ? LoginScene.Account
                : Settings.GlobalSettings.Username;
            string password = LoginScene.ResolveReconnectPassword(account);

            // UO.Connect means reconnect the current character, including the
            // remembered shard/character selection, even when global automatic
            // reconnect is disabled.
            loginScene.Reconnect = true;
            loginScene.Connect(
                account,
                password
            );
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ConnectClient`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 連接

```vb
# 連接
#
# 請求連線或重新連線目前客戶端會話。
#
# Unit - 沒有回傳值。

SUB Main()
    # 通話僅發起連線。

    # 通話僅發起連線。
    UO.Connect()
END SUB
```

**參數與執行說明:**

- 通話僅發起連線。

### 無連接時連接

```vb
# 無連接時連接
#
# 請求連線或重新連線目前客戶端會話。
#
# Unit - 沒有回傳值。

SUB Main()
    # 驗證可以避免重新請求。

    # 驗證可以避免重新請求。
    IF NOT UO.Connected THEN
        UO.Connect()
    END IF
END SUB
```

**參數與執行說明:**

- 驗證可以避免重新請求。

### 稍後檢查狀態

```vb
# 稍後檢查狀態
#
# 請求連線或重新連線目前客戶端會話。
#
# Unit - 沒有回傳值。

SUB Main()
    # 等待1000毫秒並不能保證進入；輸出顯示實際的當前標誌。

    # 等待1000毫秒並不能保證進入；輸出顯示實際的當前標誌。
    UO.Connect()
    WAIT(1000)
    UO.Print(STR(UO.Connected))
END SUB
```

**參數與執行說明:**

- 等待1000毫秒並不能保證進入；輸出顯示實際的當前標誌。

---

[ru](API-UO-Connect) · [en](API-UO-Connect-en) · [uk](API-UO-Connect-uk) · [de](API-UO-Connect-de) · [fr](API-UO-Connect-fr) · [it](API-UO-Connect-it) · [es](API-UO-Connect-es) · [zh-tw](API-UO-Connect-zh-tw) · [ja](API-UO-Connect-ja) · [ko](API-UO-Connect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
