[Українська](CSharp-Keyword-scoped) · [Русский](RU-CSharp-Keyword-scoped) · [English](EN-CSharp-Keyword-scoped) · [Deutsch](DE-CSharp-Keyword-scoped) · [Français](FR-CSharp-Keyword-scoped) · [Italiano](IT-CSharp-Keyword-scoped) · [Español](ES-CSharp-Keyword-scoped) · [繁體中文](ZH-TW-CSharp-Keyword-scoped) · [日本語](JA-CSharp-Keyword-scoped) · [한국어](KO-CSharp-Keyword-scoped)

# C#: `scoped`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

scoped limits the valid lifetime of a reference or ref-like parameter value. The compiler will not allow such a reference to be returned in a way that exceeds the set lifetime. The modifier does not make the data immutable: the scoped ref allows changing the value of the caller.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
void Add(scoped ref int value) { value += 2; }
int count = 3;
Add(ref count);
System.Console.WriteLine(count);
```

Result:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
static int Sum(scoped ReadOnlySpan<int> values);
static void Add(scoped ref int value, int amount);
```

## Reading data from stackalloc in the scoped parameter

```csharp
using System;

internal static class Program
{
    public static void Main()
    {
        ReadOnlySpan<int> readings = stackalloc int[] { 3, 5, 7 };
        Console.WriteLine(Sum(readings));
    }
    private static int Sum(scoped ReadOnlySpan<int> values)
    {
        int total = 0;
        foreach (int value in values) total += value;
        return total;
    }
}
```

Result:

```text
15
```

## Changing a number via a scoped ref without returning a reference

```csharp
using System;

internal static class Program
{
    public static void Main()
    {
        int points = 10;
        Add(ref points, 4);
        Add(ref points, 6);
        Console.WriteLine(points);
    }
    private static void Add(scoped ref int value, int amount)
    {
        value += amount;
    }
}
```

Result:

```text
20
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/declarations#scoped-ref).
