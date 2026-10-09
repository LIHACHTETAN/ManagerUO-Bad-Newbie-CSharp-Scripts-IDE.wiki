# UO.JournalSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取目前索引處的行的 serial 字段，而不更改所選條目。

## 完整語法

```text
UO.JournalSerial(index:Integer) -> String
```

## 參數

- `index` — 強制 Integer 為目前索引：0 表示最新行，1 表示前一行。當訊息到達時索引會移動。這不是 serial，不是模板的 ID 變體，也不是 InJournal 的陽性結果。

## 傳回值

String - serial 由作者命名為 0x00001234；如果索引 0x00000000 不正確。

## 行為

- 每次呼叫都會讀取目前位置。為了使相同記錄的文字和欄位一致，首先是 Journal(index)，然後是 GetFoundedText/Line*。空值可能是真實資料。
- 家族 Basic Journal：https://forum.yoko.com.ua/viewtopic.php?p=27633 。毫秒標記是這個runtime的Now()的改編。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. JournalSerial

讀取目前索引處的行的 serial 字段，而不更改所選條目。

報名表：
```text
UO.JournalSerial(index:Integer) -> String
```

每次呼叫都會讀取目前位置。為了使相同記錄的文字和欄位一致，首先是 Journal(index)，然後是 GetFoundedText/Line*。空值可能是真實資料。

測試片段C#：
```csharp
public string JournalSerial(int index) => bridge.JournalSerial(index);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `JournalSerial`.

#### 2. JournalSerial

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

系列 Basic Journal：https://forum.yoko.com.ua/viewtopic.php?p=27633。毫秒標記是這個runtime的Now()的改編。

已驗證片段C#：
```csharp
public string JournalSerial(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Serial:X8}" : "0x00000000";
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `JournalSerial`.

String - serial 由作者命名為 0x00001234；如果索引 0x00000000 不正確。


## 範例

### 新輸入字段

```vb
# 新輸入字段
#
# 讀取目前索引處的行的 serial 字段，而不更改所選條目。
#
# String - serial 由作者命名為 0x00001234；如果索引 0x00000000 不正確。

SUB Main()
    # 0 是新行的索引。檢查緩衝區是否存在。
    # String - serial 由作者命名為 0x00001234；如果索引 0x00000000 不正確。

    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.JournalSerial(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**參數與執行說明:**

- 0 是新行的索引。檢查緩衝區是否存在。
- String - serial 由作者命名為 0x00001234；如果索引 0x00000000 不正確。

### 上一篇文章 字段

```vb
# 上一篇文章 字段
#
# 讀取目前索引處的行的 serial 字段，而不更改所選條目。
#
# String - serial 由作者命名為 0x00001234；如果索引 0x00000000 不正確。

SUB Main()
    # 1 是上一行，而不是 serial=1。
    # 搜尋選擇的條目 GetFoundedText/Line* 不會變更。

    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.JournalSerial(1)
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
# 讀取目前索引處的行的 serial 字段，而不更改所選條目。
#
# String - serial 由作者命名為 0x00001234；如果索引 0x00000000 不正確。

SUB Main()
    # value 在呼叫時複製該欄位。等待不會更新變數。
    # 如需再次讀取目前行0，請再次呼叫該指令；可能已經是別人了
    # 記錄。

    VAR value = UO.JournalSerial(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**參數與執行說明:**

- value 在呼叫時複製該欄位。等待不會更新變數。
- 如需再次讀取目前行0，請再次呼叫該指令；這可能已經是另一個條目了。

---

[ru](API-UO-JournalSerial) · [en](API-UO-JournalSerial-en) · [uk](API-UO-JournalSerial-uk) · [de](API-UO-JournalSerial-de) · [fr](API-UO-JournalSerial-fr) · [it](API-UO-JournalSerial-it) · [es](API-UO-JournalSerial-es) · [zh-tw](API-UO-JournalSerial-zh-tw) · [ja](API-UO-JournalSerial-ja) · [ko](API-UO-JournalSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
