[Українська](CSharp-Operator-Null-Coalescing) · [Русский](RU-CSharp-Operator-Null-Coalescing) · [English](EN-CSharp-Operator-Null-Coalescing) · [Deutsch](DE-CSharp-Operator-Null-Coalescing) · [Français](FR-CSharp-Operator-Null-Coalescing) · [Italiano](IT-CSharp-Operator-Null-Coalescing) · [Español](ES-CSharp-Operator-Null-Coalescing) · [繁體中文](ZH-TW-CSharp-Operator-Null-Coalescing) · [日本語](JA-CSharp-Operator-Null-Coalescing) · [한국어](KO-CSharp-Operator-Null-Coalescing)

# Value at null

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

?? selects a spare value only at null; ??= writes it only if the left part is still null.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = null;
name ??= "Player";
System.Console.WriteLine(name);
```

Result:

```text
Player
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
value ?? fallback / value ??= fallback
```

## Example 1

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
        string? name = null;
        Console.WriteLine(name ?? "Unknown");
        name ??= "Archer";
        Console.WriteLine(name);
    }
}
```

## Example 2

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
        List<int>? values = null;
        (values ??= []).Add(3);
        Console.WriteLine(values.Count);
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/null-coalescing-operator).
