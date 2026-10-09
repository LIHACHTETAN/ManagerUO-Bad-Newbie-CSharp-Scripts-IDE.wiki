# left

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從開頭傳回字串的一部分。

## 完整語法

```text
left(str:String, length:Integer) -> String
```

## 參數

- `str` — 源文本。
- `length` — 單位數量 UTF-16。負值替換為0；太大受到字串長度的限制。

## 傳回值

String - 選定的部分。 length<=0 傳回空字串；使用 length>=Len(str) 傳回整個來源文字。

## 行為

- 在本地運行，不訪問遊戲伺服器。原始字串不會改變：結果必須保存或傳遞。
- 線位置和長度以 UTF-16 為單位計算。 BMP 以外的符號，例如 emoji，佔用兩個單位。這不是位元組數UTF-8。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. Left

從開頭傳回字串的一部分。在本地運行，不訪問遊戲伺服器。原始字串不會改變：結果必須保存或傳遞。線位置和長度以 UTF-16 為單位計算。 BMP 以外的符號，例如 emoji，佔用兩個單位。這不是位元組數UTF-8。

```csharp
public static string Left(string str, int length)
        {
            if (str == null) str = string.Empty;
            length = Math.Max(0, length);
            length = str.Length < length ? str.Length : length;

            return str.Substring(0, length);
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InternalSubrutines.cs`; 功能 `Left`.

外部指令的結果：String - 選定的部分。 length<=0 傳回空字串；使用 length>=Len(str) 傳回整個來源文字。


## 範例

### 選擇三個字符

```vb
# 選擇三個字符
#
# 從開頭傳回字串的一部分。
#
# String - 選定的部分。 length<=0 傳回空字串；使用 length>=Len(str) 傳回整個來源文字。

SUB Main()
    # str="abcdef"，length=3；閱讀從頭開始。
    # 預期結果：字串 abc。 result 儲存表達式的結果；Print 僅顯示它。

    # str="abcdef"，length=3；閱讀從頭開始。
    VAR result = left('abcdef', 3)
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- str="abcdef"，length=3；閱讀從頭開始。
- 預期結果：字串 abc。 result 儲存表達式的結果；Print 僅顯示它。

### 長度比文字長

```vb
# 長度比文字長
#
# 從開頭傳回字串的一部分。
#
# String - 選定的部分。 length<=0 傳回空字串；使用 length>=Len(str) 傳回整個來源文字。

SUB Main()
    # length=100 僅限於三個可用符號。
    # 預期結果：字串 abc。 result 儲存表達式的結果；Print 僅顯示它。

    # length=100 僅限於三個可用符號。
    VAR result = left('abc', 100)
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- length=100 僅限於三個可用符號。
- 預期結果：字串 abc。 result 儲存表達式的結果；Print 僅顯示它。

### 零數量

```vb
# 零數量
#
# 從開頭傳回字串的一部分。
#
# String - 選定的部分。 length<=0 傳回空字串；使用 length>=Len(str) 傳回整個來源文字。

SUB Main()
    # 零表示空部分，而不是整個字串。
    # 預期結果：空字串。 result 儲存表達式的結果；Print 只顯示它。

    # 零表示空部分，而不是整個字串。
    VAR result = left('abc', 0)
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- 零表示空部分，而不是整個字串。
- 預期結果：空字串。 result 儲存表達式的結果；Print 只顯示它。

---

[ru](API-left) · [en](API-left-en) · [uk](API-left-uk) · [de](API-left-de) · [fr](API-left-fr) · [it](API-left-it) · [es](API-left-es) · [zh-tw](API-left-zh-tw) · [ja](API-left-ja) · [ko](API-left-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
