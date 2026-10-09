# UO.QuestRequest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求伺服器任務選單。

## 完整語法

```text
UO.QuestRequest() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- QuestRequest 將 GameActions.RequestQuestMenu(_world) 傳送到遊戲串流。團隊不讀取或建立任務。
- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

請求伺服器任務選單。

QuestRequest 將 GameActions.RequestQuestMenu(_world) 傳送到遊戲串流。團隊不讀取或建立任務。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. QuestRequest

QuestRequest 將 GameActions.RequestQuestMenu(_world) 傳送到遊戲串流。團隊不讀取或建立任務。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `QuestRequest`.

在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。


## 範例

### 直接來電

```vb
# 直接來電
#
# 請求伺服器任務選單。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 請求伺服器任務選單。

    # 請求伺服器任務選單。
    UO.QuestRequest()
End Sub
```

**參數與執行說明:**

- 請求伺服器任務選單。

### 顯式選項

```vb
# 顯式選項
#
# 請求伺服器任務選單。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # QuestRequest 將 GameActions.RequestQuestMenu(_world) 傳送到遊戲串流。團隊不讀書
    # 並且不創建任務。

    # QuestRequest 將 GameActions.RequestQuestMenu(_world) 傳送到遊戲串流。團隊不讀取或建立任務。
    If UO.IsOnline() Then
        UO.QuestRequest()
    End If
End Sub
```

**參數與執行說明:**

- QuestRequest 將 GameActions.RequestQuestMenu(_world) 傳送到遊戲串流。團隊不讀取或建立任務。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 請求伺服器任務選單。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 在範例中，WAIT 僅指定腳本暫停；暫停結束並不證明請求已完成
    # 伺服器。

    # 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。
    UO.QuestRequest()
    UO.Wait(500)
    UO.Print(UO.GetGumpsCount())
End Sub
```

**參數與執行說明:**

- 在範例中，WAIT 僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

---

[ru](API-UO-QuestRequest) · [en](API-UO-QuestRequest-en) · [uk](API-UO-QuestRequest-uk) · [de](API-UO-QuestRequest-de) · [fr](API-UO-QuestRequest-fr) · [it](API-UO-QuestRequest-it) · [es](API-UO-QuestRequest-es) · [zh-tw](API-UO-QuestRequest-zh-tw) · [ja](API-UO-QuestRequest-ja) · [ko](API-UO-QuestRequest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
