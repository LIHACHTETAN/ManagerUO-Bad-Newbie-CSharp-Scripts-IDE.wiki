[Українська](CSharp-Keyword-for) · [Русский](RU-CSharp-Keyword-for) · [English](EN-CSharp-Keyword-for) · [Deutsch](DE-CSharp-Keyword-for) · [Français](FR-CSharp-Keyword-for) · [Italiano](IT-CSharp-Keyword-for) · [Español](ES-CSharp-Keyword-for) · [繁體中文](ZH-TW-CSharp-Keyword-for) · [日本語](JA-CSharp-Keyword-for) · [한국어](KO-CSharp-Keyword-for)

# C#: `for`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

A loop with an initial action, a condition, and an action after each iteration.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
for (int i = 0; i < 3; i++)
    System.Console.WriteLine(i);
```

Result:

```text
0
1
2
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
for (int i = 0; i < count; i++) { ... }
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
        for (int i = 0; i < 3; i++) Console.WriteLine(i);
    }
}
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
        int[] values = [4, 8, 12];
        for (int i = values.Length - 1; i >= 0; i--) Console.WriteLine(values[i]);
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements#the-for-statement).
