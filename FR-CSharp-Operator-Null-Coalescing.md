[Українська](CSharp-Operator-Null-Coalescing) · [Русский](RU-CSharp-Operator-Null-Coalescing) · [English](EN-CSharp-Operator-Null-Coalescing) · [Deutsch](DE-CSharp-Operator-Null-Coalescing) · [Français](FR-CSharp-Operator-Null-Coalescing) · [Italiano](IT-CSharp-Operator-Null-Coalescing) · [Español](ES-CSharp-Operator-Null-Coalescing) · [繁體中文](ZH-TW-CSharp-Operator-Null-Coalescing) · [日本語](JA-CSharp-Operator-Null-Coalescing) · [한국어](KO-CSharp-Operator-Null-Coalescing)

# Valeur à null

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

?? sélectionne une valeur de réserve uniquement à null ; ??= l'écrit uniquement si la partie gauche est toujours null.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = null;
name ??= "Player";
System.Console.WriteLine(name);
```

Résultat:

```text
Player
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
value ?? fallback / value ??= fallback
```

## Exemple 1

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
        string? name = null;
        Console.WriteLine(name ?? "Unknown");
        name ??= "Archer";
        Console.WriteLine(name);
    }
}
```

## Exemple 2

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
        List<int>? values = null;
        (values ??= []).Add(3);
        Console.WriteLine(values.Count);
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/null-coalescing-operator).
