# UO.TextClose

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

關閉本機文字窗口，儲存緩衝區。

## 完整語法

```text
UO.TextClose() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 指定現有 YokoTextWindowGump 的 _textWindowOpen=false 和 Dispose。 _textWindow 清單沒有被清除；TextOpen將再次亮相。
- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. TextClose

關閉本機文字窗口，儲存緩衝區。

指定現有 YokoTextWindowGump 的 _textWindowOpen=false 和 Dispose。 _textWindow 清單沒有被清除；TextOpen將再次亮相。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `TextClose`.

#### 2. TextClose

指定現有 YokoTextWindowGump 的 _textWindowOpen=false 和 Dispose。 _textWindow 清單沒有被清除；TextOpen將再次亮相。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `TextClose`.

此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 關閉本機文字窗口，儲存緩衝區。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 關閉本機文字窗口，儲存緩衝區。

    # 關閉本機文字窗口，儲存緩衝區。
    UO.TextClose()
End Sub
```

**參數與執行說明:**

- 關閉本機文字窗口，儲存緩衝區。

### 顯式選項

```vb
# 顯式選項
#
# 關閉本機文字窗口，儲存緩衝區。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 指定現有 YokoTextWindowGump 的 _textWindowOpen=false 和 Dispose。列表 _textWindow 不
    # 清除；TextOpen將再次展現它的線條。

    # 指定現有 YokoTextWindowGump 的 _textWindowOpen=false 和 Dispose。 _textWindow 清單沒有被清除；TextOpen將再次亮相。
    UO.TextPrint("Retained line")
    UO.TextClose()
End Sub
```

**參數與執行說明:**

- 指定現有 YokoTextWindowGump 的 _textWindowOpen=false 和 Dispose。 _textWindow 清單沒有被清除；TextOpen將再次亮相。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 關閉本機文字窗口，儲存緩衝區。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 動作是本機介面/緩衝區；網路訊息和伺服器
    # 沒有確認。

    # 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。
    UO.TextPrint("Retained line")
    UO.TextClose()
    UO.Wait(250)
    UO.TextOpen()
End Sub
```

**參數與執行說明:**

- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

---

[ru](API-UO-TextClose) · [en](API-UO-TextClose-en) · [uk](API-UO-TextClose-uk) · [de](API-UO-TextClose-de) · [fr](API-UO-TextClose-fr) · [it](API-UO-TextClose-it) · [es](API-UO-TextClose-es) · [zh-tw](API-UO-TextClose-zh-tw) · [ja](API-UO-TextClose-ja) · [ko](API-UO-TextClose-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
