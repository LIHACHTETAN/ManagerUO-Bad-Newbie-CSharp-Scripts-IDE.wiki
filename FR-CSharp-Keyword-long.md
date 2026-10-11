[Українська](CSharp-Keyword-long) · [Русский](RU-CSharp-Keyword-long) · [English](EN-CSharp-Keyword-long) · [Deutsch](DE-CSharp-Keyword-long) · [Français](FR-CSharp-Keyword-long) · [Italiano](IT-CSharp-Keyword-long) · [Español](ES-CSharp-Keyword-long) · [繁體中文](ZH-TW-CSharp-Keyword-long) · [日本語](JA-CSharp-Keyword-long) · [한국어](KO-CSharp-Keyword-long)

# C#: `long`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Un entier signé 64-bit.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
long amount = 12L;
System.Console.WriteLine(amount + 2);
```

Résultat:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
long value = 120L;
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
        long first = 120L;
        long second = 2;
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
        long[] values = [120L, 2, 3];
        foreach (long value in values) Console.WriteLine(value);
        Console.WriteLine(long.MaxValue);
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
