# UO.LineType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

傳回所選日誌條目的文字類別。

## 完整語法

```text
UO.LineType() -> Any
```

## 參數

沒有參數。

## 傳回值

Integer - 客戶類別 TextType：0 CLIENT、1 SYSTEM、2 OBJECT、3 GUILD_ALLY。沒有選擇0。這是一個顯示類別，不是serial，不是graphic，也不是MessageType。

## 行為

- 搜尋和 Journal/GetJournal/LastJournalMessage 儲存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，保留的欄位將保留，但 LineIndex/GetFoundedTextIndex 傳回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。
- Getter 不執行搜尋且不選擇最新行。 Null/空值可能是有效資料；考慮搜尋結果。
- 主目錄：

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

傳回所選日誌條目的文字類別。

報名表：
```text
UO.LineType() -> Any
```

搜尋和Journal/GetJournal/LastJournalMessage保存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，保留的欄位將保留，但 LineIndex/GetFoundedTextIndex 傳回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。

測試片段C#：
```csharp
case "linetype": return new InjectionValue(selectedJournalEntry?.TextType ?? 0);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

Integer - 客戶類別 TextType：0 CLIENT、1 SYSTEM、2 OBJECT、3 GUILD_ALLY。沒有選擇0。這是一個顯示類別，不是serial，不是graphic，也不是MessageType。


## 範例

### 搜尋後讀取字段

```vb
# 搜尋後讀取字段
#
# 傳回所選日誌條目的文字類別。
#
# Integer - 客戶類別 TextType：0 CLIENT、1 SYSTEM、2 OBJECT、3 GUILD_ALLY。別無選擇
# 0。這是一個顯示類別，不是serial，不是graphic，也不是MessageType。

SUB Main()
    # notice 是搜尋文字的範例。 Getter 成功後才呼叫不帶參數
    # 搜尋。
    # Integer - 客戶類別 TextType：0 CLIENT、1 SYSTEM、2 OBJECT、3 GUILD_ALLY。別無選擇
    # 0。這是一個顯示類別，不是serial，不是graphic，也不是MessageType。

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineType()
        UO.Print('Text category: ' + STR(value))
    END IF
END SUB
```

**參數與執行說明:**

- notice 是搜尋文字的範例。 Getter 僅在成功搜尋後才不帶參數呼叫。
- Integer - 客戶類別 TextType：0 CLIENT、1 SYSTEM、2 OBJECT、3 GUILD_ALLY。沒有選擇0。這是一個顯示類別，不是serial，不是graphic，也不是MessageType。

### 讀取特定行的字段

```vb
# 讀取特定行的字段
#
# 傳回所選日誌條目的文字類別。
#
# Integer - 客戶類別 TextType：0 CLIENT、1 SYSTEM、2 OBJECT、3 GUILD_ALLY。別無選擇
# 0。這是一個顯示類別，不是serial，不是graphic，也不是MessageType。

SUB Main()
    # Journal(0) 選擇一個新條目。 index 和 value 在 Print 之前讀取。
    # index 檢查可讓您區分不存在記錄和有效的 null 或空白欄位。

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineType()
    IF index >= 0 THEN
        UO.Print(STR(value))
    END IF
END SUB
```

**參數與執行說明:**

- Journal(0) 選擇一個新條目。 index 和 value 在 Print 之前讀取。
- index 檢查可讓您區分不存在記錄和有效的 null 或空白欄位。

### 在下次搜尋之前保存字段

```vb
# 在下次搜尋之前保存字段
#
# 傳回所選日誌條目的文字類別。
#
# Integer - 客戶類別 TextType：0 CLIENT、1 SYSTEM、2 OBJECT、3 GUILD_ALLY。別無選擇
# 0。這是一個顯示類別，不是serial，不是graphic，也不是MessageType。

SUB Main()
    # 第一次搜尋選擇 success，第二次搜尋取代或重設選擇。 saved 已包含副本
    # 必填欄位。
    # 儲存的 VAR 不會隨著新的搜尋、清除或接收訊息而改變。

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineType()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**參數與執行說明:**

- 第一次搜尋選擇 success，第二次搜尋取代或重設選擇。 saved 已包含必填欄位的副本。
- 儲存的 VAR 不會隨著新的搜尋、清除或接收訊息而改變。

---

[ru](API-UO-LineType) · [en](API-UO-LineType-en) · [uk](API-UO-LineType-uk) · [de](API-UO-LineType-de) · [fr](API-UO-LineType-fr) · [it](API-UO-LineType-it) · [es](API-UO-LineType-es) · [zh-tw](API-UO-LineType-zh-tw) · [ja](API-UO-LineType-ja) · [ko](API-UO-LineType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
