[Українська](CSharp-Keyword-allows) · [Русский](RU-CSharp-Keyword-allows) · [English](EN-CSharp-Keyword-allows) · [Deutsch](DE-CSharp-Keyword-allows) · [Français](FR-CSharp-Keyword-allows) · [Italiano](IT-CSharp-Keyword-allows) · [Español](ES-CSharp-Keyword-allows) · [繁體中文](ZH-TW-CSharp-Keyword-allows) · [日本語](JA-CSharp-Keyword-allows) · [한국어](KO-CSharp-Keyword-allows)

# C#: `allows`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

允許引用結構反限制允許您將引用結構作為參數傳遞給泛型類型或方法。它不要求每個參數都是 ref 結構。具有這樣的T的程式碼必須遵循連結安全規則並且不能進行裝箱。反限制寫在其他限制之後。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
void Ignore<T>(T value) where T : allows ref struct { }
System.Span<int> values = stackalloc int[2];
Ignore(values);
System.Console.WriteLine(values.Length);
```

結果:

```text
2
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
static int Measure<T>(T value) where T : IMeasured, allows ref struct;
static void Reset<T>(scoped ref T value) where T : allows ref struct;
```

## 沒有裝箱的 ref 結構的介面契約

```csharp
using System;

public interface IMeasured { int Length { get; } }
public readonly ref struct NumberView : IMeasured
{
    private readonly ReadOnlySpan<int> values;
    public NumberView(ReadOnlySpan<int> values) => this.values = values;
    public int Length => values.Length;
}
internal static class Program
{
    public static void Main()
    {
        ReadOnlySpan<int> values = stackalloc int[] { 4, 8, 15 };
        var view = new NumberView(values);
        Console.WriteLine(Measure(view));
    }
    private static int Measure<T>(T value) where T : IMeasured, allows ref struct
        => value.Length;
}
```

結果：

```text
3
```

## Span和常規號碼具有一次清零功能

```csharp
using System;

internal static class Program
{
    public static void Main()
    {
        Span<int> scratch = stackalloc int[] { 1, 2, 3 };
        int counter = 7;
        Reset(ref scratch);
        Reset(ref counter);
        Console.WriteLine($"Span length: {scratch.Length}; counter: {counter}");
    }
    private static void Reset<T>(scoped ref T value) where T : allows ref struct
        => value = default!;
}
```

結果：

```text
Span length: 0; counter: 0
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/where-generic-type-constraint)。
