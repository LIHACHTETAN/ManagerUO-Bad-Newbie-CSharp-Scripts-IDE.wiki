# UO.ShowJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

開啟本機客戶端日誌視窗。

## 完整語法

```text
UO.ShowJournal() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ShowJournal 呼叫 GameActions.OpenJournal(_world)。記錄不會被清除，文字也不會傳送到伺服器。
- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

開啟本機客戶端日誌視窗。

ShowJournal 呼叫 GameActions.OpenJournal(_world)。記錄不會被清除，文字也不會傳送到伺服器。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. ShowJournal

ShowJournal 呼叫 GameActions.OpenJournal(_world)。記錄不會被清除，文字也不會傳送到伺服器。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ShowJournal`.

僅修改或顯示指定的本機資料。該命令沒有伺服器確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 開啟本機客戶端日誌視窗。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 開啟本機客戶端日誌視窗。

    # 開啟本機客戶端日誌視窗。
    UO.ShowJournal()
End Sub
```

**參數與執行說明:**

- 開啟本機客戶端日誌視窗。

### 顯式選項

```vb
# 顯式選項
#
# 開啟本機客戶端日誌視窗。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # ShowJournal 呼叫 GameActions.OpenJournal(_world)。記錄不清除，文字不傳送到伺服器
    # 已發送。

    # ShowJournal 呼叫 GameActions.OpenJournal(_world)。記錄不會被清除，文字也不會傳送到伺服器。
    UO.Print("Journal example")
    UO.ShowJournal()
End Sub
```

**參數與執行說明:**

- ShowJournal 呼叫 GameActions.OpenJournal(_world)。記錄不會被清除，文字也不會傳送到伺服器。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 開啟本機客戶端日誌視窗。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 僅修改或顯示指定的本機資料。伺服器確認從這裡
    # 沒有團隊。

    # 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。
    UO.ShowJournal()
    UO.Print(UO.LineCount())
End Sub
```

**參數與執行說明:**

- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

---

[ru](API-UO-ShowJournal) · [en](API-UO-ShowJournal-en) · [uk](API-UO-ShowJournal-uk) · [de](API-UO-ShowJournal-de) · [fr](API-UO-ShowJournal-fr) · [it](API-UO-ShowJournal-it) · [es](API-UO-ShowJournal-es) · [zh-tw](API-UO-ShowJournal-zh-tw) · [ja](API-UO-ShowJournal-ja) · [ko](API-UO-ShowJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
