# UO.AddGumpIgnoreBySerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將 serial gump 新增至 `UO.GetGumpInfo` 使用的本地排除清單。

## 完整語法

```text
UO.AddGumpIgnoreBySerial(Serial:Any) -> Unit
```

## 參數

- `Serial` — 數位 serial gump，返回 `UO.GetGumpInfo`。

## 傳回值

`Unit`。新增 serial 不會關閉視窗或確認伺服器已處理它。

## 行為

- 此清單儲存在目前狀態 BASIC runtime 中。如果目前gump的serial匹配，則後續的`UO.GetGumpInfo(index)`返回空數組。此指令不會關閉 gump 或變更可見視窗清單。 `UO.ClearGumpsIgnore()` 清除了 serial 和 ID 的例外。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

將 serial gump 新增至 `UO.GetGumpInfo` 使用的本地排除清單。 `IgnoredGumpSerials` 的狀態被讀取或改變。此清單儲存在目前狀態 BASIC runtime 中。如果目前gump的serial匹配，則後續的`UO.GetGumpInfo(index)`返回空數組。此指令不會關閉 gump，也不會變更可見視窗清單。 `UO.ClearGumpsIgnore()` 清除了 serial 和 ID 的例外情況。

```csharp
case "addgumpignorebyserial": state.IgnoredGumpSerials.Add(Arg(0)); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

外部指令結果：`Unit`。新增 serial 不會關閉視窗或確認伺服器已處理它。


## 範例

### 從 UO.GetGumpInfo 的結果中排除 gump 和 serial 1073741824。

```vb
# 從 UO.GetGumpInfo 的結果中排除 gump 和 serial 1073741824。
#
# 將 serial gump 新增至 `UO.GetGumpInfo` 使用的本地排除清單。
#
# `Unit`。新增 serial 不會關閉視窗或確認伺服器已處理它。

SUB Main()
    # 從 UO.GetGumpInfo 的結果中排除 gump 和 serial 1073741824。

    # 從 UO.GetGumpInfo 的結果中排除 gump 和 serial 1073741824。
    UO.AddGumpIgnoreBySerial(1073741824)
END SUB
```

**參數與執行說明:**

- 從 UO.GetGumpInfo 的結果中排除 gump 和 serial 1073741824。

### 從變數傳遞 serial。

```vb
# 從變數傳遞 serial。
#
# 將 serial gump 新增至 `UO.GetGumpInfo` 使用的本地排除清單。
#
# `Unit`。新增 serial 不會關閉視窗或確認伺服器已處理它。

SUB Main()
    # 從變數傳遞 serial。

    # 從變數傳遞 serial。
    VAR ignoredSerial = 1073741824
    UO.AddGumpIgnoreBySerial(ignoredSerial)
END SUB
```

**參數與執行說明:**

- 從變數傳遞 serial。

### 從GetGumpInfo的發行中剔除2個serial、gump。

```vb
# 從GetGumpInfo的發行中剔除2個serial、gump。
#
# 將 serial gump 新增至 `UO.GetGumpInfo` 使用的本地排除清單。
#
# `Unit`。新增 serial 不會關閉視窗或確認伺服器已處理它。

SUB Main()
    # 從GetGumpInfo的發行中剔除2個serial、gump。

    # 從GetGumpInfo的發行中剔除2個serial、gump。
    UO.AddGumpIgnoreBySerial(1073741824)
    UO.AddGumpIgnoreBySerial(1073741825)
END SUB
```

**參數與執行說明:**

- 從GetGumpInfo的發行中剔除2個serial、gump。

---

[ru](API-UO-AddGumpIgnoreBySerial) · [en](API-UO-AddGumpIgnoreBySerial-en) · [uk](API-UO-AddGumpIgnoreBySerial-uk) · [de](API-UO-AddGumpIgnoreBySerial-de) · [fr](API-UO-AddGumpIgnoreBySerial-fr) · [it](API-UO-AddGumpIgnoreBySerial-it) · [es](API-UO-AddGumpIgnoreBySerial-es) · [zh-tw](API-UO-AddGumpIgnoreBySerial-zh-tw) · [ja](API-UO-AddGumpIgnoreBySerial-ja) · [ko](API-UO-AddGumpIgnoreBySerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
