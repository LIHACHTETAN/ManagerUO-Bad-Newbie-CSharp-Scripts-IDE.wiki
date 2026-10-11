[Українська](CSharp-Keyword-init) · [Русский](RU-CSharp-Keyword-init) · [English](EN-CSharp-Keyword-init) · [Deutsch](DE-CSharp-Keyword-init) · [Français](FR-CSharp-Keyword-init) · [Italiano](IT-CSharp-Keyword-init) · [Español](ES-CSharp-Keyword-init) · [繁體中文](ZH-TW-CSharp-Keyword-init) · [日本語](JA-CSharp-Keyword-init) · [한국어](KO-CSharp-Keyword-init)

# C#: `init`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Consente di assegnare la proprietà quando l'oggetto viene inizializzato, anziché essere modificata arbitrariamente in seguito.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var item = new Item { Name = "Ore" };
System.Console.WriteLine(item.Name);
class Item { public required string Name { get; init; } }
```

Risultato:

```text
Ore
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
public required string Name { get; init; }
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
        Profile profile = new() { Name = "Archer" };
        Console.WriteLine(profile.Name);
    }
}
public class Profile { public required string Name { get; init; } }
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
        Item item = new() { Code = 12, Label = "Ore" };
        Console.WriteLine($"{item.Code}:{item.Label}");
    }
}
public class Item { public required int Code { get; init; } public required string Label { get; init; } }
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/init).
