# UO.SetShowZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

更改本地標誌 showZ runtime。

## 完整語法

```text
UO.SetShowZ(stateValue:Any) -> Unit
```

## 參數

- `stateValue` — 0 關閉；任何非零整數包括。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 將NumberConversions.ToInt之後的0或1的值賦給showZ。該函數本身不會改變座標，也不會發送資料包。
- 這是目前runtime的compatibility儲存。項目private mulPath/showZ中沒有消費者；此變更不會重置 assets 或更改高度顯示。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. SetShowZ

更改本地標誌 showZ runtime。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `SetShowZ`.

這是目前runtime的compatibility儲存。項目private mulPath/showZ中沒有消費者；此變更不會重置 assets 或更改高度顯示。


## 範例

### 直接來電

```vb
# 直接來電
#
# 更改本地標誌 showZ runtime。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 更改本地標誌 showZ runtime。

    # 更改本地標誌 showZ runtime。
    UO.SetShowZ(1)
End Sub
```

**參數與執行說明:**

- 更改本地標誌 showZ runtime。

### 顯式選項

```vb
# 顯式選項
#
# 更改本地標誌 showZ runtime。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 將NumberConversions.ToInt之後的0或1的值賦給showZ。這個函數本身並不是
    # 更改座標並且不發送資料包。

    # 將NumberConversions.ToInt之後的0或1的值賦給showZ。該函數本身不會改變座標，也不會發送資料包。
    UO.SetShowZ(0)
End Sub
```

**參數與執行說明:**

- 將NumberConversions.ToInt之後的0或1的值賦給showZ。該函數本身不會改變座標，也不會發送資料包。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 更改本地標誌 showZ runtime。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 這是目前runtime的compatibility儲存。項目private中沒有消費者
    # mulPath/showZ；此變更不會重設 assets 或變更高度顯示。

    # 這是目前runtime的compatibility儲存。項目private mulPath/showZ中沒有消費者；此變更不會重置 assets 或更改高度顯示。
    ApplyValue(1)
End Sub

Sub ApplyValue(value)
    # value 傳輸時不進行隱藏物件搜索
    UO.SetShowZ(value)
End Sub
```

**參數與執行說明:**

- 這是目前runtime的compatibility儲存。項目private mulPath/showZ中沒有消費者；此變更不會重置 assets 或更改高度顯示。

---

[ru](API-UO-SetShowZ) · [en](API-UO-SetShowZ-en) · [uk](API-UO-SetShowZ-uk) · [de](API-UO-SetShowZ-de) · [fr](API-UO-SetShowZ-fr) · [it](API-UO-SetShowZ-it) · [es](API-UO-SetShowZ-es) · [zh-tw](API-UO-SetShowZ-zh-tw) · [ja](API-UO-SetShowZ-ja) · [ko](API-UO-SetShowZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
