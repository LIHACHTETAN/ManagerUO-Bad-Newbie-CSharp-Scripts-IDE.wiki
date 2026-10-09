# UO.WaitJournalLine

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

等待本地日誌中的合適訊息。

## 完整語法

```text
UO.WaitJournalLine(StartTime:Any, Str:Any, MaxWaitTimeMS:Any) -> Any
```

## 參數

- `StartTime` — 所需的開始標籤：Integer Now()，單位為毫秒，0 為執行開始。也接受 LineTime（現代日期 20000...100000 天）中的 Decimal OLE date。整數 20000...100000 總是毫秒，而不是日期。不要透露條目的年齡。
- `Str` — 透過 | 搜尋到的子字串或多個替代項，例如 success|failed。每個替代項邊緣的空格將被刪除，空替代項將被跳過。這是純文本，而不是正規表示式。使用非空模板。不區分大小寫的搜尋。
- `MaxWaitTimeMS` — 強制 Integer 逾時（以毫秒為單位）；正值限制等待，0 表示無限制等待。負值僅限於0。停止腳本會中斷等待。

## 傳回值

Boolean - 如果找到文字則為 TRUE，如果存在正逾時而沒有符合則為 FALSE。這不是指數或數量。布林值也可以在腳本中出現為1/0。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 搜尋和 Journal/GetJournal/LastJournalMessage 儲存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，保留的欄位將保留，但 LineIndex/GetFoundedTextIndex 傳回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。
- 呼叫時初始邊界是固定的，輪詢大約每 25 毫秒發生一次。預期本身不會觸發技能或物品。等待後的LineCount指的是最後一次搜尋。
- 若要僅過濾系統字串，請使用 WaitJournalLineSystem。
- 主目錄：

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

等待本地日誌中的合適訊息。

報名表：
```text
UO.WaitJournalLine(StartTime:Any, Str:Any, MaxWaitTimeMS:Any) -> Any
```

搜尋和Journal/GetJournal/LastJournalMessage保存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，保留的欄位將保留，但 LineIndex/GetFoundedTextIndex 傳回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。

測試片段C#：
```csharp
case "waitjournalline": return WaitJournalLine(arguments, false);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. WaitJournalLine

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

呼叫時初始邊界是固定的，輪詢大約每 25 毫秒發生一次。預期本身不會觸發技能或物品。等待後的LineCount指的是最後一次搜尋。

測試片段C#：
```csharp
private InjectionValue WaitJournalLine(InjectionValue[] arguments, bool systemOnly)
        {
            string pattern = arguments.Length > 1 ? arguments[1].ToString() : string.Empty;
            int timeout = arguments.Length > 2 ? Math.Max(0, NumberConversions.ToInt(arguments[2])) : 0;
            int startAge = GetJournalStartAge(arguments.Length > 0 ? arguments[0] : InjectionValue.Zero);
            DateTime startedAt = timeSource.Now;
            DateTime deadline = timeSource.Now.AddMilliseconds(timeout);

            do
            {
                int currentStartAge = (int)Math.Min(int.MaxValue,
                    startAge + Math.Max(0d, (timeSource.Now - startedAt).TotalMilliseconds));
                int result = systemOnly
                    ? bridge.InJournalSystemBetweenTimes(pattern, currentStartAge, 0, -1)
                    : bridge.InJournalBetweenTimes(pattern, currentStartAge, 0, -1);
                SelectJournalSearchResult(result, pattern, ignoreCase: true);
                if (result > 0)
                {
                    return InjectionValue.True;
                }
                if (timeout > 0 && timeSource.Now >= deadline)
                {
                    return InjectionValue.False;
                }
                bridge.Wait(25);
            }
            while (true);
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitJournalLine`.

#### 3. InJournalSystemBetweenTimes

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

若要僅過濾系統字串，請使用 WaitJournalLineSystem。

測試片段C#：
```csharp
public int InJournalSystemBetweenTimes(string pattern, int startTime, int endTime, int limit)
        {
            DateTime now = DateTime.Now;
            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));
            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));
            return FindJournal(pattern, start, end, limit, true, true);
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `InJournalSystemBetweenTimes`.

#### 4. InJournalBetweenTimes

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

主目錄：

測試片段C#：
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)
        {
            DateTime now = DateTime.Now;
            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));
            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));
            return FindJournal(pattern, start, end, limit, false, true);
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `InJournalBetweenTimes`.

#### 5. Wait

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

主目錄：

測試片段C#：
```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Wait`.

Boolean - 如果找到文字則為 TRUE，如果存在正逾時而沒有符合則為 FALSE。這不是指數或數量。布林值也可以在腳本中出現為1/0。


## 範例

### 儲存標籤後等待

```vb
# 儲存標籤後等待
#
# 等待本地日誌中的合適訊息。
#
# Boolean - 如果找到文字則為 TRUE，如果存在正逾時而沒有符合則為 FALSE。這不是
# 指數而不是數量。布林值也可以在腳本中出現為1/0。

SUB Main()
    # started — 等待之前的邊界。 3000 - 最長等待時間（以毫秒為單位）。此模板包含兩個
    # 結果。
    # FALSE - 在此期間未找到文字；伺服器可以使用不同的措詞。

    VAR started = Now()
    VAR found = UO.WaitJournalLine(started, 'success|failed', 3000)
    IF found THEN
        UO.Print(UO.GetFoundedText())
    ELSE
        UO.Print('Timeout')
    END IF
END SUB
```

**參數與執行說明:**

- started — 等待之前的邊界。 3000 - 最長等待時間（以毫秒為單位）。此模式包含兩個結果。
- FALSE - 在此期間未找到文字；伺服器可以使用不同的措詞。

### 從執行開始進行簡短檢查

```vb
# 從執行開始進行簡短檢查
#
# 等待本地日誌中的合適訊息。
#
# Boolean - 如果找到文字則為 TRUE，如果存在正逾時而沒有符合則為 FALSE。這不是
# 指數而不是數量。布林值也可以在腳本中出現為1/0。

SUB Main()
    # 0是runtime的開始，而不是超時。 100——超時。
    # 找到的行可能在呼叫之前已經存在於日誌中。

    IF UO.WaitJournalLine(0, 'notice', 100) THEN
        VAR author = UO.LineName()
        UO.Print(author)
    END IF
END SUB
```

**參數與執行說明:**

- 0是runtime的開始，而不是超時。 100——超時。
- 找到的行可能在呼叫之前已經存在於日誌中。

### 所選行的日曆邊界

```vb
# 所選行的日曆邊界
#
# 等待本地日誌中的合適訊息。
#
# Boolean - 如果找到文字則為 TRUE，如果存在正逾時而沒有符合則為 FALSE。這不是
# 指數而不是數量。布林值也可以在腳本中出現為1/0。

SUB Main()
    # stamp 儲存 Decimal LineTime，而不儲存 CInt/STR：這是日曆日期，而不是 Now()。 1500—
    # 毫秒的等待。
    # 邊框已開啟。如果所選字串包含 response，則它本身可能是合適的。

    VAR text = UO.Journal(0)
    IF UO.LineIndex() >= 0 THEN
        VAR stamp = UO.LineTime()
        VAR found = UO.WaitJournalLine(stamp, 'response', 1500)
        UO.Print(STR(found))
    END IF
END SUB
```

**參數與執行說明:**

- stamp 儲存 Decimal LineTime，而不儲存 CInt/STR：這是日曆日期，而不是 Now()。 1500 - 等待毫秒數。
- 邊框已開啟。如果所選字串包含 response，則它本身可能是合適的。

---

[ru](API-UO-WaitJournalLine) · [en](API-UO-WaitJournalLine-en) · [uk](API-UO-WaitJournalLine-uk) · [de](API-UO-WaitJournalLine-de) · [fr](API-UO-WaitJournalLine-fr) · [it](API-UO-WaitJournalLine-it) · [es](API-UO-WaitJournalLine-es) · [zh-tw](API-UO-WaitJournalLine-zh-tw) · [ja](API-UO-WaitJournalLine-ja) · [ko](API-UO-WaitJournalLine-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
