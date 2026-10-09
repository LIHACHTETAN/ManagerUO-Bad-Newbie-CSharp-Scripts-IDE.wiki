# UO.ClearContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

刪除目前的本機上下文選單模型。

## 完整語法

```text
UO.ClearContextMenu() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。

## 行為

- 如果有模型則從ServerMenus.Context呼叫Dispose；下一個請求後可能會出現新的伺服器選單。這不是CloseMenu。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

刪除目前的本機上下文選單模型。此階段稱為`ClearContextMenu`。如果有模型，則從 ServerMenus.Context 呼叫 Dispose；下一個請求後可能會出現新的伺服器選單。這不是CloseMenu。

```csharp
case "clearcontextmenu": bridge.ClearContextMenu(); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. ClearContextMenu

`ClearContextMenu` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void ClearContextMenu() => Invoke(() => _world.ServerMenus.Context?.Dispose());
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ClearContextMenu`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 清除狀態

```vb
# 清除狀態
#
# 刪除目前的本機上下文選單模型。
#
# Unit - 沒有回傳值。

SUB Main()
    # 刪除目前的本機上下文選單模型。

    # 刪除目前的本機上下文選單模型。
    UO.ClearContextMenu()
END SUB
```

**參數與執行說明:**

- 刪除目前的本機上下文選單模型。

### 設定後清除

```vb
# 設定後清除
#
# 刪除目前的本機上下文選單模型。
#
# Unit - 沒有回傳值。

SUB Main()
    # 讀取快照後刪除本機上下文選單。

    # 讀取快照後刪除本機上下文選單。
    VAR entries = UO.GetContextMenu()
    UO.ClearContextMenu()
END SUB
```

**參數與執行說明:**

- 讀取快照後刪除本機上下文選單。

### 重新清洗

```vb
# 重新清洗
#
# 刪除目前的本機上下文選單模型。
#
# Unit - 沒有回傳值。

SUB Main()
    # 清除空集是可以接受的，並且不會建立新設定。

    # 清除空集是可以接受的，並且不會建立新設定。
    UO.ClearContextMenu()
    UO.ClearContextMenu()
END SUB
```

**參數與執行說明:**

- 清除空集是可以接受的，並且不會建立新設定。

---

[ru](API-UO-ClearContextMenu) · [en](API-UO-ClearContextMenu-en) · [uk](API-UO-ClearContextMenu-uk) · [de](API-UO-ClearContextMenu-de) · [fr](API-UO-ClearContextMenu-fr) · [it](API-UO-ClearContextMenu-it) · [es](API-UO-ClearContextMenu-es) · [zh-tw](API-UO-ClearContextMenu-zh-tw) · [ja](API-UO-ClearContextMenu-ja) · [ko](API-UO-ClearContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
