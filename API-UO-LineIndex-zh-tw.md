# UO.LineIndex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

如果所選條目仍儲存在日誌中，則傳回該條目的目前索引。

## 完整語法

```text
UO.LineIndex() -> Any
```

## 參數

沒有參數。

## 傳回值

Integer 是 0（最新行）的目前索引。 -1 表示沒有選擇或所選條目已被刪除/逐出。這不是 InJournal 的結果：不需要從索引中減去 1。

## 行為

- 搜尋和 Journal/GetJournal/LastJournalMessage 儲存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，保留的欄位將保留，但 LineIndex/GetFoundedTextIndex 傳回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。
- 索引是根據記錄的身份重新計算的。新消息會增加它。舊儲存的索引不是永久的ID；GetFoundedText 對於文字來說更安全。
- 主目錄：  Basic: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

如果所選條目仍儲存在日誌中，則傳回該條目的目前索引。

報名表：
```text
UO.LineIndex() -> Any
```

搜尋和Journal/GetJournal/LastJournalMessage保存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，保留的欄位將保留，但 LineIndex/GetFoundedTextIndex 傳回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。

測試片段C#：
```csharp
case "lineindex": return new InjectionValue(GetFoundedTextIndex());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetFoundedTextIndex

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

索引是根據記錄的身份重新計算的。新消息會增加它。舊保存的索引不是永久的ID；GetFoundedText 對於文字來說更安全。

測試片段C#：
```csharp
public int GetFoundedTextIndex() => selectedJournalEntry != null && bridge is IApiJournalReader reader
            ? reader.FindJournalEntryIndex(selectedJournalEntry.Identity) : foundedTextIndex;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetFoundedTextIndex`.

Integer 是 0（最新行）的目前索引。 -1 表示沒有選擇或所選條目已被刪除/逐出。這不是 InJournal 的結果：不需要從索引中減去 1。


## 範例

### 找到的記錄的索引

```vb
# 找到的記錄的索引
#
# 如果所選條目仍儲存在日誌中，則傳回該條目的目前索引。
#
# Integer 是 0（最新行）的目前索引。 -1表示沒有選擇或已選擇
# 該條目已被刪除/驅逐。這不是 InJournal 的結果：1 不需要從索引中減去。

SUB Main()
    # 不含參數的 Getter 讀取目前腳本的選擇。 0 - 新線路，-1 - 無線路
    # 目前緩衝區。
    # 該文字取自已儲存的條目，因此新訊息不會取代它。

    IF UO.InJournal('notice') > 0 THEN
        VAR index = UO.LineIndex()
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
# Integer 是 0（最新行）的目前索引。 -1表示沒有選擇或已選擇
# 該條目已被刪除/驅逐。這不是 InJournal 的結果：1 不需要從索引中減去。

SUB Main()
    # Journal(0)選擇最後一個條目；檢查排除空日誌。
    # 允許使用空的 text 作為有效條目。

    VAR text = UO.Journal(0)
    IF UO.LineIndex() >= 0 THEN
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
# Integer 是 0（最新行）的目前索引。 -1表示沒有選擇或已選擇
# 該條目已被刪除/驅逐。這不是 InJournal 的結果：1 不需要從索引中減去。

SUB Main()
    # 等待 100 毫秒允許新訊息到達。 after 再次找到相同的條目。
    # after刪除後可能會增加或變成-1；GetFoundedText 仍包含已儲存
    # 文本。

    IF UO.InJournal('needle') > 0 THEN
        VAR before = UO.LineIndex()
        UO.Wait(100)
        VAR after = UO.LineIndex()
        UO.Print(STR(before) + ' -> ' + STR(after))
    END IF
END SUB
```

**參數與執行說明:**

- 等待 100 毫秒允許新訊息到達。 after 再次找到相同的條目。
- after刪除後可能會增加或變成-1；GetFoundedText 仍包含已儲存的文字。

---

[ru](API-UO-LineIndex) · [en](API-UO-LineIndex-en) · [uk](API-UO-LineIndex-uk) · [de](API-UO-LineIndex-de) · [fr](API-UO-LineIndex-fr) · [it](API-UO-LineIndex-it) · [es](API-UO-LineIndex-es) · [zh-tw](API-UO-LineIndex-zh-tw) · [ja](API-UO-LineIndex-ja) · [ko](API-UO-LineIndex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
