# UO.GetFoundedTextIndex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

如果所選條目仍儲存在日誌中，則傳回該條目的目前索引。

## 完整語法

```text
UO.GetFoundedTextIndex() -> Integer
```

## 參數

沒有參數。

## 傳回值

Integer 是 0（最新行）的目前索引。 -1 表示沒有選擇或所選條目已被刪除/逐出。這不是 InJournal 的結果：不需要從索引中減去 1。

## 行為

- 搜尋和 Journal/GetJournal/LastJournalMessage 儲存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，保留的欄位將保留，但 LineIndex/GetFoundedTextIndex 傳回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。
- 索引是根據記錄的身份重新計算的。新消息會增加它。舊儲存的索引不是永久的ID；GetFoundedText 對於文字來說更安全。
- 主目錄：  Basic: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetFoundedTextIndex

如果所選條目仍儲存在日誌中，則傳回該條目的目前索引。搜尋和 Journal/GetJournal/LastJournalMessage 儲存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，則保存的欄位將保留，但 LineIndex/GetFoundedTextIndex 返回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。索引是根據記錄的身份重新計算的。新消息會增加它。舊保存的索引不是永久的 ID;文字更安全 GetFoundedText。主目錄：  Basic: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

```csharp
public int GetFoundedTextIndex() => selectedJournalEntry != null && bridge is IApiJournalReader reader
            ? reader.FindJournalEntryIndex(selectedJournalEntry.Identity) : foundedTextIndex;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetFoundedTextIndex`.

外部指令的結果：Integer - 0（最新行）的目前索引。 -1 表示沒有選擇或所選條目已被刪除/逐出。這不是 InJournal 的結果：不需要從索引中減去 1。


## 範例

### 找到的記錄的索引

```vb
# 找到的記錄的索引
#
# 如果所選條目仍儲存在日誌中，則傳回該條目的目前索引。
#
# Integer 是 0（最新行）的目前索引。 -1 表示沒有選擇或所選條目已被刪除/逐出。這不是 InJournal 的結果：不需要從索引中減去 1。

SUB Main()
    # 不含參數的 Getter 讀取目前腳本的選擇。 0 - 新行，-1 - 目前緩衝區中沒有行。
    # 該文字取自已儲存的條目，因此新訊息不會取代它。

    # 不含參數的 Getter 讀取目前腳本的選擇。 0 - 新行，-1 - 目前緩衝區中沒有行。
    IF UO.InJournal('notice') > 0 THEN
        VAR index = UO.GetFoundedTextIndex()
        VAR text = UO.GetFoundedText()
        UO.Print(STR(index) + ': ' + text)
    END IF
END SUB
```

**參數與執行說明:**

- 不含參數的 Getter 讀取目前腳本的選擇。 0 - 新行，-1 - 目前緩衝區中沒有行。
- 該文字取自已儲存的條目，因此新訊息不會取代它。

### 檢查正讀

```vb
# 檢查正讀
#
# 如果所選條目仍儲存在日誌中，則傳回該條目的目前索引。
#
# Integer 是 0（最新行）的目前索引。 -1 表示沒有選擇或所選條目已被刪除/逐出。這不是 InJournal 的結果：不需要從索引中減去 1。

SUB Main()
    # Journal(0)選擇最後一個條目；檢查排除空日誌。
    # 允許使用空的 text 作為有效條目。

    # Journal(0)選擇最後一個條目；檢查排除空日誌。
    VAR text = UO.Journal(0)
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(text)
    END IF
END SUB
```

**參數與執行說明:**

- Journal(0)選擇最後一個條目；檢查排除空日誌。
- 允許使用空的 text 作為有效條目。

### 等待後更新索引

```vb
# 等待後更新索引
#
# 如果所選條目仍儲存在日誌中，則傳回該條目的目前索引。
#
# Integer 是 0（最新行）的目前索引。 -1 表示沒有選擇或所選條目已被刪除/逐出。這不是 InJournal 的結果：不需要從索引中減去 1。

SUB Main()
    # 等待 100 毫秒允許新訊息到達。 after 再次找到相同的條目。
    # after刪除後可能會增加或變成-1；GetFoundedText 仍包含已儲存的文字。

    # 等待 100 毫秒允許新訊息到達。 after 再次找到相同的條目。
    IF UO.InJournal('needle') > 0 THEN
        VAR before = UO.GetFoundedTextIndex()
        UO.Wait(100)
        VAR after = UO.GetFoundedTextIndex()
        UO.Print(STR(before) + ' -> ' + STR(after))
    END IF
END SUB
```

**參數與執行說明:**

- 等待 100 毫秒允許新訊息到達。 after 再次找到相同的條目。
- after刪除後可能會增加或變成-1；GetFoundedText 仍包含已儲存的文字。

---

[ru](API-UO-GetFoundedTextIndex) · [en](API-UO-GetFoundedTextIndex-en) · [uk](API-UO-GetFoundedTextIndex-uk) · [de](API-UO-GetFoundedTextIndex-de) · [fr](API-UO-GetFoundedTextIndex-fr) · [it](API-UO-GetFoundedTextIndex-it) · [es](API-UO-GetFoundedTextIndex-es) · [zh-tw](API-UO-GetFoundedTextIndex-zh-tw) · [ja](API-UO-GetFoundedTextIndex-ja) · [ko](API-UO-GetFoundedTextIndex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
