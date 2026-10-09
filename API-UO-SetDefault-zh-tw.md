# UO.SetDefault

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將名為 alias serial 的狀態儲存為 runtime。

## 完整語法

```text
UO.SetDefault(name:Any, object:Any) -> Unit
```

## 參數

- `name` — 名稱 alias 作為文本，大小寫由 Objects 字典處理。
- `object` — Serial/別名透過 Arg/GetObject。名稱和 serial 按此順序排列。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteLegacyManualAlias 呼叫 state.Objects.Set(Text(0),Arg(1))。沒有互動選擇； serial的存在尚未得到證實。
- 這是記錄物件名稱，而不是重置設定檔或更改 defaults 上的所有設定。在後續呼叫中，alias 會重新啟用。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

將名為 alias serial 的狀態儲存為 runtime。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

這是記錄物件名稱，而不是重置設定檔或更改 defaults 上的所有設定。在後續呼叫中，alias 會重新啟用。


## 範例

### 直接來電

```vb
# 直接來電
#
# 將名為 alias serial 的狀態儲存為 runtime。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 將名為 alias serial 的狀態儲存為 runtime。

    # 將名為 alias serial 的狀態儲存為 runtime。
    UO.SetDefault("manualObject", UO.Self())
End Sub
```

**參數與執行說明:**

- 將名為 alias serial 的狀態儲存為 runtime。

### 顯式選項

```vb
# 顯式選項
#
# 將名為 alias serial 的狀態儲存為 runtime。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # ExecuteLegacyManualAlias 呼叫 state.Objects.Set(Text(0),Arg(1))。互動選擇
    # 否；不檢查 serial 是否存在。

    # ExecuteLegacyManualAlias 呼叫 state.Objects.Set(Text(0),Arg(1))。沒有互動選擇； serial的存在尚未得到證實。
    UO.SetDefault("manualBag", UO.Backpack())
    UO.Print(UO.GetSerial("manualBag"))
End Sub
```

**參數與執行說明:**

- ExecuteLegacyManualAlias 呼叫 state.Objects.Set(Text(0),Arg(1))。沒有互動選擇； serial的存在尚未得到證實。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 將名為 alias serial 的狀態儲存為 runtime。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 這是記錄物件名稱，而不是重置設定檔或更改 defaults 上的所有設定。當
    # 再次啟用 alias 的後續呼叫。

    # 這是記錄物件名稱，而不是重置設定檔或更改 defaults 上的所有設定。在後續呼叫中，alias 會重新啟用。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.SetDefault("manualTarget", id)
        UO.Print(UO.GetName("manualTarget"))
    End If
End Sub
```

**參數與執行說明:**

- 這是記錄物件名稱，而不是重置設定檔或更改 defaults 上的所有設定。在後續呼叫中，alias 會重新啟用。

---

[ru](API-UO-SetDefault) · [en](API-UO-SetDefault-en) · [uk](API-UO-SetDefault-uk) · [de](API-UO-SetDefault-de) · [fr](API-UO-SetDefault-fr) · [it](API-UO-SetDefault-it) · [es](API-UO-SetDefault-es) · [zh-tw](API-UO-SetDefault-zh-tw) · [ja](API-UO-SetDefault-ja) · [ko](API-UO-SetDefault-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
