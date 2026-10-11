[Українська](CSharp-Keyword-allows) · [Русский](RU-CSharp-Keyword-allows) · [English](EN-CSharp-Keyword-allows) · [Deutsch](DE-CSharp-Keyword-allows) · [Français](FR-CSharp-Keyword-allows) · [Italiano](IT-CSharp-Keyword-allows) · [Español](ES-CSharp-Keyword-allows) · [繁體中文](ZH-TW-CSharp-Keyword-allows) · [日本語](JA-CSharp-Keyword-allows) · [한국어](KO-CSharp-Keyword-allows)

# C#: `allows`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Mit der Antieinschränkung „allows ref struct“ können Sie eine ref struct als Argument an einen generischen Typ oder eine generische Methode übergeben. Es ist nicht erforderlich, dass jedes Argument eine Ref-Struktur ist. Code mit einem solchen T muss den Regeln der Linksicherheit folgen und kann kein Boxen durchführen. Anti-Einschränkungen werden nach anderen Einschränkungen geschrieben.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
void Ignore<T>(T value) where T : allows ref struct { }
System.Span<int> values = stackalloc int[2];
Ignore(values);
System.Console.WriteLine(values.Length);
```

Ergebnis:

```text
2
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
static int Measure<T>(T value) where T : IMeasured, allows ref struct;
static void Reset<T>(scoped ref T value) where T : allows ref struct;
```

## Schnittstellenvertrag für Ref-Struktur ohne Boxing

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

Ergebnis:

```text
3
```

## Eine Reset-Funktion für Span und reguläre Zahl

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

Ergebnis:

```text
Span length: 0; counter: 0
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/where-generic-type-constraint).
