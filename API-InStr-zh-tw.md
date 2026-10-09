# InStr

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

尋找文字第一次出現的位置，例如設定名稱與值之間的分隔符，或已讀訊息中的詞。

## 完整語法

```text
InStr(start:Integer, value:String, search:String) -> Integer
InStr(value:String, search:String) -> Integer
```

## 參數

- `value` — 輸入字串，例如設定或已讀取的日誌行。函式本身不讀取日誌。
- `search` — 要找的子字串，可為 ""。若要忽略大小寫，可先對兩字串使用 LCase；這不是函式的模式。
- `start` — InStr(start,value,search) 的可選第一參數，從 1 起且包含該位置。省略或 start <= 1 都從開頭搜尋。start > Len(value)+1 傳回 0。

## 傳回值

Integer：第一個符合位置，從 1 起；不存在為 0。空搜尋符合選定位置，包括 Len(value)+1。這是位置而非 Boolean：5 不等於 True（1）。請檢查 result > 0。

## 行為

- 本機文字處理，不傳封包或執行遊戲動作，也不修改輸入。位置和長度按 UTF-16 單位計算；emoji 可能占兩個單位，不等於 UTF-8 位元組或可見字元數。搜尋區分大小寫且精確比對，沒有額外比較或正規表示式參數。
- [InStr](API-InStr-zh-tw) · [InStrRev](API-InStrRev-zh-tw) · [mid](API-mid-zh-tw)

### 內部函式：從呼叫到結果

本機文字處理，不傳封包或執行遊戲動作，也不修改輸入。位置和長度按 UTF-16 單位計算；emoji 可能占兩個單位，不等於 UTF-8 位元組或可見字元數。搜尋區分大小寫且精確比對，沒有額外比較或正規表示式參數。

#### 1. BasicInStr

輸入字串，例如設定或已讀取的日誌行。函式本身不讀取日誌。 要找的子字串，可為 ""。若要忽略大小寫，可先對兩字串使用 LCase；這不是函式的模式。 InStr(start,value,search) 的可選第一參數，從 1 起且包含該位置。省略或 start <= 1 都從開頭搜尋。start > Len(value)+1 傳回 0。

Integer：第一個符合位置，從 1 起；不存在為 0。空搜尋符合選定位置，包括 Len(value)+1。這是位置而非 Boolean：5 不等於 True（1）。請檢查 result > 0。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 函式 `BasicInStr`.




## 範例

### InStr — 1

```vb
# InStr — 1
#
# 尋找文字第一次出現的位置，例如設定名稱與值之間的分隔符，或已讀訊息中的詞。
#
# Integer：第一個符合位置，從 1 起；不存在為 0。空搜尋符合選定位置，包括 Len(value)+1。這是位置而非 Boolean：5 不等於 True（1）。請檢查 result
# > 0。

SUB Main()
    # ReadSetting 收到 "loot=gold"。InStr 找到 = 在 5；p < 2 拒絕缺少 = 或空名稱。Mid(text,p+1) 從位置 6 取出
    # gold。可有空值；不儲存設定。

    RETURN ReadSetting("loot=gold")
END SUB

SUB ReadSetting(text)
    VAR p = InStr(text, "=")
    IF p < 2 THEN
        RETURN ""
    END IF
    RETURN Mid(text, p + 1)
END SUB
```

**參數與執行說明:**

- ReadSetting 收到 "loot=gold"。InStr 找到 = 在 5；p < 2 拒絕缺少 = 或空名稱。Mid(text,p+1) 從位置 6 取出 gold。可有空值；不儲存設定。

### InStr — 2

```vb
# InStr — 2
#
# 尋找文字第一次出現的位置，例如設定名稱與值之間的分隔符，或已讀訊息中的詞。
#
# Integer：第一個符合位置，從 1 起；不存在為 0。空搜尋符合選定位置，包括 Len(value)+1。這是位置而非 Boolean：5 不等於 True（1）。請檢查 result
# > 0。

SUB Main()
    # CountMatches 收到 text="aaaa"、needle="aa"，傳回 2 個不重疊符合。下次從 p + Len(needle) 開始。needle 為空時傳回 0
    # 避免迴圈停滯；無符合也為 0。

    RETURN CountMatches("aaaa", "aa")
END SUB

SUB CountMatches(text, needle)
    IF Len(needle) = 0 THEN
        RETURN 0
    END IF
    VAR start = 1
    VAR count = 0
    WHILE start <= Len(text)
        VAR p = InStr(start, text, needle)
        IF p = 0 THEN
            RETURN count
        END IF
        count = count + 1
        start = p + Len(needle)
    WEND
    RETURN count
END SUB
```

**參數與執行說明:**

- CountMatches 收到 text="aaaa"、needle="aa"，傳回 2 個不重疊符合。下次從 p + Len(needle) 開始。needle 為空時傳回 0 避免迴圈停滯；無符合也為 0。

### InStr — 3

```vb
# InStr — 3
#
# 尋找文字第一次出現的位置，例如設定名稱與值之間的分隔符，或已讀訊息中的詞。
#
# Integer：第一個符合位置，從 1 起；不存在為 0。空搜尋符合選定位置，包括 Len(value)+1。這是位置而非 Boolean：5 不等於 True（1）。請檢查 result
# > 0。

SUB Main()
    # MentionsBackpack 收到已讀取的 "You put logs in your backpack."。LCase 後找到 backpack 的位置 > 0，輔助函式傳回
    # 1。這不是移動成功證明：含同一詞的否定訊息也會符合。其他語言請改搜尋詞。

    RETURN MentionsBackpack("You put logs in your backpack.")
END SUB

SUB MentionsBackpack(text)
    RETURN InStr(LCase(text), "backpack") > 0
END SUB
```

**參數與執行說明:**

- MentionsBackpack 收到已讀取的 "You put logs in your backpack."。LCase 後找到 backpack 的位置 > 0，輔助函式傳回 1。這不是移動成功證明：含同一詞的否定訊息也會符合。其他語言請改搜尋詞。

---

[ru](API-InStr) · [en](API-InStr-en) · [uk](API-InStr-uk) · [de](API-InStr-de) · [fr](API-InStr-fr) · [it](API-InStr-it) · [es](API-InStr-es) · [zh-tw](API-InStr-zh-tw) · [ja](API-InStr-ja) · [ko](API-InStr-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
