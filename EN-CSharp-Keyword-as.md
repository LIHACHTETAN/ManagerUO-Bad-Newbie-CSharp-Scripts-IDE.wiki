[Українська](CSharp-Keyword-as) · [Русский](RU-CSharp-Keyword-as) · [English](EN-CSharp-Keyword-as) · [Deutsch](DE-CSharp-Keyword-as) · [Français](FR-CSharp-Keyword-as) · [Italiano](IT-CSharp-Keyword-as) · [Español](ES-CSharp-Keyword-as) · [繁體中文](ZH-TW-CSharp-Keyword-as) · [日本語](JA-CSharp-Keyword-as) · [한국어](KO-CSharp-Keyword-as)

# C#: `as`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Attempts to convert a reference or nullable value; returns null if the conversion does not fit.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
object value = "ore";
string? text = value as string;
System.Console.WriteLine(text ?? "Missing");
```

Result:

```text
ore
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
value as Type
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
        object value = "ore";
        string? text = value as string;
        Console.WriteLine(text ?? "Missing");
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
        object value = 12;
        int? number = value as int?;
        Console.WriteLine(number.GetValueOrDefault());
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/type-testing-and-cast#the-as-operator).
