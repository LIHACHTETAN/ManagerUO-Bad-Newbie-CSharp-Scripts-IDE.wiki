# UO.InJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

在本機日誌中搜尋訊息並儲存找到的記錄及其欄位。

## 完整語法

```text
UO.InJournal(Str:Any) -> Any
UO.InJournal(pattern:Any, serial:Any, color:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any, caseSensitive:Any) -> Integer
UO.InJournal(pattern:String) -> Integer
UO.InJournal(pattern:String, maxLinesOrIgnoreCase:Integer) -> Integer
```

## 參數

- `pattern` — 透過 | 搜尋到的子字串或多個替代項，例如 success|failed。每個替代項邊緣的空格將被刪除，空替代項將被跳過。這是純文本，而不是正規表示式。使用非空模板。
- `Str` — 透過 | 搜尋到的子字串或多個替代項，例如 success|failed。每個替代項邊緣的空格將被刪除，空替代項將被跳過。這是純文本，而不是正規表示式。使用非空模板。
- `maxLinesOrIgnoreCase` — 只有兩個參數的形式： -1 - 整個可用日誌，不區分大小寫； 0 - 不檢查任何行；正數 - 檢查最後一行的數量不超過此數量，區分大小寫。其他負值僅限於0。
- `serial` — 第三個及後續參數包括擴展形式。此形式的第二個參數是訊息作者的數字 serial，而不是 graphic/type。 -1 停用濾波器；0 選擇serial=0。 Hex－字串帶數字也轉換為數字；這裡不允許使用物件別名。
- `color` — 擴展形式的第三個參數是數位 UO hue； -1 或 0xFFFF 停用濾波器。 0選擇hue=0。這不是RGB。
- `startTime` — 可選起始標籤Now()、Integer（以毫秒為單位）。當指定正的endTime時，值startTime=0表示開始執行。如果兩個標記都缺失/非正，則沒有時間過濾器。
- `endTime` — 可選結束標籤Now()、Integer（以毫秒為單位）。缺席或 0 - 當前時間。正邊界的順序並不重要。未來標籤僅限於當前時間。
- `newestOnly` — 可選Boolean，預設FALSE。 TRUE 在第一次配對後停止搜尋； LineCount 然後 0 或 1。 FALSE 統計所有符合行，仍然選擇最新的。
- `caseSensitive` — 可選擴展形式Boolean，預設FALSE。 TRUE 區分大小寫。另一方面，僅 pattern 形式始終區分大小寫。

## 傳回值

Integer - 0，如果沒有符合；否則，最新符合行的目前索引加上 1（1 是最新條目，2 是前一個條目）。這不是匹配數或 serial。請參閱 result > 0。對於文字使用 GetFoundedText()，對於數量使用 LineCount()。這BASIC API使用索引加1；零表示不符。

## 行為

- 搜尋和 Journal/GetJournal/LastJournalMessage 儲存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，保留的欄位將保留，但 LineIndex/GetFoundedTextIndex 傳回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。
- 搜尋不需要新文字。目前 InJournal 中的空模式會符合任何字串，但未指定 ID 替代項；要檢查字串，請使用 HighJournal/LowJournal。
- 兩個參數形式指定限制/暫存器，而不是 serial。對於 serial，也必須傳輸 color。單參數SetJournalLine可以限制搜尋區域。
- 主目錄： https://forum.yoko.com.ua/viewtopic.php?p=27633 ； 。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. InJournal

在本機日誌中搜尋訊息並儲存找到的記錄及其欄位。

報名表：
```text
UO.InJournal(pattern:String) -> Integer
UO.InJournal(Str:Any) -> Any
UO.InJournal(pattern:String, maxLinesOrIgnoreCase:Integer) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any, caseSensitive:Any) -> Integer
```

搜尋和Journal/GetJournal/LastJournalMessage保存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，保留的欄位將保留，但 LineIndex/GetFoundedTextIndex 傳回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。

測試片段C#：
```csharp
public int InJournal(string pattern)
            => InJournalCore(pattern, -1, ignoreCase: false);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `InJournal`.

#### 2. InJournal

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

搜尋不需要新文字。目前InJournal中的空模式會匹配任何字串，但不指定ID替代；要檢查字串，請使用 HighJournal/LowJournal。

測試片段C#：
```csharp
public int InJournal(string pattern, int maxLinesOrIgnoreCase)
            => InJournalCore(pattern,
                maxLinesOrIgnoreCase == -1 ? -1 : Math.Max(0, maxLinesOrIgnoreCase),
                ignoreCase: maxLinesOrIgnoreCase == -1);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `InJournal`.

#### 3. ExecuteClientApiCompatibility

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

兩個參數形式指定限制/暫存器，而不是 serial。對於 serial，也必須傳輸 color。單參數SetJournalLine可以限制搜尋區域。

測試片段C#：
```csharp
case "injournal": return new InjectionValue(InJournal(Text(0)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 4. Register

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

主目錄： https://forum.yoko.com.ua/viewtopic.php?p=27633 ； 。

已驗證片段C#：
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int>)InJournal));
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int, int>)InJournal));
            // Compact journal search keeps the historical 1/2-argument meanings intact and
            // extends arities 3..7 with real serial/color/time/newest/case filters.
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Register`.

#### 5. Register

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

主目錄： https://forum.yoko.com.ua/viewtopic.php?p=27633 ； 。

已驗證片段C#：
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int>)InJournal));
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int, int>)InJournal));
            // Compact journal search keeps the historical 1/2-argument meanings intact and
            // extends arities 3..7 with real serial/color/time/newest/case filters.
            for (int arity = 3; arity <= 7; arity++)
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Register`.

#### 6. Register

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

主目錄： https://forum.yoko.com.ua/viewtopic.php?p=27633 ； 。

已驗證片段C#：
```csharp
                string[] names = { "pattern", "serial", "color", "startTime", "endTime", "newestOnly", "caseSensitive" };
                metadata.Add(new NativeSubrutineDefinition("UO.InJournal", capturedArity,
                    values => new InjectionValue(CompactInJournal(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactInJournal", names, capturedArity,
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Register`.

Integer - 0，如果沒有符合；否則，最新符合行的目前索引加上 1（1 是最新條目，2 是前一個條目）。這不是匹配數或 serial。請參閱 result > 0。對於文字使用 GetFoundedText()，對於數量使用 LineCount()。這BASIC API使用索引加1；零表示不符。


## 範例

### 檢查訊息並區分大小寫

```vb
# 檢查訊息並區分大小寫
#
# 在本機日誌中搜尋訊息並儲存找到的記錄及其欄位。
#
# Integer — 0，如果沒有符合；否則最新符合行的目前索引加上 1 (1
# - 最新條目，2 - 上一個）。這不是匹配數或 serial。檢查
# result > 0。對於文字使用 GetFoundedText()，對於數量使用 LineCount()。在這個
# BASIC API 索引加上1 即可使用；零表示不符。

SUB Main()
    # pattern=You see 是子字串，大小寫很重要。 found=0 表示缺席。
    # 文字是從找到的條目中複製的；新訊息的到來不會取代它。

    VAR found = UO.InJournal('You see')
    IF found > 0 THEN
        VAR text = UO.GetFoundedText()
        UO.Print(text)
    END IF
END SUB
```

**參數與執行說明:**

- pattern=You see 是子字串，大小寫很重要。 found=0 表示缺席。
- 文字是從找到的條目中複製的；新訊息的到來不會取代它。

### 多項選擇不區分大小寫

```vb
# 多項選擇不區分大小寫
#
# 在本機日誌中搜尋訊息並儲存找到的記錄及其欄位。
#
# Integer — 0，如果沒有符合；否則最新符合行的目前索引加上 1 (1
# - 最新條目，2 - 上一個）。這不是匹配數或 serial。檢查
# result > 0。對於文字使用 GetFoundedText()，對於數量使用 LineCount()。在這個
# BASIC API 索引加上1 即可使用；零表示不符。

SUB Main()
    # 第二個參數 -1 刪除行限制並停用區分大小寫。
    # 對於success來說outcome=0，對於failed來說1；這是替代品的編號，而不是揚聲器的ID。

    VAR found = UO.InJournal('success|failed', -1)
    IF found > 0 THEN
        VAR outcome = UO.GetFoundedTextID()
        UO.Print('Alternative: ' + STR(outcome))
    END IF
END SUB
```

**參數與執行說明:**

- 第二個參數 -1 刪除行限制並停用區分大小寫。
- 對於success來說outcome=0，對於failed來說1；這是替代品的編號，而不是揚聲器的ID。

### 只檢查最後二十行

```vb
# 只檢查最後二十行
#
# 在本機日誌中搜尋訊息並儲存找到的記錄及其欄位。
#
# Integer — 0，如果沒有符合；否則最新符合行的目前索引加上 1 (1
# - 最新條目，2 - 上一個）。這不是匹配數或 serial。檢查
# result > 0。對於文字使用 GetFoundedText()，對於數量使用 LineCount()。在這個
# BASIC API 索引加上1 即可使用；零表示不符。

SUB Main()
    # 20 - 要檢查的最大行數，大小寫很重要。 matches - 中適當的行數
    # 檢查區域。
    # found 包含部位加上 1，而不是 matches。記錄診斷文字也可以
    # 補充雜誌。

    VAR found = UO.InJournal('bank', 20)
    VAR matches = UO.LineCount()
    UO.Print('Matches: ' + STR(matches))
END SUB
```

**參數與執行說明:**

- 20 - 要檢查的最大行數，大小寫很重要。 matches 是檢查區域中符合的行數。
- found 包含部位加上 1，而不是 matches。寫入診斷文字也可以加入到日誌中。

### 所有進階選項

```vb
# 所有進階選項
#
# 在本機日誌中搜尋訊息並儲存找到的記錄及其欄位。
#
# Integer — 0，如果沒有符合；否則最新符合行的目前索引加上 1 (1
# - 最新條目，2 - 上一個）。這不是匹配數或 serial。檢查
# result > 0。對於文字使用 GetFoundedText()，對於數量使用 LineCount()。在這個
# BASIC API 索引加上1 即可使用；零表示不符。

SUB Main()
    # serial=0x00001234 - 作者的範例，color=0x0044 - hue。替換為實際值。
    # started/endTime - 毫秒標記。
    # TRUE 在第一行停止搜尋；FALSE 不區分大小寫。等待 350 毫秒
    # 分開，InJournal自己也不等。

    VAR started = Now()
    UO.Wait(350)
    VAR found = UO.InJournal('hello', 0x00001234, 0x0044, started, Now(), TRUE, FALSE)
    IF found > 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**參數與執行說明:**

- serial=0x00001234 - 作者的範例，color=0x0044 - hue。替換為實際值。 started/endTime - 毫秒標記。
- TRUE 在第一行停止搜尋；FALSE 不區分大小寫。 350單獨等待ms，InJournal不等待自身。

### 僅按時間過濾

```vb
# 僅按時間過濾
#
# 在本機日誌中搜尋訊息並儲存找到的記錄及其欄位。
#
# Integer — 0，如果沒有符合；否則最新符合行的目前索引加上 1 (1
# - 最新條目，2 - 上一個）。這不是匹配數或 serial。檢查
# result > 0。對於文字使用 GetFoundedText()，對於數量使用 LineCount()。在這個
# BASIC API 索引加上1 即可使用；零表示不符。

SUB Main()
    # serial=-1 和 color=-1 停用兩個濾波器。兩個標記限制時間。
    # 省略newestOnly和caseSensitive：FALSE和FALSE。如果沒有匹配，則傳回 0。

    VAR started = Now()
    UO.Wait(100)
    VAR found = UO.InJournal('notice', -1, -1, started, Now())
    IF found = 0 THEN
        UO.Print('No matching message')
    END IF
END SUB
```

**參數與執行說明:**

- serial=-1 和 color=-1 停用兩個濾波器。兩個標記限制時間。
- 省略newestOnly和caseSensitive：FALSE和FALSE。如果沒有匹配，則傳回 0。

---

[ru](API-UO-InJournal) · [en](API-UO-InJournal-en) · [uk](API-UO-InJournal-uk) · [de](API-UO-InJournal-de) · [fr](API-UO-InJournal-fr) · [it](API-UO-InJournal-it) · [es](API-UO-InJournal-es) · [zh-tw](API-UO-InJournal-zh-tw) · [ja](API-UO-InJournal-ja) · [ko](API-UO-InJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
