[Українська](CSharp-Operator-Conditional) · [Русский](RU-CSharp-Operator-Conditional) · [English](EN-CSharp-Operator-Conditional) · [Deutsch](DE-CSharp-Operator-Conditional) · [Français](FR-CSharp-Operator-Conditional) · [Italiano](IT-CSharp-Operator-Conditional) · [Español](ES-CSharp-Operator-Conditional) · [繁體中文](ZH-TW-CSharp-Operator-Conditional) · [日本語](JA-CSharp-Operator-Conditional) · [한국어](KO-CSharp-Operator-Conditional)

# Conditional expression

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Computes only one of the two branches under the bool condition and returns its result. Also supports conditional ref.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int health = 30;
string label = health < 50 ? "Low" : "Ready";
System.Console.WriteLine(label);
```

Result:

```text
Low
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
condition ? whenTrue : whenFalse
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
        int health = 35;
        string action = health < 50 ? "Heal" : "Ready";
        Console.WriteLine(action);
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
        int left = 2, right = 5;
        ref int selected = ref (left > right ? ref left : ref right);
        selected++;
        Console.WriteLine($"{left}:{right}");
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/conditional-operator).
