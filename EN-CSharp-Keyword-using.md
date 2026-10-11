[Українська](CSharp-Keyword-using) · [Русский](RU-CSharp-Keyword-using) · [English](EN-CSharp-Keyword-using) · [Deutsch](DE-CSharp-Keyword-using) · [Français](FR-CSharp-Keyword-using) · [Italiano](IT-CSharp-Keyword-using) · [Español](ES-CSharp-Keyword-using) · [繁體中文](ZH-TW-CSharp-Keyword-using) · [日本語](JA-CSharp-Keyword-using) · [한국어](KO-CSharp-Keyword-using)

# C#: `using`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Imports names, sets an alias, or manages an IDisposable/IAsyncDisposable resource. The import itself does not add the missing dependency.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
using System;
using (var stream = new System.IO.MemoryStream())
{
    stream.WriteByte(65);
    Console.WriteLine(stream.Length);
}
```

Result:

```text
1
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
using Namespace; / using Alias = Type; / using var resource = ...; / await using ...;
```

the using declaration is valid until the end of the scope. For .csx use using (...) { ... } if the top-level declaration is ambiguous for script syntax.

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
        using var stream = new MemoryStream();
        stream.WriteByte(65);
        Console.WriteLine(stream.Length);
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
        await using var stream = new MemoryStream();
        await stream.WriteAsync(new byte[] { 1, 2, 3 });
        Console.WriteLine(stream.Length);
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/using).
