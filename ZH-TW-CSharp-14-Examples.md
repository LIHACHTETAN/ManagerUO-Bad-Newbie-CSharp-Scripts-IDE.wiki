[Українська](CSharp-14-Examples) · [Русский](RU-CSharp-14-Examples) · [English](EN-CSharp-14-Examples) · [Deutsch](DE-CSharp-14-Examples) · [Français](FR-CSharp-14-Examples) · [Italiano](IT-CSharp-14-Examples) · [Español](ES-CSharp-14-Examples) · [繁體中文](ZH-TW-CSharp-14-Examples) · [日本語](JA-CSharp-14-Examples) · [한국어](KO-CSharp-14-Examples)

# C# 14 範例

[實務指南](ZH-TW-CSharp-Language-Manual) · [實務指南](ZH-TW-CSharp-Practical-Guide) · [遊戲 API](ZH-TW-Runtime-API-Alphabetical-Index)

這些範例以 .NET 10 上的 C# 14 為目標。每個區塊請另存為獨立的 `.cs` 檔。若要在 SDK 更新後保留指定的語言版本，請在 SDK 專案中設定 `LangVersion`。指令碼引擎支援的語法取決於其隨附的 Roslyn 編譯器。

- [擴充成員](ZH-TW-CSharp-14-Examples#extension-members)
- [使用 ?. 的條件式指派](ZH-TW-CSharp-14-Examples#conditional-assignment)
- [開放式泛型的 nameof](ZH-TW-CSharp-14-Examples#nameof-generics)
- [ReadOnlySpan 的型別推斷](ZH-TW-CSharp-14-Examples#span-inference)
- [Lambda 參數修飾元](ZH-TW-CSharp-14-Examples#lambda-parameters)
- [由 field 支援的屬性](ZH-TW-CSharp-14-Examples#field-backed-properties)
- [部分建構函式和事件](ZH-TW-CSharp-14-Examples#partial-members)
- [自訂複合指派](ZH-TW-CSharp-14-Examples#compound-operators)
- [以檔案為基礎的 SDK 應用程式](ZH-TW-CSharp-14-Examples#file-based)

<a id="extension-members"></a>

## 擴充成員

`extension` 區塊可將計算屬性或方法加到既有型別。此範例需要非空的陣列。若要修改型別的實際狀態，請使用它自己的 API。 [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#extension-members)

### 精簡範例

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(3.Twice);

public static class NumberExtensions
{
    extension(int value)
    {
        public int Twice => value * 2;
    }
}
```

輸出

```text
6
```

### 完整範例

```csharp
// PROJECT-EXAMPLE
using System;

Console.WriteLine(new[] { 4, 8, 12 }.Middle);

public static class Measurements
{
    extension(int[] values)
    {
        public int Middle => values[values.Length / 2];
    }
}
```

輸出

```text
8
```

<a id="conditional-assignment"></a>

## 使用 ?. 的條件式指派

可用於接收者不一定存在的情況。如果接收者為 `null`，就略過右側運算。若接收者不存在時需要執行動作或顯示訊息，請使用明確的檢查。 [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#null-conditional-assignment)

### 精簡範例

```csharp
// PROJECT-EXAMPLE
Counter? counter = null;
counter?.Value = 9;
System.Console.WriteLine(counter?.Value ?? 0);

sealed class Counter
{
    public int Value { get; set; }
}
```

輸出

```text
0
```

### 完整範例

```csharp
// PROJECT-EXAMPLE
using System;

Counter? absent = null;
var present = new Counter();
int reads = 0;

absent?.Count = ++reads;
present?.Count += ++reads;
Console.WriteLine($"{reads}, {present?.Count}");

sealed class Counter
{
    public int Count { get; set; }
}
```

輸出

```text
1, 1
```

<a id="nameof-generics"></a>

## 開放式泛型的 nameof

若標籤要在重構時隨識別碼重新命名，可使用 `nameof`。具有兩個參數的開放式泛型會保留 `<,>` 中的兩個空白位置。 [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#unbound-generic-types-and-nameof)

### 精簡範例

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(nameof(System.Collections.Generic.List<>));
```

輸出

```text
List
```

### 完整範例

```csharp
// PROJECT-EXAMPLE
using System;
using System.Collections.Generic;

Console.WriteLine(nameof(Dictionary<,>));
```

輸出

```text
Dictionary
```

<a id="span-inference"></a>

## ReadOnlySpan 的型別推斷

使用 `ReadOnlySpan<T>` 的泛型方法可以接收陣列而不複製。編譯器會從 `int[]` 推斷 `T`。該方法會讀取第一個元素，因此須傳入非空資料。 [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#implicit-span-conversions)

### 精簡範例

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(First(new[] { 1 }));

static T First<T>(System.ReadOnlySpan<T> values) => values[0];
```

輸出

```text
1
```

### 完整範例

```csharp
// PROJECT-EXAMPLE
using System;

int[] offsets = [3, 7, 11];
Console.WriteLine(First(offsets));

static T First<T>(ReadOnlySpan<T> values) => values[0];
```

輸出

```text
3
```

<a id="lambda-parameters"></a>

## Lambda 參數修飾元

委派提供參數型別。`out` 清楚顯示 Lambda 會寫入參數。如果無法從內容推斷委派型別，請明確宣告。 [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#simple-lambda-parameters-with-modifiers)

### 精簡範例

```csharp
// PROJECT-EXAMPLE
Read read = (out value) => value = 5;
read(out int number);
System.Console.WriteLine(number);

delegate void Read(out int value);
```

輸出

```text
5
```

### 完整範例

```csharp
// PROJECT-EXAMPLE
using System;

Measure readWidth = (text, out width) =>
{
    width = text.Length;
    return width > 0;
};
if (readWidth("oak", out int width))
    Console.WriteLine(width);

delegate bool Measure(string text, out int width);
```

輸出

```text
3
```

<a id="field-backed-properties"></a>

## 由 field 支援的屬性

若只需在 setter 中做簡單檢查或正規化，可用 `field`。儲存欄位由編譯器建立。多個值之間有關聯的規則，往往用明確欄位比較清楚。 [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#the-field-keyword)

### 精簡範例

```csharp
// PROJECT-EXAMPLE
var counter = new Counter { Count = -2 };
System.Console.WriteLine(counter.Count);

sealed class Counter
{
    public int Count
    {
        get;
        set => field = System.Math.Max(0, value);
    }
}
```

輸出

```text
0
```

### 完整範例

```csharp
// PROJECT-EXAMPLE
using System;

var download = new Download { Progress = 140 };
Console.WriteLine(download.Progress);

sealed class Download
{
    public int Progress
    {
        get;
        set => field = Math.Clamp(value, 0, 100);
    }
}
```

輸出

```text
100
```

<a id="partial-members"></a>

## 部分建構函式和事件

若型別分成多部分，例如有程式碼產生器參與，可分開宣告與實作。事件實作會定義 `add` 和 `remove`。小型型別通常用一般成員較簡單。 [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#more-partial-members)

### 精簡範例

```csharp
// PROJECT-EXAMPLE
_ = new Signal();

sealed partial class Signal
{
    public partial Signal();
}

sealed partial class Signal
{
    public partial Signal() => System.Console.WriteLine(1);
}
```

輸出

```text
1
```

### 完整範例

```csharp
// PROJECT-EXAMPLE
using System;

var meter = new Meter(7);
meter.Changed += () => Console.WriteLine(meter.Step);
meter.Raise();

sealed partial class Meter
{
    public partial Meter(int step);
    public partial event Action Changed;
    public int Step { get; }
}

sealed partial class Meter
{
    private Action? listeners;

    public partial Meter(int step) => Step = step;

    public partial event Action Changed
    {
        add => listeners += value;
        remove => listeners -= value;
    }

    public void Raise() => listeners?.Invoke();
}
```

輸出

```text
7
```

<a id="compound-operators"></a>

## 自訂複合指派

執行個體 `+=` 適用於特意改變狀態的累加器。若效果不明顯，請用具名稱的方法。運算子的行為應易於預測。 [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#user-defined-compound-assignment)

### 精簡範例

```csharp
// PROJECT-EXAMPLE
var sum = new Total();
sum += 2;
System.Console.WriteLine(sum.Value);

sealed class Total
{
    public int Value { get; private set; }
    public void operator +=(int number) => Value += number;
}
```

輸出

```text
2
```

### 完整範例

```csharp
// PROJECT-EXAMPLE
using System;

var total = new WorkingTotal();
total += 8;
Console.WriteLine(total.Value);

sealed class WorkingTotal
{
    public int Value { get; private set; }
    public void operator +=(int value) => Value += value;
}
```

輸出

```text
8
```

<a id="file-based"></a>

## 以檔案為基礎的 SDK 應用程式

這種格式適合小型主控台工具。將區塊另存為 `Example.cs` 並執行 `dotnet run --file Example.cs -- 12`。`#:property` 用來設定 SDK 建置。遊戲指令碼由引擎透過獨立的 `.csx` 流程執行。 [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/tutorials/file-based-programs)

### 精簡範例

```csharp
#:property PublishAot=false
// PROJECT-EXAMPLE
System.Console.WriteLine(4);
```

輸出

```text
4
```

### 完整範例

```csharp
#:property LangVersion=14.0
#:property PublishAot=false
// PROJECT-EXAMPLE
using System;

int cells = args.Length == 1 && int.TryParse(args[0], out int n) ? n : 4;
Console.WriteLine($"Cells: {cells}");
```

輸出

```text
Cells: 12
```
