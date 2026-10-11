[Українська](CSharp-Keyword-checked) · [Русский](RU-CSharp-Keyword-checked) · [English](EN-CSharp-Keyword-checked) · [Deutsch](DE-CSharp-Keyword-checked) · [Français](FR-CSharp-Keyword-checked) · [Italiano](IT-CSharp-Keyword-checked) · [Español](ES-CSharp-Keyword-checked) · [繁體中文](ZH-TW-CSharp-Keyword-checked) · [日本語](JA-CSharp-Keyword-checked) · [한국어](KO-CSharp-Keyword-checked)

# C#: `checked`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Enables overflow checking for integer arithmetic and corresponding conversions in its lexical context.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int value = int.MaxValue;
try { System.Console.WriteLine(checked(value + 1)); }
catch (System.OverflowException) { System.Console.WriteLine("Overflow"); }
```

Result:

```text
Overflow
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
checked(expression) / checked { ... }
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
        int maximum = int.MaxValue;
        try { Console.WriteLine(checked(maximum + 1)); } catch (OverflowException) { Console.WriteLine("Overflow"); }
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
        int maximum = int.MaxValue;
        int wrapped = unchecked(maximum + 1);
        Console.WriteLine(wrapped);
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/checked-and-unchecked).
