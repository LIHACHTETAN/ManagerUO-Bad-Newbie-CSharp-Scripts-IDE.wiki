# UO.TextOpen

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

開啟本機文字視窗。

## 完整語法

```text
UO.TextOpen() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 儲存_textWindowOpen=true並用目前的_textWindow呼叫YokoTextWindowGump.Show。緩衝區沒有被清除；重新開啟會顯示累積的行數。
- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. TextOpen

開啟本機文字視窗。

儲存_textWindowOpen=true並用目前的_textWindow呼叫YokoTextWindowGump.Show。緩衝區沒有被清除；重新開啟會顯示累積的行數。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `TextOpen`.

#### 2. TextOpen

儲存_textWindowOpen=true並用目前的_textWindow呼叫YokoTextWindowGump.Show。緩衝區沒有被清除；重新開啟會顯示累積的行數。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `TextOpen`.

此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 開啟本機文字視窗。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 開啟本機文字視窗。

    # 開啟本機文字視窗。
    UO.TextOpen()
End Sub
```

**參數與執行說明:**

- 開啟本機文字視窗。

### 顯式選項

```vb
# 顯式選項
#
# 開啟本機文字視窗。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 儲存_textWindowOpen=true並用目前的_textWindow呼叫YokoTextWindowGump.Show。緩衝器
    # 沒有清理乾淨；重新開啟會顯示累積的行數。

    # 儲存_textWindowOpen=true並用目前的_textWindow呼叫YokoTextWindowGump.Show。緩衝區沒有被清除；重新開啟會顯示累積的行數。
    UO.TextPrint("Example")
    UO.TextOpen()
End Sub
```

**參數與執行說明:**

- 儲存_textWindowOpen=true並用目前的_textWindow呼叫YokoTextWindowGump.Show。緩衝區沒有被清除；重新開啟會顯示累積的行數。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 開啟本機文字視窗。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 動作是本機介面/緩衝區；網路訊息和伺服器
    # 沒有確認。

    # 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。
    UO.TextOpen()
    UO.Wait(500)
    UO.TextClose()
End Sub
```

**參數與執行說明:**

- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

---

[ru](API-UO-TextOpen) · [en](API-UO-TextOpen-en) · [uk](API-UO-TextOpen-uk) · [de](API-UO-TextOpen-de) · [fr](API-UO-TextOpen-fr) · [it](API-UO-TextOpen-it) · [es](API-UO-TextOpen-es) · [zh-tw](API-UO-TextOpen-zh-tw) · [ja](API-UO-TextOpen-ja) · [ko](API-UO-TextOpen-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
