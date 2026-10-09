# UO.AddGumpIgnoreByID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將數字 ID gump 加入到 `UO.GetGumpInfo` 使用的本地排除清單中。

## 完整語法

```text
UO.AddGumpIgnoreByID(ID:Any) -> Unit
```

## 參數

- `ID` — 數位 ID gump，返回 `UO.GetGumpInfo`。

## 傳回值

`Unit`。新增 ID 不會關閉視窗或確認伺服器已處理它。

## 行為

- 此清單儲存在目前狀態 BASIC runtime 中。如果目前gump的ID匹配，則後續的`UO.GetGumpInfo(index)`返回空數組。此指令不會關閉 gump 或變更可見視窗清單。 `UO.ClearGumpsIgnore()` 清除了 ID 和 serial 的例外。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

將數字 ID gump 新增至 `UO.GetGumpInfo` 使用的本地排除清單。 `IgnoredGumpIds` 的狀態被讀取或改變。此清單儲存在目前狀態 BASIC runtime 中。如果目前gump的ID匹配，則後續的`UO.GetGumpInfo(index)`返回空數組。此指令不會關閉 gump，也不會變更可見視窗清單。 `UO.ClearGumpsIgnore()` 清除了 ID 和 serial 的例外情況。

```csharp
case "addgumpignorebyid": state.IgnoredGumpIds.Add(Arg(0)); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

外部指令結果：`Unit`。新增 ID 不會關閉視窗或確認伺服器已處理它。


## 範例

### 從 UO.GetGumpInfo 的結果中排除 gump 和 ID 123。

```vb
# 從 UO.GetGumpInfo 的結果中排除 gump 和 ID 123。
#
# 將數字 ID gump 加入到 `UO.GetGumpInfo` 使用的本地排除清單中。
#
# `Unit`。新增 ID 不會關閉視窗或確認伺服器已處理它。

SUB Main()
    # 從 UO.GetGumpInfo 的結果中排除 gump 和 ID 123。

    # 從 UO.GetGumpInfo 的結果中排除 gump 和 ID 123。
    UO.AddGumpIgnoreByID(123)
END SUB
```

**參數與執行說明:**

- 從 UO.GetGumpInfo 的結果中排除 gump 和 ID 123。

### 在新增異常之前將 ID 儲存在變數中。

```vb
# 在新增異常之前將 ID 儲存在變數中。
#
# 將數字 ID gump 加入到 `UO.GetGumpInfo` 使用的本地排除清單中。
#
# `Unit`。新增 ID 不會關閉視窗或確認伺服器已處理它。

SUB Main()
    # 在新增異常之前將 ID 儲存在變數中。

    # 在新增異常之前將 ID 儲存在變數中。
    VAR ignoredId = 123
    UO.AddGumpIgnoreByID(ignoredId)
END SUB
```

**參數與執行說明:**

- 在新增異常之前將 ID 儲存在變數中。

### 加入一些ID；每個異常都會影響 GetGumpInfo。

```vb
# 加入一些ID；每個異常都會影響 GetGumpInfo。
#
# 將數字 ID gump 加入到 `UO.GetGumpInfo` 使用的本地排除清單中。
#
# `Unit`。新增 ID 不會關閉視窗或確認伺服器已處理它。

SUB Main()
    # 加入一些ID；每個異常都會影響 GetGumpInfo。

    # 加入一些ID；每個異常都會影響 GetGumpInfo。
    UO.AddGumpIgnoreByID(123)
    UO.AddGumpIgnoreByID(456)
END SUB
```

**參數與執行說明:**

- 加入一些ID；每個異常都會影響 GetGumpInfo。

---

[ru](API-UO-AddGumpIgnoreByID) · [en](API-UO-AddGumpIgnoreByID-en) · [uk](API-UO-AddGumpIgnoreByID-uk) · [de](API-UO-AddGumpIgnoreByID-de) · [fr](API-UO-AddGumpIgnoreByID-fr) · [it](API-UO-AddGumpIgnoreByID-it) · [es](API-UO-AddGumpIgnoreByID-es) · [zh-tw](API-UO-AddGumpIgnoreByID-zh-tw) · [ja](API-UO-AddGumpIgnoreByID-ja) · [ko](API-UO-AddGumpIgnoreByID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
