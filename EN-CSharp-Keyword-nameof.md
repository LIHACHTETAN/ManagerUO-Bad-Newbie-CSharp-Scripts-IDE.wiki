[Українська](CSharp-Keyword-nameof) · [Русский](RU-CSharp-Keyword-nameof) · [English](EN-CSharp-Keyword-nameof) · [Deutsch](DE-CSharp-Keyword-nameof) · [Français](FR-CSharp-Keyword-nameof) · [Italiano](IT-CSharp-Keyword-nameof) · [Español](ES-CSharp-Keyword-nameof) · [繁體中文](ZH-TW-CSharp-Keyword-nameof) · [日本語](JA-CSharp-Keyword-nameof) · [한국어](KO-CSharp-Keyword-nameof)

# C#: `nameof`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Creates a string with the name of the symbol at compile time; useful for reporting and checking arguments.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 3;
System.Console.WriteLine(nameof(count));
```

Result:

```text
count
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
nameof(symbol)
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
        int amount = 3;
        Console.WriteLine($"{nameof(amount)}={amount}");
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
        Console.WriteLine(nameof(Profile.Name));
    }
}
public class Profile { public string Name { get; set; } = ""; }
```

## Example 3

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
        Console.WriteLine(nameof(List<>));
        Console.WriteLine(nameof(Dictionary<,>));
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/nameof).
