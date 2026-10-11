[Українська](CSharp-Keyword-float) · [Русский](RU-CSharp-Keyword-float) · [English](EN-CSharp-Keyword-float) · [Deutsch](DE-CSharp-Keyword-float) · [Français](FR-CSharp-Keyword-float) · [Italiano](IT-CSharp-Keyword-float) · [Español](ES-CSharp-Keyword-float) · [繁體中文](ZH-TW-CSharp-Keyword-float) · [日本語](JA-CSharp-Keyword-float) · [한국어](KO-CSharp-Keyword-float)

# C#: `float`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

32 nombre binaire à virgule flottante de bits ; arithmétique approximative.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
float amount = 12.5F;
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
float value = 12.5F;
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
        float first = 12.5F;
        float second = 2;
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
        float[] values = [12.5F, 2, 3];
        foreach (float value in values) Console.WriteLine(value);
        Console.WriteLine(float.MaxValue);
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types).
