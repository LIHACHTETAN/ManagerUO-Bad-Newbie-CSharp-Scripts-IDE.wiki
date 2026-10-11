[Українська](CSharp-Keyword-default) · [Русский](RU-CSharp-Keyword-default) · [English](EN-CSharp-Keyword-default) · [Deutsch](DE-CSharp-Keyword-default) · [Français](FR-CSharp-Keyword-default) · [Italiano](IT-CSharp-Keyword-default) · [Español](ES-CSharp-Keyword-default) · [繁體中文](ZH-TW-CSharp-Keyword-default) · [日本語](JA-CSharp-Keyword-default) · [한국어](KO-CSharp-Keyword-default)

# C#: `default`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

`default` produces the default value of a type or defines the fallback branch of `switch`. The `where T : default` constraint applies to a generic method override or explicit interface implementation; it does not declare an interface method body.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = default;
string? name = default;
System.Console.WriteLine($"{count}:{name is null}");
```

Result:

```text
0:True
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
default(T) / default / default:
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
        int count = default;
        string? name = default(string);
        Console.WriteLine($"{count}:{name is null}");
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
        int state = 9;
        switch (state) { case 1: Console.WriteLine("Known"); break; default: Console.WriteLine("Unknown"); break; }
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
        IReport report = new Report();
        Console.WriteLine(report.Text());
    }
}
public interface IReport { string Text() => "default implementation"; }
public class Report : IReport { }
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/default).
