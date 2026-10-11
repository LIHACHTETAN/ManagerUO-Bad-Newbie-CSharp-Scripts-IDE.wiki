[Українська](CSharp-Keyword-static) · [Русский](RU-CSharp-Keyword-static) · [English](EN-CSharp-Keyword-static) · [Deutsch](DE-CSharp-Keyword-static) · [Français](FR-CSharp-Keyword-static) · [Italiano](IT-CSharp-Keyword-static) · [Español](ES-CSharp-Keyword-static) · [繁體中文](ZH-TW-CSharp-Keyword-static) · [日本語](JA-CSharp-Keyword-static) · [한국어](KO-CSharp-Keyword-static)

# C#: `static`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Lie un membre à un type au lieu d'une instance. la classe statique ne contient que des membres statiques ; lambda statique ne capture pas les variables locales.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(Tools.Double(4));
static class Tools { public static int Double(int x) => x * 2; }
```

Résultat:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
static class Tools { public static int Value { get; } }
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
        Console.WriteLine(Tools.Double(6));
    }
}
public static class Tools { public static int Double(int value) => value * 2; }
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
        int[] values = [1, 2, 3];
        Console.WriteLine(values.Select(static value => value * value).Sum());
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/static).
