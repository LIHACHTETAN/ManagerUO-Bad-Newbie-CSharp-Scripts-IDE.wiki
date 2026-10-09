# UO.WaitingForJournalText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

需要附加比較模式和可選技能/項目啟動的文字。

## 完整語法

```text
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer, skillNameOrObjectId:Any) -> Unit
```

## 參數

- `startTime` — 強制標籤Now()，Integer從runtime開始的毫秒數。檢查標籤不小於startTime的行；0 包括帶有零標籤的條目。
- `maxDelay` — 強制最大等待時間（以毫秒為單位）。 0 和負值意味著立即通過而不是無限等待。
- `text` — 透過 | 搜尋到的子字串或多個替代項，例如 success|failed。每個替代項邊緣的空格將被刪除，空替代項將被跳過。這是純文本，而不是正規表示式。使用非空模板。
- `equals` — 可選 Integer：0（預設）- 子字串；非零值 - 所有文字必須符合一種替代文字。
- `ignoreCase` — 可選 Integer：0（預設）- 區分大小寫；非零 - 忽略。
- `skillNameOrObjectId` — 依名稱、serial/hex 字串或可解析物件別名的可選技能。首先識別技能名稱，否則使用物件。 0/空字串禁用此操作。技能/物品在搜尋前觸發一次。

## 傳回值

Unit - 無回傳值，不要將呼叫指派給變數。完成後 GetFoundedTextIndex >= 0表示所選條目仍然可用；-1 - 未找到/記錄已刪除。只有當選擇成功時，GetFoundedTextID 才會顯示相符的備選方案。

## 行為

- 搜尋和 Journal/GetJournal/LastJournalMessage 儲存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，保留的欄位將保留，但 LineIndex/GetFoundedTextIndex 傳回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。
- 輪詢暫停時間長達 25 毫秒；停止腳本會中斷它。空的替代列表找不到文字。對於 Boolean 結果，使用 WaitJournalLine 及其自己的參數和零逾時的意義。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. WaitingForJournalText

需要附加比較模式和可選技能/項目啟動的文字。

報名表：
```text
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer, skillNameOrObjectId:Any) -> Unit
```

搜尋和Journal/GetJournal/LastJournalMessage保存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，保留的欄位將保留，但 LineIndex/GetFoundedTextIndex 傳回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。

測試片段C#：
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text)
            => WaitingForJournalText(startTime, maxDelay, text, 0, 0, InjectionValue.Zero);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitingForJournalText`.

#### 2. WaitingForJournalText

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

輪詢暫停時間長達 25 毫秒；停止腳本會中斷它。空的替代列表找不到文字。對於 Boolean 結果，使用 WaitJournalLine 及其自己的參數和零逾時的意義。

測試片段C#：
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)
            => WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitingForJournalText`.

#### 3. WaitingForJournalText

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

輪詢暫停時間長達 25 毫秒；停止腳本會中斷它。空的替代列表找不到文字。對於 Boolean 結果，使用 WaitJournalLine 及其自己的參數和零逾時的意義。

測試片段C#：
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase)
            => WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, InjectionValue.Zero);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitingForJournalText`.

#### 4. WaitingForJournalText

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

輪詢暫停時間長達 25 毫秒；停止腳本會中斷它。空的替代列表找不到文字。對於 Boolean 結果，使用 WaitJournalLine 及其自己的參數和零逾時的意義。

測試片段C#：
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase, InjectionValue skillNameOrObjectId)
        {
            int timeout = Math.Max(0, maxDelay);
            bool exactMatch = equals != 0;
            bool caseInsensitive = ignoreCase != 0;
            string pattern = text ?? string.Empty;
            DateTime deadline = timeSource.Now.AddMilliseconds(timeout);
            SelectJournalEntry(null);

            TriggerWaitAction(skillNameOrObjectId);

            do
            {
                int journalCount = Math.Max(0, bridge.JournalEntryCount());
                for (int index = 0; index < journalCount; index++)
                {
                    JournalEntrySnapshot entry = ReadJournalSnapshot(index);
                    int lineTime = entry == null ? -1 : JournalEntryTime(entry.Timestamp);
                    if (lineTime < 0 || lineTime < startTime)
                        continue;

                    string journalText = entry.Text;
                    int matchId = FindJournalPatternId(journalText, pattern, exactMatch, caseInsensitive);
                    if (matchId >= 0)
                    {
                        SelectJournalEntry(entry);
                        foundedTextId = matchId;
                        return;
                    }
                }
                if (timeSource.Now >= deadline)
                    break;
                bridge.Wait(Math.Min(25, Math.Max(1, timeout)));
            }
            while (true);
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitingForJournalText`.

#### 5. JournalEntryCount

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

輪詢暫停時間長達 25 毫秒；停止腳本會中斷它。空的替代列表找不到文字。對於 Boolean 結果，使用 WaitJournalLine 及其自己的參數和零逾時的意義。

測試片段C#：
```csharp
public int JournalEntryCount() => Invoke(() => JournalManager.Entries.Count);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `JournalEntryCount`.

#### 6. Wait

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

輪詢暫停時間長達 25 毫秒；停止腳本會中斷它。空的替代列表找不到文字。對於 Boolean 結果，使用 WaitJournalLine 及其自己的參數和零逾時的意義。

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

Unit - 無回傳值，不要將呼叫指派給變數。完成後 GetFoundedTextIndex >= 0表示所選條目仍然可用；-1 - 未找到/記錄已刪除。只有當選擇成功時，GetFoundedTextID 才會顯示相符的備選方案。


## 範例

### 期望一個子字串

```vb
# 期望一個子字串
#
# 需要附加比較模式和可選技能/項目啟動的文字。
#
# Unit - 無回傳值，不要將呼叫指派給變數。完成後
# GetFoundedTextIndex >= 0 表示所選條目仍然可用；-1 - 未找到/記錄
# 已刪除。 GetFoundedTextID 僅在選擇成功時才顯示相符的備選方案。

SUB Main()
    # startTime — 等待前標記；maxDelay=2000 毫秒；區分大小寫的子字串比較。
    # 此指令不傳回 TRUE/FALSE：選取的條目已檢查。

    VAR started = Now()
    UO.WaitingForJournalText(started, 2000, 'notice')
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**參數與執行說明:**

- startTime — 等待前標記；maxDelay=2000 毫秒；區分大小寫的子字串比較。
- 此指令不傳回 TRUE/FALSE：選取的條目已檢查。

### 不區分大小寫的精確匹配

```vb
# 不區分大小寫的精確匹配
#
# 需要附加比較模式和可選技能/項目啟動的文字。
#
# Unit - 無回傳值，不要將呼叫指派給變數。完成後
# GetFoundedTextIndex >= 0 表示所選條目仍然可用；-1 - 未找到/記錄
# 已刪除。 GetFoundedTextID 僅在選擇成功時才顯示相符的備選方案。

SUB Main()
    # startTime=0; maxDelay=0 - 一次通過。 equals=1 - 所有文本，ignoreCase=1 - 無大小寫。
    # 顯示替代號碼0或1；帶有額外單字的長行是行不通的。

    UO.WaitingForJournalText(0, 0, 'success|failed', 1, 1)
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(STR(UO.GetFoundedTextID()))
    END IF
END SUB
```

**參數與執行說明:**

- startTime=0; maxDelay=0 - 一次通過。 equals=1 - 所有文本，ignoreCase=1 - 無大小寫。
- 顯示替代號碼0或1；帶有額外單字的長行是行不通的。

### 運行技能並期待結果

```vb
# 運行技能並期待結果
#
# 需要附加比較模式和可選技能/項目啟動的文字。
#
# Unit - 無回傳值，不要將呼叫指派給變數。完成後
# GetFoundedTextIndex >= 0 表示所選條目仍然可用；-1 - 未找到/記錄
# 已刪除。 GetFoundedTextID 僅在選擇成功時才顯示相符的備選方案。

SUB Main()
    # 第六個參數 Hiding 運行該技能一次。 equals=0 - 子字串，ignoreCase=1 - 不含
    # 註冊。
    # hidden/failed 是範例，請將其替換為您伺服器的文字。您可以指定技能，而不是技能
    # serial 或 lastobject 使用此項目。

    VAR started = Now()
    UO.WaitingForJournalText(started, 3000, 'hidden|failed', 0, 1, 'Hiding')
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**參數與執行說明:**

- 第六個參數 Hiding 運行該技能一次。 equals=0 - 子字串，ignoreCase=1 - 無大小寫。
- hidden/failed 是範例，請將其替換為您伺服器的文字。您可以指定 serial 或 lastobject 來使用該物品，而不是技能。

---

[ru](API-UO-WaitingForJournalText) · [en](API-UO-WaitingForJournalText-en) · [uk](API-UO-WaitingForJournalText-uk) · [de](API-UO-WaitingForJournalText-de) · [fr](API-UO-WaitingForJournalText-fr) · [it](API-UO-WaitingForJournalText-it) · [es](API-UO-WaitingForJournalText-es) · [zh-tw](API-UO-WaitingForJournalText-zh-tw) · [ja](API-UO-WaitingForJournalText-ja) · [ko](API-UO-WaitingForJournalText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
