# UO.DropCheckCoord

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將物品掉落在地面上時讀取或更改座標範圍檢查。

## 完整語法

```text
UO.DropCheckCoord() -> Any
UO.DropCheckCoord(value:Any) -> Any
```

## 參數

- `value` — 可選值：0 停用，非零 Integer 啟用。如果沒有參數，則只能讀取狀態。

## 傳回值

Integer 0/1 - 可能記錄後的目前狀態；兩種形式都傳回一個數字。

## 行為

- MoveItemChecked，當分配到地面且標誌開啟時，拒絕與角色的 Chebyshev 距離 X/Y 大於 2 單元。檢查不改變座標，也不檢查伺服器是否允許傳輸。容器分配不限於此標誌。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

將物品掉落在地面上時讀取或更改座標範圍檢查。 `DropCheckCoord` 的狀態被讀取或改變。 MoveItemChecked，當分配到地面且標誌開啟時，拒絕與角色的 Chebyshev 距離 X/Y 大於 2 單元。檢查不改變座標，也不檢查伺服器是否允許傳輸。容器分配不限於此標誌。

```csharp
case "dropcheckcoord":
                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;
                    return new InjectionValue(state.DropCheckCoord);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

外部指令的結果：Integer 0/1 - 可能記錄後的目前狀態；兩種形式都會傳回一個數字。


## 範例

### 讀取標誌

```vb
# 讀取標誌
#
# 將物品掉落在地面上時讀取或更改座標範圍檢查。
#
# Integer 0/1 - 可能記錄後的目前狀態；兩種形式都傳回一個數字。

SUB Main()
    # 讀取返回目前標準化設定。

    # 讀取返回目前標準化設定。
    VAR enabled = UO.DropCheckCoord()
    UO.Print(STR(enabled))
END SUB
```

**參數與執行說明:**

- 讀取返回目前標準化設定。

### 啟用範圍保護

```vb
# 啟用範圍保護
#
# 將物品掉落在地面上時讀取或更改座標範圍檢查。
#
# Integer 0/1 - 可能記錄後的目前狀態；兩種形式都傳回一個數字。

SUB Main()
    # 通過 MoveItemChecked 的地面交通現在僅限於兩個方格。

    # 通過 MoveItemChecked 的地面交通現在僅限於兩個方格。
    VAR enabled = UO.DropCheckCoord(1)
    UO.Print(STR(enabled))
END SUB
```

**參數與執行說明:**

- 通過 MoveItemChecked 的地面交通現在僅限於兩個方格。

### 恢復設定

```vb
# 恢復設定
#
# 將物品掉落在地面上時讀取或更改座標範圍檢查。
#
# Integer 0/1 - 可能記錄後的目前狀態；兩種形式都傳回一個數字。

SUB Main()
    # 明確保存和恢復原始值。

    # 明確保存和恢復原始值。
    VAR old = UO.DropCheckCoord()
    VAR temporary = UO.DropCheckCoord(0)
    VAR restored = UO.DropCheckCoord(old)
END SUB
```

**參數與執行說明:**

- 明確保存和恢復原始值。

---

[ru](API-UO-DropCheckCoord) · [en](API-UO-DropCheckCoord-en) · [uk](API-UO-DropCheckCoord-uk) · [de](API-UO-DropCheckCoord-de) · [fr](API-UO-DropCheckCoord-fr) · [it](API-UO-DropCheckCoord-it) · [es](API-UO-DropCheckCoord-es) · [zh-tw](API-UO-DropCheckCoord-zh-tw) · [ja](API-UO-DropCheckCoord-ja) · [ko](API-UO-DropCheckCoord-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
