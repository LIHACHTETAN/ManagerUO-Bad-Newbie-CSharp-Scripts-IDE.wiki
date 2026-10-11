[Українська](CSharp-Operator-Lambda) · [Русский](RU-CSharp-Operator-Lambda) · [English](EN-CSharp-Operator-Lambda) · [Deutsch](DE-CSharp-Operator-Lambda) · [Français](FR-CSharp-Operator-Lambda) · [Italiano](IT-CSharp-Operator-Lambda) · [Español](ES-CSharp-Operator-Lambda) · [繁體中文](ZH-TW-CSharp-Operator-Lambda) · [日本語](JA-CSharp-Operator-Lambda) · [한국어](KO-CSharp-Operator-Lambda)

# Lambda expressions and body expressions

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

`=>` introduces an expression lambda or the body of an expression-bodied member. Parameter and result types can be inferred from the context when appropriate.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Func<int, int> twice = value => value * 2;
System.Console.WriteLine(twice(4));
```

Result:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
value => expression / (left, right) => { ... }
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
        Func<int, int> square = value => value * value;
        Console.WriteLine(square(4));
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
        int offset = 3;
        Func<int, int> adjusted = value => { int result = value + offset; return result; };
        Console.WriteLine(adjusted(5));
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions).
