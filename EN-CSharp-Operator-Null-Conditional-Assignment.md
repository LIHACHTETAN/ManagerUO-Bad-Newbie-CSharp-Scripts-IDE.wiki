[Українська](CSharp-Operator-Null-Conditional-Assignment) · [Русский](RU-CSharp-Operator-Null-Conditional-Assignment) · [English](EN-CSharp-Operator-Null-Conditional-Assignment) · [Deutsch](DE-CSharp-Operator-Null-Conditional-Assignment) · [Français](FR-CSharp-Operator-Null-Conditional-Assignment) · [Italiano](IT-CSharp-Operator-Null-Conditional-Assignment) · [Español](ES-CSharp-Operator-Null-Conditional-Assignment) · [繁體中文](ZH-TW-CSharp-Operator-Null-Conditional-Assignment) · [日本語](JA-CSharp-Operator-Null-Conditional-Assignment) · [한국어](KO-CSharp-Operator-Null-Conditional-Assignment)

# Assignment via null-conditional

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

In C# 14 null-conditional access can be the left part of the assignment. If receiver is null, the right part is not calculated.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int[]? values = null;
int calls = 0;
int Compute() { calls++; return 7; }
values?[0] = Compute();
System.Console.WriteLine(calls);
```

Result:

```text
0
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
receiver?.Property = value; / values?[index] = value;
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
        Profile? profile = new();
        profile?.Name = "Archer";
        Console.WriteLine(profile.Name);
    }
}
public class Profile { public string Name { get; set; } = ""; }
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
        int[]? values = null;
        int calls = 0;
        int Compute() { calls++; return 7; }
        values?[0] = Compute();
        Console.WriteLine(calls);
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/member-access-operators#null-conditional-assignment).
