[Українська](CSharp-Keyword-out) · [Русский](RU-CSharp-Keyword-out) · [English](EN-CSharp-Keyword-out) · [Deutsch](DE-CSharp-Keyword-out) · [Français](FR-CSharp-Keyword-out) · [Italiano](IT-CSharp-Keyword-out) · [Español](ES-CSharp-Keyword-out) · [繁體中文](ZH-TW-CSharp-Keyword-out) · [日本語](JA-CSharp-Keyword-out) · [한국어](KO-CSharp-Keyword-out)

# C#: `out`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Allows the method to write the result to the parameter; the method must assign it before returning normally. In the generic type, sets the covariance.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
if (int.TryParse("12", out int number))
    System.Console.WriteLine(number);
```

Result:

```text
12
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
Method(out value) / interface IProducer<out T>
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
        if (int.TryParse("42", out int number)) Console.WriteLine(number);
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
        IProducer<string> text = new TextProducer();
        IProducer<object> value = text;
        Console.WriteLine(value.Create());
    }
}
public interface IProducer<out T> { T Create(); }
public class TextProducer : IProducer<string> { public string Create() => "ore"; }
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/out).
