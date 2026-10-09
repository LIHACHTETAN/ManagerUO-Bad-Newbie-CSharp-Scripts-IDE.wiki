# UO.LastJournalMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取最新本機日誌條目的文字。

## 完整語法

```text
UO.LastJournalMessage() -> Any
```

## 參數

沒有參數。

## 傳回值

String — 新條目的文本；如果沒有日誌或條目本身包含空文本，則為空字串。

## 行為

- 搜尋和 Journal/GetJournal/LastJournalMessage 儲存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，保留的欄位將保留，但 LineIndex/GetFoundedTextIndex 傳回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。
- 以與 Journal(0) 相同的方式更新 Line* 的選擇和欄位。
- 主目錄：

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

讀取最新本機日誌條目的文字。

報名表：
```text
UO.LastJournalMessage() -> Any
```

搜尋和Journal/GetJournal/LastJournalMessage保存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，保留的欄位將保留，但 LineIndex/GetFoundedTextIndex 傳回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。

測試片段C#：
```csharp
case "lastjournalmessage": return new InjectionValue(GetJournalText(0));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetJournalText

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

以與 Journal(0) 相同的方式更新 Line* 的選擇和欄位。

測試片段C#：
```csharp
public string GetJournalText(int index)
        {
            SelectJournalEntry(ReadJournalSnapshot(index));
            return selectedJournalEntry?.Text ?? string.Empty;
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetJournalText`.

String — 新條目的文本；如果沒有日誌或條目本身包含空文本，則為空字串。


## 範例

### 讀取並保存文本

```vb
# 讀取並保存文本
#
# 讀取最新本機日誌條目的文字。
#
# String — 新條目的文字；如果沒有日誌或條目本身包含空字串，則為空字串
# 文本。

SUB Main()
    # 沒有爭論；text 複製當前最後一行。
    # 閱讀後的列印本身可能成為最後一條訊息。

    VAR text = UO.LastJournalMessage()
    UO.Print(text)
END SUB
```

**參數與執行說明:**

- 沒有爭論；text 複製當前最後一行。
- 閱讀後的列印本身可能成為最後一條訊息。

### 檢查子字串

```vb
# 檢查子字串
#
# 讀取最新本機日誌條目的文字。
#
# String — 新條目的文字；如果沒有日誌或條目本身包含空字串，則為空字串
# 文本。

SUB Main()
    # InStr 傳回 1 或 0 的位置。僅檢查最後一行。
    # 要搜尋整本雜誌，請使用 InJournal。

    VAR text = UO.LastJournalMessage()
    IF InStr(text, 'bank') > 0 THEN
        UO.Print('Text contains bank')
    END IF
END SUB
```

**參數與執行說明:**

- InStr 傳回 1 或 0 的位置。僅檢查最後一行。
- 要搜尋整本雜誌，請使用 InJournal。

### 與搜尋結果比較

```vb
# 與搜尋結果比較
#
# 讀取最新本機日誌條目的文字。
#
# String — 新條目的文字；如果沒有日誌或條目本身包含空字串，則為空字串
# 文本。

SUB Main()
    # matched 一直儲存到 latest 被讀取為止，因此它不會隨著新的選擇而改變。
    # 最後一則訊息可能與找到的訊息不同； found > 0 表示搜尋成功。

    VAR found = UO.InJournal('needle')
    VAR matched = UO.GetFoundedText()
    VAR latest = UO.LastJournalMessage()
    UO.Print('Found: ' + matched)
    UO.Print('Latest: ' + latest)
END SUB
```

**參數與執行說明:**

- matched 一直儲存到 latest 被讀取為止，因此它不會隨著新的選擇而改變。
- 最後一則訊息可能與找到的訊息不同； found > 0 表示搜尋成功。

---

[ru](API-UO-LastJournalMessage) · [en](API-UO-LastJournalMessage-en) · [uk](API-UO-LastJournalMessage-uk) · [de](API-UO-LastJournalMessage-de) · [fr](API-UO-LastJournalMessage-fr) · [it](API-UO-LastJournalMessage-it) · [es](API-UO-LastJournalMessage-es) · [zh-tw](API-UO-LastJournalMessage-zh-tw) · [ja](API-UO-LastJournalMessage-ja) · [ko](API-UO-LastJournalMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
