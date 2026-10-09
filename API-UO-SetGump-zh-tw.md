# UO.SetGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

更改現有伺服器 gump 的欄位。

## 完整語法

```text
UO.SetGump(gumpId:Any, identifier:Any, key:Any, stateValue:Any) -> Unit
UO.SetGump(identifier:Any, key:Any, stateValue:Any) -> Unit
```

## 參數

- `gumpId` — 僅四參數形式：serial/id 或零索引 gump。具有三個用途的表格 -1 - 選定/最後一個 gump。
- `identifier` — 字串 "checkbox"、"radio" 或 "textentry"，大小寫不重要。不受支援的名稱不會變更該欄位。
- `key` — Integer：第一個 LocalSerial/ID 元素，然後是指定型別元素中的零索引。無元素 - 錯誤訊息。
- `stateValue` — 對於 checkbox/radio："checked"、"true" 不區分大小寫或非零識別的 Integer 包括；另一個關閉。對於 textentry - 所有文字均通過 ToString。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- SetGumpValue 呼叫 TrySetGumpValue；當 0 顯示訊息。更改已存在的 gump 的本地字段，並且不註冊等待新視窗的 hook。
- 更改 checkbox/textentry 本身不會向伺服器發送回應。若要接聽，請透過 SendGumpSelect/WaitGump 選擇按鈕；單選按鈕在單獨的視圖中處理。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. SetGump

更改現有伺服器 gump 的欄位。

SetGumpValue 呼叫 TrySetGumpValue；當 0 顯示訊息。更改已存在的 gump 的本地字段，並且不註冊等待新視窗的 hook。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `SetGump`.

#### 2. SetGumpValue

SetGumpValue 呼叫 TrySetGumpValue；當 0 顯示訊息。更改已存在的 gump 的本地字段，並且不註冊等待新視窗的 hook。

更改 checkbox/textentry 本身不會向伺服器發送回應。若要接聽，請透過 SendGumpSelect/WaitGump 選擇按鈕；單選按鈕在單獨的視圖中處理。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

更改 checkbox/textentry 本身不會向伺服器發送回應。若要接聽，請透過 SendGumpSelect/WaitGump 選擇按鈕；單選按鈕在單獨的視圖中處理。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `TrySetGumpValueUnsafe`.

更改 checkbox/textentry 本身不會向伺服器發送回應。若要接聽，請透過 SendGumpSelect/WaitGump 選擇按鈕；單選按鈕在單獨的視圖中處理。


## 範例

### 直接來電

```vb
# 直接來電
#
# 更改現有伺服器 gump 的欄位。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 更改現有伺服器 gump 的欄位。

    # 更改現有伺服器 gump 的欄位。
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump("checkbox", 0, 1)
    End If
End Sub
```

**參數與執行說明:**

- 更改現有伺服器 gump 的欄位。

### 顯式選項

```vb
# 顯式選項
#
# 更改現有伺服器 gump 的欄位。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # SetGumpValue 呼叫 TrySetGumpValue；當 0 顯示訊息。已經更改本地字段
    # 現有的 gump 並且不註冊等待新視窗的 hook。

    # SetGumpValue 呼叫 TrySetGumpValue；當 0 顯示訊息。更改已存在的 gump 的本地字段，並且不註冊等待新視窗的 hook。
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump(0, "textentry", 0, "Example")
    End If
End Sub
```

**參數與執行說明:**

- SetGumpValue 呼叫 TrySetGumpValue；當 0 顯示訊息。更改已存在的 gump 的本地字段，並且不註冊等待新視窗的 hook。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 更改現有伺服器 gump 的欄位。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 更改 checkbox/textentry 本身不會向伺服器發送回應。要回答，請選擇
    # 透過 SendGumpSelect/WaitGump 按鈕；單選按鈕在單獨的視圖中處理。

    # 更改 checkbox/textentry 本身不會向伺服器發送回應。若要接聽，請透過 SendGumpSelect/WaitGump 選擇按鈕；單選按鈕在單獨的視圖中處理。
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump("radio", 0, "true")
        UO.SetGump("checkbox", 0, 0)
    End If
End Sub
```

**參數與執行說明:**

- 更改 checkbox/textentry 本身不會向伺服器發送回應。若要接聽，請透過 SendGumpSelect/WaitGump 選擇按鈕；單選按鈕在單獨的視圖中處理。

---

[ru](API-UO-SetGump) · [en](API-UO-SetGump-en) · [uk](API-UO-SetGump-uk) · [de](API-UO-SetGump-de) · [fr](API-UO-SetGump-fr) · [it](API-UO-SetGump-it) · [es](API-UO-SetGump-es) · [zh-tw](API-UO-SetGump-zh-tw) · [ja](API-UO-SetGump-ja) · [ko](API-UO-SetGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
