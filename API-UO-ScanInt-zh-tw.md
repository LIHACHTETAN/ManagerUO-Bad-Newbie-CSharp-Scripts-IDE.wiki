# UO.ScanInt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

尋找字串中第一個帶符號的 decimal/hex 數字，從 位置開始。

## 完整語法

```text
UO.ScanInt(textValue:Any, startValue:Any) -> Integer
```

## 參數

- `textValue` — 透過 ToString 發簡訊。搜尋正規表示式 [-+]?(?:0[xX][0-9A-Fa-f]+|\d+) 的第一個符合項。
- `startValue` — Integer，零位元UTF-16。僅限0..text.Length；不是 1 的索引。

## 傳回值

Integer 是第一個被辨識的 32 位元數字。沒有匹配或號碼不適合-0；真零也給 0。

## 行為

- Regex.Match 適用於 Substring(start)。如果第一個符合無法轉換 TryStr2Int，則不會搜尋下一個數字。小數部分（例如 .5）不包含在數字標記中。
- 負的 start 變成 0，超出行尾的 start 變成 text.Length，結果為 0。原線不變。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ScanInt

尋找字串中第一個帶符號的 decimal/hex 數字，從 位置開始。

Regex.Match 適用於 Substring(start)。如果第一個符合無法轉換 TryStr2Int，則不會搜尋下一個數字。小數部分（例如 .5）不包含在數字標記中。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ScanInt`.

#### 2. TryStr2Int

Regex.Match 適用於 Substring(start)。如果第一個符合無法轉換 TryStr2Int，則不會搜尋下一個數字。小數部分（例如 .5）不包含在數字標記中。

Integer 是第一個被辨識的 32 位元數字。沒有匹配或號碼不適合-0；真零也給 0。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; 功能 `TryStr2Int`.

負的 start 變成 0，超出行尾的 start 變成 text.Length，結果為 0。原線不變。


## 範例

### 直接來電

```vb
# 直接來電
#
# 尋找字串中第一個帶符號的 decimal/hex 數字，從 位置開始。
#
# Integer 是第一個被辨識的 32 位元數字。沒有匹配或號碼不適合-0；
# 真零也給 0。

Sub Main()
    # 尋找字串中第一個帶符號的 decimal/hex 數字，從 位置開始。

    # 尋找字串中第一個帶符號的 decimal/hex 數字，從 位置開始。
    UO.Print(UO.ScanInt("gold=123", 0))
End Sub
```

**參數與執行說明:**

- 尋找字串中第一個帶符號的 decimal/hex 數字，從 位置開始。

### 顯式選項

```vb
# 顯式選項
#
# 尋找字串中第一個帶符號的 decimal/hex 數字，從 位置開始。
#
# Integer 是第一個被辨識的 32 位元數字。沒有匹配或號碼不適合-0；
# 真零也給 0。

Sub Main()
    # Regex.Match 適用於 Substring(start)。如果第一個匹配失敗
    # TryStr2Int，以下號碼不被搜尋。小數部分（例如 .5）不包含在數字標記中。

    # Regex.Match 適用於 Substring(start)。如果第一個符合無法轉換 TryStr2Int，則不會搜尋下一個數字。小數部分（例如 .5）不包含在數字標記中。
    UO.Print(UO.ScanInt("-7 0xFF", 3))
End Sub
```

**參數與執行說明:**

- Regex.Match 適用於 Substring(start)。如果第一個符合無法轉換 TryStr2Int，則不會搜尋下一個數字。小數部分（例如 .5）不包含在數字標記中。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 尋找字串中第一個帶符號的 decimal/hex 數字，從 位置開始。
#
# Integer 是第一個被辨識的 32 位元數字。沒有匹配或號碼不適合-0；
# 真零也給 0。

Sub Main()
    # 負的 start 變成 0，超出行尾的 start 變成 text.Length，結果為 0。原創
    # 該行沒有改變。

    # 負的 start 變成 0，超出行尾的 start 變成 text.Length，結果為 0。原線不變。
    Dim text = "count=0x20"
    Dim amount = UO.ScanInt(text, 6)
    UO.Print(amount)
End Sub
```

**參數與執行說明:**

- 負的 start 變成 0，超出行尾的 start 變成 text.Length，結果為 0。原線不變。

---

[ru](API-UO-ScanInt) · [en](API-UO-ScanInt-en) · [uk](API-UO-ScanInt-uk) · [de](API-UO-ScanInt-de) · [fr](API-UO-ScanInt-fr) · [it](API-UO-ScanInt-it) · [es](API-UO-ScanInt-es) · [zh-tw](API-UO-ScanInt-zh-tw) · [ja](API-UO-ScanInt-ja) · [ko](API-UO-ScanInt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
