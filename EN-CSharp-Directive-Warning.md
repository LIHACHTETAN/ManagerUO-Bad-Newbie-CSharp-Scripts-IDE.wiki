[Українська](CSharp-Directive-Warning) · [Русский](RU-CSharp-Directive-Warning) · [English](EN-CSharp-Directive-Warning) · [Deutsch](DE-CSharp-Directive-Warning) · [Français](FR-CSharp-Directive-Warning) · [Italiano](IT-CSharp-Directive-Warning) · [Español](ES-CSharp-Directive-Warning) · [繁體中文](ZH-TW-CSharp-Directive-Warning) · [日本語](JA-CSharp-Directive-Warning) · [한국어](KO-CSharp-Directive-Warning)

# Compiler message

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Adds an author-supplied compiler warning. Compilation continues unless warnings are treated as errors.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#warning Review this example
System.Console.WriteLine("Ready");
```

Result:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
#warning message
```

## Example 1

```csharp
#warning Review the sample configuration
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
        Console.WriteLine("Ready");
    }
}
```

## Example 2

```csharp
#define SAMPLE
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
        #if SAMPLE
        #warning Sample mode is active
        #endif
        Console.WriteLine("Mode selected");
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
