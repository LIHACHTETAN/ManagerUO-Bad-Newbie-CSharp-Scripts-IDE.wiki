[Українська](CSharp-Keyword-continue) · [Русский](RU-CSharp-Keyword-continue) · [English](EN-CSharp-Keyword-continue) · [Deutsch](DE-CSharp-Keyword-continue) · [Français](FR-CSharp-Keyword-continue) · [Italiano](IT-CSharp-Keyword-continue) · [Español](ES-CSharp-Keyword-continue) · [繁體中文](ZH-TW-CSharp-Keyword-continue) · [日本語](JA-CSharp-Keyword-continue) · [한국어](KO-CSharp-Keyword-continue)

# C#: `continue`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Skips the rest of the current iteration and goes to the next one.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
for (int i = 0; i < 3; i++)
{
    if (i == 1) continue;
    System.Console.WriteLine(i);
}
```

Result:

```text
0
2
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
continue;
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
        for (int i = 0; i < 6; i++) { if (i % 2 == 0) continue; Console.WriteLine(i); }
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
        foreach (string name in new[] { "", "ore", " " }) { if (string.IsNullOrWhiteSpace(name)) continue; Console.WriteLine(name); }
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/jump-statements#the-continue-statement).
