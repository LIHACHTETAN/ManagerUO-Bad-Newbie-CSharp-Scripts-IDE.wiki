[Українська](CSharp-Operator-Index-Range) · [Русский](RU-CSharp-Operator-Index-Range) · [English](EN-CSharp-Operator-Index-Range) · [Deutsch](DE-CSharp-Operator-Index-Range) · [Français](FR-CSharp-Operator-Index-Range) · [Italiano](IT-CSharp-Operator-Index-Range) · [Español](ES-CSharp-Operator-Index-Range) · [繁體中文](ZH-TW-CSharp-Operator-Index-Range) · [日本語](JA-CSharp-Operator-Index-Range) · [한국어](KO-CSharp-Operator-Index-Range)

# End indices and ranges

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

^1 denotes the last element. The range excludes the right border; .. unbounded means the entire supported object.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int[] values = [10, 20, 30];
System.Console.WriteLine(values[^1]);
System.Console.WriteLine(string.Join(",", values[..2]));
```

Result:

```text
30
10,20
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
items[^1] / items[start..end]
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
        int[] values = [10, 20, 30, 40];
        Console.WriteLine(values[^1]);
        Console.WriteLine(string.Join(",", values[1..3]));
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
        string name = "archer";
        Console.WriteLine(name[..3]);
        Console.WriteLine(name[^2..]);
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/member-access-operators#range-operator-).
