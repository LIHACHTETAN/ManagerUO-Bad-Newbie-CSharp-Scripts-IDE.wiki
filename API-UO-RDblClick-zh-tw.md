# UO.RDblClick

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

合成雙擊滑鼠：右鍵。

## 完整語法

```text
UO.RDblClick(x:Integer, y:Integer) -> Unit
```

## 參數

- `x` — Integer X 視窗像素 ClassicUO，不是世界座標。
- `y` — Integer Y 視窗像素 ClassicUO，不是世界座標。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Bridge 呼叫 WarpMouse(x,y)，更新 Mouse.Position 和 SDL_WarpMouseInWindow，然後更新 MouseButton down/up 兩次。雙擊之間沒有停頓。
- 需要一個有輸入焦點的開啟圖形視窗 ClassicUO；否則 RequireGameInput 拋出 InvalidOperationException。 user32 mouse_event 適用於 Windows。點下的按鈕/物件取決於目前介面。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. RDblClick

合成雙擊滑鼠：右鍵。

Bridge 呼叫 WarpMouse(x,y)，更新 Mouse.Position 和 SDL_WarpMouseInWindow，然後更新 MouseButton down/up 兩次。雙擊之間沒有停頓。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `RDblClick`.

#### 2. RDblClick

Bridge 呼叫 WarpMouse(x,y)，更新 Mouse.Position 和 SDL_WarpMouseInWindow，然後更新 MouseButton down/up 兩次。雙擊之間沒有停頓。

需要一個有輸入焦點的開啟圖形視窗 ClassicUO；否則 RequireGameInput 拋出 InvalidOperationException。 user32 mouse_event 適用於 Windows。點下的按鈕/物件取決於目前介面。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `RDblClick`.

#### 3. WarpMouse

需要一個有輸入焦點的開啟圖形視窗 ClassicUO；否則 RequireGameInput 拋出 InvalidOperationException。 user32 mouse_event 適用於 Windows。點下的按鈕/物件取決於目前介面。

需要一個有輸入焦點的開啟圖形視窗 ClassicUO；否則 RequireGameInput 拋出 InvalidOperationException。 user32 mouse_event 適用於 Windows。點下的按鈕/物件取決於目前介面。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `WarpMouse`.

#### 4. RequireGameInput

需要一個有輸入焦點的開啟圖形視窗 ClassicUO；否則 RequireGameInput 拋出 InvalidOperationException。 user32 mouse_event 適用於 Windows。點下的按鈕/物件取決於目前介面。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `RequireGameInput`.

需要一個有輸入焦點的開啟圖形視窗 ClassicUO；否則 RequireGameInput 拋出 InvalidOperationException。 user32 mouse_event 適用於 Windows。點下的按鈕/物件取決於目前介面。


## 範例

### 直接來電

```vb
# 直接來電
#
# 合成雙擊滑鼠：右鍵。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 合成雙擊滑鼠：右鍵。

    # 合成雙擊滑鼠：右鍵。
    UO.RDblClick(100, 100)
End Sub
```

**參數與執行說明:**

- 合成雙擊滑鼠：右鍵。

### 顯式選項

```vb
# 顯式選項
#
# 合成雙擊滑鼠：右鍵。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Bridge 呼叫 WarpMouse(x,y)，更新 Mouse.Position 和 SDL_WarpMouseInWindow，然後兩個
    # 次 MouseButton down/up。雙擊之間沒有停頓。

    # Bridge 呼叫 WarpMouse(x,y)，更新 Mouse.Position 和 SDL_WarpMouseInWindow，然後更新 MouseButton down/up 兩次。雙擊之間沒有停頓。
    Dim x = 120
    Dim y = 140
    UO.RDblClick(x, y)
End Sub
```

**參數與執行說明:**

- Bridge 呼叫 WarpMouse(x,y)，更新 Mouse.Position 和 SDL_WarpMouseInWindow，然後更新 MouseButton down/up 兩次。雙擊之間沒有停頓。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 合成雙擊滑鼠：右鍵。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 需要一個帶有輸入焦點的開啟圖形視窗 ClassicUO；否則 RequireGameInput 拋出
    # InvalidOperationException。 user32 mouse_event 可在 Windows 上使用。點下的按鈕/對象
    # 取決於當前介面。

    # 需要一個有輸入焦點的開啟圖形視窗 ClassicUO；否則 RequireGameInput 拋出 InvalidOperationException。 user32 mouse_event 適用於 Windows。點下的按鈕/物件取決於目前介面。
    ClickAt(100, 100)
End Sub

Sub ClickAt(x, y)
    # x/y - 視窗像素，設定適當的點
    UO.RDblClick(x, y)
End Sub
```

**參數與執行說明:**

- 需要一個有輸入焦點的開啟圖形視窗 ClassicUO；否則 RequireGameInput 拋出 InvalidOperationException。 user32 mouse_event 適用於 Windows。點下的按鈕/物件取決於目前介面。

---

[ru](API-UO-RDblClick) · [en](API-UO-RDblClick-en) · [uk](API-UO-RDblClick-uk) · [de](API-UO-RDblClick-de) · [fr](API-UO-RDblClick-fr) · [it](API-UO-RDblClick-it) · [es](API-UO-RDblClick-es) · [zh-tw](API-UO-RDblClick-zh-tw) · [ja](API-UO-RDblClick-ja) · [ko](API-UO-RDblClick-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
