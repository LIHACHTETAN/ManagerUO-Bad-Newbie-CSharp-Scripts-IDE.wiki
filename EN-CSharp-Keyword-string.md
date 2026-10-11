[Українська](CSharp-Keyword-string) · [Русский](RU-CSharp-Keyword-string) · [English](EN-CSharp-Keyword-string) · [Deutsch](DE-CSharp-Keyword-string) · [Français](FR-CSharp-Keyword-string) · [Italiano](IT-CSharp-Keyword-string) · [Español](ES-CSharp-Keyword-string) · [繁體中文](ZH-TW-CSharp-Keyword-string) · [日本語](JA-CSharp-Keyword-string) · [한국어](KO-CSharp-Keyword-string)

# C#: `string`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Invariable sequence of code elements UTF-16. String operations return new strings.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string name = "Player";
System.Console.WriteLine($"Hello, {name}!");
```

Result:

```text
Hello, Player!
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
string message = "Ready";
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
        string name = "Player";
        string message = $"Hello, {name}!";
        Console.WriteLine(message);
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
        string text = " ore, wood, food ";
        string[] parts = text.Split(',', StringSplitOptions.TrimEntries);
        Console.WriteLine(string.Join(" | ", parts));
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/reference-types).
