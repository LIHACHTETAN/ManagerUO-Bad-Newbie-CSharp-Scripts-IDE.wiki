# Round

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Basic](Basic-Language-Manual)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將計算結果取到指定小數位數，例如顯示資源百分比。

## 完整語法

```text
Round(number:Any, digits:Any) -> Decimal
Round(value:Any) -> Any
```

## 參數

- `value` — 必須提供一個 Integer/Decimal 或數字 String。文字使用小數點和可選指數，不受介面語言影響；此處 "0x0EED" 不是數字字串。無效文字、Array、Object、Unit 轉成 0。先以 IsNumeric 檢查輸入。
- `number` — 必須提供一個 Integer/Decimal 或數字 String。文字使用小數點和可選指數，不受介面語言影響；此處 "0x0EED" 不是數字字串。無效文字、Array、Object、Unit 轉成 0。先以 IsNumeric 檢查輸入。
- `digits` — 可選 Integer 小數位數，省略為 0；限制在 0..15。負數不代表取到十位或百位。

## 傳回值

Decimal；正好一半時取最接近的偶數：Round(2.5) = 2、Round(3.5) = 4，與 CInt/CLng 不同。二進位表示會影響看似剛好一半的十進位值。結果是數字，不是固定格式文字。

## 行為

- 必須提供一個 Integer/Decimal 或數字 String。文字使用小數點和可選指數，不受介面語言影響；此處 "0x0EED" 不是數字字串。無效文字、Array、Object、Unit 轉成 0。先以 IsNumeric 檢查輸入。
- Decimal；正好一半時取最接近的偶數：Round(2.5) = 2、Round(3.5) = 4，與 CInt/CLng 不同。二進位表示會影響看似剛好一半的十進位值。結果是數字，不是固定格式文字。

### 內部函式：從呼叫到結果

將計算結果取到指定小數位數，例如顯示資源百分比。

#### 1. BasicRound

必須提供一個 Integer/Decimal 或數字 String。文字使用小數點和可選指數，不受介面語言影響；此處 "0x0EED" 不是數字字串。無效文字、Array、Object、Unit 轉成 0。先以 IsNumeric 檢查輸入。

Decimal；正好一半時取最接近的偶數：Round(2.5) = 2、Round(3.5) = 4，與 CInt/CLng 不同。二進位表示會影響看似剛好一半的十進位值。結果是數字，不是固定格式文字。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 函式 `BasicRound`.




## 範例

### Round — 1

```vb
# Round — 1
#
# 將計算結果取到指定小數位數，例如顯示資源百分比。
#
# Decimal；正好一半時取最接近的偶數：Round(2.5) = 2、Round(3.5) = 4，與 CInt/CLng
# 不同。二進位表示會影響看似剛好一半的十進位值。結果是數字，不是固定格式文字。

SUB Main()
    # Round(2.5) 的單參數形式取 0 位小數，傳回 Decimal 2；此引擎的 CInt(2.5) 則傳回 Integer 3。

    RETURN Round(2.5)
END SUB
```

**參數與執行說明:**

- Round(2.5) 的單參數形式取 0 位小數，傳回 Decimal 2；此引擎的 CInt(2.5) 則傳回 Integer 3。

### Round — 2

```vb
# Round — 2
#
# 將計算結果取到指定小數位數，例如顯示資源百分比。
#
# Decimal；正好一半時取最接近的偶數：Round(2.5) = 2、Round(3.5) = 4，與 CInt/CLng
# 不同。二進位表示會影響看似剛好一半的十進位值。結果是數字，不是固定格式文字。

SUB Main()
    # number=12.375、digits=2 得到 Decimal 12.38。digits 是小數位數，不是有效位數。

    RETURN Round(12.375,2)
END SUB
```

**參數與執行說明:**

- number=12.375、digits=2 得到 Decimal 12.38。digits 是小數位數，不是有效位數。

### Round — 3

```vb
# Round — 3
#
# 將計算結果取到指定小數位數，例如顯示資源百分比。
#
# Decimal；正好一半時取最接近的偶數：Round(2.5) = 2、Round(3.5) = 4，與 CInt/CLng
# 不同。二進位表示會影響看似剛好一半的十進位值。結果是數字，不是固定格式文字。

SUB Main()
    # Percent 接收 current=37、maximum=80，算出 46.25 並取一位小數，得到 Decimal 46.2。maximum 非正數時傳回
    # -1，避免除以零。請傳入已驗證的有限資源值。

    RETURN Percent(37,80)
END SUB

SUB Percent(current,maximum)
    IF maximum <= 0 THEN
        RETURN -1
    END IF
    RETURN Round(CDbl(current) * 100 / maximum,1)
END SUB
```

**參數與執行說明:**

- Percent 接收 current=37、maximum=80，算出 46.25 並取一位小數，得到 Decimal 46.2。maximum 非正數時傳回 -1，避免除以零。請傳入已驗證的有限資源值。

[Русский](API-Round) · [English](API-Round-en) · [Українська](API-Round-uk) · [Français](API-Round-fr) · [Deutsch](API-Round-de) · [Italiano](API-Round-it) · [Español](API-Round-es) · [繁體中文](API-Round-zh-tw) · [日本語](API-Round-ja) · [한국어](API-Round-ko)
