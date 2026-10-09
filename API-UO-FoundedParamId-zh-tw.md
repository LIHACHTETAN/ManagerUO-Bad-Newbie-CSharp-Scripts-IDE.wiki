# UO.FoundedParamId

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

傳回符合的搜尋模式替代項的編號。

## 完整語法

```text
UO.FoundedParamId() -> Any
```

## 參數

沒有參數。

## 傳回值

Integer - 非空替代清單中 0 的索引，透過 |: success|failed 為 success 提供 0，為 failed 提供 1。如果有多個合適的替代方案，則採用範本中的第一個。不匹配或直接Journal後也可0。這不是作者的serial，不是行號，也不是訊息的type。

## 行為

- 搜尋和 Journal/GetJournal/LastJournalMessage 儲存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，保留的欄位將保留，但 LineIndex/GetFoundedTextIndex 傳回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。
- 首先查看搜尋結果>0。 0 值本身並未確認成功。在編號之前刪除邊緣空格和空的替代項。
- 主目錄： https://forum.yoko.com.ua/viewtopic.php?p=27633 ； 。在此改編中，ID 代表替代，作者和類型欄位可透過 LineID/LineMsgType 單獨取得。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

傳回符合的搜尋模式替代項的編號。搜尋和 Journal/GetJournal/LastJournalMessage 儲存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，則保存的欄位將保留，但 LineIndex/GetFoundedTextIndex 返回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。首先檢查您的搜尋結果 > 0。意義 0 其本身並不能確認成功。在編號之前刪除邊緣空格和空的替代項。主要目錄： https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  ID 意味著替代，作者和類型字段可透過以下方式單獨獲得 LineID/LineMsgType.

```csharp
case "foundedparamid":
                    return new InjectionValue(foundedTextId >= 0 ? foundedTextId : 0);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

外部指令的結果：Integer - 非空替代清單中 0 的索引，透過 |: success|failed 為 success 提供 0，為 failed 提供 1。如果有多個合適的替代方案，則採用範本中的第一個。不匹配或直接Journal後也可0。這不是作者的serial，不是行號，也不是訊息的type。


## 範例

### 兩種結果

```vb
# 兩種結果
#
# 傳回符合的搜尋模式替代項的編號。
#
# Integer - 非空替代清單中 0 的索引，透過 |: success|failed 為 success 提供 0，為 failed 提供
# 1。如果有多個合適的替代方案，則採用範本中的第一個。不匹配或直接Journal後也可0。這不是作者的serial，不是行號，也不是訊息的type。

SUB Main()
    # success 是 0 的替代品，failed 是 1 的替代品。單獨檢查搜尋是否成功。
    # 這是文字分析，而不是伺服器對遊戲操作的確認。

    # success 是 0 的替代品，failed 是 1 的替代品。單獨檢查搜尋是否成功。
    IF UO.InJournal('success|failed') > 0 THEN
        VAR outcome = UO.FoundedParamId()
        IF outcome = 0 THEN
            UO.Print('Success text')
        ELSE
            UO.Print('Failure text')
        END IF
    END IF
END SUB
```

**參數與執行說明:**

- success 是 0 的替代品，failed 是 1 的替代品。單獨檢查搜尋是否成功。
- 這是文字分析，而不是伺服器對遊戲操作的確認。

### 三選無案例

```vb
# 三選無案例
#
# 傳回符合的搜尋模式替代項的編號。
#
# Integer - 非空替代清單中 0 的索引，透過 |: success|failed 為 success 提供 0，為 failed 提供
# 1。如果有多個合適的替代方案，則採用範本中的第一個。不匹配或直接Journal後也可0。這不是作者的serial，不是行號，也不是訊息的type。

SUB Main()
    # -1 禁用此暫存器。結果 0、1、2 對應於備選方案的順序。
    # 如果字串包含多個選項，則依序傳回第一個符合模式。

    # -1 禁用此暫存器。結果 0、1、2 對應於備選方案的順序。
    IF UO.InJournal('mining|ore|empty', -1) > 0 THEN
        VAR kind = UO.FoundedParamId()
        UO.Print('Alternative: ' + STR(kind))
    END IF
END SUB
```

**參數與執行說明:**

- -1 禁用此暫存器。結果 0、1、2 對應於備選方案的順序。
- 如果字串包含多個選項，則依序傳回第一個符合模式。

### 在閱讀另一行之前儲存結果

```vb
# 在閱讀另一行之前儲存結果
#
# 傳回符合的搜尋模式替代項的編號。
#
# Integer - 非空替代清單中 0 的索引，透過 |: success|failed 為 success 提供 0，為 failed 提供
# 1。如果有多個合適的替代方案，則採用範本中的第一個。不匹配或直接Journal後也可0。這不是作者的serial，不是行號，也不是訊息的type。

SUB Main()
    # Journal(0)反轉選擇並重置ID替代項，因此outcome被事先儲存。
    # Journal 之後的新呼叫 getter 不再描述先前的模式。

    # Journal(0)反轉選擇並重置ID替代項，因此outcome被事先儲存。
    IF UO.InJournal('success|failed') > 0 THEN
        VAR outcome = UO.FoundedParamId()
        VAR latest = UO.Journal(0)
        UO.Print('Saved outcome: ' + STR(outcome))
    END IF
END SUB
```

**參數與執行說明:**

- Journal(0)反轉選擇並重置ID替代項，因此outcome被事先儲存。
- Journal 之後的新呼叫 getter 不再描述先前的模式。

---

[ru](API-UO-FoundedParamId) · [en](API-UO-FoundedParamId-en) · [uk](API-UO-FoundedParamId-uk) · [de](API-UO-FoundedParamId-de) · [fr](API-UO-FoundedParamId-fr) · [it](API-UO-FoundedParamId-it) · [es](API-UO-FoundedParamId-es) · [zh-tw](API-UO-FoundedParamId-zh-tw) · [ja](API-UO-FoundedParamId-ja) · [ko](API-UO-FoundedParamId-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
