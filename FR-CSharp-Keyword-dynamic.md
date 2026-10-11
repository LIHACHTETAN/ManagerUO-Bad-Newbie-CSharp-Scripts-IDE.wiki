[Українська](CSharp-Keyword-dynamic) · [Русский](RU-CSharp-Keyword-dynamic) · [English](EN-CSharp-Keyword-dynamic) · [Deutsch](DE-CSharp-Keyword-dynamic) · [Français](FR-CSharp-Keyword-dynamic) · [Italiano](IT-CSharp-Keyword-dynamic) · [Español](ES-CSharp-Keyword-dynamic) · [繁體中文](ZH-TW-CSharp-Keyword-dynamic) · [日本語](JA-CSharp-Keyword-dynamic) · [한국어](KO-CSharp-Keyword-dynamic)

# C#: `dynamic`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Retarde la sélection des opérations prises en charge jusqu’à l’exécution. Des erreurs de membre manquant se produisent au démarrage.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
dynamic text = "ore";
System.Console.WriteLine(text.ToUpperInvariant());
```

Résultat:

```text
ORE
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
dynamic value = expression;
```

## Exemple 1 : formulaire de base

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
        dynamic value = "ore";
        Console.WriteLine(value.ToUpperInvariant());
    }
}
```

## Exemple 2 : une autre forme pratique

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
        dynamic value = new System.Dynamic.ExpandoObject();
        value.Name = "wood"; value.Count = 4;
        Console.WriteLine($"{value.Name}:{value.Count}");
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/reference-types).
