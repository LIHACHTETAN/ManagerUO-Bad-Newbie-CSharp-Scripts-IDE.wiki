[Українська](CSharp-Keyword-extern) · [Русский](RU-CSharp-Keyword-extern) · [English](EN-CSharp-Keyword-extern) · [Deutsch](DE-CSharp-Keyword-extern) · [Français](FR-CSharp-Keyword-extern) · [Italiano](IT-CSharp-Keyword-extern) · [Español](ES-CSharp-Keyword-extern) · [繁體中文](ZH-TW-CSharp-Keyword-extern) · [日本語](JA-CSharp-Keyword-extern) · [한국어](KO-CSharp-Keyword-extern)

# C#: `extern`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Declares a member implemented outside the C# code; typical for native interop via DllImport. extern alias specifies an external assembly alias.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
class NativeMethods
{
    [System.Runtime.InteropServices.DllImport("kernel32.dll")]
    public static extern uint GetCurrentProcessId();
}
```

Declaration only: this code compiles as a library; call it from Main to run it.

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
[DllImport(...)] public static extern ReturnType Method(...);
```

These two native examples are for Windows. Library name, ABI and feature availability are platform dependent; the compilation itself does not check for their presence.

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
        Console.WriteLine(Native.GetCurrentProcessId());
    }
}
public static class Native { [DllImport("kernel32.dll")] public static extern uint GetCurrentProcessId(); }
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
        Console.WriteLine(Native.GetTickCount64());
    }
}
public static class Native { [DllImport("kernel32.dll")] public static extern ulong GetTickCount64(); }
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/extern).
