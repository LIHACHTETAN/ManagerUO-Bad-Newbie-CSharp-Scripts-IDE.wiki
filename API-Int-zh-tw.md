# Int

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

Int(value) 將 Basic 數值向負無限方向取整。

## 完整語法

```text
Int(value:Any) -> Integer
```

## 參數

- `value` — 必須提供一個 Integer/Decimal 或數字字串。小數點不受介面語言影響。無法辨識的文字、Array、Object、Unit 會轉成 0；請先用 IsNumeric 檢查輸入。

## 傳回值

Integer：floor(value)，例如 2.9 -> 2、-2.9 -> -3。取整結果必須在有號 Int32 範圍內；不要傳入非有限值或超出範圍的值。 取整後的結果必須是有限數，且介於 -2147483648 到 2147483647。NaN、無限大及超出範圍的結果會產生可由 TRY/CATCH 處理的執行錯誤；FINALLY 仍會執行。指派失敗時變數保留原值，不會截限數值或改成最小 Integer。此規則適用於 CInt、CLng、Int 和 Fix；無效文字仍依原規則轉為 0。

## 行為

- 兩者都在本機計算，不查詢遊戲。省略參數會出錯。角色屬性應用 UO.Int()/UO.Str()，不是 Int()/Str()。Int 經過 BasicDouble 與 Math.Floor；Str 依種類選擇 InternalSubrutines.Str 並以固定文化格式輸出。
- 取整後的結果必須是有限數，且介於 -2147483648 到 2147483647。NaN、無限大及超出範圍的結果會產生可由 TRY/CATCH 處理的執行錯誤；FINALLY 仍會執行。指派失敗時變數保留原值，不會截限數值或改成最小 Integer。此規則適用於 CInt、CLng、Int 和 Fix；無效文字仍依原規則轉為 0。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. Register

Int(value) 將數字 Basic 向下捨去到負無窮大。這兩個函數都是在本地評估的，而不是參考遊戲。缺少參數是一個錯誤。 Int()和Str()不讀取特徵：UO.Int()和UO.Str()用於此目的。 Int經過BasicDouble和Math.Floor；Str 選擇具有與語言無關的格式的對應 InternalSubrutines.Str。四捨五入後，結果應為最終結果，位於 -2147483648..2147483647 中。 NaN，無限大以及超過此範圍會導致TRY/CATCH出現運行時錯誤；FINALLY正在運作。如果發生錯誤，賦值不會更改變數的先前值。數量沒有被截斷或替換為最小Integer。此規則對於CInt、CLng、Int和Fix通用；錯誤的文字根據相同的規則轉換為 0。

```csharp
                    "RESULT -> rounded Decimal value" }, InjectionValueKind.Decimal));
            metadata.Add(new NativeSubrutineDefinition("Int", (Func<InjectionValue, int>)(value => BasicInteger(Math.Floor(BasicDouble(value)), "Int"))));
            metadata.Add(new NativeSubrutineDefinition("Fix", (Func<InjectionValue, int>)(value => BasicInteger(Math.Truncate(BasicDouble(value)), "Fix"))));
            metadata.Add(new NativeSubrutineDefinition("CInt", (Func<InjectionValue, int>)(value => BasicInteger(Math.Round(BasicDouble(value), MidpointRounding.AwayFromZero), "CInt"))));
            metadata.Add(new NativeSubrutineDefinition("CDbl", 1,
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 功能 `Register`.

外部指令的結果：Integer：floor(value)，例如2.9 -> 2、-2.9 -> -3。四捨五入後的數字必須適合有符號的 Int32；請勿使用無限大、NaN 和超量程。四捨五入後，結果應為最終結果，位於 -2147483648..2147483647 中。 NaN，無窮大，超過此範圍會導致TRY/CATCH出現運行時錯誤；FINALLY 正在運作。如果發生錯誤，賦值不會更改變數的先前值。該數字沒有被截斷或替換為最小Integer。此規則對於CInt、CLng、Int和Fix通用；錯誤的文字根據相同的規則轉換為 0。


## 範例

### Int — 1

```vb
# Int — 1
#
# Int(value) 將 Basic 數值向負無限方向取整。
#
# Integer：floor(value)，例如 2.9 -> 2、-2.9 -> -3。取整結果必須在有號 Int32 範圍內；不要傳入非有限值或超出範圍的值。
# 取整後的結果必須是有限數，且介於 -2147483648 到 2147483647。NaN、無限大及超出範圍的結果會產生可由 TRY/CATCH 處理的執行錯誤；FINALLY
# 仍會執行。指派失敗時變數保留原值，不會截限數值或改成最小 Integer。此規則適用於 CInt、CLng、Int 和 Fix；無效文字仍依原規則轉為 0。

SUB Main()
    # value=2.9。向下取整得到 Integer 2，由 Main 傳回。

    RETURN Int(2.9)
END SUB
```

**參數與執行說明:**

- value=2.9。向下取整得到 Integer 2，由 Main 傳回。

### Int — 2

```vb
# Int — 2
#
# Int(value) 將 Basic 數值向負無限方向取整。
#
# Integer：floor(value)，例如 2.9 -> 2、-2.9 -> -3。取整結果必須在有號 Int32 範圍內；不要傳入非有限值或超出範圍的值。
# 取整後的結果必須是有限數，且介於 -2147483648 到 2147483647。NaN、無限大及超出範圍的結果會產生可由 TRY/CATCH 處理的執行錯誤；FINALLY
# 仍會執行。指派失敗時變數保留原值，不會截限數值或改成最小 Integer。此規則適用於 CInt、CLng、Int 和 Fix；無效文字仍依原規則轉為 0。

SUB Main()
    # value=-2.9。向下取整是 -3；朝零截斷才會是 -2。Main 傳回 Integer -3。

    VAR value = -2.9
    RETURN Int(value)
END SUB
```

**參數與執行說明:**

- value=-2.9。向下取整是 -3；朝零截斷才會是 -2。Main 傳回 Integer -3。

### Int — 3

```vb
# Int — 3
#
# Int(value) 將 Basic 數值向負無限方向取整。
#
# Integer：floor(value)，例如 2.9 -> 2、-2.9 -> -3。取整結果必須在有號 Int32 範圍內；不要傳入非有限值或超出範圍的值。
# 取整後的結果必須是有限數，且介於 -2147483648 到 2147483647。NaN、無限大及超出範圍的結果會產生可由 TRY/CATCH 處理的執行錯誤；FINALLY
# 仍會執行。指派失敗時變數保留原值，不會截限數值或改成最小 Integer。此規則適用於 CInt、CLng、Int 和 Fix；無效文字仍依原規則轉為 0。

SUB Main()
    # WholeUnits 的 total=27、size=5。size<=0 時傳回 0，否則 Int(total/size) 將 5.4 向下取整。Main 傳回 5
    # 個完整單位。範例完整定義函式及兩個參數。

    RETURN WholeUnits(27,5)
END SUB

SUB WholeUnits(total,size)
    IF size <= 0 THEN
        RETURN 0
    END IF
    RETURN Int(total/size)
END SUB
```

**參數與執行說明:**

- WholeUnits 的 total=27、size=5。size<=0 時傳回 0，否則 Int(total/size) 將 5.4 向下取整。Main 傳回 5 個完整單位。範例完整定義函式及兩個參數。

---

[ru](API-Int) · [en](API-Int-en) · [uk](API-Int-uk) · [de](API-Int-de) · [fr](API-Int-fr) · [it](API-Int-it) · [es](API-Int-es) · [zh-tw](API-Int-zh-tw) · [ja](API-Int-ja) · [ko](API-Int-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
