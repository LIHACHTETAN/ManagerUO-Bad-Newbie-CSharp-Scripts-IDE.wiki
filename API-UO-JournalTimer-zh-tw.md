# UO.JournalTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取目前索引處的行的 timestamp 字段，而不更改所選條目。

## 完整語法

```text
UO.JournalTimer(index:Integer) -> Integer
```

## 參數

- `index` — 強制 Integer 為目前索引：0 表示最新行，1 表示前一行。當訊息到達時索引會移動。這不是 serial，不是模板的 ID 變體，也不是 InJournal 的陽性結果。

## 傳回值

Integer - 從runtime開始以毫秒為單位記錄標籤，與Now()相容。 0用於啟動runtime之前的錄音；-1 索引/時間無效。這不是錄音的年齡或十分之一秒 UO.Timer()。

## 行為

- 每次呼叫都會讀取目前位置。為了使相同記錄的文字和欄位一致，首先是 Journal(index)，然後是 GetFoundedText/Line*。空值可能是真實資料。
- 家族 Basic Journal：https://forum.yoko.com.ua/viewtopic.php?p=27633 。毫秒標記是這個runtime的Now()的改編。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. JournalTimer

讀取目前索引處的行的 timestamp 字段，而不更改所選條目。

報名表：
```text
UO.JournalTimer(index:Integer) -> Integer
```

每次呼叫都會讀取目前位置。為了使相同記錄的文字和欄位一致，首先是 Journal(index)，然後是 GetFoundedText/Line*。空值可能是真實資料。

測試片段C#：
```csharp
public int JournalTimer(int index) => JournalEntryTime(index);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `JournalTimer`.

Integer - 從runtime開始以毫秒為單位記錄標籤，與Now()相容。 0用於啟動runtime之前的錄音；-1 索引/時間無效。這不是錄音的年齡或十分之一秒 UO.Timer()。


## 範例

### 新輸入字段

```vb
# 新輸入字段
#
# 讀取目前索引處的行的 timestamp 字段，而不更改所選條目。
#
# Integer - 從runtime開始以毫秒為單位記錄標籤，與Now()相容。 0 最多可錄製
# 發射runtime；-1 表示索引/時間無效。這不是錄音的年齡，也不是零點幾秒
# UO.Timer().

SUB Main()
    # 0 是新行的索引。檢查緩衝區是否存在。
    # Integer - 從runtime開始以毫秒為單位記錄標籤，與Now()相容。 0 最多可錄製
    # 發射runtime；-1 表示索引/時間無效。這不是錄音的年齡，也不是零點幾秒
    # UO.Timer().

    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.JournalTimer(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**參數與執行說明:**

- 0 是新行的索引。檢查緩衝區是否存在。
- Integer - 從runtime開始以毫秒為單位記錄標籤，與Now()相容。 0用於啟動runtime之前的錄音；-1 索引/時間無效。這不是錄音的年齡或十分之一秒 UO.Timer()。

### 上一篇文章 字段

```vb
# 上一篇文章 字段
#
# 讀取目前索引處的行的 timestamp 字段，而不更改所選條目。
#
# Integer - 從runtime開始以毫秒為單位記錄標籤，與Now()相容。 0 最多可錄製
# 發射runtime；-1 表示索引/時間無效。這不是錄音的年齡，也不是零點幾秒
# UO.Timer().

SUB Main()
    # 1 是上一行，而不是 serial=1。
    # 搜尋選擇的條目 GetFoundedText/Line* 不會變更。

    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.JournalTimer(1)
        UO.Print(STR(value))
    END IF
END SUB
```

**參數與執行說明:**

- 1 是上一行，而不是 serial=1。
- 搜尋選擇的條目 GetFoundedText/Line* 不會變更。

### 在執行下一步操作之前儲存值

```vb
# 在執行下一步操作之前儲存值
#
# 讀取目前索引處的行的 timestamp 字段，而不更改所選條目。
#
# Integer - 從runtime開始以毫秒為單位記錄標籤，與Now()相容。 0 最多可錄製
# 發射runtime；-1 表示索引/時間無效。這不是錄音的年齡，也不是零點幾秒
# UO.Timer().

SUB Main()
    # value 在呼叫時複製該欄位。等待不會更新變數。
    # 如需再次讀取目前行0，請再次呼叫該指令；可能已經是別人了
    # 記錄。

    VAR value = UO.JournalTimer(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**參數與執行說明:**

- value 在呼叫時複製該欄位。等待不會更新變數。
- 如需再次讀取目前行0，請再次呼叫該指令；這可能已經是另一個條目了。

---

[ru](API-UO-JournalTimer) · [en](API-UO-JournalTimer-en) · [uk](API-UO-JournalTimer-uk) · [de](API-UO-JournalTimer-de) · [fr](API-UO-JournalTimer-fr) · [it](API-UO-JournalTimer-it) · [es](API-UO-JournalTimer-es) · [zh-tw](API-UO-JournalTimer-zh-tw) · [ja](API-UO-JournalTimer-ja) · [ko](API-UO-JournalTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
