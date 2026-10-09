# mid

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

取出部分文字，例如設定值或記錄欄位。本引擎的兩種形式使用不同索引起點。

## 完整語法

```text
mid(str:String, start:Integer, length:Integer) -> String
mid(value:String, start:Integer) -> String
```

## 參數

- `value` — 輸入字串，例如設定或已讀取的日誌行。函式本身不讀取日誌。
- `str` — 輸入字串，例如設定或已讀取的日誌行。函式本身不讀取日誌。
- `start` — Mid(value,start) 從 1 起，start <= 1 表示開頭。Mid(str,start,length) 索引從 0 起，負 start 傳回 ""。移除第三參數時必須調整索引。
- `length` — 僅三參數形式：最多取出的 UTF-16 單位數。length <= 0 傳回 ""，過長則限於剩餘文字。兩參數形式取出全部剩餘文字。

## 傳回值

String：取出的文字，超過結尾為 ""。Mid("abc",2) = "bc"，Mid("abc",2,1) = "c"。對 InStr 的位置 p，含找到的字元用 Mid(text,p) 或 Mid(text,p-1,length)；字元之後用 Mid(text,p+1) 或 Mid(text,p,length)。

## 行為

- 本機文字處理，不傳封包或執行遊戲動作，也不修改輸入。位置和長度按 UTF-16 單位計算；emoji 可能占兩個單位，不等於 UTF-8 位元組或可見字元數。搜尋區分大小寫且精確比對，沒有額外比較或正規表示式參數。
- [InStr](API-InStr-zh-tw) · [InStrRev](API-InStrRev-zh-tw) · [mid](API-mid-zh-tw)

### 內部函式：從呼叫到結果

本機文字處理，不傳封包或執行遊戲動作，也不修改輸入。位置和長度按 UTF-16 單位計算；emoji 可能占兩個單位，不等於 UTF-8 位元組或可見字元數。搜尋區分大小寫且精確比對，沒有額外比較或正規表示式參數。

#### 1. BasicMid

輸入字串，例如設定或已讀取的日誌行。函式本身不讀取日誌。 Mid(value,start) 從 1 起，start <= 1 表示開頭。Mid(str,start,length) 索引從 0 起，負 start 傳回 ""。移除第三參數時必須調整索引。

String：取出的文字，超過結尾為 ""。Mid("abc",2) = "bc"，Mid("abc",2,1) = "c"。對 InStr 的位置 p，含找到的字元用 Mid(text,p) 或 Mid(text,p-1,length)；字元之後用 Mid(text,p+1) 或 Mid(text,p,length)。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 函式 `BasicMid`.

#### 2. Mid

Mid(value,start) 從 1 起，start <= 1 表示開頭。Mid(str,start,length) 索引從 0 起，負 start 傳回 ""。移除第三參數時必須調整索引。 僅三參數形式：最多取出的 UTF-16 單位數。length <= 0 傳回 ""，過長則限於剩餘文字。兩參數形式取出全部剩餘文字。

String：取出的文字，超過結尾為 ""。Mid("abc",2) = "bc"，Mid("abc",2,1) = "c"。對 InStr 的位置 p，含找到的字元用 Mid(text,p) 或 Mid(text,p-1,length)；字元之後用 Mid(text,p+1) 或 Mid(text,p,length)。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InternalSubrutines.cs`; 函式 `Mid`.




## 範例

### mid — 1

```vb
# mid — 1
#
# 取出部分文字，例如設定值或記錄欄位。本引擎的兩種形式使用不同索引起點。
#
# String：取出的文字，超過結尾為 ""。Mid("abc",2) = "bc"，Mid("abc",2,1) = "c"。對 InStr 的位置 p，含找到的字元用
# Mid(text,p) 或 Mid(text,p-1,length)；字元之後用 Mid(text,p+1) 或 Mid(text,p,length)。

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

### mid — 2

```vb
# mid — 2
#
# 取出部分文字，例如設定值或記錄欄位。本引擎的兩種形式使用不同索引起點。
#
# String：取出的文字，超過結尾為 ""。Mid("abc",2) = "bc"，Mid("abc",2,1) = "c"。對 InStr 的位置 p，含找到的字元用
# Mid(text,p) 或 Mid(text,p-1,length)；字元之後用 Mid(text,p+1) 或 Mid(text,p,length)。

SUB Main()
    # ReadField 收到 "qty=50;next"。= 在 4，下個 ; 在 7。三參數 Mid 從零基索引 p=4，即 = 後開始，長度
    # 7-4-1=2："50"。不轉換數字。缺少分隔符或空名稱傳回 ""。

    RETURN ReadField("qty=50;next")
END SUB

SUB ReadField(text)
    VAR p = InStr(text, "=")
    IF p < 2 THEN
        RETURN ""
    END IF
    VAR finish = InStr(p + 1, text, ";")
    IF finish = 0 THEN
        RETURN ""
    END IF
    RETURN Mid(text, p, finish - p - 1)
END SUB
```

**參數與執行說明:**

- ReadField 收到 "qty=50;next"。= 在 4，下個 ; 在 7。三參數 Mid 從零基索引 p=4，即 = 後開始，長度 7-4-1=2："50"。不轉換數字。缺少分隔符或空名稱傳回 ""。

### mid — 3

```vb
# mid — 3
#
# 取出部分文字，例如設定值或記錄欄位。本引擎的兩種形式使用不同索引起點。
#
# String：取出的文字，超過結尾為 ""。Mid("abc",2) = "bc"，Mid("abc",2,1) = "c"。對 InStr 的位置 p，含找到的字元用
# Mid(text,p) 或 Mid(text,p-1,length)；字元之後用 Mid(text,p+1) 或 Mid(text,p,length)。

SUB Main()
    # UnpackPoint 收到固定九單位記錄 "144516900"。零基索引 0,4,8 和長度 4,4,1 選出 X,Y,Z："1445,1690,0"。長度不符傳回 ""。範例 Z
    # 僅一位無正負號，不是通用 UO 座標格式，也不驗證數字。

    RETURN UnpackPoint("144516900")
END SUB

SUB UnpackPoint(record)
    IF Len(record) <> 9 THEN
        RETURN ""
    END IF
    VAR x = Mid(record, 0, 4)
    VAR y = Mid(record, 4, 4)
    VAR z = Mid(record, 8, 1)
    RETURN x + "," + y + "," + z
END SUB
```

**參數與執行說明:**

- UnpackPoint 收到固定九單位記錄 "144516900"。零基索引 0,4,8 和長度 4,4,1 選出 X,Y,Z："1445,1690,0"。長度不符傳回 ""。範例 Z 僅一位無正負號，不是通用 UO 座標格式，也不驗證數字。

---

[ru](API-mid) · [en](API-mid-en) · [uk](API-mid-uk) · [de](API-mid-de) · [fr](API-mid-fr) · [it](API-mid-it) · [es](API-mid-es) · [zh-tw](API-mid-zh-tw) · [ja](API-mid-ja) · [ko](API-mid-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
