# UO.TextClear

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

清除本機文字視窗的緩衝區。

## 完整語法

```text
UO.TextClear() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 清潔_textWindow；如果視窗已打開，請用空列表重新顯示它。關閉的視窗仍然關閉。客戶端日誌未清除。
- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. TextClear

清除本機文字視窗的緩衝區。

清潔_textWindow；如果視窗已打開，請用空列表重新顯示它。關閉的視窗仍然關閉。客戶端日誌未清除。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `TextClear`.

#### 2. TextClear

清潔_textWindow；如果視窗已打開，請用空列表重新顯示它。關閉的視窗仍然關閉。客戶端日誌未清除。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `TextClear`.

此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 清除本機文字視窗的緩衝區。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 清除本機文字視窗的緩衝區。

    # 清除本機文字視窗的緩衝區。
    UO.TextClear()
End Sub
```

**參數與執行說明:**

- 清除本機文字視窗的緩衝區。

### 顯式選項

```vb
# 顯式選項
#
# 清除本機文字視窗的緩衝區。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 清潔_textWindow；如果視窗已打開，請用空列表重新顯示它。關閉
    # 窗戶仍然關閉。客戶端日誌未清除。

    # 清潔_textWindow；如果視窗已打開，請用空列表重新顯示它。關閉的視窗仍然關閉。客戶端日誌未清除。
    UO.TextPrint("Old line")
    UO.TextClear()
End Sub
```

**參數與執行說明:**

- 清潔_textWindow；如果視窗已打開，請用空列表重新顯示它。關閉的視窗仍然關閉。客戶端日誌未清除。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 清除本機文字視窗的緩衝區。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 動作是本機介面/緩衝區；網路訊息和伺服器
    # 沒有確認。

    # 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。
    UO.TextClose()
    UO.TextClear()
    UO.TextOpen()
End Sub
```

**參數與執行說明:**

- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

---

[ru](API-UO-TextClear) · [en](API-UO-TextClear-en) · [uk](API-UO-TextClear-uk) · [de](API-UO-TextClear-de) · [fr](API-UO-TextClear-fr) · [it](API-UO-TextClear-it) · [es](API-UO-TextClear-es) · [zh-tw](API-UO-TextClear-zh-tw) · [ja](API-UO-TextClear-ja) · [ko](API-UO-TextClear-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
