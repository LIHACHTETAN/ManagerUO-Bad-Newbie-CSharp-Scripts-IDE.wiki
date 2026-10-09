# UO.GetWordCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

計算非空文字欄位數，可在解析座標前檢查數量，或設定清單迴圈範圍。

## 完整語法

```text
UO.GetWordCount(value:String) -> Integer
UO.GetWordCount(value:String, delimiter:String) -> Integer
```

## 參數

- `value` — 輸入字串。只解析傳入文字，不會自行讀取日誌、檔案、裝備或世界。
- `delimiter` — 可省略的分隔符。省略、"" 或單一空格 " " 都表示所有 Unicode 空白，包括定位字元和換行。其他分隔符是完整且精確的序列："::" 表示連續兩個冒號，不是其中任一冒號。空部分會刪除；非空部分不會去除前後空白。

## 傳回值

Integer：非空部分數。空文字或只有分隔符會得到 0。這是計數而非 Boolean，2 也是有效結果；請比較 count > 0 或指定的精確數量。

## 行為

- 本機運算，不傳封包、不執行遊戲動作。GetWord/UO.GetWord 共用處理函式，GetWordCount/UO.GetWordCount 也相同。每次呼叫都重新切割整段文字。迴圈前先儲存數量；大型重複解析應把已解析欄位存入陣列。這不是 CSV 解析器：引號不會保護分隔符，空欄位會遺失。
- [GetWord](API-GetWord-zh-tw) · [GetWordCount](API-GetWordCount-zh-tw) · [IsNumeric](API-IsNumeric-zh-tw)

### 內部函式：從呼叫到結果

本機運算，不傳封包、不執行遊戲動作。GetWord/UO.GetWord 共用處理函式，GetWordCount/UO.GetWordCount 也相同。每次呼叫都重新切割整段文字。迴圈前先儲存數量；大型重複解析應把已解析欄位存入陣列。這不是 CSV 解析器：引號不會保護分隔符，空欄位會遺失。

#### 1. SplitWords

輸入字串。只解析傳入文字，不會自行讀取日誌、檔案、裝備或世界。 可省略的分隔符。省略、"" 或單一空格 " " 都表示所有 Unicode 空白，包括定位字元和換行。其他分隔符是完整且精確的序列："::" 表示連續兩個冒號，不是其中任一冒號。空部分會刪除；非空部分不會去除前後空白。

String[]

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 函式 `SplitWords`.

#### 2. GetWordCount

可省略的分隔符。省略、"" 或單一空格 " " 都表示所有 Unicode 空白，包括定位字元和換行。其他分隔符是完整且精確的序列："::" 表示連續兩個冒號，不是其中任一冒號。空部分會刪除；非空部分不會去除前後空白。

Integer：非空部分數。空文字或只有分隔符會得到 0。這是計數而非 Boolean，2 也是有效結果；請比較 count > 0 或指定的精確數量。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 函式 `GetWordCount`.




## 範例

### UO.GetWordCount — 1

```vb
# UO.GetWordCount — 1
#
# 計算非空文字欄位數，可在解析座標前檢查數量，或設定清單迴圈範圍。
#
# Integer：非空部分數。空文字或只有分隔符會得到 0。這是計數而非 Boolean，2 也是有效結果；請比較 count > 0 或指定的精確數量。

SUB Main()
    # HasPoint 接收 "1445 1690 0"。要求恰好三個數字詞，符合傳回 1，否則 0。只檢查格式，不檢查地圖、座標範圍或通行性。GetWordCount 傳回 3；Boolean
    # 是輔助函式產生的。
    # HasPoint 也拒絕 IsNumeric 可能接受的 NaN 和無限值。有限小數仍允許；移動前需另外驗證整數遊戲座標。

    RETURN HasPoint("1445 1690 0")
END SUB

SUB HasPoint(text)
    IF UO.GetWordCount(text) <> 3 THEN
        RETURN 0
    END IF
    VAR i = 0
    WHILE i < 3
        IF NOT IsNumeric(UO.GetWord(text, i)) THEN
            RETURN 0
        END IF
        VAR value = CStr(CDbl(UO.GetWord(text, i)))
        IF value = "NaN" OR value = "Infinity" OR value = "-Infinity" THEN
            RETURN 0
        END IF
        i = i + 1
    WEND
    RETURN 1
END SUB
```

**參數與執行說明:**

- HasPoint 接收 "1445 1690 0"。要求恰好三個數字詞，符合傳回 1，否則 0。只檢查格式，不檢查地圖、座標範圍或通行性。GetWordCount 傳回 3；Boolean 是輔助函式產生的。
- HasPoint 也拒絕 IsNumeric 可能接受的 NaN 和無限值。有限小數仍允許；移動前需另外驗證整數遊戲座標。

### UO.GetWordCount — 2

```vb
# UO.GetWordCount — 2
#
# 計算非空文字欄位數，可在解析座標前檢查數量，或設定清單迴圈範圍。
#
# Integer：非空部分數。空文字或只有分隔符會得到 0。這是計數而非 Boolean，2 也是有效結果；請比較 count > 0 或指定的精確數量。

SUB Main()
    # JoinPriorities 對 "mage||tank|archer|" 只計數一次，取得三個非空項，走訪索引 0..2，傳回 "mage > tank >
    # archer"。開頭、結尾與重複的 | 不會建立額外優先項。

    RETURN JoinPriorities("mage||tank|archer|")
END SUB

SUB JoinPriorities(names)
    VAR count = UO.GetWordCount(names, "|")
    VAR i = 0
    VAR result = ""
    WHILE i < count
        IF i > 0 THEN
            result = result + " > "
        END IF
        result = result + UO.GetWord(names, i, "|")
        i = i + 1
    WEND
    RETURN result
END SUB
```

**參數與執行說明:**

- JoinPriorities 對 "mage||tank|archer|" 只計數一次，取得三個非空項，走訪索引 0..2，傳回 "mage > tank > archer"。開頭、結尾與重複的 | 不會建立額外優先項。

### UO.GetWordCount — 3

```vb
# UO.GetWordCount — 3
#
# 計算非空文字欄位數，可在解析座標前檢查數量，或設定清單迴圈範圍。
#
# Integer：非空部分數。空文字或只有分隔符會得到 0。這是計數而非 Boolean，2 也是有效結果；請比較 count > 0 或指定的精確數量。

SUB Main()
    # CountPlaces 接收 "Britain::Bank:west::"。:: 產生兩欄，移除結尾空欄，結果 2。Bank:west 中單一 :
    # 不分隔。這是自訂設定格式，不是內建城市清單。

    RETURN CountPlaces("Britain::Bank:west::")
END SUB

SUB CountPlaces(text)
    RETURN UO.GetWordCount(text, "::")
END SUB
```

**參數與執行說明:**

- CountPlaces 接收 "Britain::Bank:west::"。:: 產生兩欄，移除結尾空欄，結果 2。Bank:west 中單一 : 不分隔。這是自訂設定格式，不是內建城市清單。

---

[ru](API-UO-GetWordCount) · [en](API-UO-GetWordCount-en) · [uk](API-UO-GetWordCount-uk) · [de](API-UO-GetWordCount-de) · [fr](API-UO-GetWordCount-fr) · [it](API-UO-GetWordCount-it) · [es](API-UO-GetWordCount-es) · [zh-tw](API-UO-GetWordCount-zh-tw) · [ja](API-UO-GetWordCount-ja) · [ko](API-UO-GetWordCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
