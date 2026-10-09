# UO.LineMsgType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

傳回所選日誌條目的網路訊息類型。

## 完整語法

```text
UO.LineMsgType() -> Any
```

## 參數

沒有參數。

## 傳回值

Integer - 程式碼 MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8 Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255 Party。別無選擇 0。這些是代碼 Classic UO;請勿使用第三方範例中的不同數字來取代它們。

## 行為

- 搜尋和 Journal/GetJournal/LastJournalMessage 儲存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，保留的欄位將保留，但 LineIndex/GetFoundedTextIndex 傳回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。
- Getter 不執行搜尋且不選擇最新行。 Null/空值可能是有效資料；考慮搜尋結果。
- 主目錄：

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

傳回所選日誌條目的網路訊息類型。

報名表：
```text
UO.LineMsgType() -> Any
```

搜尋和Journal/GetJournal/LastJournalMessage保存目前腳本中一筆記錄的文字和欄位。新訊息不會取代這些欄位。如果從有限日誌中逐出記錄，保留的欄位將保留，但 LineIndex/GetFoundedTextIndex 傳回 -1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。

測試片段C#：
```csharp
case "linemsgtype": return new InjectionValue(selectedJournalEntry?.MessageType ?? 0);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

Integer - 程式碼 MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8 Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255 Party。別無選擇 0。這些是代碼 Classic UO;請勿使用第三方範例中的不同數字來取代它們。


## 範例

### 搜尋後讀取字段

```vb
# 搜尋後讀取字段
#
# 傳回所選日誌條目的網路訊息類型。
#
# Integer - 程式碼 MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8
# Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255
# Party。沒有選擇0。這些是代碼 Classic UO；不要用第三方的不同號碼取代它們
# 例子。

SUB Main()
    # notice 是搜尋文字的範例。 Getter 成功後才呼叫不帶參數
    # 搜尋。
    # Integer - 程式碼 MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8
    # Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255
    # Party。沒有選擇0。這些是代碼 Classic UO；不要用第三方的不同號碼取代它們
    # 例子。

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineMsgType()
        UO.Print('Message type: ' + STR(value))
    END IF
END SUB
```

**參數與執行說明:**

- notice 是搜尋文字的範例。 Getter 僅在成功搜尋後才不帶參數呼叫。
- Integer - 程式碼 MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8 Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255 Party。別無選擇 0。這些是代碼 Classic UO;請勿使用第三方範例中的不同數字來取代它們。

### 讀取特定行的字段

```vb
# 讀取特定行的字段
#
# 傳回所選日誌條目的網路訊息類型。
#
# Integer - 程式碼 MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8
# Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255
# Party。沒有選擇0。這些是代碼 Classic UO；不要用第三方的不同號碼取代它們
# 例子。

SUB Main()
    # Journal(0) 選擇一個新條目。 index 和 value 在 Print 之前讀取。
    # index 檢查可讓您區分不存在記錄和有效的 null 或空白欄位。

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineMsgType()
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
# 傳回所選日誌條目的網路訊息類型。
#
# Integer - 程式碼 MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8
# Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255
# Party。沒有選擇0。這些是代碼 Classic UO；不要用第三方的不同號碼取代它們
# 例子。

SUB Main()
    # 第一次搜尋選擇 success，第二次搜尋取代或重設選擇。 saved 已包含副本
    # 必填欄位。
    # 儲存的 VAR 不會隨著新的搜尋、清除或接收訊息而改變。

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineMsgType()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**參數與執行說明:**

- 第一次搜尋選擇 success，第二次搜尋取代或重設選擇。 saved 已包含必填欄位的副本。
- 儲存的 VAR 不會隨著新的搜尋、清除或接收訊息而改變。

---

[ru](API-UO-LineMsgType) · [en](API-UO-LineMsgType-en) · [uk](API-UO-LineMsgType-uk) · [de](API-UO-LineMsgType-de) · [fr](API-UO-LineMsgType-fr) · [it](API-UO-LineMsgType-it) · [es](API-UO-LineMsgType-es) · [zh-tw](API-UO-LineMsgType-zh-tw) · [ja](API-UO-LineMsgType-ja) · [ko](API-UO-LineMsgType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
