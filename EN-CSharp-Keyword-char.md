[Українська](CSharp-Keyword-char) · [Русский](RU-CSharp-Keyword-char) · [English](EN-CSharp-Keyword-char) · [Deutsch](DE-CSharp-Keyword-char) · [Français](FR-CSharp-Keyword-char) · [Italiano](IT-CSharp-Keyword-char) · [Español](ES-CSharp-Keyword-char) · [繁體中文](ZH-TW-CSharp-Keyword-char) · [日本語](JA-CSharp-Keyword-char) · [한국어](KO-CSharp-Keyword-char)

# C#: `char`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

One 16-bit code element UTF-16. The symbol is written in single quotes; one Unicode character can consist of several elements.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
char letter = 'A';
System.Console.WriteLine((int)letter);
```

Result:

```text
65
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
char letter = 'A';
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
        char letter = 'A';
        Console.WriteLine(char.ToLowerInvariant(letter));
        Console.WriteLine((int)letter);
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
        char[] letters = ['a', '7', 'Я'];
        foreach (char letter in letters) Console.WriteLine($"{letter}: {char.IsLetter(letter)}");
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/char).
