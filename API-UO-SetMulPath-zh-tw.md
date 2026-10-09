# UO.SetMulPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將路徑字串 mulPath 儲存到 runtime。

## 完整語法

```text
UO.SetMulPath(pathValue:Any) -> Unit
```

## 參數

- `pathValue` — 透過 ToString 發送簡訊；儲存為已發送。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 分配 mulPath = ToString 或空字串。該函數不會開啟文件，不會重新載入地圖數據，也不會檢查路徑可用性。
- 這是目前runtime的compatibility儲存。項目private mulPath/showZ中沒有消費者；此變更不會重置 assets 或更改高度顯示。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. SetMulPath

將路徑字串 mulPath 儲存到 runtime。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `SetMulPath`.

這是目前runtime的compatibility儲存。項目private mulPath/showZ中沒有消費者；此變更不會重置 assets 或更改高度顯示。


## 範例

### 直接來電

```vb
# 直接來電
#
# 將路徑字串 mulPath 儲存到 runtime。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 將路徑字串 mulPath 儲存到 runtime。

    # 將路徑字串 mulPath 儲存到 runtime。
    UO.SetMulPath("C:\Ultima Online")
End Sub
```

**參數與執行說明:**

- 將路徑字串 mulPath 儲存到 runtime。

### 顯式選項

```vb
# 顯式選項
#
# 將路徑字串 mulPath 儲存到 runtime。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 分配 mulPath = ToString 或空字串。文件打不開，卡數據打不開
    # 重新啟動且此功能不檢查路徑可用性。

    # 分配 mulPath = ToString 或空字串。該函數不會開啟文件，不會重新載入地圖數據，也不會檢查路徑可用性。
    UO.SetMulPath("")
End Sub
```

**參數與執行說明:**

- 分配 mulPath = ToString 或空字串。該函數不會開啟文件，不會重新載入地圖數據，也不會檢查路徑可用性。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 將路徑字串 mulPath 儲存到 runtime。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 這是目前runtime的compatibility儲存。項目private中沒有消費者
    # mulPath/showZ；此變更不會重設 assets 或變更高度顯示。

    # 這是目前runtime的compatibility儲存。項目private mulPath/showZ中沒有消費者；此變更不會重置 assets 或更改高度顯示。
    ApplyValue("C:\Ultima Online")
End Sub

Sub ApplyValue(value)
    # value 傳輸時不進行隱藏物件搜索
    UO.SetMulPath(value)
End Sub
```

**參數與執行說明:**

- 這是目前runtime的compatibility儲存。項目private mulPath/showZ中沒有消費者；此變更不會重置 assets 或更改高度顯示。

---

[ru](API-UO-SetMulPath) · [en](API-UO-SetMulPath-en) · [uk](API-UO-SetMulPath-uk) · [de](API-UO-SetMulPath-de) · [fr](API-UO-SetMulPath-fr) · [it](API-UO-SetMulPath-it) · [es](API-UO-SetMulPath-es) · [zh-tw](API-UO-SetMulPath-zh-tw) · [ja](API-UO-SetMulPath-ja) · [ko](API-UO-SetMulPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
