[Українська](CSharp-Keyword-double) · [Русский](RU-CSharp-Keyword-double) · [English](EN-CSharp-Keyword-double) · [Deutsch](DE-CSharp-Keyword-double) · [Français](FR-CSharp-Keyword-double) · [Italiano](IT-CSharp-Keyword-double) · [Español](ES-CSharp-Keyword-double) · [繁體中文](ZH-TW-CSharp-Keyword-double) · [日本語](JA-CSharp-Keyword-double) · [한국어](KO-CSharp-Keyword-double)

# C#: `double`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

64 nombre binaire à virgule flottante de bits ; arithmétique approximative.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
double amount = 12.5D;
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
double value = 12.5D;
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
        double first = 12.5D;
        double second = 2;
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
        double[] values = [12.5D, 2, 3];
        foreach (double value in values) Console.WriteLine(value);
        Console.WriteLine(double.MaxValue);
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types).
