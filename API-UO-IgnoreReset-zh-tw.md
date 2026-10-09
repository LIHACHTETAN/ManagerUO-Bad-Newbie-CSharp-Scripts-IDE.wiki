# UO.IgnoreReset

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

清除被忽略的 serial 的正常清單。

## 完整語法

```text
UO.IgnoreReset() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Bridge.IgnoreReset 呼叫 State.IgnoredSerials.Clear。從此過濾器中刪除所有 serial，包括在常規 bridge 會話中透過其他搜尋新增的內容。
- 不清除命名的 AddIgnoreList、刪除物件或重置 FindType 結果。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. IgnoreReset

清除被忽略的 serial 的正常清單。

Bridge.IgnoreReset 呼叫 State.IgnoredSerials.Clear。從此過濾器中刪除所有 serial，包括在常規 bridge 會話中透過其他搜尋新增的內容。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `IgnoreReset`.

#### 2. IgnoreReset

Bridge.IgnoreReset 呼叫 State.IgnoredSerials.Clear。從此過濾器中刪除所有 serial，包括在常規 bridge 會話中透過其他搜尋新增的內容。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `IgnoreReset`.

不清除命名的 AddIgnoreList、刪除物件或重置 FindType 結果。


## 範例

### 直接來電

```vb
# 直接來電
#
# 清除被忽略的 serial 的正常清單。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 清除被忽略的 serial 的正常清單。

    # 清除被忽略的 serial 的正常清單。
    UO.IgnoreReset()
End Sub
```

**參數與執行說明:**

- 清除被忽略的 serial 的正常清單。

### 顯式選項

```vb
# 顯式選項
#
# 清除被忽略的 serial 的正常清單。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Bridge.IgnoreReset 呼叫 State.IgnoredSerials.Clear。從此過濾器中刪除所有 serial，
    # 包括在常規 bridge 會話中透過其他搜尋添加的內容。

    # Bridge.IgnoreReset 呼叫 State.IgnoredSerials.Clear。從此過濾器中刪除所有 serial，包括在常規 bridge 會話中透過其他搜尋新增的內容。
    UO.Print(UO.GetIgnoreList())
    UO.IgnoreReset()
End Sub
```

**參數與執行說明:**

- Bridge.IgnoreReset 呼叫 State.IgnoredSerials.Clear。從此過濾器中刪除所有 serial，包括在常規 bridge 會話中透過其他搜尋新增的內容。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 清除被忽略的 serial 的正常清單。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 不清除命名的 AddIgnoreList、刪除物件或重置 FindType 結果。

    # 不清除命名的 AddIgnoreList、刪除物件或重置 FindType 結果。
    UO.Ignore("lasttarget")
    UO.IgnoreReset()
    UO.Print(UO.GetIgnoreList())
End Sub
```

**參數與執行說明:**

- 不清除命名的 AddIgnoreList、刪除物件或重置 FindType 結果。

---

[ru](API-UO-IgnoreReset) · [en](API-UO-IgnoreReset-en) · [uk](API-UO-IgnoreReset-uk) · [de](API-UO-IgnoreReset-de) · [fr](API-UO-IgnoreReset-fr) · [it](API-UO-IgnoreReset-it) · [es](API-UO-IgnoreReset-es) · [zh-tw](API-UO-IgnoreReset-zh-tw) · [ja](API-UO-IgnoreReset-ja) · [ko](API-UO-IgnoreReset-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
