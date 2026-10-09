# UO.TextPrint

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將一行新增至本機文字視窗並將其開啟。

## 完整語法

```text
UO.TextPrint(text:String) -> Unit
```

## 參數

- `text` — 透過 ToString 發送簡訊；儲存為已發送。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 當限制為MaxTextWindowLines=2000時，刪除舊行，然後新增text或空白行，設定_textWindowOpen=true並顯示視窗。這不是日誌中的 UO.Print，也不是對伺服器的演講。
- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. TextPrint

將一行新增至本機文字視窗並將其開啟。

當限制為MaxTextWindowLines=2000時，刪除舊行，然後新增text或空白行，設定_textWindowOpen=true並顯示視窗。這不是日誌中的 UO.Print，也不是對伺服器的演講。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `TextPrint`.

#### 2. TextPrint

當限制為MaxTextWindowLines=2000時，刪除舊行，然後新增text或空白行，設定_textWindowOpen=true並顯示視窗。這不是日誌中的 UO.Print，也不是對伺服器的演講。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `TextPrint`.

此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 將一行新增至本機文字視窗並將其開啟。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 將一行新增至本機文字視窗並將其開啟。

    # 將一行新增至本機文字視窗並將其開啟。
    UO.TextPrint("Example")
End Sub
```

**參數與執行說明:**

- 將一行新增至本機文字視窗並將其開啟。

### 顯式選項

```vb
# 顯式選項
#
# 將一行新增至本機文字視窗並將其開啟。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 如果限制為MaxTextWindowLines=2000，則刪除舊行，然後新增text或空白
    # 行，設定 _textWindowOpen=true 並顯示視窗。這不是雜誌上的 UO.Print 也不是演講
    # 伺服器。

    # 當限制為MaxTextWindowLines=2000時，刪除舊行，然後新增text或空白行，設定_textWindowOpen=true並顯示視窗。這不是日誌中的 UO.Print，也不是對伺服器的演講。
    Dim message = "Line 1"
    UO.TextPrint(message)
    UO.TextPrint("Line 2")
End Sub
```

**參數與執行說明:**

- 當限制為MaxTextWindowLines=2000時，刪除舊行，然後新增text或空白行，設定_textWindowOpen=true並顯示視窗。這不是日誌中的 UO.Print，也不是對伺服器的演講。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 將一行新增至本機文字視窗並將其開啟。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 動作是本機介面/緩衝區；網路訊息和伺服器
    # 沒有確認。

    # 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。
    UO.TextClear()
    UO.TextPrint("Fresh report")
    UO.TextClose()
End Sub
```

**參數與執行說明:**

- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

---

[ru](API-UO-TextPrint) · [en](API-UO-TextPrint-en) · [uk](API-UO-TextPrint-uk) · [de](API-UO-TextPrint-de) · [fr](API-UO-TextPrint-fr) · [it](API-UO-TextPrint-it) · [es](API-UO-TextPrint-es) · [zh-tw](API-UO-TextPrint-zh-tw) · [ja](API-UO-TextPrint-ja) · [ko](API-UO-TextPrint-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
