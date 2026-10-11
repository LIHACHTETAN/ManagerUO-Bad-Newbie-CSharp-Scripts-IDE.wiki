[Українська](CSharp-Keyword-not) · [Русский](RU-CSharp-Keyword-not) · [English](EN-CSharp-Keyword-not) · [Deutsch](DE-CSharp-Keyword-not) · [Français](FR-CSharp-Keyword-not) · [Italiano](IT-CSharp-Keyword-not) · [Español](ES-CSharp-Keyword-not) · [繁體中文](ZH-TW-CSharp-Keyword-not) · [日本語](JA-CSharp-Keyword-not) · [한국어](KO-CSharp-Keyword-not)

# C#: `not`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Refuse la correspondance d’image. A une priorité plus élevée que et et ou.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = null;
System.Console.WriteLine(name is not null);
```

Résultat:

```text
False
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
value is not pattern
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
