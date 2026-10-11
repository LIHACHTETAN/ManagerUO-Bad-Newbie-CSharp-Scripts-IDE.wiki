[Українська](CSharp-Keyword-const) · [Русский](RU-CSharp-Keyword-const) · [English](EN-CSharp-Keyword-const) · [Deutsch](DE-CSharp-Keyword-const) · [Français](FR-CSharp-Keyword-const) · [Italiano](IT-CSharp-Keyword-const) · [Español](ES-CSharp-Keyword-const) · [繁體中文](ZH-TW-CSharp-Keyword-const) · [日本語](JA-CSharp-Keyword-const) · [한국어](KO-CSharp-Keyword-const)

# C#: `const`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Declares a value known at compile time; after the announcement, it is not changed.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
const int Limit = 3;
System.Console.WriteLine(Limit);
```

Result:

```text
3
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
const int Limit = 5;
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
        const int Limit = 3;
        for (int i = 0; i < Limit; i++) Console.WriteLine(i);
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
        Console.WriteLine(Defaults.Prefix + Defaults.Maximum);
    }
}
public static class Defaults { public const string Prefix = "Limit="; public const int Maximum = 10; }
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/const).
