# UO.KeyPress

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

合成一個或多個沖壓件 virtual-key。

## 完整語法

```text
UO.KeyPress(key:Integer) -> Unit
UO.KeyPress(key:Integer, count:Integer) -> Unit
UO.KeyPress(key:Integer, count:Integer, delay:Integer) -> Unit
```

## 參數

- `key` — Integer virtual-key Windows，減少為byte。這不是一個字串，也不是ID target。
- `count` — 重複次數可選，預設1。 0/負 - 無需按下或等待。
- `delay` — 每次按下（包括最後一次按下）後可選擇毫秒暫停；預設105。由bridge.Wait發送，不受此功能的進一步限制。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Press 將所有表格轉寄至 KeyPress。 KeyPress執行循環count>0：bridge.KeyPress(key)、bridge.Wait(delay)、count--。 Bridge 向下/向上傳送 user32 keybd_event。
- 需要開啟帶有輸入焦點的圖形ClassicUO；否則 RequireGameInput 會拋出錯誤。按一下處理目前介面/宏，不傳回伺服器指令的結果。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. KeyPress

合成一個或多個沖壓件 virtual-key。

Press 將所有表格轉寄至 KeyPress。 KeyPress執行循環count>0：bridge.KeyPress(key)、bridge.Wait(delay)、count--。 Bridge 向下/向上傳送 user32 keybd_event。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `KeyPress`.

#### 2. KeyPress

Press 將所有表格轉寄至 KeyPress。 KeyPress執行循環count>0：bridge.KeyPress(key)、bridge.Wait(delay)、count--。 Bridge 向下/向上傳送 user32 keybd_event。

需要開啟帶有輸入焦點的圖形ClassicUO；否則 RequireGameInput 會拋出錯誤。按一下處理目前介面/宏，不傳回伺服器指令的結果。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `KeyPress`.

#### 3. KeyPress

需要開啟帶有輸入焦點的圖形ClassicUO；否則 RequireGameInput 會拋出錯誤。按一下處理目前介面/宏，不傳回伺服器指令的結果。

需要開啟帶有輸入焦點的圖形ClassicUO；否則 RequireGameInput 會拋出錯誤。按一下處理目前介面/宏，不傳回伺服器指令的結果。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `KeyPress`.

#### 4. RequireGameInput

需要開啟帶有輸入焦點的圖形ClassicUO；否則 RequireGameInput 會拋出錯誤。按一下處理目前介面/宏，不傳回伺服器指令的結果。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `RequireGameInput`.

需要開啟帶有輸入焦點的圖形ClassicUO；否則 RequireGameInput 會拋出錯誤。按一下處理目前介面/宏，不傳回伺服器指令的結果。


## 範例

### 直接來電

```vb
# 直接來電
#
# 合成一個或多個沖壓件 virtual-key。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 合成一個或多個沖壓件 virtual-key。

    # 合成一個或多個沖壓件 virtual-key。
    UO.KeyPress(0x70)
End Sub
```

**參數與執行說明:**

- 合成一個或多個沖壓件 virtual-key。

### 顯式選項

```vb
# 顯式選項
#
# 合成一個或多個沖壓件 virtual-key。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Press 將所有表格轉寄至 KeyPress。 KeyPress執行循環count>0：bridge.KeyPress(key)，
    # bridge.Wait(delay)、count--。 Bridge 向下/向上傳送 user32 keybd_event。

    # Press 將所有表格轉寄至 KeyPress。 KeyPress執行循環count>0：bridge.KeyPress(key)、bridge.Wait(delay)、count--。 Bridge 向下/向上傳送 user32 keybd_event。
    UO.KeyPress(0x70, 2, 250)
End Sub
```

**參數與執行說明:**

- Press 將所有表格轉寄至 KeyPress。 KeyPress執行循環count>0：bridge.KeyPress(key)、bridge.Wait(delay)、count--。 Bridge 向下/向上傳送 user32 keybd_event。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 合成一個或多個沖壓件 virtual-key。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 需要開啟帶有輸入焦點的圖形ClassicUO；否則 RequireGameInput 拋出
    # 錯誤。按一下處理目前介面/宏，伺服器指令的結果不處理
    # 返回。

    # 需要開啟帶有輸入焦點的圖形ClassicUO；否則 RequireGameInput 會拋出錯誤。按一下處理目前介面/宏，不傳回伺服器指令的結果。
    UO.KeyPress(0x70, 0)
    UO.Print("Zero count sends no key")
End Sub
```

**參數與執行說明:**

- 需要開啟帶有輸入焦點的圖形ClassicUO；否則 RequireGameInput 會拋出錯誤。按一下處理目前介面/宏，不傳回伺服器指令的結果。

---

[ru](API-UO-KeyPress) · [en](API-UO-KeyPress-en) · [uk](API-UO-KeyPress-uk) · [de](API-UO-KeyPress-de) · [fr](API-UO-KeyPress-fr) · [it](API-UO-KeyPress-it) · [es](API-UO-KeyPress-es) · [zh-tw](API-UO-KeyPress-zh-tw) · [ja](API-UO-KeyPress-ja) · [ko](API-UO-KeyPress-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
