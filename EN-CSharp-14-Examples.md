[Українська](CSharp-14-Examples) · [Русский](RU-CSharp-14-Examples) · [English](EN-CSharp-14-Examples) · [Deutsch](DE-CSharp-14-Examples) · [Français](FR-CSharp-14-Examples) · [Italiano](IT-CSharp-14-Examples) · [Español](ES-CSharp-14-Examples) · [繁體中文](ZH-TW-CSharp-14-Examples) · [日本語](JA-CSharp-14-Examples) · [한국어](KO-CSharp-14-Examples)

# C# 14 by example

[Practical guide](EN-CSharp-Language-Manual) · [Practical guide](EN-CSharp-Practical-Guide) · [Game API](EN-Runtime-API-Alphabetical-Index)

These examples target C# 14 with .NET 10. Save each block as its own .cs file. In SDK projects, set LangVersion when you need the build to keep using a specific language version after SDK updates. The scripting engine’s bundled Roslyn compiler determines its available syntax.

- [Extension members](EN-CSharp-14-Examples#extension-members)
- [Assignment through ?.](EN-CSharp-14-Examples#conditional-assignment)
- [nameof with an open generic type](EN-CSharp-14-Examples#nameof-generics)
- [Type inference with ReadOnlySpan](EN-CSharp-14-Examples#span-inference)
- [Lambda parameter modifiers](EN-CSharp-14-Examples#lambda-parameters)
- [Properties backed by field](EN-CSharp-14-Examples#field-backed-properties)
- [Partial constructors and events](EN-CSharp-14-Examples#partial-members)
- [User-defined compound assignment](EN-CSharp-14-Examples#compound-operators)
- [SDK file-based apps](EN-CSharp-14-Examples#file-based)

<a id="extension-members"></a>

## Extension members

An `extension` block can add a calculated property or methods to a type you do not control. Use the array example with a nonempty array. Use the type’s own API to change its actual state. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#extension-members)

### Short example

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

Output

```text
6
```

### Worked example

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

Output

```text
8
```

<a id="conditional-assignment"></a>

## Assignment through ?.

Use this for an optional receiver. If it is `null`, the right side is skipped. Use an explicit check when a missing object calls for an action or a message. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#null-conditional-assignment)

### Short example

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

Output

```text
0
```

### Worked example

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

Output

```text
1, 1
```

<a id="nameof-generics"></a>

## nameof with an open generic type

Use `nameof` for labels that should follow identifiers during refactoring. Leave both arguments blank as `<,>` when referring to an open type with two parameters. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#unbound-generic-types-and-nameof)

### Short example

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(nameof(System.Collections.Generic.List<>));
```

Output

```text
List
```

### Worked example

```csharp
// PROJECT-EXAMPLE
using System;
using System.Collections.Generic;

Console.WriteLine(nameof(Dictionary<,>));
```

Output

```text
Dictionary
```

<a id="span-inference"></a>

## Type inference with ReadOnlySpan

A generic method taking `ReadOnlySpan<T>` can accept an array without a copy. The example infers `T` from `int[]`. Pass nonempty data because the method reads the first element. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#implicit-span-conversions)

### Short example

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(First(new[] { 1 }));

static T First<T>(System.ReadOnlySpan<T> values) => values[0];
```

Output

```text
1
```

### Worked example

```csharp
// PROJECT-EXAMPLE
using System;

int[] offsets = [3, 7, 11];
Console.WriteLine(First(offsets));

static T First<T>(ReadOnlySpan<T> values) => values[0];
```

Output

```text
3
```

<a id="lambda-parameters"></a>

## Lambda parameter modifiers

The delegate supplies parameter types. The `out` modifier stays explicit, so readers see that the lambda sets a value. Declare the delegate type when the context cannot infer it. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#simple-lambda-parameters-with-modifiers)

### Short example

```csharp
// PROJECT-EXAMPLE
Read read = (out value) => value = 5;
read(out int number);
System.Console.WriteLine(number);

delegate void Read(out int value);
```

Output

```text
5
```

### Worked example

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

Output

```text
3
```

<a id="field-backed-properties"></a>

## Properties backed by field

Use `field` for a property with small validation or normalization in its setter. The compiler supplies the backing storage. An explicit field can be clearer for larger invariants involving multiple values. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#the-field-keyword)

### Short example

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

Output

```text
0
```

### Worked example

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

Output

```text
100
```

<a id="partial-members"></a>

## Partial constructors and events

Split declaration and implementation when a type spans files, for example in generated code. The event implementation defines both `add` and `remove`. Ordinary members are usually simpler for a small type. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#more-partial-members)

### Short example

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

Output

```text
1
```

### Worked example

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

Output

```text
7
```

<a id="compound-operators"></a>

## User-defined compound assignment

An instance `+=` can express an accumulator whose state is meant to change. Prefer a named method when an operation's effects are not obvious. Keep operator behavior predictable for callers. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#user-defined-compound-assignment)

### Short example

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

Output

```text
2
```

### Worked example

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

Output

```text
8
```

<a id="file-based"></a>

## SDK file-based apps

Use this format for a small console utility. Save as `Example.cs` and run `dotnet run --file Example.cs -- 12`. The `#:property` directive configures the SDK build. For game scripts, use the engine’s separate `.csx` workflow. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/tutorials/file-based-programs)

### Short example

```csharp
#:property PublishAot=false
// PROJECT-EXAMPLE
System.Console.WriteLine(4);
```

Output

```text
4
```

### Worked example

```csharp
#:property LangVersion=14.0
#:property PublishAot=false
// PROJECT-EXAMPLE
using System;

int cells = args.Length == 1 && int.TryParse(args[0], out int n) ? n : 4;
Console.WriteLine($"Cells: {cells}");
```

Output

```text
Cells: 12
```
