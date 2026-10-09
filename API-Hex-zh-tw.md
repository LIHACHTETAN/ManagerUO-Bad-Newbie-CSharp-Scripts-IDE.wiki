# Hex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將整數格式化為十六進位文字。

## 完整語法

```text
Hex(value:Integer) -> String
```

## 參數

- `value` — 有符號整數 Int32。負值由其補碼32位元表示。

## 傳回值

String - 數字 0..9/A..F 沒有 0x 前綴，也沒有固定的最小寬度。 Hex(0) 給出 "0"、Hex(-1) - "FFFFFFFF"。這是文本，不是 graphic 也不是 serial 本身。

## 行為

- 在本地運行，不訪問遊戲伺服器。原始字串不會改變：結果必須保存或傳遞。
- 線位置和長度以 UTF-16 為單位計算。 BMP 以外的符號，例如 emoji，佔用兩個單位。這不是位元組數UTF-8。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. Register

將整數格式化為十六進位文字。在本地運行，不訪問遊戲伺服器。原始字串不會改變：結果必須保存或傳遞。線位置和長度以 UTF-16 為單位計算。 BMP 以外的符號，例如 emoji，佔用兩個單位。這不是位元組數UTF-8。

```csharp
            metadata.Add(new NativeSubrutineDefinition("IsNumeric", (Func<InjectionValue, int>)BasicIsNumeric));
            metadata.Add(new NativeSubrutineDefinition("Hex", (Func<int, string>)(value => value.ToString("X", CultureInfo.InvariantCulture))));
            metadata.Add(new NativeSubrutineDefinition("Sin", 1,
                values => new InjectionValue(Math.Sin(BasicDouble(values[0]))), new[] { "radians" },
                new[] { "CALCULATION -> Math.Sin(radians)",
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 功能 `Register`.

外部指令的結果：String - 數字 0..9/A..F 沒有 0x 前綴，也沒有固定的最小寬度。 Hex(0) 給出 "0"、Hex(-1) - "FFFFFFFF"。這是文本，不是 graphic 也不是 serial 本身。


## 範例

### 圖形type為hex

```vb
# 圖形type為hex
#
# 將整數格式化為十六進位文字。
#
# String - 數字 0..9/A..F 沒有 0x 前綴，也沒有固定的最小寬度。 Hex(0) 給出 "0"、Hex(-1) - "FFFFFFFF"。這是文本，不是 graphic
# 也不是 serial 本身。

SUB Main()
    # 3821 是 0x0EED 的十進位值。
    # 預期結果：字串 EED。 result 儲存表達式的結果；Print 僅顯示它。

    # 3821 是 0x0EED 的十進位值。
    VAR result = Hex(3821)
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- 3821 是 0x0EED 的十進位值。
- 預期結果：字串 EED。 result 儲存表達式的結果；Print 僅顯示它。

### 為輸出加上前綴 serial

```vb
# 為輸出加上前綴 serial
#
# 將整數格式化為十六進位文字。
#
# String - 數字 0..9/A..F 沒有 0x 前綴，也沒有固定的最小寬度。 Hex(0) 給出 "0"、Hex(-1) - "FFFFFFFF"。這是文本，不是 graphic
# 也不是 serial 本身。

SUB Main()
    # 明確新增前綴； number 儲存所有 32 位元。
    # 預期結果：字串 0x40001234。 result 儲存表達式的結果；Print 只顯示它。

    # 明確新增前綴； number 儲存所有 32 位元。
    VAR result = '0x' + Hex(0x40001234)
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- 明確新增前綴； number 儲存所有 32 位元。
- 預期結果：字串 0x40001234。 result 儲存表達式的結果；Print 只顯示它。

### 有符號負值

```vb
# 有符號負值
#
# 將整數格式化為十六進位文字。
#
# String - 數字 0..9/A..F 沒有 0x 前綴，也沒有固定的最小寬度。 Hex(0) 給出 "0"、Hex(-1) - "FFFFFFFF"。這是文本，不是 graphic
# 也不是 serial 本身。

SUB Main()
    # -1 表示為雙補 Int32 的八個 hex 數字。
    # 預期結果：字串 FFFFFFFF。 result 儲存表達式的結果；Print 僅顯示它。

    # -1 表示為雙補 Int32 的八個 hex 數字。
    VAR result = Hex(-1)
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- -1 表示為雙補 Int32 的八個 hex 數字。
- 預期結果：字串 FFFFFFFF。 result 儲存表達式的結果；Print 僅顯示它。

---

[ru](API-Hex) · [en](API-Hex-en) · [uk](API-Hex-uk) · [de](API-Hex-de) · [fr](API-Hex-fr) · [it](API-Hex-it) · [es](API-Hex-es) · [zh-tw](API-Hex-zh-tw) · [ja](API-Hex-ja) · [ko](API-Hex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
