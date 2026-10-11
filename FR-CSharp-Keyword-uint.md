[Українська](CSharp-Keyword-uint) · [Русский](RU-CSharp-Keyword-uint) · [English](EN-CSharp-Keyword-uint) · [Deutsch](DE-CSharp-Keyword-uint) · [Français](FR-CSharp-Keyword-uint) · [Italiano](IT-CSharp-Keyword-uint) · [Español](ES-CSharp-Keyword-uint) · [繁體中文](ZH-TW-CSharp-Keyword-uint) · [日本語](JA-CSharp-Keyword-uint) · [한국어](KO-CSharp-Keyword-uint)

# C#: `uint`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Un entier non signé de 32 bits.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
uint amount = 12U;
System.Console.WriteLine(amount + 2);
```

Résultat:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
uint value = 120U;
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
        uint first = 120U;
        uint second = 2;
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
        uint[] values = [120U, 2, 3];
        foreach (uint value in values) Console.WriteLine(value);
        Console.WriteLine(uint.MaxValue);
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
