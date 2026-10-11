[Українська](CSharp-Operator-Member-Access) · [Русский](RU-CSharp-Operator-Member-Access) · [English](EN-CSharp-Operator-Member-Access) · [Deutsch](DE-CSharp-Operator-Member-Access) · [Français](FR-CSharp-Operator-Member-Access) · [Italiano](IT-CSharp-Operator-Member-Access) · [Español](ES-CSharp-Operator-Member-Access) · [繁體中文](ZH-TW-CSharp-Operator-Member-Access) · [日本語](JA-CSharp-Operator-Member-Access) · [한국어](KO-CSharp-Operator-Member-Access)

# Members, calling and indexing

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

A dot selects a member, () calls a callable, [] reads an element or an indexer. ?. and ?[] terminate access at null.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = null;
System.Console.WriteLine(name?.Length ?? 0);
```

Result:

```text
0
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
value.Member / method(args) / items[index] / value?.Member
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
        string text = "ore";
        Console.WriteLine(text.ToUpperInvariant());
        Console.WriteLine(text[1]);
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
        string[]? names = null;
        Console.WriteLine(names?[0] ?? "Missing");
        string? text = "wood";
        Console.WriteLine(text?.Length);
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/member-access-operators).
