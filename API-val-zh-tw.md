# val

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將整個字串解析為整數或分數。

## 完整語法

```text
val(str:String) -> Any
```

## 參數

- `str` — 帶有可選符號、外部空格、小數點和指數的數字文字。不支援 Hex 0x：使用 ASC(text,fallback) 或 UO.Hex2Int。

## 傳回值

Integer，如果你成功拆解了Int32；否則 Decimal，如果可以拆下 double；否則為 Integer 0。透過一個結果與數字 0 無法區分無效輸入。 Decimal內部使用的是double，而不是金融型decimal。

## 行為

- 在本地運行，不訪問遊戲伺服器。原始字串不會改變：結果必須保存或傳遞。
- 線位置和長度以 UTF-16 為單位計算。 BMP 以外的符號，例如 emoji，佔用兩個單位。這不是位元組數UTF-8。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. Val

將整個字串解析為整數或分數。

報名表：
```text
val(str:String) -> Any
```

在本地運行，不訪問遊戲伺服器。原始字串不會改變：結果必須保存或傳遞。

測試片段C#：
```csharp
public static InjectionValue Val(string str)
        {
            if (int.TryParse(str, NumberStyles.Integer, CultureInfo.InvariantCulture, out var integer))
                return new InjectionValue(integer);
            else if (double.TryParse(str, NumberStyles.Float, CultureInfo.InvariantCulture, out var dec))
                return new InjectionValue(dec);

            return InjectionValue.Zero;
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InternalSubrutines.cs`; 功能 `Val`.

Integer，如果你成功拆解了Int32；否則 Decimal，如果可以拆下 double；否則為 Integer 0。透過一個結果與數字 0 無法區分無效輸入。 Decimal內部使用的是double，而不是金融型decimal。


## 範例

### 全部數量

```vb
# 全部數量
#
# 將整個字串解析為整數或分數。
#
# Integer，如果你成功拆解了Int32；否則 Decimal，如果可以拆下 double；否則
# Integer 0。透過一個結果與數字 0 無法區分無效輸入。內部Decimal
# 使用的是double，而不是金融型decimal。

SUB Main()
    # 整條生產線適用於 Int32。
    # 預期結果：350 (Integer)。 result 儲存表達式的結果；僅限Print
    # 顯示它。

    VAR result = val('350')
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- 整條生產線適用於 Int32。
- 預期結果：350 (Integer)。 result 儲存表達式的結果；Print 僅顯示它。

### 帶指數的分數

```vb
# 帶指數的分數
#
# 將整個字串解析為整數或分數。
#
# Integer，如果你成功拆解了Int32；否則 Decimal，如果可以拆下 double；否則
# Integer 0。透過一個結果與數字 0 無法區分無效輸入。內部Decimal
# 使用的是double，而不是金融型decimal。

SUB Main()
    # 指數允許進行小數解析；使用點。
    # 預期結果：125 (Decimal)。 result 儲存表達式的結果；僅限Print
    # 顯示它。

    VAR result = val('1.25e2')
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- 指數允許進行小數解析；使用點。
- 預期結果：125 (Decimal)。 result 儲存表達式的結果；Print 僅顯示它。

### 帶有無關後綴的文本

```vb
# 帶有無關後綴的文本
#
# 將整個字串解析為整數或分數。
#
# Integer，如果你成功拆解了Int32；否則 Decimal，如果可以拆下 double；否則
# Integer 0。透過一個結果與數字 0 無法區分無效輸入。內部Decimal
# 使用的是double，而不是金融型decimal。

SUB Main()
    # 與某些 BASIC 實作不同，50 前綴不會單獨擷取。
    # 預期結果：0 (Integer)。 result 儲存表達式的結果；僅限Print
    # 顯示它。

    VAR result = val('50 items')
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- 與某些 BASIC 實作不同，50 前綴不會單獨擷取。
- 預期結果：0 (Integer)。 result 儲存表達式的結果；Print 僅顯示它。

---

[ru](API-val) · [en](API-val-en) · [uk](API-val-uk) · [de](API-val-de) · [fr](API-val-fr) · [it](API-val-it) · [es](API-val-es) · [zh-tw](API-val-zh-tw) · [ja](API-val-ja) · [ko](API-val-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
