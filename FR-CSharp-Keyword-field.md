[Українська](CSharp-Keyword-field) · [Русский](RU-CSharp-Keyword-field) · [English](EN-CSharp-Keyword-field) · [Deutsch](DE-CSharp-Keyword-field) · [Français](FR-CSharp-Keyword-field) · [Italiano](IT-CSharp-Keyword-field) · [Español](ES-CSharp-Keyword-field) · [繁體中文](ZH-TW-CSharp-Keyword-field) · [日本語](JA-CSharp-Keyword-field) · [한국어](KO-CSharp-Keyword-field)

# C#: `field`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Fait référence à un champ de propriété généré automatiquement à l'intérieur de son accesseur. Vous permet de combiner le stockage automatique avec la vérification.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var item = new Item();
item.Count = -2;
System.Console.WriteLine(item.Count);
class Item { public int Count { get; set => field = System.Math.Max(0, value); } }
```

Résultat:

```text
0
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
public int Count { get; set => field = Math.Max(0, value); }
```

Syntaxe C# 14. L'identifiant @field peut faire référence à son propre membre portant le même nom.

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
        Meter meter = new() { Count = -3 };
        Console.WriteLine(meter.Count);
    }
}
public class Meter { public int Count { get; set => field = Math.Max(0, value); } }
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
        Profile profile = new() { Name = " archer " };
        Console.WriteLine(profile.Name);
    }
}
public class Profile { public string Name { get => field ?? ""; set => field = value.Trim(); } }
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/field).
