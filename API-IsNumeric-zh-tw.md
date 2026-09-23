# IsNumeric

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Basic](Basic-Language-Manual)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

在把輸入當成數量、間隔或上限之前，檢查它是否為數值。

## 完整語法

```text
IsNumeric(value:Any) -> Integer
```

## 參數

- `value` — 一個必要參數，可為任意執行期種類。Integer/Decimal 一律通過；String 接受正負號、小數點、前後空白及指數。逗號、十六進位文字、空字串、Array、Object、Unit 不通過。

## 傳回值

數字或可解析數字文字傳回 Integer 1（True），否則 0（False）。可用 IF result、result = True 或 result = 1。NaN、Infinity 及溢位指數可能通過；這不是有限值或遊戲範圍檢查。

## 行為

- 一個必要參數，可為任意執行期種類。Integer/Decimal 一律通過；String 接受正負號、小數點、前後空白及指數。逗號、十六進位文字、空字串、Array、Object、Unit 不通過。
- 數字或可解析數字文字傳回 Integer 1（True），否則 0（False）。可用 IF result、result = True 或 result = 1。NaN、Infinity 及溢位指數可能通過；這不是有限值或遊戲範圍檢查。

### 內部函式：從呼叫到結果

在把輸入當成數量、間隔或上限之前，檢查它是否為數值。

#### 1. BasicIsNumeric

一個必要參數，可為任意執行期種類。Integer/Decimal 一律通過；String 接受正負號、小數點、前後空白及指數。逗號、十六進位文字、空字串、Array、Object、Unit 不通過。

數字或可解析數字文字傳回 Integer 1（True），否則 0（False）。可用 IF result、result = True 或 result = 1。NaN、Infinity 及溢位指數可能通過；這不是有限值或遊戲範圍檢查。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 函式 `BasicIsNumeric`.




## 範例

### IsNumeric — 1

```vb
# IsNumeric — 1
#
# 在把輸入當成數量、間隔或上限之前，檢查它是否為數值。
#
# 數字或可解析數字文字傳回 Integer 1（True），否則 0（False）。可用 IF result、result = True 或 result = 1。NaN、Infinity
# 及溢位指數可能通過；這不是有限值或遊戲範圍檢查。

SUB Main()
    # " -1.5e2 " 含正負號和指數，傳回 1；不表示遊戲動作允許負數數量。

    RETURN IsNumeric(" -1.5e2 ")
END SUB
```

**參數與執行說明:**

- " -1.5e2 " 含正負號和指數，傳回 1；不表示遊戲動作允許負數數量。

### IsNumeric — 2

```vb
# IsNumeric — 2
#
# 在把輸入當成數量、間隔或上限之前，檢查它是否為數值。
#
# 數字或可解析數字文字傳回 Integer 1（True），否則 0（False）。可用 IF result、result = True 或 result = 1。NaN、Infinity
# 及溢位指數可能通過；這不是有限值或遊戲範圍檢查。

SUB Main()
    # "0x0EED" 傳回 0。十六進位圖形編號文字應使用適當的 ID/type 轉換。

    RETURN IsNumeric("0x0EED")
END SUB
```

**參數與執行說明:**

- "0x0EED" 傳回 0。十六進位圖形編號文字應使用適當的 ID/type 轉換。

### IsNumeric — 3

```vb
# IsNumeric — 3
#
# 在把輸入當成數量、間隔或上限之前，檢查它是否為數值。
#
# 數字或可解析數字文字傳回 Integer 1（True），否則 0（False）。可用 IF result、result = True 或 result = 1。NaN、Infinity
# 及溢位指數可能通過；這不是有限值或遊戲範圍檢查。

SUB Main()
    # ReadQuantity 接收 text="25"、maximum=100，傳回 Integer 25。只允許 1..maximum
    # 的有限整數；空文字、NaN、小數及超出上限都在操作物品前傳回 -1。

    RETURN ReadQuantity("25",100)
END SUB

SUB ReadQuantity(text,maximum)
    IF NOT IsNumeric(text) THEN
        RETURN -1
    END IF
    IF NOT IsNumeric(maximum) THEN
        RETURN -1
    END IF
    VAR limit = CDbl(maximum)
    IF CStr(limit) = "NaN" OR limit < 1 OR limit > 2147483647 THEN
        RETURN -1
    END IF
    VAR quantity = CDbl(text)
    IF CStr(quantity) = "NaN" OR quantity < 1 OR quantity > limit THEN
        RETURN -1
    END IF
    IF quantity <> Fix(quantity) THEN
        RETURN -1
    END IF
    RETURN CInt(quantity)
END SUB
```

**參數與執行說明:**

- ReadQuantity 接收 text="25"、maximum=100，傳回 Integer 25。只允許 1..maximum 的有限整數；空文字、NaN、小數及超出上限都在操作物品前傳回 -1。

[Русский](API-IsNumeric) · [English](API-IsNumeric-en) · [Українська](API-IsNumeric-uk) · [Français](API-IsNumeric-fr) · [Deutsch](API-IsNumeric-de) · [Italiano](API-IsNumeric-it) · [Español](API-IsNumeric-es) · [繁體中文](API-IsNumeric-zh-tw) · [日本語](API-IsNumeric-ja) · [한국어](API-IsNumeric-ko)
