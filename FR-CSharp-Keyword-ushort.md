[Українська](CSharp-Keyword-ushort) · [Русский](RU-CSharp-Keyword-ushort) · [English](EN-CSharp-Keyword-ushort) · [Deutsch](DE-CSharp-Keyword-ushort) · [Français](FR-CSharp-Keyword-ushort) · [Italiano](IT-CSharp-Keyword-ushort) · [Español](ES-CSharp-Keyword-ushort) · [繁體中文](ZH-TW-CSharp-Keyword-ushort) · [日本語](JA-CSharp-Keyword-ushort) · [한국어](KO-CSharp-Keyword-ushort)

# C#: `ushort`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Un entier non signé de 16 bits.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
ushort amount = 12;
System.Console.WriteLine(amount + 2);
```

Résultat:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
ushort value = 120;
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
        ushort first = 120;
        ushort second = 2;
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
        ushort[] values = [120, 2, 3];
        foreach (ushort value in values) Console.WriteLine(value);
        Console.WriteLine(ushort.MaxValue);
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
