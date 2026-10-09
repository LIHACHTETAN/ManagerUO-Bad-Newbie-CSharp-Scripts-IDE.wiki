# UO.GumpObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

選擇現有伺服器 gump 進行後續呼叫。

## 完整語法

```text
UO.GumpObject(gumpId:Any) -> Unit
```

## 參數

- `id` — Integer：首先符合LocalSerial或ServerSerial，然後符合目前清單中的零索引gumps。這些不是 ID 按鈕。
- `gumpId` — Integer：首先符合LocalSerial或ServerSerial，然後符合目前清單中的零索引gumps。這些不是 ID 按鈕。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Bridge.SelectGump 儲存 _selectedServerGump。如果 serial 不匹配，則採用索引 0..count-1。未找到 - 選定的 gump 變為 null，並顯示一則訊息。
- Gump 未打開，也沒有向伺服器發送回應。開啟/關閉視窗時索引會變更；對於 stable 選擇，請使用目前的 serial/id。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

選擇現有伺服器 gump 進行後續呼叫。

Bridge.SelectGump 儲存 _selectedServerGump。如果 serial 不匹配，則採用索引 0..count-1。未找到 - 選定的 gump 變為 null，並顯示一則訊息。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. SelectGump

Bridge.SelectGump 儲存 _selectedServerGump。如果 serial 不匹配，則採用索引 0..count-1。未找到 - 選定的 gump 變為 null，並顯示一則訊息。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SelectGump`.

Gump 未打開，也沒有向伺服器發送回應。開啟/關閉視窗時索引會變更；對於 stable 選擇，請使用目前的 serial/id。


## 範例

### 直接來電

```vb
# 直接來電
#
# 選擇現有伺服器 gump 進行後續呼叫。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 選擇現有伺服器 gump 進行後續呼叫。

    # 選擇現有伺服器 gump 進行後續呼叫。
    If UO.GumpExists(0) Then
        UO.GumpObject(0)
    End If
End Sub
```

**參數與執行說明:**

- 選擇現有伺服器 gump 進行後續呼叫。

### 顯式選項

```vb
# 顯式選項
#
# 選擇現有伺服器 gump 進行後續呼叫。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Bridge.SelectGump 儲存 _selectedServerGump。如果 serial 不匹配，則取索引
    # 0..count-1。未找到 - 選定的 gump 變為 null，並顯示一則訊息。

    # Bridge.SelectGump 儲存 _selectedServerGump。如果 serial 不匹配，則採用索引 0..count-1。未找到 - 選定的 gump 變為 null，並顯示一則訊息。
    If UO.GetGumpsCount() > 0 Then
        Dim serial = UO.GetGumpSerial(0)
        UO.GumpObject(serial)
    End If
End Sub
```

**參數與執行說明:**

- Bridge.SelectGump 儲存 _selectedServerGump。如果 serial 不匹配，則採用索引 0..count-1。未找到 - 選定的 gump 變為 null，並顯示一則訊息。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 選擇現有伺服器 gump 進行後續呼叫。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Gump 未打開，也沒有向伺服器發送回應。開盤/收盤時指數發生變化
    # 窗戶；對於 stable 選擇，請使用目前的 serial/id。

    # Gump 未打開，也沒有向伺服器發送回應。開啟/關閉視窗時索引會變更；對於 stable 選擇，請使用目前的 serial/id。
    If UO.GetGumpsCount() > 0 Then
        UO.GumpObject(0)
        UO.Print(UO.LastGump("gumpid"))
    End If
End Sub
```

**參數與執行說明:**

- Gump 未打開，也沒有向伺服器發送回應。開啟/關閉視窗時索引會變更；對於 stable 選擇，請使用目前的 serial/id。

---

[ru](API-UO-GumpObject) · [en](API-UO-GumpObject-en) · [uk](API-UO-GumpObject-uk) · [de](API-UO-GumpObject-de) · [fr](API-UO-GumpObject-fr) · [it](API-UO-GumpObject-it) · [es](API-UO-GumpObject-es) · [zh-tw](API-UO-GumpObject-zh-tw) · [ja](API-UO-GumpObject-ja) · [ko](API-UO-GumpObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
