# BasicMod

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

計算整數除法的餘數。 BASIC 也使用 Mod 運算子。

## 完整語法

```text
BasicMod(numerator:Integer, denominator:Integer) -> Integer
```

## 參數

- `numerator` — 有符號整數 int32 是被除數。
- `denominator` — 有符號整數 int32 是除數。零導致錯誤 BASIC Mod cannot divide by zero。

## 傳回值

Integer - 餘數。非零餘數的符號與被除數的符號一致。除數 -1 給出 0，包括最小值 int32。

## 行為

- 它是在本地計算的，無需等待伺服器回應。
- Decimal 在該語言中儲存為 double：可能存在二進位算術錯誤。這不是十進制金融類型 .NET decimal。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. BasicMod

計算整數除法的餘數。 BASIC 也使用 Mod 運算子。錯誤分支拋出 NativeSubrutineException：程式碼中給出了條件。它是在本地計算的，無需等待伺服器回應。 Decimal 在該語言中儲存為 double：可能存在二進位算術錯誤。這不是十進制金融類型 .NET decimal。

```csharp
private static int BasicMod(int numerator, int denominator)
        {
            if (denominator == 0) throw new NativeSubrutineException("BASIC Mod cannot divide by zero.");
            return denominator == -1 ? 0 : numerator % denominator;
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 功能 `BasicMod`.

外部指令的結果：Integer - 餘數。非零餘數的符號與被除數的符號一致。除數 -1 給出 0，包括最小值 int32。


## 範例

### 除法的餘數

```vb
# 除法的餘數
#
# 計算整數除法的餘數。 BASIC 也使用 Mod 運算子。
#
# Integer - 餘數。非零餘數的符號與被除數的符號一致。除數 -1 給出 0，包括最小值 int32。

SUB Main()
    # numerator=17, denominator=5: 17=3*5+2.
    # 預期結果：2。 value 儲存回傳值；Print 只輸出它。

    # numerator=17, denominator=5: 17=3*5+2.
    VAR value = BasicMod(17, 5)
    UO.Print(STR(value))
END SUB
```

**參數與執行說明:**

- numerator=17, denominator=5: 17=3*5+2.
- 預期結果：2。 value 儲存回傳值；Print 只輸出它。

### 負股息

```vb
# 負股息
#
# 計算整數除法的餘數。 BASIC 也使用 Mod 運算子。
#
# Integer - 餘數。非零餘數的符號與被除數的符號一致。除數 -1 給出 0，包括最小值 int32。

SUB Main()
    # numerator=-17，denominator=5。這是餘數，並不總是正 modulo。
    # 預期結果：-2。 value 儲存回傳值；Print 只輸出它。

    # numerator=-17，denominator=5。這是餘數，並不總是正 modulo。
    VAR value = BasicMod(-17, 5)
    UO.Print(STR(value))
END SUB
```

**參數與執行說明:**

- numerator=-17，denominator=5。這是餘數，並不總是正 modulo。
- 預期結果：-2。 value 儲存回傳值；Print 只輸出它。

### 每五個週期執行一次該動作

```vb
# 每五個週期執行一次該動作
#
# 計算整數除法的餘數。 BASIC 也使用 Mod 運算子。
#
# Integer - 餘數。非零餘數的符號與被除數的符號一致。除數 -1 給出 0，包括最小值 int32。

SUB Main()
    # numerator=i - 迭代次數，denominator=5 - 週期。
    # 當 i=5 且 i=10 時，會出現訊息。循環是有限的，不會移動遊戲中的任何東西。

    # numerator=i - 迭代次數，denominator=5 - 週期。
    VAR i = 0
    FOR i = 1 TO 10
        IF BasicMod(i, 5) = 0 THEN
            UO.Print('Checkpoint: ' + STR(i))
        END IF
    NEXT
END SUB
```

**參數與執行說明:**

- numerator=i - 迭代次數，denominator=5 - 週期。
- 當 i=5 且 i=10 時，會出現訊息。循環是有限的，不會移動遊戲中的任何東西。

---

[ru](API-BasicMod) · [en](API-BasicMod-en) · [uk](API-BasicMod-uk) · [de](API-BasicMod-de) · [fr](API-BasicMod-fr) · [it](API-BasicMod-it) · [es](API-BasicMod-es) · [zh-tw](API-BasicMod-zh-tw) · [ja](API-BasicMod-ja) · [ko](API-BasicMod-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
