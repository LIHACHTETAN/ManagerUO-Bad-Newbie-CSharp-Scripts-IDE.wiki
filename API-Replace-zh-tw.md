# Replace

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

替換所有精確出現的子字串。

## 完整語法

```text
Replace(value:String, search:String, replacement:String) -> String
```

## 參數

- `value` — 源文本。
- `search` — 搜尋到的非空白文字；情況被考慮。空的 search 保留原始字串。
- `replacement` — 替換文字；空字串會刪除匹配項。

## 傳回值

String - 替換後的全文；如果沒有匹配，則為原始字串。返回的是文本，而不是替換的數量。 replacement 內的新匹配不會再次被取代。

## 行為

- 在本地運行，不訪問遊戲伺服器。原始字串不會改變：結果必須保存或傳遞。
- 線位置和長度以 UTF-16 為單位計算。 BMP 以外的符號，例如 emoji，佔用兩個單位。這不是位元組數UTF-8。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. BasicReplace

替換所有精確出現的子字串。在本地運行，不訪問遊戲伺服器。原始字串不會改變：結果必須保存或傳遞。線位置和長度以 UTF-16 為單位計算。 BMP 以外的符號，例如 emoji，佔用兩個單位。這不是位元組數UTF-8。

```csharp
private static string BasicReplace(string value, string search, string replacement)
            => string.IsNullOrEmpty(search) ? value ?? string.Empty
                : (value ?? string.Empty).Replace(search, replacement ?? string.Empty);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 功能 `BasicReplace`.

外部命令的結果：String——替換後的全文；如果沒有匹配，則為原始字串。返回的是文本，而不是替換的數量。 replacement 內的新匹配不會再次被取代。


## 範例

### 更換分隔符

```vb
# 更換分隔符
#
# 替換所有精確出現的子字串。
#
# String - 替換後的全文；如果沒有匹配，則為原始字串。返回的是文本，而不是替換的數量。 replacement 內的新匹配不會再次被取代。

SUB Main()
    # value——列表；search=","; replacement=";"。
    # 預期結果：字串 a;b;c。 result 儲存表達式的結果；Print 只顯示它。

    # value——列表；search=","; replacement=";"。
    VAR result = Replace('a,b,c', ',', ';')
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- value——列表；search=","; replacement=";"。
- 預期結果：字串 a;b;c。 result 儲存表達式的結果；Print 只顯示它。

### 刪除空格

```vb
# 刪除空格
#
# 替換所有精確出現的子字串。
#
# String - 替換後的全文；如果沒有匹配，則為原始字串。返回的是文本，而不是替換的數量。 replacement 內的新匹配不會再次被取代。

SUB Main()
    # 每個普通空格都被替換為空字串。
    # 預期結果：字串 abc。 result 儲存表達式的結果；Print 僅顯示它。

    # 每個普通空格都被替換為空字串。
    VAR result = Replace('a b c', ' ', '')
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- 每個普通空格都被替換為空字串。
- 預期結果：字串 abc。 result 儲存表達式的結果；Print 僅顯示它。

### 空白搜尋是安全的

```vb
# 空白搜尋是安全的
#
# 替換所有精確出現的子字串。
#
# String - 替換後的全文；如果沒有匹配，則為原始字串。返回的是文本，而不是替換的數量。 replacement 內的新匹配不會再次被取代。

SUB Main()
    # 空 search 不會在字元之間插入 x。
    # 預期結果：字串 abc。 result 儲存表達式的結果；Print 僅顯示它。

    # 空 search 不會在字元之間插入 x。
    VAR result = Replace('abc', '', 'x')
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- 空 search 不會在字元之間插入 x。
- 預期結果：字串 abc。 result 儲存表達式的結果；Print 僅顯示它。

---

[ru](API-Replace) · [en](API-Replace-en) · [uk](API-Replace-uk) · [de](API-Replace-de) · [fr](API-Replace-fr) · [it](API-Replace-it) · [es](API-Replace-es) · [zh-tw](API-Replace-zh-tw) · [ja](API-Replace-ja) · [ko](API-Replace-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
