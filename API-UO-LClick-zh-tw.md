# UO.LClick

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

合成一次滑鼠點選：左鍵。

## 完整語法

```text
UO.LClick(x:Integer, y:Integer) -> Unit
```

## 參數

- `x` — Integer X 視窗像素 ClassicUO，不是世界座標。
- `y` — Integer Y 視窗像素 ClassicUO，不是世界座標。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Bridge 呼叫 WarpMouse(x,y)，更新 Mouse.Position 和 SDL_WarpMouseInWindow，然後更新 MouseButton down/up 一次。雙擊之間沒有停頓。
- 需要一個有輸入焦點的開啟圖形視窗 ClassicUO；否則 RequireGameInput 拋出 InvalidOperationException。 user32 mouse_event 適用於 Windows。點下的按鈕/物件取決於目前介面。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. LClick

合成一次滑鼠點選：左鍵。

Bridge 呼叫 WarpMouse(x,y)，更新 Mouse.Position 和 SDL_WarpMouseInWindow，然後更新 MouseButton down/up 一次。雙擊之間沒有停頓。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `LClick`.

#### 2. LClick

Bridge 呼叫 WarpMouse(x,y)，更新 Mouse.Position 和 SDL_WarpMouseInWindow，然後更新 MouseButton down/up 一次。雙擊之間沒有停頓。

需要一個有輸入焦點的開啟圖形視窗 ClassicUO；否則 RequireGameInput 拋出 InvalidOperationException。 user32 mouse_event 適用於 Windows。點下的按鈕/物件取決於目前介面。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `LClick`.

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
# 合成一次滑鼠點選：左鍵。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 合成一次滑鼠點選：左鍵。

    # 合成一次滑鼠點選：左鍵。
    UO.LClick(100, 100)
End Sub
```

**參數與執行說明:**

- 合成一次滑鼠點選：左鍵。

### 顯式選項

```vb
# 顯式選項
#
# 合成一次滑鼠點選：左鍵。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Bridge 呼叫 WarpMouse(x,y)，更新 Mouse.Position 和 SDL_WarpMouseInWindow，然後一
    # 次 MouseButton down/up。雙擊之間沒有停頓。

    # Bridge 呼叫 WarpMouse(x,y)，更新 Mouse.Position 和 SDL_WarpMouseInWindow，然後更新 MouseButton down/up 一次。雙擊之間沒有停頓。
    Dim x = 120
    Dim y = 140
    UO.LClick(x, y)
End Sub
```

**參數與執行說明:**

- Bridge 呼叫 WarpMouse(x,y)，更新 Mouse.Position 和 SDL_WarpMouseInWindow，然後更新 MouseButton down/up 一次。雙擊之間沒有停頓。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 合成一次滑鼠點選：左鍵。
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
    UO.LClick(x, y)
End Sub
```

**參數與執行說明:**

- 需要一個有輸入焦點的開啟圖形視窗 ClassicUO；否則 RequireGameInput 拋出 InvalidOperationException。 user32 mouse_event 適用於 Windows。點下的按鈕/物件取決於目前介面。

---

[ru](API-UO-LClick) · [en](API-UO-LClick-en) · [uk](API-UO-LClick-uk) · [de](API-UO-LClick-de) · [fr](API-UO-LClick-fr) · [it](API-UO-LClick-it) · [es](API-UO-LClick-es) · [zh-tw](API-UO-LClick-zh-tw) · [ja](API-UO-LClick-ja) · [ko](API-UO-LClick-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
