# UO.GetARStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取目前管理器會話或全域用戶端自動重新連線的標誌。

## 完整語法

```text
UO.GetARStatus() -> Any
```

## 參數

沒有參數。

## 傳回值

Integer 1 — 自動 reconnect 啟用； 0 - 停用。

## 行為

- SessionControl.AutoReconnect 優先。如果缺少 SessionControl，則使用 Settings.GlobalSettings.Reconnect。這是一個設置，而不是當前連接的狀態或嘗試次數。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

讀取目前管理器會話或全域用戶端自動重新連線的標誌。此階段稱為`GetAutoReconnect`。 SessionControl.AutoReconnect 優先。如果 SessionControl 不可用，則使用 Settings.GlobalSettings.Reconnect。這是一個設置，而不是當前連接的狀態或嘗試次數。

```csharp
case "getarstatus": return new InjectionValue(bridge.GetAutoReconnect());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetAutoReconnect

`GetAutoReconnect` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetAutoReconnect() => Invoke(() =>
            (_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect) ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetAutoReconnect`.

外部指令結果：Integer 1——自動reconnect啟用；0 - 停用。


## 範例

### 讀取設定

```vb
# 讀取設定
#
# 讀取目前管理器會話或全域用戶端自動重新連線的標誌。
#
# Integer 1 — 自動 reconnect 啟用； 0 - 停用。

SUB Main()
    # 讀取未連接。

    # 讀取未連接。
    VAR enabled = UO.GetARStatus()
    UO.Print(STR(enabled))
END SUB
```

**參數與執行說明:**

- 讀取未連接。

### 與連接匹配

```vb
# 與連接匹配
#
# 讀取目前管理器會話或全域用戶端自動重新連線的標誌。
#
# Integer 1 — 自動 reconnect 啟用； 0 - 停用。

SUB Main()
    # AR 設定和實際連接是兩個單獨的值。

    # AR 設定和實際連接是兩個單獨的值。
    VAR enabled = UO.GetARStatus()
    VAR online = UO.Connected
    UO.Print(STR(enabled)+' '+STR(online))
END SUB
```

**參數與執行說明:**

- AR 設定和實際連接是兩個單獨的值。

### AR關閉時手動連接

```vb
# AR關閉時手動連接
#
# 讀取目前管理器會話或全域用戶端自動重新連線的標誌。
#
# Integer 1 — 自動 reconnect 啟用； 0 - 停用。

SUB Main()
    # 當自動 reconnect 停用時，允許手動 Connect。

    # 當自動 reconnect 停用時，允許手動 Connect。
    IF UO.GetARStatus() = 0 AND NOT UO.Connected THEN
        UO.Connect()
    END IF
END SUB
```

**參數與執行說明:**

- 當自動 reconnect 停用時，允許手動 Connect。

---

[ru](API-UO-GetARStatus) · [en](API-UO-GetARStatus-en) · [uk](API-UO-GetARStatus-uk) · [de](API-UO-GetARStatus-de) · [fr](API-UO-GetARStatus-fr) · [it](API-UO-GetARStatus-it) · [es](API-UO-GetARStatus-es) · [zh-tw](API-UO-GetARStatus-zh-tw) · [ja](API-UO-GetARStatus-ja) · [ko](API-UO-GetARStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
