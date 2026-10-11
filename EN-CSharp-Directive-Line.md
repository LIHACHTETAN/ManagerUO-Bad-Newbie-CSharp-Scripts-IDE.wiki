[Українська](CSharp-Directive-Line) · [Русский](RU-CSharp-Directive-Line) · [English](EN-CSharp-Directive-Line) · [Deutsch](DE-CSharp-Directive-Line) · [Français](FR-CSharp-Directive-Line) · [Italiano](IT-CSharp-Directive-Line) · [Español](ES-CSharp-Directive-Line) · [繁體中文](ZH-TW-CSharp-Directive-Line) · [日本語](JA-CSharp-Directive-Line) · [한국어](KO-CSharp-Directive-Line)

# Display of initial positions

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Changes the line number and file name in the diagnostics or hides the section from the debugger. Does not change the actions being performed.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#line 100 "Original.cs"
System.Console.WriteLine("Mapped");
#line default
```

Result:

```text
Mapped
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
#line number "file" / #line hidden / #line default
```

## Example 1

```csharp
#line 100 "Original.cs"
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
        Console.WriteLine("Mapped");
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
        #line hidden
        int value = 3;
        #line default
        Console.WriteLine(value);
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
