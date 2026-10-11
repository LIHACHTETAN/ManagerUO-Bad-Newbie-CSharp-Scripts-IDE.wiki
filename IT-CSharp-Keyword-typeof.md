[Українська](CSharp-Keyword-typeof) · [Русский](RU-CSharp-Keyword-typeof) · [English](EN-CSharp-Keyword-typeof) · [Deutsch](DE-CSharp-Keyword-typeof) · [Français](FR-CSharp-Keyword-typeof) · [Italiano](IT-CSharp-Keyword-typeof) · [Español](ES-CSharp-Keyword-typeof) · [繁體中文](ZH-TW-CSharp-Keyword-typeof) · [日本語](JA-CSharp-Keyword-typeof) · [한국어](KO-CSharp-Keyword-typeof)

# C#: `typeof`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Restituisce System.Type per il tipo specificato; l'operando non è un'istanza.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(typeof(int).Name);
```

Risultato:

```text
Int32
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
typeof(Type) / typeof(Generic<>)
```

## Esempio 1: forma base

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

## Esempio 2: un'altra forma pratica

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

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/type-testing-and-cast#the-typeof-operator).
