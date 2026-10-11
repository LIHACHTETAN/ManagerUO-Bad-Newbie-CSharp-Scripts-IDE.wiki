[Українська](CSharp-Keyword-goto) · [Русский](RU-CSharp-Keyword-goto) · [English](EN-CSharp-Keyword-goto) · [Deutsch](DE-CSharp-Keyword-goto) · [Français](FR-CSharp-Keyword-goto) · [Italiano](IT-CSharp-Keyword-goto) · [Español](ES-CSharp-Keyword-goto) · [繁體中文](ZH-TW-CSharp-Keyword-goto) · [日本語](JA-CSharp-Keyword-goto) · [한국어](KO-CSharp-Keyword-goto)

# C#: `goto`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Jumps to the label, case, or default in the available area. Use carefully: arbitrary transitions make reading difficult.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
goto finished;
finished:
System.Console.WriteLine("Done");
```

Result:

```text
Done
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
goto label; / goto case value; / goto default;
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
        int attempt = 0;
        retry:
        attempt++;
        Console.WriteLine(attempt);
        if (attempt < 3) goto retry;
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
        int state = 1;
        switch (state) { case 1: Console.WriteLine("Prepare"); goto case 2; case 2: Console.WriteLine("Execute"); break; default: Console.WriteLine("Stop"); break; }
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/jump-statements#the-goto-statement).
