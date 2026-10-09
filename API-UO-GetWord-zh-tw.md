# UO.GetWord

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從文字取出一個詞或欄位，可用於座標、優先順序清單和儲存的腳本設定。

## 完整語法

```text
UO.GetWord(value:String, wordIndex:Integer) -> String
UO.GetWord(value:String, wordIndex:Integer, delimiter:String) -> String
```

## 參數

- `value` — 輸入字串。只解析傳入文字，不會自行讀取日誌、檔案、裝備或世界。
- `wordIndex` — 從 0 起算的整數詞索引：0 是第一個，1 是第二個。負數或大於等於詞數時傳回空字串。
- `delimiter` — 可省略的分隔符。省略、"" 或單一空格 " " 都表示所有 Unicode 空白，包括定位字元和換行。其他分隔符是完整且精確的序列："::" 表示連續兩個冒號，不是其中任一冒號。空部分會刪除；非空部分不會去除前後空白。

## 傳回值

String：選中的非空部分；索引不存在時為 ""。這是文字，不是 ID、type 或數字；需要數字時請先以 IsNumeric 檢查再轉換。

## 行為

- 本機運算，不傳封包、不執行遊戲動作。GetWord/UO.GetWord 共用處理函式，GetWordCount/UO.GetWordCount 也相同。每次呼叫都重新切割整段文字。迴圈前先儲存數量；大型重複解析應把已解析欄位存入陣列。這不是 CSV 解析器：引號不會保護分隔符，空欄位會遺失。
- [GetWord](API-GetWord-zh-tw) · [GetWordCount](API-GetWordCount-zh-tw) · [IsNumeric](API-IsNumeric-zh-tw)

### 內部函式：從呼叫到結果

本機運算，不傳封包、不執行遊戲動作。GetWord/UO.GetWord 共用處理函式，GetWordCount/UO.GetWordCount 也相同。每次呼叫都重新切割整段文字。迴圈前先儲存數量；大型重複解析應把已解析欄位存入陣列。這不是 CSV 解析器：引號不會保護分隔符，空欄位會遺失。

#### 1. SplitWords

輸入字串。只解析傳入文字，不會自行讀取日誌、檔案、裝備或世界。 可省略的分隔符。省略、"" 或單一空格 " " 都表示所有 Unicode 空白，包括定位字元和換行。其他分隔符是完整且精確的序列："::" 表示連續兩個冒號，不是其中任一冒號。空部分會刪除；非空部分不會去除前後空白。

String[]

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 函式 `SplitWords`.

#### 2. GetWord

從 0 起算的整數詞索引：0 是第一個，1 是第二個。負數或大於等於詞數時傳回空字串。

String：選中的非空部分；索引不存在時為 ""。這是文字，不是 ID、type 或數字；需要數字時請先以 IsNumeric 檢查再轉換。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 函式 `GetWord`.




## 範例

### UO.GetWord — 1

```vb
# UO.GetWord — 1
#
# 從文字取出一個詞或欄位，可用於座標、優先順序清單和儲存的腳本設定。
#
# String：選中的非空部分；索引不存在時為 ""。這是文字，不是 ID、type 或數字；需要數字時請先以 IsNumeric 檢查再轉換。

SUB Main()
    # ReadX 接收 "move   1445 1690"，確認三個詞和 move。索引 1 選出 X，IsNumeric 檢查後 CInt 傳回
    # 1445。只解析設定，不移動角色。格式錯誤傳回 -1。
    # ReadX 在 CInt 前要求 X 為 0..65535 的整數，拒絕 NaN、無限值和小數 X。此處不檢查 Y。

    RETURN ReadX("move   1445 1690")
END SUB

SUB ReadX(text)
    IF UO.GetWordCount(text) <> 3 THEN
        RETURN -1
    END IF
    IF UO.GetWord(text, 0) <> "move" THEN
        RETURN -1
    END IF
    VAR xText = UO.GetWord(text, 1)
    IF NOT IsNumeric(xText) THEN
        RETURN -1
    END IF
    VAR x = CDbl(xText)
    IF CStr(x) = "NaN" OR x < 0 OR x > 65535 THEN
        RETURN -1
    END IF
    IF x <> Fix(x) THEN
        RETURN -1
    END IF
    RETURN CInt(x)
END SUB
```

**參數與執行說明:**

- ReadX 接收 "move   1445 1690"，確認三個詞和 move。索引 1 選出 X，IsNumeric 檢查後 CInt 傳回 1445。只解析設定，不移動角色。格式錯誤傳回 -1。
- ReadX 在 CInt 前要求 X 為 0..65535 的整數，拒絕 NaN、無限值和小數 X。此處不檢查 Y。

### UO.GetWord — 2

```vb
# UO.GetWord — 2
#
# 從文字取出一個詞或欄位，可用於座標、優先順序清單和儲存的腳本設定。
#
# String：選中的非空部分；索引不存在時為 ""。這是文字，不是 ID、type 或數字；需要數字時請先以 IsNumeric 檢查再轉換。

SUB Main()
    # PriorityAt 接收 "mage||tank|archer|" 和 index=1。| 會刪除空項，結果為 tank。名稱可自訂，但此處不註冊 ClassMask
    # 或檢查衣服。計數和選取必須使用相同切割規則。

    RETURN PriorityAt("mage||tank|archer|", 1)
END SUB

SUB PriorityAt(names, index)
    RETURN UO.GetWord(names, index, "|")
END SUB
```

**參數與執行說明:**

- PriorityAt 接收 "mage||tank|archer|" 和 index=1。| 會刪除空項，結果為 tank。名稱可自訂，但此處不註冊 ClassMask 或檢查衣服。計數和選取必須使用相同切割規則。

### UO.GetWord — 3

```vb
# UO.GetWord — 3
#
# 從文字取出一個詞或欄位，可用於座標、優先順序清單和儲存的腳本設定。
#
# String：選中的非空部分；索引不存在時為 ""。這是文字，不是 ID、type 或數字；需要數字時請先以 IsNumeric 檢查再轉換。

SUB Main()
    # ReadPlace 以 :: 精確切割 "Britain::Bank:west"。索引 1 傳回 Bank:west，保留其中單一冒號。若不是恰好兩個非空部分，輔助函式傳回
    # ""。部分前後的空白保留。

    RETURN ReadPlace("Britain::Bank:west")
END SUB

SUB ReadPlace(text)
    IF UO.GetWordCount(text, "::") <> 2 THEN
        RETURN ""
    END IF
    RETURN UO.GetWord(text, 1, "::")
END SUB
```

**參數與執行說明:**

- ReadPlace 以 :: 精確切割 "Britain::Bank:west"。索引 1 傳回 Bank:west，保留其中單一冒號。若不是恰好兩個非空部分，輔助函式傳回 ""。部分前後的空白保留。

---

[ru](API-UO-GetWord) · [en](API-UO-GetWord-en) · [uk](API-UO-GetWord-uk) · [de](API-UO-GetWord-de) · [fr](API-UO-GetWord-fr) · [it](API-UO-GetWord-it) · [es](API-UO-GetWord-es) · [zh-tw](API-UO-GetWord-zh-tw) · [ja](API-UO-GetWord-ja) · [ko](API-UO-GetWord-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
