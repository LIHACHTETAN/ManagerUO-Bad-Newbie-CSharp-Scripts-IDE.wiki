# UO.GetFoundedTextTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

傳回所選日誌條目的毫秒時間戳記。

## 完整語法

```text
UO.GetFoundedTextTimer() -> Integer
```

## 參數

沒有參數。

## 傳回值

Integer — 從 runtime 開始錄製時刻（以毫秒為單位），與 Now() 相容。開始前的條目為 0。沒選也0；不正確的日曆標記為 -1。這不是過去的時間，也不是十分之一秒 UO.Timer()。

## 行為

- 搜尋和 Journal/GetJournal/LastJournalMessage 儲存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，保留的欄位將保留，但 LineIndex/GetFoundedTextIndex 傳回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。
- Getter 不執行搜尋且不選擇最新行。 Null/空值可能是有效資料；考慮搜尋結果。
- 主目錄：https://forum.yoko.com.ua/viewtopic.php?p=27633。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetFoundedTextTimer

傳回所選日誌條目的毫秒時間戳記。搜尋和 Journal/GetJournal/LastJournalMessage 儲存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，保留的欄位將保留，但 LineIndex/GetFoundedTextIndex 傳回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。 Getter 不執行搜索，也不選擇最新行。 Null/空值可能是有效資料；考慮搜尋結果。主目錄：https://forum.yoko.com.ua/viewtopic.php?p=27633。

```csharp
public int GetFoundedTextTimer() => selectedJournalEntry != null ? JournalEntryTime(selectedJournalEntry.Timestamp) : 0;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetFoundedTextTimer`.

外部指令的結果：Integer - 從 runtime 開始記錄時刻（以毫秒為單位），與 Now() 相容。開始前的條目為 0。沒選也0；不正確的日曆標記為 -1。這不是過去的時間，也不是十分之一秒 UO.Timer()。


## 範例

### 搜尋後讀取字段

```vb
# 搜尋後讀取字段
#
# 傳回所選日誌條目的毫秒時間戳記。
#
# Integer — 從 runtime 開始錄製時刻（以毫秒為單位），與 Now() 相容。開始前的條目為 0。沒選也0；不正確的日曆標記為 -1。這不是過去的時間，也不是十分之一秒
# UO.Timer()。

SUB Main()
    # notice 是搜尋文字的範例。 Getter 僅在成功搜尋後才不帶參數呼叫。
    # Integer — 從 runtime 開始錄製時刻（以毫秒為單位），與 Now() 相容。開始前的條目為 0。沒選也0；不正確的日曆標記為 -1。這不是過去的時間，也不是十分之一秒
    # UO.Timer()。

    # notice 是搜尋文字的範例。 Getter 僅在成功搜尋後才不帶參數呼叫。
    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.GetFoundedTextTimer()
        UO.Print('Timestamp ms: ' + STR(value))
    END IF
END SUB
```

**參數與執行說明:**

- notice 是搜尋文字的範例。 Getter 僅在成功搜尋後才不帶參數呼叫。
- Integer — 從 runtime 開始錄製時刻（以毫秒為單位），與 Now() 相容。開始前的條目為 0。沒選也0；不正確的日曆標記為 -1。這不是過去的時間，也不是十分之一秒 UO.Timer()。

### 讀取特定行的字段

```vb
# 讀取特定行的字段
#
# 傳回所選日誌條目的毫秒時間戳記。
#
# Integer — 從 runtime 開始錄製時刻（以毫秒為單位），與 Now() 相容。開始前的條目為 0。沒選也0；不正確的日曆標記為 -1。這不是過去的時間，也不是十分之一秒
# UO.Timer()。

SUB Main()
    # Journal(0) 選擇一個新條目。 index 和 value 在 Print 之前讀取。
    # index 檢查可讓您區分不存在記錄和有效的 null 或空白欄位。

    # Journal(0) 選擇一個新條目。 index 和 value 在 Print 之前讀取。
    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.GetFoundedTextTimer()
    IF index >= 0 THEN
        UO.Print(STR(value))
    END IF
END SUB
```

**參數與執行說明:**

- Journal(0) 選擇一個新條目。 index 和 value 在 Print 之前讀取。
- index 檢查可讓您區分不存在記錄和有效的 null 或空白欄位。

### 在下次搜尋之前保存字段

```vb
# 在下次搜尋之前保存字段
#
# 傳回所選日誌條目的毫秒時間戳記。
#
# Integer — 從 runtime 開始錄製時刻（以毫秒為單位），與 Now() 相容。開始前的條目為 0。沒選也0；不正確的日曆標記為 -1。這不是過去的時間，也不是十分之一秒
# UO.Timer()。

SUB Main()
    # 第一次搜尋選擇 success，第二次搜尋取代或重設選擇。 saved 已包含必填欄位的副本。
    # 儲存的 VAR 不會隨著新的搜尋、清除或接收訊息而改變。

    # 第一次搜尋選擇 success，第二次搜尋取代或重設選擇。 saved 已包含必填欄位的副本。
    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedTextTimer()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**參數與執行說明:**

- 第一次搜尋選擇 success，第二次搜尋取代或重設選擇。 saved 已包含必填欄位的副本。
- 儲存的 VAR 不會隨著新的搜尋、清除或接收訊息而改變。

---

[ru](API-UO-GetFoundedTextTimer) · [en](API-UO-GetFoundedTextTimer-en) · [uk](API-UO-GetFoundedTextTimer-uk) · [de](API-UO-GetFoundedTextTimer-de) · [fr](API-UO-GetFoundedTextTimer-fr) · [it](API-UO-GetFoundedTextTimer-it) · [es](API-UO-GetFoundedTextTimer-es) · [zh-tw](API-UO-GetFoundedTextTimer-zh-tw) · [ja](API-UO-GetFoundedTextTimer-ja) · [ko](API-UO-GetFoundedTextTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
