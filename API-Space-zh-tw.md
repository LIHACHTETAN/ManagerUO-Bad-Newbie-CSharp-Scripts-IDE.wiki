# Space

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從常規空格建立字串。

## 完整語法

```text
Space(count:Integer) -> String
```

## 參數

- `count` — 空格數 U+0020。 <=0 給出一個空字串。較大的值需要適當的內存量。

## 傳回值

String 來自 count 空格，或帶有 count<=0 的空字串。這不是執行中的暫停。

## 行為

- 在本地運行，不訪問遊戲伺服器。原始字串不會改變：結果必須保存或傳遞。
- 線位置和長度以 UTF-16 為單位計算。 BMP 以外的符號，例如 emoji，佔用兩個單位。這不是位元組數UTF-8。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. Register

從常規空格建立字串。在本地運行，不訪問遊戲伺服器。原始字串不會改變：結果必須保存或傳遞。線位置和長度以 UTF-16 為單位計算。 BMP 以外的符號，例如 emoji，佔用兩個單位。這不是位元組數UTF-8。

```csharp
            metadata.Add(new NativeSubrutineDefinition("Replace", (Func<string, string, string, string>)BasicReplace));
            metadata.Add(new NativeSubrutineDefinition("Space", (Func<int, string>)(count => new string(' ', Math.Max(0, count)))));
            metadata.Add(new NativeSubrutineDefinition("String", (Func<int, string, string>)BasicString));
            metadata.Add(new NativeSubrutineDefinition("String", (Func<int, int, string>)BasicString));
            metadata.Add(new NativeSubrutineDefinition("Abs", (Func<InjectionValue, InjectionValue>)BasicAbs));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 功能 `Register`.

外部指令的結果：count 空格中的 String，或帶有 count<=0 的空白行。這不是執行中的暫停。


## 範例

### 分割簽名

```vb
# 分割簽名
#
# 從常規空格建立字串。
#
# String 來自 count 空格，或帶有 count<=0 的空字串。這不是執行中的暫停。

SUB Main()
    # count=3 在 A 和 B 之間插入三個空格。
    # 預期結果：字串 A B。 result 儲存表達式的結果；Print 只顯示它。

    # count=3 在 A 和 B 之間插入三個空格。
    VAR result = 'A' + Space(3) + 'B'
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- count=3 在 A 和 B 之間插入三個空格。
- 預期結果：字串 A B。 result 儲存表達式的結果；Print 只顯示它。

### 檢查長度

```vb
# 檢查長度
#
# 從常規空格建立字串。
#
# String 來自 count 空格，或帶有 count<=0 的空字串。這不是執行中的暫停。

SUB Main()
    # 五個空格佔用五個單元UTF-16。
    # 預期結果：5。 result 儲存表達式的結果；Print 只顯示它。

    # 五個空格佔用五個單元UTF-16。
    VAR result = Len(Space(5))
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- 五個空格佔用五個單元UTF-16。
- 預期結果：5。 result 儲存表達式的結果；Print 只顯示它。

### 零數量

```vb
# 零數量
#
# 從常規空格建立字串。
#
# String 來自 count 空格，或帶有 count<=0 的空字串。這不是執行中的暫停。

SUB Main()
    # 零建立一個空字串。
    # 預期結果：0。 result 儲存表達式的結果；Print 只顯示它。

    # 零建立一個空字串。
    VAR result = Len(Space(0))
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- 零建立一個空字串。
- 預期結果：0。 result 儲存表達式的結果；Print 只顯示它。

---

[ru](API-Space) · [en](API-Space-en) · [uk](API-Space-uk) · [de](API-Space-de) · [fr](API-Space-fr) · [it](API-Space-it) · [es](API-Space-es) · [zh-tw](API-Space-zh-tw) · [ja](API-Space-ja) · [ko](API-Space-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
