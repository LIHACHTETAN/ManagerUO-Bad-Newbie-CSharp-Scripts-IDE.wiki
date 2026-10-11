[Українська](CSharp-Keyword-stackalloc) · [Русский](RU-CSharp-Keyword-stackalloc) · [English](EN-CSharp-Keyword-stackalloc) · [Deutsch](DE-CSharp-Keyword-stackalloc) · [Français](FR-CSharp-Keyword-stackalloc) · [Italiano](IT-CSharp-Keyword-stackalloc) · [Español](ES-CSharp-Keyword-stackalloc) · [繁體中文](ZH-TW-CSharp-Keyword-stackalloc) · [日本語](JA-CSharp-Keyword-stackalloc) · [한국어](KO-CSharp-Keyword-stackalloc)

# C#: `stackalloc`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Allocates a buffer on the stack of the current call; allows pointer or span form. The buffer size must be limited.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Span<int> values = stackalloc int[] { 2, 3 };
System.Console.WriteLine(values[0] + values[1]);
```

Result:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
Span<int> values = stackalloc int[3];
```

In .csproj, set <AllowUnsafeBlocks>true</AllowUnsafeBlocks>. For managed data, it's usually easier to work through Span<T> without raw pointers.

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
        unsafe { int* values = stackalloc int[2]; values[0] = 3; values[1] = 7; Console.WriteLine(values[0] + values[1]); Console.WriteLine(sizeof(int)); }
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
        Span<int> values = stackalloc int[3];
        values[0] = 2; values[1] = 4; values[2] = 8;
        int sum = 0; foreach (int value in values) sum += value;
        Console.WriteLine(sum);
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/stackalloc).
