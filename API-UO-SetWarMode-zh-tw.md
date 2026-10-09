# UO.SetWarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求角色的戰鬥或和平模式。

## 完整語法

```text
UO.SetWarMode(Value:Any) -> Unit
```

## 參數

- `Value` — 0－和平模式；任何非零整數都是戰鬥模式。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- WarMode 將模式傳遞給 GameActions.ToggleWarMode：0 停用，任何非零值啟用。如果沒有 Player，則不會執行任何操作。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

請求角色的戰鬥或和平模式。

WarMode 將模式傳遞給 GameActions.ToggleWarMode：0 停用，任何非零值啟用。如果沒有 Player，則不會執行任何操作。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. WarMode

WarMode 將模式傳遞給 GameActions.ToggleWarMode：0 停用，任何非零值啟用。如果沒有 Player，則不會執行任何操作。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `WarMode`.

Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 請求角色的戰鬥或和平模式。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 請求角色的戰鬥或和平模式。

    # 請求角色的戰鬥或和平模式。
    UO.SetWarMode(1)
End Sub
```

**參數與執行說明:**

- 請求角色的戰鬥或和平模式。

### 顯式選項

```vb
# 顯式選項
#
# 請求角色的戰鬥或和平模式。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # WarMode 將模式傳輸到 GameActions.ToggleWarMode：0 停用，任何非零值
    # 包括。如果沒有 Player，則不會執行任何操作。

    # WarMode 將模式傳遞給 GameActions.ToggleWarMode：0 停用，任何非零值啟用。如果沒有 Player，則不會執行任何操作。
    UO.SetWarMode(0)
End Sub
```

**參數與執行說明:**

- WarMode 將模式傳遞給 GameActions.ToggleWarMode：0 停用，任何非零值啟用。如果沒有 Player，則不會執行任何操作。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 請求角色的戰鬥或和平模式。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Bridge 在遊戲串流上發送請求。伺服器規則適用；內建等待
    # 沒有確認。

    # Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode 作為單獨的參數傳遞
    UO.SetWarMode(mode)
End Sub
```

**參數與執行說明:**

- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

---

[ru](API-UO-SetWarMode) · [en](API-UO-SetWarMode-en) · [uk](API-UO-SetWarMode-uk) · [de](API-UO-SetWarMode-de) · [fr](API-UO-SetWarMode-fr) · [it](API-UO-SetWarMode-it) · [es](API-UO-SetWarMode-es) · [zh-tw](API-UO-SetWarMode-zh-tw) · [ja](API-UO-SetWarMode-ja) · [ko](API-UO-SetWarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
