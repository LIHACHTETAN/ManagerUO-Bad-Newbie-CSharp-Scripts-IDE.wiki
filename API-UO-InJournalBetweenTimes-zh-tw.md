# UO.InJournalBetweenTimes

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

搜尋兩個執行時間戳之間的字串並儲存最新的匹配條目。

## 完整語法

```text
UO.InJournalBetweenTimes(pattern:String, startTime:Integer) -> Integer
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer) -> Integer
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer, limit:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any) -> Any
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any) -> Any
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any, maxLinesOrIgnoreCase:Any) -> Any
```

## 參數

- `pattern` — 透過 | 搜尋到的子字串或多個替代項，例如 success|failed。每個替代項邊緣的空格將被刪除，空替代項將被跳過。這是純文本，而不是正規表示式。使用非空模板。
- `text` — 透過 | 搜尋到的子字串或多個替代項，例如 success|failed。每個替代項邊緣的空格將被刪除，空替代項將被跳過。這是純文本，而不是正規表示式。使用非空模板。
- `startTime` — 所需標籤 Now()：從 runtime 開始起的 Integer 毫秒。 0 - 開始執行。這不是記錄的年齡或小數日期 LineTime。
- `endTime` — 可選的結束標籤 Now()。如果省略或非正數，則使用目前時間。正邊界可以以相反的順序傳達；未來的邊界僅限於當前時間。
- `limit` — 可選的第四個參數：-1 - 無限制且不區分大小寫；正數 — 區間內的最大行數，區分大小寫；0 和 -1 之外的負值 - 不檢查行。
- `maxLinesOrIgnoreCase` — 相容註冊中 limit 的第四個參數的另一個名稱是：-1 停用限制和區分大小寫，否則停用非負行限制。

## 傳回值

Integer - 0，如果沒有符合；否則，最新符合行的目前索引加上 1（1 是最新條目，2 是前一個條目）。這不是匹配數或 serial。請參閱 result > 0。對於文字使用 GetFoundedText()，對於數量使用 LineCount()。這BASIC API使用索引加1；零表示不符。

## 行為

- 搜尋和 Journal/GetJournal/LastJournalMessage 儲存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，保留的欄位將保留，但 LineIndex/GetFoundedTextIndex 傳回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。
- 具有兩個或三個參數的表單區分大小寫。包括邊框。計算間隔不會暫停腳本。
- 在這裡，將整個標籤傳遞給 Now()。 LineTime 返回另一個單位。主目錄：

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. InJournalBetweenTimes

搜尋兩個執行時間戳之間的字串並儲存最新的匹配條目。

報名表：
```text
UO.InJournalBetweenTimes(pattern:String, startTime:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any) -> Any
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any) -> Any
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer, limit:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any, maxLinesOrIgnoreCase:Any) -> Any
```

搜尋和Journal/GetJournal/LastJournalMessage保存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，保留的欄位將保留，但 LineIndex/GetFoundedTextIndex 傳回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。

測試片段C#：
```csharp
public int InJournalBetweenTimes(string pattern, int startTime)
            => InJournalBetweenTimesCore(pattern, startTime, CurrentJournalTime(), -1, ignoreCase: false);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `InJournalBetweenTimes`.

#### 2. InJournalBetweenTimes

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

具有兩個或三個參數的表單區分大小寫。包括邊框。計算間隔不會暫停腳本。

測試片段C#：
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime)
            => InJournalBetweenTimesCore(pattern, startTime, endTime, -1, ignoreCase: false);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `InJournalBetweenTimes`.

#### 3. InJournalBetweenTimes

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

在這裡，將整個標籤傳遞給 Now()。 LineTime 返回另一個單位。主目錄：

測試片段C#：
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)
            => InJournalBetweenTimesCore(pattern, startTime, endTime,
                limit == -1 ? -1 : Math.Max(0, limit), ignoreCase: limit == -1);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `InJournalBetweenTimes`.

#### 4. ExecuteClientApiCompatibility

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

在這裡，將整個標籤傳遞給 Now()。 LineTime 返回另一個單位。主目錄：

測試片段C#：
```csharp
case "injournalbetweentimes":
                    if (arguments.Length > 3)
                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));
                    if (arguments.Length > 2)
                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));
                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

Integer - 0，如果沒有符合；否則，最新符合行的目前索引加上 1（1 是最新條目，2 是前一個條目）。這不是匹配數或 serial。請參閱 result > 0。對於文字使用 GetFoundedText()，對於數量使用 LineCount()。這BASIC API使用索引加1；零表示不符。


## 範例

### 操作後檢查訊息

```vb
# 操作後檢查訊息
#
# 搜尋兩個執行時間戳之間的字串並儲存最新的匹配條目。
#
# Integer — 0，如果沒有符合；否則最新符合行的目前索引加上 1 (1
# - 最新條目，2 - 上一個）。這不是匹配數或 serial。檢查
# result > 0。對於文字使用 GetFoundedText()，對於數量使用 LineCount()。在這個
# BASIC API 索引加上1 即可使用；零表示不符。

SUB Main()
    # started 被儲存到 UseSkill。 endTime 省略 - 直到目前時間； hidden - 範例
    # 伺服器文字。
    # 考慮案例。該訊息並未證明目前狀態；UO.Hidden() 讀取狀態
    # 性格。

    VAR started = Now()
    UO.UseSkill('Hiding')
    UO.Wait(500)
    IF UO.InJournalBetweenTimes('hidden', started) > 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**參數與執行說明:**

- started 被儲存到 UseSkill。 endTime 省略 - 直到目前時間； hidden 是伺服器文字的範例。
- 考慮案例。該訊息並未證明目前狀態； UO.Hidden() 讀取角色的狀態。

### 從開始的固定間隔

```vb
# 從開始的固定間隔
#
# 搜尋兩個執行時間戳之間的字串並儲存最新的匹配條目。
#
# Integer — 0，如果沒有符合；否則最新符合行的目前索引加上 1 (1
# - 最新條目，2 - 上一個）。這不是匹配數或 serial。檢查
# result > 0。對於文字使用 GetFoundedText()，對於數量使用 LineCount()。在這個
# BASIC API 索引加上1 即可使用；零表示不符。

SUB Main()
    # startTime=0 — 開始執行；ended 是儲存的結束標籤，單位是毫秒。
    # 不包括 ended 之後的新消息。 runtime推出前的舊款也出爐
    # 間隔。

    VAR ended = Now()
    VAR found = UO.InJournalBetweenTimes('notice', 0, ended)
    UO.Print('Search result: ' + STR(found))
END SUB
```

**參數與執行說明:**

- startTime=0 — 開始執行；ended 是儲存的結束標籤，單位是毫秒。
- 不包括 ended 之後的新消息。 runtime推出之前的舊紀錄也在區間外。

### 間隔和不區分大小寫的替代方案

```vb
# 間隔和不區分大小寫的替代方案
#
# 搜尋兩個執行時間戳之間的字串並儲存最新的匹配條目。
#
# Integer — 0，如果沒有符合；否則最新符合行的目前索引加上 1 (1
# - 最新條目，2 - 上一個）。這不是匹配數或 serial。檢查
# result > 0。對於文字使用 GetFoundedText()，對於數量使用 LineCount()。在這個
# BASIC API 索引加上1 即可使用；零表示不符。

SUB Main()
    # 最後一個 -1 刪除行限制並停用大小寫。第三個參數是結束標籤，
    # 不是延遲。
    # 結果 ID：success 為 0，failed 為 1。需要檢查 found > 0。

    VAR started = Now()
    UO.Wait(350)
    VAR found = UO.InJournalBetweenTimes('success|failed', started, Now(), -1)
    IF found > 0 THEN
        UO.Print(STR(UO.GetFoundedTextID()))
    END IF
END SUB
```

**參數與執行說明:**

- 最後一個 -1 刪除行限制並停用大小寫。第三個參數是結束標籤，而不是延遲。
- 結果 ID：success 為 0，failed 為 1。需要檢查 found > 0。

---

[ru](API-UO-InJournalBetweenTimes) · [en](API-UO-InJournalBetweenTimes-en) · [uk](API-UO-InJournalBetweenTimes-uk) · [de](API-UO-InJournalBetweenTimes-de) · [fr](API-UO-InJournalBetweenTimes-fr) · [it](API-UO-InJournalBetweenTimes-it) · [es](API-UO-InJournalBetweenTimes-es) · [zh-tw](API-UO-InJournalBetweenTimes-zh-tw) · [ja](API-UO-InJournalBetweenTimes-ja) · [ko](API-UO-InJournalBetweenTimes-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
