# UO.ClearBadLocationList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

刪除 SetBadLocation 所儲存的所有對。

## 完整語法

```text
UO.ClearBadLocationList() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是步數。

## 行為

- 不改變伺服器上的地圖、人物或障礙物。僅清除應用程式清單runtime。
- 已接收到的路徑數組和運行路徑的禁止快照不會改變。對於新結果，重複路徑請求或再次開始移動。列表SetBadObject被單獨清除。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

刪除 SetBadLocation 所儲存的所有對。 `BadLocations` 的狀態被讀取或改變。不改變伺服器上的地圖、人物或障礙物。僅清除應用程式清單runtime。已接收到的路徑數組和運行路徑的禁止快照不會改變。對於新結果，重複路徑請求或再次開始移動。 SetBadObject清單單獨清除。

```csharp
case "clearbadlocationlist": state.BadLocations.Clear(); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

外部指令的結果：Unit - 無回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是步數。


## 範例

### 清除列表

```vb
# 清除列表
#
# 刪除 SetBadLocation 所儲存的所有對。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是步數。

SUB Main()
    # 沒有參數。
    # 沒有回傳值。

    # 沒有參數。
    UO.ClearBadLocationList()
END SUB
```

**參數與執行說明:**

- 沒有參數。
- 沒有回傳值。

### 啟動一套新的禁令

```vb
# 啟動一套新的禁令
#
# 刪除 SetBadLocation 所儲存的所有對。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是步數。

SUB Main()
    # 首先，刪除先前的對，然後新增新的對。
    # 這不是物理障礙或對客戶端卡的更改。

    # 首先，刪除先前的對，然後新增新的對。
    UO.ClearBadLocationList()
    UO.SetBadLocation(1445, 1690)
END SUB
```

**參數與執行說明:**

- 首先，刪除先前的對，然後新增新的對。
- 這不是物理障礙或對客戶端卡的更改。

### 清洗後重複計算

```vb
# 清洗後重複計算
#
# 刪除 SetBadLocation 所儲存的所有對。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是步數。

SUB Main()
    # 目標是東邊四個單元格，Optimized=TRUE，Accuracy=0。
    # 清除後的空數組可能是由於常見的阻塞或搜尋限製造成的。

    # 目標是東邊四個單元格，Optimized=TRUE，Accuracy=0。
    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), TRUE, 0)
    IF GetArrayLength(path) == 0 THEN
        UO.Print("No complete path under current constraints")
    END IF
END SUB
```

**參數與執行說明:**

- 目標是東邊四個單元格，Optimized=TRUE，Accuracy=0。
- 清除後的空數組可能是由於常見的阻塞或搜尋限製造成的。

---

[ru](API-UO-ClearBadLocationList) · [en](API-UO-ClearBadLocationList-en) · [uk](API-UO-ClearBadLocationList-uk) · [de](API-UO-ClearBadLocationList-de) · [fr](API-UO-ClearBadLocationList-fr) · [it](API-UO-ClearBadLocationList-it) · [es](API-UO-ClearBadLocationList-es) · [zh-tw](API-UO-ClearBadLocationList-zh-tw) · [ja](API-UO-ClearBadLocationList-ja) · [ko](API-UO-ClearBadLocationList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
