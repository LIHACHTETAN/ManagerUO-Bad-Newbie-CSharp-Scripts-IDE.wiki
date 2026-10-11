[Українська](CSharp-Keyword-or) · [Русский](RU-CSharp-Keyword-or) · [English](EN-CSharp-Keyword-or) · [Deutsch](DE-CSharp-Keyword-or) · [Français](FR-CSharp-Keyword-or) · [Italiano](IT-CSharp-Keyword-or) · [Español](ES-CSharp-Keyword-or) · [繁體中文](ZH-TW-CSharp-Keyword-or) · [日本語](JA-CSharp-Keyword-or) · [한국어](KO-CSharp-Keyword-or)

# C#: `or`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Combine des images alternatives. Il s'agit d'un combinateur de modèles, pas d'un opérateur logique ||.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int value = 2;
System.Console.WriteLine(value is 1 or 2);
```

Résultat:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
value is pattern1 or pattern2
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
        int value = 15;
        Console.WriteLine(value is > 10 and < 20);
        Console.WriteLine(value is 12 or 15);
        Console.WriteLine(value is not 0);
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
        string? text = "ore";
        Console.WriteLine(text is not null and { Length: > 1 });
        Console.WriteLine(text is "ore" or "wood");
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/patterns#logical-patterns).
