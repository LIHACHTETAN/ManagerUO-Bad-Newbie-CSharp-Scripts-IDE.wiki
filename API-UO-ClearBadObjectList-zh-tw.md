# UO.ClearBadObjectList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

刪除目前runtime中SetBadObject新增的所有type/hue/radius規則。

## 完整語法

```text
UO.ClearBadObjectList() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是步數。

## 行為

- 沒有參數。當列表為空時再次呼叫是安全的。
- 不要清潔 SetBadLocation 或清除自然障礙物。新的移動或路徑請求使用已清除的清單；先前啟動的路線會儲存自己的快照。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

刪除目前runtime中SetBadObject新增的所有type/hue/radius規則。 `BadObjects` 的狀態被讀取或改變。沒有參數。當列表為空時再次呼叫是安全的。不要清潔 SetBadLocation 或清除自然障礙物。新的移動或路徑請求使用已清除的清單；先前啟動的路線會儲存自己的快照。

```csharp
case "clearbadobjectlist": state.BadObjects.Clear(); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

外部指令的結果：Unit - 無回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是步數。


## 範例

### 重置項目規則

```vb
# 重置項目規則
#
# 刪除目前runtime中SetBadObject新增的所有type/hue/radius規則。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是步數。

SUB Main()
    # 沒有爭論；通話記錄在單獨的線路上。
    # 沒有結果true/false，也沒有刪除的規則數。

    # 沒有爭論；通話記錄在單獨的線路上。
    UO.ClearBadObjectList()
END SUB
```

**參數與執行說明:**

- 沒有爭論；通話記錄在單獨的線路上。
- 沒有結果true/false，也沒有刪除的規則數。

### 替換規則集

```vb
# 替換規則集
#
# 刪除目前runtime中SetBadObject新增的所有type/hue/radius規則。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是步數。

SUB Main()
    # 清除後，只加入任一顏色的type=0x398C。
    # Radius=2 消除下一條路線中合適物品周圍的正方形 5×5。

    # 清除後，只加入任一顏色的type=0x398C。
    UO.ClearBadObjectList()
    UO.SetBadObject(0x398C, -1, 2)
END SUB
```

**參數與執行說明:**

- 清除後，只加入任一顏色的type=0x398C。
- Radius=2 消除下一條路線中合適物品周圍的正方形 5×5。

### 完全重置應用程式限制後重新計算路徑

```vb
# 完全重置應用程式限制後重新計算路徑
#
# 刪除目前runtime中SetBadObject新增的所有type/hue/radius規則。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是步數。

SUB Main()
    # 這兩個列表是獨立的：呼叫兩個命令來重置兩者。
    # 東邊的三個方塊是目標的一個例子。保留地圖通行性、海拔高度和搜尋限制；空數組仍然是有效結果。

    # 這兩個列表是獨立的：呼叫兩個命令來重置兩者。
    UO.ClearBadObjectList()
    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**參數與執行說明:**

- 這兩個列表是獨立的：呼叫兩個命令來重置兩者。
- 東邊的三個方塊是目標的一個例子。保留地圖通行性、海拔高度和搜尋限制；空數組仍然是有效結果。

---

[ru](API-UO-ClearBadObjectList) · [en](API-UO-ClearBadObjectList-en) · [uk](API-UO-ClearBadObjectList-uk) · [de](API-UO-ClearBadObjectList-de) · [fr](API-UO-ClearBadObjectList-fr) · [it](API-UO-ClearBadObjectList-it) · [es](API-UO-ClearBadObjectList-es) · [zh-tw](API-UO-ClearBadObjectList-zh-tw) · [ja](API-UO-ClearBadObjectList-ja) · [ko](API-UO-ClearBadObjectList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
