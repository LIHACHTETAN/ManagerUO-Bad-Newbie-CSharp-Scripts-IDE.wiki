# Rnd

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

傳回具有序列控制的偽隨機分數。

## 完整語法

```text
Rnd() -> Decimal
Rnd(seedMode:Any) -> Decimal
```

## 參數

- `seedMode` — 可選號碼。 >0 或缺席 - 下一個數字； 0 - 重複最後一個（第一次調用時創建它）； <0 - 使用該值重新初始化序列並返回其第一個數字。

## 傳回值

半區間[0,1)中的Decimal：可接受0，不返回1。這不是一個隨機的整體。此序列屬於目前的 runtime，不適用於密碼學。

## 行為

- 負值每次都會重設生成器。若要在 Rnd(-123) 之後繼續，請呼叫 Rnd() 或 Rnd(1)，而不是再次呼叫 Rnd(-123)。
- 對於包含範圍內的整數，請使用 Random(min,max)。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. BasicRnd

傳回具有序列控制的偽隨機分數。負值每次都會重設生成器。若要在 Rnd(-123) 之後繼續，請呼叫 Rnd() 或 Rnd(1)，而不是再次呼叫 Rnd(-123)。對於包含範圍內的整數，請使用 Random(min,max)。

```csharp
private double BasicRnd() => BasicRnd(1d);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 功能 `BasicRnd`.

#### 2. BasicRnd

`BasicRnd` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
private double BasicRnd(double seedMode)
        {
            lock (RandomLock)
            {
                if (seedMode < 0d)
                {
                    long bits = BitConverter.DoubleToInt64Bits(seedMode);
                    BasicRandom = new Random(unchecked((int)(bits ^ (bits >> 32))));
                }
                if (seedMode != 0d || !hasRandom)
                {
                    lastRandom = BasicRandom.NextDouble();
                    hasRandom = true;
                }
                return lastRandom;
            }
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 功能 `BasicRnd`.

#### 3. Register

`Register` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
                    "RESULT -> natural logarithm as Decimal" }, InjectionValueKind.Decimal));
            metadata.Add(new NativeSubrutineDefinition("Rnd", (Func<double>)BasicRnd));
            metadata.Add(new NativeSubrutineDefinition("Rnd", 1,
                values => new InjectionValue(BasicRnd(BasicDouble(values[0]))), new[] { "seedMode" },
                new[] { "CALCULATION -> positive: next value; zero: repeat last value; negative: restart a deterministic runtime-local sequence",
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 功能 `Register`.

#### 4. Register

`Register` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
            metadata.Add(new NativeSubrutineDefinition("Rnd", (Func<double>)BasicRnd));
            metadata.Add(new NativeSubrutineDefinition("Rnd", 1,
                values => new InjectionValue(BasicRnd(BasicDouble(values[0]))), new[] { "seedMode" },
                new[] { "CALCULATION -> positive: next value; zero: repeat last value; negative: restart a deterministic runtime-local sequence",
                    "ARGUMENT -> position 1 seedMode: BASIC-compatible seed/repetition selector",
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 功能 `Register`.

外部指令結果：半區間[0,1)中的Decimal：可接受0，不回傳1。這不是一個隨機的整體。此序列屬於目前的 runtime，不適用於密碼學。


## 範例

### 新的隨機分數

```vb
# 新的隨機分數
#
# 傳回具有序列控制的偽隨機分數。
#
# 半區間[0,1)中的Decimal：可接受0，不返回1。這不是一個隨機的整體。此序列屬於目前的 runtime，不適用於密碼學。

SUB Main()
    # 沒有參數：採用序列的下一個元素。
    # 結果不小於0且嚴格小於1。

    # 沒有參數：採用序列的下一個元素。
    VAR value = Rnd()
    UO.Print(CStr(value))
END SUB
```

**參數與執行說明:**

- 沒有參數：採用序列的下一個元素。
- 結果不小於0且嚴格小於1。

### 重複最後的結果

```vb
# 重複最後的結果
#
# 傳回具有序列控制的偽隨機分數。
#
# 半區間[0,1)中的Decimal：可接受0，不返回1。這不是一個隨機的整體。此序列屬於目前的 runtime，不適用於密碼學。

SUB Main()
    # seedMode=0 重複已建立的結果。
    # 如果這些行之間在同一 runtime 中沒有對 Rnd 的其他調用，則比較將產生 1。

    # seedMode=0 重複已建立的結果。
    VAR first = Rnd()
    VAR same = Rnd(0)
    UO.Print(STR(first = same))
END SUB
```

**參數與執行說明:**

- seedMode=0 重複已建立的結果。
- 如果這些行之間在同一 runtime 中沒有對 Rnd 的其他調用，則比較將產生 1。

### 可播放序列

```vb
# 可播放序列
#
# 傳回具有序列控制的偽隨機分數。
#
# 半區間[0,1)中的Decimal：可接受0，不返回1。這不是一個隨機的整體。此序列屬於目前的 runtime，不適用於密碼學。

SUB Main()
    # -123 重置序列；沒有參數的呼叫繼續它。
    # 第一個和repeated會重疊。重複復位不會產生second。

    # -123 重置序列；沒有參數的呼叫繼續它。
    VAR first = Rnd(-123)
    VAR second = Rnd()
    VAR repeated = Rnd(-123)
    UO.Print(STR(first = repeated))
END SUB
```

**參數與執行說明:**

- -123 重置序列；沒有參數的呼叫繼續它。
- 第一個和repeated會重疊。重複復位不會產生second。

---

[ru](API-Rnd) · [en](API-Rnd-en) · [uk](API-Rnd-uk) · [de](API-Rnd-de) · [fr](API-Rnd-fr) · [it](API-Rnd-it) · [es](API-Rnd-es) · [zh-tw](API-Rnd-zh-tw) · [ja](API-Rnd-ja) · [ko](API-Rnd-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
