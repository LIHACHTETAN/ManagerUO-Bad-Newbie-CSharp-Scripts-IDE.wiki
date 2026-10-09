# UO.CloseHandle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

透過 Client.Game.Exit 請求當前客戶端應用程式退出。

## 完整語法

```text
UO.CloseHandle() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。

## 行為

- CloseUO 被送到同一個 bridge.CloseHandle。 Exit運行在遊戲執行緒上；如果缺少 Client.Game，則不執行任何操作。此指令不會關閉單獨的 gump。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. CloseHandle

透過 Client.Game.Exit 請求當前客戶端應用程式退出。此階段稱為`CloseHandle`。 CloseUO 發送到同一個 bridge.CloseHandle。 Exit運行在遊戲執行緒上；如果缺少 Client.Game，則不執行任何操作。此指令不會關閉單獨的 gump。

```csharp
public void CloseHandle() => bridge.CloseHandle();
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `CloseHandle`.

#### 2. CloseHandle

`CloseHandle` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void CloseHandle() => Invoke(() => Client.Game?.Exit());
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `CloseHandle`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 終止客戶端

```vb
# 終止客戶端
#
# 透過 Client.Game.Exit 請求當前客戶端應用程式退出。
#
# Unit - 沒有回傳值。

SUB Main()
    # 該呼叫請求終止客戶端應用程式。

    # 該呼叫請求終止客戶端應用程式。
    UO.CloseHandle()
END SUB
```

**參數與執行說明:**

- 該呼叫請求終止客戶端應用程式。

### 明確終止條件

```vb
# 明確終止條件
#
# 透過 Client.Game.Exit 請求當前客戶端應用程式退出。
#
# Unit - 沒有回傳值。

SUB Main()
    # 此範例顯示了受控條件；值 0 使客戶端保持開啟。

    # 此範例顯示了受控條件；值 0 使客戶端保持開啟。
    VAR finishClient = 0
    IF finishClient THEN
        UO.CloseHandle()
    END IF
END SUB
```

**參數與執行說明:**

- 此範例顯示了受控條件；值 0 使客戶端保持開啟。

### 完成程式

```vb
# 完成程式
#
# 透過 Client.Game.Exit 請求當前客戶端應用程式退出。
#
# Unit - 沒有回傳值。

SUB FinishClient(enabled)
    # 僅當 enabled 非零時才發送輸出。
    IF enabled THEN
        UO.CloseHandle()
    END IF
END SUB

SUB Main()
    # 完全聲明的 helper 允許明確啟用輸出。

    FinishClient(0)
END SUB
```

**參數與執行說明:**

- 完全聲明的 helper 允許明確啟用輸出。

---

[ru](API-UO-CloseHandle) · [en](API-UO-CloseHandle-en) · [uk](API-UO-CloseHandle-uk) · [de](API-UO-CloseHandle-de) · [fr](API-UO-CloseHandle-fr) · [it](API-UO-CloseHandle-it) · [es](API-UO-CloseHandle-es) · [zh-tw](API-UO-CloseHandle-zh-tw) · [ja](API-UO-CloseHandle-ja) · [ko](API-UO-CloseHandle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
