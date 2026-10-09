# UCase

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將字母轉換為大寫。

## 完整語法

```text
UCase(value:String) -> String
```

## 參數

- `value` — 來源字串；原始變數沒有改變。

## 傳回值

String - 轉換後的文字。空行保持為空。大小寫變更使用 invariant Unicode 規則；Trim/LTrim/RTrim 刪除 Unicode whitespace，保留文字內的空格。

## 行為

- 在本地運行，不訪問遊戲伺服器。原始字串不會改變：結果必須保存或傳遞。
- 線位置和長度以 UTF-16 為單位計算。 BMP 以外的符號，例如 emoji，佔用兩個單位。這不是位元組數UTF-8。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. Register

將字母轉換為大寫。在本地運行，不訪問遊戲伺服器。原始字串不會改變：結果必須保存或傳遞。線位置和長度以 UTF-16 為單位計算。 BMP 以外的符號，例如 emoji，佔用兩個單位。這不是位元組數UTF-8。

```csharp
            metadata.Add(new NativeSubrutineDefinition("LCase", (Func<string, string>)(value => (value ?? string.Empty).ToLowerInvariant())));
            metadata.Add(new NativeSubrutineDefinition("UCase", (Func<string, string>)(value => (value ?? string.Empty).ToUpperInvariant())));
            metadata.Add(new NativeSubrutineDefinition("Trim", (Func<string, string>)(value => (value ?? string.Empty).Trim())));
            metadata.Add(new NativeSubrutineDefinition("LTrim", (Func<string, string>)(value => (value ?? string.Empty).TrimStart())));
            metadata.Add(new NativeSubrutineDefinition("RTrim", (Func<string, string>)(value => (value ?? string.Empty).TrimEnd())));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 功能 `Register`.

外部指令的結果：String - 轉換後的文字。空行保持為空。大小寫變更使用 invariant Unicode 規則；Trim/LTrim/RTrim 刪除 Unicode whitespace，保留文字內的空格。


## 範例

### 轉換文字

```vb
# 轉換文字
#
# 將字母轉換為大寫。
#
# String - 轉換後的文字。空行保持為空。大小寫變更使用 invariant Unicode 規則；Trim/LTrim/RTrim 刪除 Unicode
# whitespace，保留文字內的空格。

SUB Main()
    # value 包含所示的來源文字。
    # 預期結果：'ABC'。 result 儲存表達式的結果；Print 僅顯示它。

    # value 包含所示的來源文字。
    VAR result = UCase('AbC')
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- value 包含所示的來源文字。
- 預期結果：'ABC'。 result 儲存表達式的結果；Print 僅顯示它。

### 處理空值

```vb
# 處理空值
#
# 將字母轉換為大寫。
#
# String - 轉換後的文字。空行保持為空。大小寫變更使用 invariant Unicode 規則；Trim/LTrim/RTrim 刪除 Unicode
# whitespace，保留文字內的空格。

SUB Main()
    # 空字串是可以接受的。
    # 預期結果：空字串。 result 儲存表達式的結果；Print 只顯示它。

    # 空字串是可以接受的。
    VAR result = UCase('')
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- 空字串是可以接受的。
- 預期結果：空字串。 result 儲存表達式的結果；Print 只顯示它。

### 在不改變原始變數的情況下進行檢查

```vb
# 在不改變原始變數的情況下進行檢查
#
# 將字母轉換為大寫。
#
# String - 轉換後的文字。空行保持為空。大小寫變更使用 invariant Unicode 規則；Trim/LTrim/RTrim 刪除 Unicode
# whitespace，保留文字內的空格。

SUB Main()
    # 將函數結果與預期字串進行比較，包括任何剩餘的空格。
    # 預期結果：1。 result 儲存表達式的結果；Print 只顯示它。

    # 將函數結果與預期字串進行比較，包括任何剩餘的空格。
    VAR result = UCase('AbC') = 'ABC'
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- 將函數結果與預期字串進行比較，包括任何剩餘的空格。
- 預期結果：1。 result 儲存表達式的結果；Print 只顯示它。

---

[ru](API-UCase) · [en](API-UCase-en) · [uk](API-UCase-uk) · [de](API-UCase-de) · [fr](API-UCase-fr) · [it](API-UCase-it) · [es](API-UCase-es) · [zh-tw](API-UCase-zh-tw) · [ja](API-UCase-ja) · [ko](API-UCase-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
