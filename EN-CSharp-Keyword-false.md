[Українська](CSharp-Keyword-false) · [Русский](RU-CSharp-Keyword-false) · [English](EN-CSharp-Keyword-false) · [Deutsch](DE-CSharp-Keyword-false) · [Français](FR-CSharp-Keyword-false) · [Italiano](IT-CSharp-Keyword-false) · [Español](ES-CSharp-Keyword-false) · [繁體中文](ZH-TW-CSharp-Keyword-false) · [日本語](JA-CSharp-Keyword-false) · [한국어](KO-CSharp-Keyword-false)

# C#: `false`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

A literal with a false logical value.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
bool ready = true;
bool stopped = false;
System.Console.WriteLine(ready && !stopped);
```

Result:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
bool ready = true; bool stopped = false;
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
        bool ready = true; bool stopped = false;
        Console.WriteLine(ready && !stopped);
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
        bool[] flags = [true, false, true];
        int enabled = flags.Count(value => value == true);
        Console.WriteLine(enabled);
    }
}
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
        Flag value = new(true);
        if (value) Console.WriteLine("Enabled");
    }
}
public readonly record struct Flag(bool Enabled) { public static bool operator true(Flag value) => value.Enabled; public static bool operator false(Flag value) => !value.Enabled; }
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool).
