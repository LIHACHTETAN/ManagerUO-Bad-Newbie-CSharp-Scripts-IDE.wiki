# UO.CloseMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

透過 CancelForYoko 取消所有活動的舊伺服器選單。

## 完整語法

```text
UO.CloseMenu() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。

## 行為

- 迭代快照 ServerMenus 並丟棄每個模型。不刪除自動 menu hooks 且不關閉隨機 gump/interface 視窗。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

透過 CancelForYoko 取消所有活動的舊伺服器選單。此階段稱為`CloseMenu`。迭代快照 ServerMenus 並丟棄每個模型。不刪除自動 menu hooks 且不關閉隨機 gump/interface 視窗。

```csharp
case "closemenu": bridge.CloseMenu(); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. CloseMenu

`CloseMenu` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void CloseMenu() => Invoke(() =>
        {
            foreach (SessionMenu menu in _world.ServerMenus.Snapshot())
                menu.CancelForYoko();
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `CloseMenu`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 取消開啟的選單

```vb
# 取消開啟的選單
#
# 透過 CancelForYoko 取消所有活動的舊伺服器選單。
#
# Unit - 沒有回傳值。

SUB Main()
    # 取消適用於舊的 MenuGump/伺服器選單。

    # 取消適用於舊的 MenuGump/伺服器選單。
    UO.CloseMenu()
END SUB
```

**參數與執行說明:**

- 取消適用於舊的 MenuGump/伺服器選單。

### 刪除hooks並取消選單

```vb
# 刪除hooks並取消選單
#
# 透過 CancelForYoko 取消所有活動的舊伺服器選單。
#
# Unit - 沒有回傳值。

SUB Main()
    # 自動選擇和開啟選單由單獨的命令處理。

    # 自動選擇和開啟選單由單獨的命令處理。
    UO.CancelAllMenuHooks()
    UO.CloseMenu()
END SUB
```

**參數與執行說明:**

- 自動選擇和開啟選單由單獨的命令處理。

### 查看後取消

```vb
# 查看後取消
#
# 透過 CancelForYoko 取消所有活動的舊伺服器選單。
#
# Unit - 沒有回傳值。

SUB Main()
    # 即使取消選單後，清單快照也會儲存在 items 中。

    # 即使取消選單後，清單快照也會儲存在 items 中。
    VAR items = UO.GetLastMenuItems()
    UO.Print(STR(GetArrayLength(items)))
    UO.CloseMenu()
END SUB
```

**參數與執行說明:**

- 即使取消選單後，清單快照也會儲存在 items 中。

---

[ru](API-UO-CloseMenu) · [en](API-UO-CloseMenu-en) · [uk](API-UO-CloseMenu-uk) · [de](API-UO-CloseMenu-de) · [fr](API-UO-CloseMenu-fr) · [it](API-UO-CloseMenu-it) · [es](API-UO-CloseMenu-es) · [zh-tw](API-UO-CloseMenu-zh-tw) · [ja](API-UO-CloseMenu-ja) · [ko](API-UO-CloseMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
