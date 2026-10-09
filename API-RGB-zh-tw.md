# RGB

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將三個顏色組件封裝成一個相容的整體 TColor。

## 完整語法

```text
RGB(red:Integer, green:Integer, blue:Integer) -> Integer
```

## 參數

- `red` — 紅色分量0..255；超出範圍是有極限的。
- `green` — 綠色組件0..255；超出範圍是有限的。
- `blue` — 藍色分量0..255；超出範圍是有極限的。

## 傳回值

Integer — red | green<<8 | blue<<16，即0x00BBGGRR。這不是調色板索引 UO hue；不要將其而不是 hue 傳遞給正在等待調色板的命令。

## 行為

- 在本地運行，不訪問遊戲伺服器。原始字串不會改變：結果必須保存或傳遞。
- 線位置和長度以 UTF-16 為單位計算。 BMP 以外的符號，例如 emoji，佔用兩個單位。這不是位元組數UTF-8。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. BasicRgb

將三個顏色組件封裝成一個相容的整體 TColor。在本地運行，不訪問遊戲伺服器。原始字串不會改變：結果必須保存或傳遞。線位置和長度以 UTF-16 為單位計算。 BMP 以外的符號，例如 emoji，佔用兩個單位。這不是位元組數UTF-8。

```csharp
private static int BasicRgb(int red, int green, int blue)
            => Math.Max(0, Math.Min(255, red))
                | (Math.Max(0, Math.Min(255, green)) << 8)
                | (Math.Max(0, Math.Min(255, blue)) << 16);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 功能 `BasicRgb`.

外部指令的結果：Integer - red | green<<8 | blue<<16，即0x00BBGGRR。這不是調色板索引 UO hue；不要將其而不是 hue 傳遞給正在等待調色板的命令。


## 範例

### 紅牌圖

```vb
# 紅牌圖
#
# 將三個顏色組件封裝成一個相容的整體 TColor。
#
# Integer — red | green<<8 | blue<<16，即0x00BBGGRR。這不是調色板索引 UO hue；不要將其而不是 hue 傳遞給正在等待調色板的命令。

SUB Main()
    # red=255，green=0，blue=0。紅色儲存在低位元組中。
    # 預期結果：255。 result 儲存表達式的結果；Print 只顯示它。

    # red=255，green=0，blue=0。紅色儲存在低位元組中。
    VAR result = RGB(255,0,0)
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- red=255，green=0，blue=0。紅色儲存在低位元組中。
- 預期結果：255。 result 儲存表達式的結果；Print 只顯示它。

### hex 中的藍色

```vb
# hex 中的藍色
#
# 將三個顏色組件封裝成一個相容的整體 TColor。
#
# Integer — red | green<<8 | blue<<16，即0x00BBGGRR。這不是調色板索引 UO hue；不要將其而不是 hue 傳遞給正在等待調色板的命令。

SUB Main()
    # 藍色位於三個顏色位元組中的最高位元。
    # 預期結果：字串 FF0000。 result 儲存表達式的結果；Print 僅顯示它。

    # 藍色位於三個顏色位元組中的最高位元。
    VAR result = Hex(RGB(0,0,255))
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- 藍色位於三個顏色位元組中的最高位元。
- 預期結果：字串 FF0000。 result 儲存表達式的結果；Print 僅顯示它。

### 限制無效組件

```vb
# 限制無效組件
#
# 將三個顏色組件封裝成一個相容的整體 TColor。
#
# Integer — red | green<<8 | blue<<16，即0x00BBGGRR。這不是調色板索引 UO hue；不要將其而不是 hue 傳遞給正在等待調色板的命令。

SUB Main()
    # 紅色僅限於255，綠色僅限於0，藍色仍為0。
    # 預期結果：255。 result 儲存表達式的結果；Print 只顯示它。

    # 紅色僅限於255，綠色僅限於0，藍色仍為0。
    VAR result = RGB(300,-10,0)
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- 紅色僅限於255，綠色僅限於0，藍色仍為0。
- 預期結果：255。 result 儲存表達式的結果；Print 只顯示它。

---

[ru](API-RGB) · [en](API-RGB-en) · [uk](API-RGB-uk) · [de](API-RGB-de) · [fr](API-RGB-fr) · [it](API-RGB-it) · [es](API-RGB-es) · [zh-tw](API-RGB-zh-tw) · [ja](API-RGB-ja) · [ko](API-RGB-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
