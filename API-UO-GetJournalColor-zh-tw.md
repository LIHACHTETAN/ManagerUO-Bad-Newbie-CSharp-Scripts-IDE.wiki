# UO.GetJournalColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取目前索引處的行的 hue 字段，而不更改所選條目。

## 完整語法

```text
UO.GetJournalColor(index:Integer) -> String
```

## 參數

- `index` — 強制 Integer 為目前索引：0 表示最新行，1 表示前一行。當訊息到達時索引會移動。這不是 serial，不是模板的 ID 變體，也不是 InJournal 的陽性結果。

## 傳回值

String - UO hue 為 0x0044；如果索引 0x0000 不正確。這不是RGB。

## 行為

- 每次呼叫都會讀取目前位置。為了使相同記錄的文字和欄位一致，首先是 Journal(index)，然後是 GetFoundedText/Line*。空值可能是真實資料。
- 家族 Basic Journal：https://forum.yoko.com.ua/viewtopic.php?p=27633 。毫秒標記是這個runtime的Now()的改編。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. JournalColor

讀取目前索引處的行的 hue 字段，而不更改所選條目。此階段稱為`JournalColor`。每次呼叫都會讀取目前位置。為了使相同記錄的文字和欄位一致，首先是 Journal(index)，然後是 GetFoundedText/Line*。空值可能是真實資料。家族 Basic Journal：https://forum.yoko.com.ua/viewtopic.php?p=27633 。毫秒標記是這個runtime的Now()的改編。

```csharp
public string JournalColor(int index) => bridge.JournalColor(index);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `JournalColor`.

#### 2. JournalColor

`JournalColor` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string JournalColor(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Hue:X4}" : "0x0000";
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `JournalColor`.

外部指令結果：String - UO hue 為 0x0044；如果索引 0x0000 不正確。這不是RGB。


## 範例

### 新輸入字段

```vb
# 新輸入字段
#
# 讀取目前索引處的行的 hue 字段，而不更改所選條目。
#
# String - UO hue 為 0x0044；如果索引 0x0000 不正確。這不是RGB。

SUB Main()
    # 0 是新行的索引。檢查緩衝區是否存在。
    # String - UO hue 為 0x0044；如果索引 0x0000 不正確。這不是RGB。

    # 0 是新行的索引。檢查緩衝區是否存在。
    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.GetJournalColor(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**參數與執行說明:**

- 0 是新行的索引。檢查緩衝區是否存在。
- String - UO hue 為 0x0044；如果索引 0x0000 不正確。這不是RGB。

### 上一篇文章 字段

```vb
# 上一篇文章 字段
#
# 讀取目前索引處的行的 hue 字段，而不更改所選條目。
#
# String - UO hue 為 0x0044；如果索引 0x0000 不正確。這不是RGB。

SUB Main()
    # 1 是上一行，而不是 serial=1。
    # 搜尋選擇的條目 GetFoundedText/Line* 不會變更。

    # 1 是上一行，而不是 serial=1。
    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.GetJournalColor(1)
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
# 讀取目前索引處的行的 hue 字段，而不更改所選條目。
#
# String - UO hue 為 0x0044；如果索引 0x0000 不正確。這不是RGB。

SUB Main()
    # value 在呼叫時複製該欄位。等待不會更新變數。
    # 如需再次讀取目前行0，請再次呼叫該指令；這可能已經是另一個條目了。

    # value 在呼叫時複製該欄位。等待不會更新變數。
    VAR value = UO.GetJournalColor(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**參數與執行說明:**

- value 在呼叫時複製該欄位。等待不會更新變數。
- 如需再次讀取目前行0，請再次呼叫該指令；這可能已經是另一個條目了。

---

[ru](API-UO-GetJournalColor) · [en](API-UO-GetJournalColor-en) · [uk](API-UO-GetJournalColor-uk) · [de](API-UO-GetJournalColor-de) · [fr](API-UO-GetJournalColor-fr) · [it](API-UO-GetJournalColor-it) · [es](API-UO-GetJournalColor-es) · [zh-tw](API-UO-GetJournalColor-zh-tw) · [ja](API-UO-GetJournalColor-ja) · [ko](API-UO-GetJournalColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
