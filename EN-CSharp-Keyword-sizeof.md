[Українська](CSharp-Keyword-sizeof) · [Русский](RU-CSharp-Keyword-sizeof) · [English](EN-CSharp-Keyword-sizeof) · [Deutsch](DE-CSharp-Keyword-sizeof) · [Français](FR-CSharp-Keyword-sizeof) · [Italiano](IT-CSharp-Keyword-sizeof) · [Español](ES-CSharp-Keyword-sizeof) · [繁體中文](ZH-TW-CSharp-Keyword-sizeof) · [日本語](JA-CSharp-Keyword-sizeof) · [한국어](KO-CSharp-Keyword-sizeof)

# C#: `sizeof`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Returns the size of the unmanaged type in bytes. No unsafe context is required for certain primitives.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(sizeof(int));
```

Result:

```text
4
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
sizeof(Type)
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
        int[] values = [2, 4, 6];
        unsafe { fixed (int* pointer = values) { pointer[1] = 9; Console.WriteLine(*(pointer + 1)); Console.WriteLine(sizeof(long)); } }
        Console.WriteLine(values[1]);
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/sizeof).
