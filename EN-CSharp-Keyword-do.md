[Українська](CSharp-Keyword-do) · [Русский](RU-CSharp-Keyword-do) · [English](EN-CSharp-Keyword-do) · [Deutsch](DE-CSharp-Keyword-do) · [Français](FR-CSharp-Keyword-do) · [Italiano](IT-CSharp-Keyword-do) · [Español](ES-CSharp-Keyword-do) · [繁體中文](ZH-TW-CSharp-Keyword-do) · [日本語](JA-CSharp-Keyword-do) · [한국어](KO-CSharp-Keyword-do)

# C#: `do`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Executes the body of the loop before the condition is checked, so at least once.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 5;
do { System.Console.WriteLine(count); } while (count < 0);
```

Result:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
do { ... } while (condition);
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
        int count = 0;
        do { Console.WriteLine(count++); } while (count < 3);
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
        int value = 20;
        do { value /= 2; Console.WriteLine(value); } while (value > 3);
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements#the-do-statement).
