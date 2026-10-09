# UO.WarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取或查詢角色的戰鬥模式。

## 完整語法

```text
UO.WarMode() -> Integer
UO.WarMode(mode:Integer) -> Unit
```

## 參數

- `mode` — 可選 Integer：0 停用，任何非零值啟用。沒有參數的形式只能讀取。

## 傳回值

無參數 Integer Boolean：1 - 目前 Player 處於戰鬥模式，0 - 和平模式/無 Player。從mode - Unit，沒有結果。

## 行為

- WarMode()在本地讀取Player.InWarMode。 WarMode(mode)以選擇的模式呼叫GameActions.ToggleWarMode；如果沒有 Player，則不會執行請求。
- 不要將帶有參數的表單的結果指派給變數。立即重讀並不是在線確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. WarMode

讀取或查詢角色的戰鬥模式。

WarMode()在本地讀取Player.InWarMode。 WarMode(mode)以選擇的模式呼叫GameActions.ToggleWarMode；如果沒有 Player，則不會執行請求。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WarMode`.

#### 2. WarMode

WarMode()在本地讀取Player.InWarMode。 WarMode(mode)以選擇的模式呼叫GameActions.ToggleWarMode；如果沒有 Player，則不會執行請求。

無參數 Integer Boolean：1 - 目前 Player 處於戰鬥模式，0 - 和平模式/無 Player。從mode - Unit，沒有結果。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `WarMode`.

不要將帶有參數的表單的結果指派給變數。立即重讀並不是在線確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 讀取或查詢角色的戰鬥模式。
#
# 無參數 Integer Boolean：1 - 目前 Player 處於戰鬥模式，0 - 和平模式/無
# Player。從mode - Unit，沒有結果。

Sub Main()
    # 讀取或查詢角色的戰鬥模式。

    # 讀取或查詢角色的戰鬥模式。
    Dim active = UO.WarMode()
    UO.Print(active)
End Sub
```

**參數與執行說明:**

- 讀取或查詢角色的戰鬥模式。

### 顯式選項

```vb
# 顯式選項
#
# 讀取或查詢角色的戰鬥模式。
#
# 無參數 Integer Boolean：1 - 目前 Player 處於戰鬥模式，0 - 和平模式/無
# Player。從mode - Unit，沒有結果。

Sub Main()
    # WarMode()在本地讀取Player.InWarMode。 WarMode(mode) 呼叫 GameActions.ToggleWarMode
    # 選定的模式；如果沒有 Player，則不會執行請求。

    # WarMode()在本地讀取Player.InWarMode。 WarMode(mode)以選擇的模式呼叫GameActions.ToggleWarMode；如果沒有 Player，則不會執行請求。
    UO.WarMode(1)
    UO.Wait(250)
    UO.Print(UO.WarMode())
End Sub
```

**參數與執行說明:**

- WarMode()在本地讀取Player.InWarMode。 WarMode(mode)以選擇的模式呼叫GameActions.ToggleWarMode；如果沒有 Player，則不會執行請求。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 讀取或查詢角色的戰鬥模式。
#
# 無參數 Integer Boolean：1 - 目前 Player 處於戰鬥模式，0 - 和平模式/無
# Player。從mode - Unit，沒有結果。

Sub Main()
    # 不要將帶有參數的表單的結果指派給變數。立即重讀不是
    # 是網路確認。

    # 不要將帶有參數的表單的結果指派給變數。立即重讀並不是在線確認。
    Dim before = UO.WarMode()
    UO.WarMode(0)
    UO.Print(before)
End Sub
```

**參數與執行說明:**

- 不要將帶有參數的表單的結果指派給變數。立即重讀並不是在線確認。

---

[ru](API-UO-WarMode) · [en](API-UO-WarMode-en) · [uk](API-UO-WarMode-uk) · [de](API-UO-WarMode-de) · [fr](API-UO-WarMode-fr) · [it](API-UO-WarMode-it) · [es](API-UO-WarMode-es) · [zh-tw](API-UO-WarMode-zh-tw) · [ja](API-UO-WarMode-ja) · [ko](API-UO-WarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
