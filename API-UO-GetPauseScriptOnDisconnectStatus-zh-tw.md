# UO.GetPauseScriptOnDisconnectStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

停用管理員時讀取腳本暫停設定。

## 完整語法

```text
UO.GetPauseScriptOnDisconnectStatus() -> Any
```

## 參數

沒有參數。

## 傳回值

Integer 1 — PauseScriptsOnDisconnect 啟用； 0 - 停用。

## 行為

- 讀取管理器標誌，而不是單一腳本的目前暫停。通話本身不會暫停或取消暫停。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

停用管理員時讀取腳本暫停設定。此階段稱為`GetPauseScriptOnDisconnectStatus`。讀取管理器標誌，而不是單一腳本的目前暫停。通話本身不會暫停或取消暫停。

```csharp
case "getpausescriptondisconnectstatus": return new InjectionValue(bridge.GetPauseScriptOnDisconnectStatus());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetPauseScriptOnDisconnectStatus

`GetPauseScriptOnDisconnectStatus` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetPauseScriptOnDisconnectStatus() => _manager.PauseScriptsOnDisconnect ? 1 : 0;
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetPauseScriptOnDisconnectStatus`.

外部指令結果：Integer 1 - PauseScriptsOnDisconnect 啟用；0 - 停用。


## 範例

### 讀取設定

```vb
# 讀取設定
#
# 停用管理員時讀取腳本暫停設定。
#
# Integer 1 — PauseScriptsOnDisconnect 啟用； 0 - 停用。

SUB Main()
    # 該值描述了管理器設定。

    # 該值描述了管理器設定。
    VAR enabled = UO.GetPauseScriptOnDisconnectStatus()
    UO.Print(STR(enabled))
END SUB
```

**參數與執行說明:**

- 該值描述了管理器設定。

### 單獨檢查連接狀況

```vb
# 單獨檢查連接狀況
#
# 停用管理員時讀取腳本暫停設定。
#
# Integer 1 — PauseScriptsOnDisconnect 啟用； 0 - 停用。

SUB Main()
    # 配置標誌和連接是獨立讀取的。

    # 配置標誌和連接是獨立讀取的。
    VAR pauseOnDisconnect = UO.GetPauseScriptOnDisconnectStatus()
    VAR online = UO.Connected
    UO.Print(STR(pauseOnDisconnect)+' '+STR(online))
END SUB
```

**參數與執行說明:**

- 配置標誌和連接是獨立讀取的。

### 節省價值

```vb
# 節省價值
#
# 停用管理員時讀取腳本暫停設定。
#
# Integer 1 — PauseScriptsOnDisconnect 啟用； 0 - 停用。

SUB Main()
    # 此變數包含讀取時設定的快照。

    # 此變數包含讀取時設定的快照。
    VAR saved = UO.GetPauseScriptOnDisconnectStatus()
    WAIT(100)
    UO.Print(STR(saved))
END SUB
```

**參數與執行說明:**

- 此變數包含讀取時設定的快照。

---

[ru](API-UO-GetPauseScriptOnDisconnectStatus) · [en](API-UO-GetPauseScriptOnDisconnectStatus-en) · [uk](API-UO-GetPauseScriptOnDisconnectStatus-uk) · [de](API-UO-GetPauseScriptOnDisconnectStatus-de) · [fr](API-UO-GetPauseScriptOnDisconnectStatus-fr) · [it](API-UO-GetPauseScriptOnDisconnectStatus-it) · [es](API-UO-GetPauseScriptOnDisconnectStatus-es) · [zh-tw](API-UO-GetPauseScriptOnDisconnectStatus-zh-tw) · [ja](API-UO-GetPauseScriptOnDisconnectStatus-ja) · [ko](API-UO-GetPauseScriptOnDisconnectStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
