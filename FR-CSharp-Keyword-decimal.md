[Українська](CSharp-Keyword-decimal) · [Русский](RU-CSharp-Keyword-decimal) · [English](EN-CSharp-Keyword-decimal) · [Deutsch](DE-CSharp-Keyword-decimal) · [Français](FR-CSharp-Keyword-decimal) · [Italiano](IT-CSharp-Keyword-decimal) · [Español](ES-CSharp-Keyword-decimal) · [繁體中文](ZH-TW-CSharp-Keyword-decimal) · [日本語](JA-CSharp-Keyword-decimal) · [한국어](KO-CSharp-Keyword-decimal)

# C#: `decimal`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Un nombre décimal pour les calculs où la représentation décimale est importante.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
decimal amount = 12.5M;
var result = amount + 2;
System.Console.WriteLine(result.ToString(System.Globalization.CultureInfo.InvariantCulture));
```

Résultat:

```text
14.5
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
decimal value = 12.5M;
```

Le type de variable détermine la plage et les règles de l'arithmétique. Pour vérifier le débordement d'entiers, utilisez vérifié; pour la conversion de texte — TryParse.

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
        decimal first = 12.5M;
        decimal second = 2;
        Console.WriteLine(first + second);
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
        decimal[] values = [12.5M, 2, 3];
        foreach (decimal value in values) Console.WriteLine(value);
        Console.WriteLine(decimal.MaxValue);
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types).
