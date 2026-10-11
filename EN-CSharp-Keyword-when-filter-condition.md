[Українська](CSharp-Keyword-when-filter-condition) · [Русский](RU-CSharp-Keyword-when-filter-condition) · [English](EN-CSharp-Keyword-when-filter-condition) · [Deutsch](DE-CSharp-Keyword-when-filter-condition) · [Français](FR-CSharp-Keyword-when-filter-condition) · [Italiano](IT-CSharp-Keyword-when-filter-condition) · [Español](ES-CSharp-Keyword-when-filter-condition) · [繁體中文](ZH-TW-CSharp-Keyword-when-filter-condition) · [日本語](JA-CSharp-Keyword-when-filter-condition) · [한국어](KO-CSharp-Keyword-when-filter-condition)

# C#: `when` is the filter condition

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Filters a catch exception or adds a condition to the pattern matching branch.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
try { throw new System.Exception("sample"); }
catch (System.Exception error) when (error.Message == "sample")
{
    System.Console.WriteLine("Matched");
}
```

Result:

```text
Matched
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
catch (Exception e) when (condition) / case pattern when condition:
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
        try { throw new ArgumentException("sample", "count"); }
        catch (ArgumentException error) when (error.ParamName == "count") { Console.WriteLine("Handled count"); }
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
        object value = 20;
        switch (value) { case int number when number > 10: Console.WriteLine("Large"); break; case int: Console.WriteLine("Small"); break; }
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/when).
