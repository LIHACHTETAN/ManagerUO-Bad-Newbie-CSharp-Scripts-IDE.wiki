[Українська](CSharp-Keyword-file) · [Русский](RU-CSharp-Keyword-file) · [English](EN-CSharp-Keyword-file) · [Deutsch](DE-CSharp-Keyword-file) · [Français](FR-CSharp-Keyword-file) · [Italiano](IT-CSharp-Keyword-file) · [Español](ES-CSharp-Keyword-file) · [繁體中文](ZH-TW-CSharp-Keyword-file) · [日本語](JA-CSharp-Keyword-file) · [한국어](KO-CSharp-Keyword-file)

# C#: `file`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Limits a type’s visibility to its source file. It modifies a top-level type, rather than a class member.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(Helper.Double(3));
file static class Helper { public static int Double(int x) => x * 2; }
```

Result:

```text
6
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
file class Helper { ... }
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
        Console.WriteLine(Helper.Double(3));
    }
}
file static class Helper { public static int Double(int value) => value * 2; }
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
        Token value = new(7);
        Console.WriteLine(value.Value);
    }
}
file readonly record struct Token(int Value);
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/file).
