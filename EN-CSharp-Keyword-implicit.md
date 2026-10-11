[Українська](CSharp-Keyword-implicit) · [Русский](RU-CSharp-Keyword-implicit) · [English](EN-CSharp-Keyword-implicit) · [Deutsch](DE-CSharp-Keyword-implicit) · [Français](FR-CSharp-Keyword-implicit) · [Italiano](IT-CSharp-Keyword-implicit) · [Español](ES-CSharp-Keyword-implicit) · [繁體中文](ZH-TW-CSharp-Keyword-implicit) · [日本語](JA-CSharp-Keyword-implicit) · [한국어](KO-CSharp-Keyword-implicit)

# C#: `implicit`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Declare a custom conversion that the compiler can apply without an explicit cast.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
Count count = 7;
System.Console.WriteLine(count.Value);
readonly record struct Count(int Value)
{
    public static implicit operator Count(int value) => new(value);
}
```

Result:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
public static implicit operator Target(Source value) => ...;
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
        Distance distance = 12;
        Console.WriteLine((int)distance);
    }
}
public readonly record struct Distance(int Value) { public static implicit operator Distance(int value) => new(value); public static explicit operator int(Distance value) => value.Value; }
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
        Label label = "ore";
        Console.WriteLine((string)label);
    }
}
public readonly record struct Label(string Text) { public static implicit operator Label(string text) => new(text); public static explicit operator string(Label label) => label.Text; }
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/user-defined-conversion-operators).
