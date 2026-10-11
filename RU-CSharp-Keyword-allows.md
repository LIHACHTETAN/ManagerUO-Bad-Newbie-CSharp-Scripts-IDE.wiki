[Українська](CSharp-Keyword-allows) · [Русский](RU-CSharp-Keyword-allows) · [English](EN-CSharp-Keyword-allows) · [Deutsch](DE-CSharp-Keyword-allows) · [Français](FR-CSharp-Keyword-allows) · [Italiano](IT-CSharp-Keyword-allows) · [Español](ES-CSharp-Keyword-allows) · [繁體中文](ZH-TW-CSharp-Keyword-allows) · [日本語](JA-CSharp-Keyword-allows) · [한국어](KO-CSharp-Keyword-allows)

# C#: `allows`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Антиограничение allows ref struct позволяет передавать ref struct как аргумент обобщенного типа или метода. Оно не требует, чтобы каждый довод был ref struct. Код с таким T должен соблюдать правила безопасности ссылок и не может выполнять boxing. Антиограничения пишут после других ограничений.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
void Ignore<T>(T value) where T : allows ref struct { }
System.Span<int> values = stackalloc int[2];
Ignore(values);
System.Console.WriteLine(values.Length);
```

Результат:

```text
2
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
static int Measure<T>(T value) where T : IMeasured, allows ref struct;
static void Reset<T>(scoped ref T value) where T : allows ref struct;
```

## Интерфейсный контракт для ref struct без boxing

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

Результат:

```text
3
```

## Одна функция сброса для Span и обычного числа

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

Результат:

```text
Span length: 0; counter: 0
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/where-generic-type-constraint).
