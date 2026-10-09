# UO.Journal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取目前索引處的行文字並為 GetFoundedText/Line* 選擇該條目。

## 完整語法

```text
UO.Journal(StringIndex:Any) -> Any
UO.Journal(index:Integer) -> String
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

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. GetJournalText

讀取目前索引處的行文字並為 GetFoundedText/Line* 選擇該條目。

報名表：
```text
UO.Journal(index:Integer) -> String
UO.Journal(StringIndex:Any) -> Any
```

搜尋和Journal/GetJournal/LastJournalMessage保存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，保留的欄位將保留，但 LineIndex/GetFoundedTextIndex 傳回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。

測試片段C#：
```csharp
public string GetJournalText(int index)
        {
            SelectJournalEntry(ReadJournalSnapshot(index));
            return selectedJournalEntry?.Text ?? string.Empty;
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetJournalText`.

#### 2. ExecuteClientApiCompatibility

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

直讀重置ID替代品；GetFoundedTextID/FoundedParamId 之後給出 0。 Journal本身不會重新計算LineCount。

測試片段C#：
```csharp
case "journal": return new InjectionValue(GetJournalText(Arg(0)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

String - 行文本，如果索引不正確/日誌為空，則為空白行。現有行也可以有空文字：讀取 LineIndex >= 0 後確認該條目已被選取。這不是行數。


## 範例

### 最後一行及其作者

```vb
# 最後一行及其作者
#
# 讀取目前索引處的行文字並為 GetFoundedText/Line* 選擇該條目。
#
# String - 行文本，如果索引不正確/日誌為空，則為空白行。現有的
# 行，文字也可以為空：讀取 LineIndex >= 0 後確認該條目是
# 已選擇。這不是行數。

SUB Main()
    # 0 是最新系列。首先，讀取文字和作者，然後顯示結果。
    # Print可新增留言；已儲存的 text/author 參考先前所選的條目。

    VAR text = UO.Journal(0)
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
# String - 行文本，如果索引不正確/日誌為空，則為空白行。現有的
# 行，文字也可以為空：讀取 LineIndex >= 0 後確認該條目是
# 已選擇。這不是行數。

SUB Main()
    # 1 是前一個條目，HighJournal 是最大可用索引。
    # 日誌可能會在呼叫之間發生變化。對於已找到的行資料使用
    # GetFoundedText.

    IF UO.HighJournal() >= 1 THEN
        VAR text = UO.Journal(1)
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
# String - 行文本，如果索引不正確/日誌為空，則為空白行。現有的
# 行，文字也可以為空：讀取 LineIndex >= 0 後確認該條目是
# 已選擇。這不是行數。

SUB Main()
    # LineIndex=-1 表示所選條目遺失/刪除。 Len(text)=0 本身並不會這樣做
    # 意味著。
    # 儲存測試結果，直到診斷輸出加入到日誌中。

    VAR text = UO.Journal(0)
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

[ru](API-UO-Journal) · [en](API-UO-Journal-en) · [uk](API-UO-Journal-uk) · [de](API-UO-Journal-de) · [fr](API-UO-Journal-fr) · [it](API-UO-Journal-it) · [es](API-UO-Journal-es) · [zh-tw](API-UO-Journal-zh-tw) · [ja](API-UO-Journal-ja) · [ko](API-UO-Journal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
