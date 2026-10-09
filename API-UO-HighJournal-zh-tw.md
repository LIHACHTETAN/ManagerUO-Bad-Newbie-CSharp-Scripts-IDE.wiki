# UO.HighJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

傳回最大可用日誌索引。

## 完整語法

```text
UO.HighJournal() -> Any
```

## 參數

沒有參數。

## 傳回值

Integer — 行數減去 1（對於非空日誌），-1（對於空日誌）。在Basic中，索引0是最新的行，最大索引是最舊的。這是索引限制，而不是匹配數。

## 行為

- 新消息和清潔改變了界限。這裡從新記錄到舊記錄的順序是 Journal(0)。
- 主目錄：

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

傳回最大可用日誌索引。

報名表：
```text
UO.HighJournal() -> Any
```

新消息和清潔改變了界限。這裡從新記錄到舊記錄的順序是Journal(0)。

測試片段C#：
```csharp
case "highjournal": return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : bridge.JournalEntryCount() - 1);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. JournalEntryCount

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

主目錄：

測試片段C#：
```csharp
public int JournalEntryCount() => Invoke(() => JournalManager.Entries.Count);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `JournalEntryCount`.

Integer — 行數減去 1（對於非空日誌），-1（對於空日誌）。在Basic中，索引0是最新的行，最大索引是最舊的。這是索引限制，而不是匹配數。


## 範例

### 檢查條目

```vb
# 檢查條目
#
# 傳回最大可用日誌索引。
#
# Integer — 行數減去 1（對於非空日誌），-1（對於空日誌）。在 Basic 中，索引 0 是
# 最新的行，最大索引是最舊的。這是索引限制，而不是數量
# 巧合。

SUB Main()
    # 負邊界意味著緩衝區為空。
    # 如果緩衝區不為空，則 Journal(0) 讀取新條目。

    IF UO.HighJournal() >= 0 THEN
        VAR text = UO.Journal(0)
        UO.Print(text)
    END IF
END SUB
```

**參數與執行說明:**

- 負邊界意味著緩衝區為空。
- 如果緩衝區不為空，則 Journal(0) 讀取新條目。

### 可用線路數

```vb
# 可用線路數
#
# 傳回最大可用日誌索引。
#
# Integer — 行數減去 1（對於非空日誌），-1（對於空日誌）。在 Basic 中，索引 0 是
# 最新的行，最大索引是最舊的。這是索引限制，而不是數量
# 巧合。

SUB Main()
    # 當日誌為空時，HighJournal=-1，所以total=0。 LowJournal 描述的是下界，而不是
    # 行數。
    # 這是本地儲存的行總數； LineCount 指的是最後一次搜尋。

    VAR total = UO.HighJournal() + 1
    UO.Print('Rows: ' + STR(total))
END SUB
```

**參數與執行說明:**

- 當日誌為空時，HighJournal=-1，所以total=0。 LowJournal 描述的是下界，而不是行數。
- 這是本地儲存的行總數； LineCount 指的是最後一次搜尋。

### 讀取邊框上的線

```vb
# 讀取邊框上的線
#
# 傳回最大可用日誌索引。
#
# Integer — 行數減去 1（對於非空日誌），-1（對於空日誌）。在 Basic 中，索引 0 是
# 最新的行，最大索引是最舊的。這是索引限制，而不是數量
# 巧合。

SUB Main()
    # index直接轉為Journal，不減一。
    # 此索引可能會隨著傳入訊息而變化；緩衝區在呼叫之間不會凍結。

    VAR index = UO.HighJournal()
    IF index >= 0 THEN
        VAR text = UO.Journal(index)
        UO.Print(text)
    END IF
END SUB
```

**參數與執行說明:**

- index直接轉為Journal，不減一。
- 此索引可能會隨著傳入訊息而變化；緩衝區在呼叫之間不會凍結。

---

[ru](API-UO-HighJournal) · [en](API-UO-HighJournal-en) · [uk](API-UO-HighJournal-uk) · [de](API-UO-HighJournal-de) · [fr](API-UO-HighJournal-fr) · [it](API-UO-HighJournal-it) · [es](API-UO-HighJournal-es) · [zh-tw](API-UO-HighJournal-zh-tw) · [ja](API-UO-HighJournal-ja) · [ko](API-UO-HighJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
