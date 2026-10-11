[Українська](CSharp-Keyword-yield) · [Русский](RU-CSharp-Keyword-yield) · [English](EN-CSharp-Keyword-yield) · [Deutsch](DE-CSharp-Keyword-yield) · [Français](FR-CSharp-Keyword-yield) · [Italiano](IT-CSharp-Keyword-yield) · [Español](ES-CSharp-Keyword-yield) · [繁體中文](ZH-TW-CSharp-Keyword-yield) · [日本語](JA-CSharp-Keyword-yield) · [한국어](KO-CSharp-Keyword-yield)

# C#: `yield`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Creates an iterator method: yield return issues the next element; yield break ends the sequence. The code is executed while iterating.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Collections.Generic.IEnumerable<int> Numbers()
{
    yield return 1;
    yield return 2;
}
foreach (int value in Numbers()) System.Console.WriteLine(value);
```

Result:

```text
1
2
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
yield return expression; / yield break;
```

## Example 1: simple form

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        foreach (int value in Sequences.Count(3)) Console.WriteLine(value);
    }
}
public static class Sequences { public static IEnumerable<int> Count(int count) { for (int i = 0; i < count; i++) yield return i; yield break; } }
```

## Example 2: another practical form

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        await foreach (int value in Sequences.CountAsync(3)) Console.WriteLine(value);
    }
}
public static class Sequences { public static async IAsyncEnumerable<int> CountAsync(int count) { for (int i = 0; i < count; i++) { await Task.Delay(1); yield return i; } } }
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/yield).
