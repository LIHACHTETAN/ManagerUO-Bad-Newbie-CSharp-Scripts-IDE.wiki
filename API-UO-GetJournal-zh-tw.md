# UO.GetJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取目前索引處的行文字並為 GetFoundedText/Line* 選擇該條目。

## 完整語法

```text
UO.GetJournal(index:Integer) -> String
```

## 參數

- `index` — 強制 Integer 為目前索引：0 表示最新行，1 表示前一行。當訊息到達時索引會移動。這不是 serial，不是模板的 ID 變體，也不是 InJournal 的陽性結果。
- `StringIndex` — 強制 Integer 為目前索引：0 表示最新行，1 表示前一行。當訊息到達時索引會移動。這不是 serial，不是模板的 ID 變體，也不是 InJournal 的陽性結果。

## 傳回值

String - 行文本，如果索引不正確/日誌為空，則為空白行。現有行也可以有空文字：讀取 LineIndex >= 0 後確認該條目已被選取。這不是行數。

## 行為

- 搜尋和 Journal/GetJournal/LastJournalMessage 儲存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，保留的欄位將保留，但 LineIndex/GetFoundedTextIndex 傳回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。
- 直讀重置ID替代品；GetFoundedTextID/FoundedParamId 後給出 0。 Journal本身不會重新計算LineCount。
- 主目錄： https://forum.yoko.com.ua/viewtopic.php?p=27633 ； 。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetJournalText

讀取目前索引處的行文字並選擇該條目 GetFoundedText/Line*。搜尋和 Journal/GetJournal/LastJournalMessage 儲存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，則保存的欄位將保留，但 LineIndex/GetFoundedTextIndex 返回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。直讀復位 ID 替代方案； GetFoundedTextID/FoundedParamId 之後他們給 0。我 Journal 不重新計算 LineCount。主要目錄： https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

```csharp
public string GetJournalText(int index)
        {
            SelectJournalEntry(ReadJournalSnapshot(index));
            return selectedJournalEntry?.Text ?? string.Empty;
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetJournalText`.

外部命令的結果：String - 該行的文本，如果索引不正確/空日誌，則為空白行。現有行也可以有空文字：讀取 LineIndex >= 0 後確認該條目已被選取。這不是行數。


## 範例

### 最後一行及其作者

```vb
# 最後一行及其作者
#
# 讀取目前索引處的行文字並為 GetFoundedText/Line* 選擇該條目。
#
# String - 行文本，如果索引不正確/日誌為空，則為空白行。現有行也可以有空文字：讀取 LineIndex >= 0 後確認該條目已被選取。這不是行數。

SUB Main()
    # 0 是最新系列。首先，讀取文字和作者，然後顯示結果。
    # Print可新增留言；已儲存的 text/author 參考先前所選的條目。

    # 0 是最新系列。首先，讀取文字和作者，然後顯示結果。
    VAR text = UO.GetJournal(0)
    VAR author = UO.LineName()
    UO.Print(author + ': ' + text)
END SUB
```

**參數與執行說明:**

- 0 是最新系列。首先，讀取文字和作者，然後顯示結果。
- Print可新增留言；已儲存的 text/author 參考先前所選的條目。

### 上一行（如果存在）

```vb
# 上一行（如果存在）
#
# 讀取目前索引處的行文字並為 GetFoundedText/Line* 選擇該條目。
#
# String - 行文本，如果索引不正確/日誌為空，則為空白行。現有行也可以有空文字：讀取 LineIndex >= 0 後確認該條目已被選取。這不是行數。

SUB Main()
    # 1 是前一個條目，HighJournal 是最大可用索引。
    # 日誌可能會在呼叫之間發生變化。對於已經找到的行數據，使用GetFoundedText。

    # 1 是前一個條目，HighJournal 是最大可用索引。
    IF UO.HighJournal() >= 1 THEN
        VAR text = UO.GetJournal(1)
        UO.Print(text)
    END IF
END SUB
```

**參數與執行說明:**

- 1 是前一個條目，HighJournal 是最大可用索引。
- 日誌可能會在呼叫之間發生變化。對於已經找到的行數據，使用GetFoundedText。

### 區分空文本和無行文本

```vb
# 區分空文本和無行文本
#
# 讀取目前索引處的行文字並為 GetFoundedText/Line* 選擇該條目。
#
# String - 行文本，如果索引不正確/日誌為空，則為空白行。現有行也可以有空文字：讀取 LineIndex >= 0 後確認該條目已被選取。這不是行數。

SUB Main()
    # LineIndex=-1 表示所選條目遺失/刪除。 Len(text)=0 本身並不意味著這個。
    # 儲存測試結果，直到診斷輸出加入到日誌中。

    # LineIndex=-1 表示所選條目遺失/刪除。 Len(text)=0 本身並不意味著這個。
    VAR text = UO.GetJournal(0)
    VAR index = UO.LineIndex()
    IF index < 0 THEN
        UO.Print('No record')
    ELSE
        UO.Print('Text length: ' + STR(Len(text)))
    END IF
END SUB
```

**參數與執行說明:**

- LineIndex=-1 表示所選條目遺失/刪除。 Len(text)=0 本身並不意味著這個。
- 儲存測試結果，直到診斷輸出加入到日誌中。

---

[ru](API-UO-GetJournal) · [en](API-UO-GetJournal-en) · [uk](API-UO-GetJournal-uk) · [de](API-UO-GetJournal-de) · [fr](API-UO-GetJournal-fr) · [it](API-UO-GetJournal-it) · [es](API-UO-GetJournal-es) · [zh-tw](API-UO-GetJournal-zh-tw) · [ja](API-UO-GetJournal-ja) · [ko](API-UO-GetJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
