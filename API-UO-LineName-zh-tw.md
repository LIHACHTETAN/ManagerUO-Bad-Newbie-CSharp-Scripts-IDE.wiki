# UO.LineName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

返回所選日記條目的作者姓名。

## 完整語法

```text
UO.LineName() -> Any
```

## 參數

沒有參數。

## 傳回值

String - 所選條目的作者姓名，例如 System 或角色姓名；沒有選擇/沒有名稱的空字串。名稱並不能保證角色的唯一性。

## 行為

- 搜尋和 Journal/GetJournal/LastJournalMessage 儲存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，保留的欄位將保留，但 LineIndex/GetFoundedTextIndex 傳回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。
- Getter 不執行搜尋且不選擇最新行。 Null/空值可能是有效資料；考慮搜尋結果。
- 主目錄：

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

返回所選日記條目的作者姓名。

報名表：
```text
UO.LineName() -> Any
```

搜尋和Journal/GetJournal/LastJournalMessage保存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，保留的欄位將保留，但 LineIndex/GetFoundedTextIndex 傳回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。

測試片段C#：
```csharp
case "linename": return new InjectionValue(selectedJournalEntry?.Name ?? string.Empty);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

String - 所選條目的作者姓名，例如 System 或角色姓名；沒有選擇/沒有名稱的空字串。名稱並不能保證角色的唯一性。


## 範例

### 搜尋後讀取字段

```vb
# 搜尋後讀取字段
#
# 返回所選日記條目的作者姓名。
#
# String - 所選條目的作者姓名，例如 System 或角色姓名；空行無
# 選擇/無名。名稱並不能保證角色的唯一性。

SUB Main()
    # notice 是搜尋文字的範例。 Getter 成功後才呼叫不帶參數
    # 搜尋。
    # String - 所選條目的作者姓名，例如 System 或角色姓名；空行無
    # 選擇/無名。名稱並不能保證角色的唯一性。

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineName()
        UO.Print('Speaker: ' + STR(value))
    END IF
END SUB
```

**參數與執行說明:**

- notice 是搜尋文字的範例。 Getter 僅在成功搜尋後才不帶參數呼叫。
- String - 所選條目的作者姓名，例如 System 或角色姓名；沒有選擇/沒有名稱的空字串。名稱並不能保證角色的唯一性。

### 讀取特定行的字段

```vb
# 讀取特定行的字段
#
# 返回所選日記條目的作者姓名。
#
# String - 所選條目的作者姓名，例如 System 或角色姓名；空行無
# 選擇/無名。名稱並不能保證角色的唯一性。

SUB Main()
    # Journal(0) 選擇一個新條目。 index 和 value 在 Print 之前讀取。
    # index 檢查可讓您區分不存在記錄和有效的 null 或空白欄位。

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineName()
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
# 返回所選日記條目的作者姓名。
#
# String - 所選條目的作者姓名，例如 System 或角色姓名；空行無
# 選擇/無名。名稱並不能保證角色的唯一性。

SUB Main()
    # 第一次搜尋選擇 success，第二次搜尋取代或重設選擇。 saved 已包含副本
    # 必填欄位。
    # 儲存的 VAR 不會隨著新的搜尋、清除或接收訊息而改變。

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineName()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**參數與執行說明:**

- 第一次搜尋選擇 success，第二次搜尋取代或重設選擇。 saved 已包含必填欄位的副本。
- 儲存的 VAR 不會隨著新的搜尋、清除或接收訊息而改變。

---

[ru](API-UO-LineName) · [en](API-UO-LineName-en) · [uk](API-UO-LineName-uk) · [de](API-UO-LineName-de) · [fr](API-UO-LineName-fr) · [it](API-UO-LineName-it) · [es](API-UO-LineName-es) · [zh-tw](API-UO-LineName-zh-tw) · [ja](API-UO-LineName-ja) · [ko](API-UO-LineName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
