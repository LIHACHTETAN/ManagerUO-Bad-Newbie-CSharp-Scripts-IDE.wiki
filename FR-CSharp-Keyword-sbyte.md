[Українська](CSharp-Keyword-sbyte) · [Русский](RU-CSharp-Keyword-sbyte) · [English](EN-CSharp-Keyword-sbyte) · [Deutsch](DE-CSharp-Keyword-sbyte) · [Français](FR-CSharp-Keyword-sbyte) · [Italiano](IT-CSharp-Keyword-sbyte) · [Español](ES-CSharp-Keyword-sbyte) · [繁體中文](ZH-TW-CSharp-Keyword-sbyte) · [日本語](JA-CSharp-Keyword-sbyte) · [한국어](KO-CSharp-Keyword-sbyte)

# C#: `sbyte`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Un entier signé 8-bit, de −128 à 127.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
sbyte amount = 12;
System.Console.WriteLine(amount + 2);
```

Résultat:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
sbyte value = 12;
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
        sbyte first = 12;
        sbyte second = 2;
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
        sbyte[] values = [12, 2, 3];
        foreach (sbyte value in values) Console.WriteLine(value);
        Console.WriteLine(sbyte.MaxValue);
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
