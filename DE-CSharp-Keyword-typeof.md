[Українська](CSharp-Keyword-typeof) · [Русский](RU-CSharp-Keyword-typeof) · [English](EN-CSharp-Keyword-typeof) · [Deutsch](DE-CSharp-Keyword-typeof) · [Français](FR-CSharp-Keyword-typeof) · [Italiano](IT-CSharp-Keyword-typeof) · [Español](ES-CSharp-Keyword-typeof) · [繁體中文](ZH-TW-CSharp-Keyword-typeof) · [日本語](JA-CSharp-Keyword-typeof) · [한국어](KO-CSharp-Keyword-typeof)

# C#: `typeof`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Gibt System.Type für den angegebenen Typ zurück; operand ist keine Instanz.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(typeof(int).Name);
```

Ergebnis:

```text
Int32
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
typeof(Type) / typeof(Generic<>)
```

## Beispiel 1: Grundform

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
        Type type = typeof(Dictionary<string, int>);
        Console.WriteLine(type.FullName);
    }
}
```

## Beispiel 2: eine weitere praktische Form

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
        Type generic = typeof(List<>);
        Console.WriteLine(generic.IsGenericTypeDefinition);
        Console.WriteLine(typeof(int).IsValueType);
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/type-testing-and-cast#the-typeof-operator).
