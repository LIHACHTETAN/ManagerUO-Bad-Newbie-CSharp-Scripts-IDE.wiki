[Українська](CSharp-Keyword-required) · [Русский](RU-CSharp-Keyword-required) · [English](EN-CSharp-Keyword-required) · [Deutsch](DE-CSharp-Keyword-required) · [Français](FR-CSharp-Keyword-required) · [Italiano](IT-CSharp-Keyword-required) · [Español](ES-CSharp-Keyword-required) · [繁體中文](ZH-TW-CSharp-Keyword-required) · [日本語](JA-CSharp-Keyword-required) · [한국어](KO-CSharp-Keyword-required)

# C#: `required`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Nécessite que le membre soit appelé lors de l'initialisation, sauf si le constructeur est marqué SetsRequiredMembers.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var item = new Item { Name = "Ore" };
System.Console.WriteLine(item.Name);
class Item { public required string Name { get; init; } }
```

Résultat:

```text
Ore
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
public required string Name { get; init; }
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
        Profile profile = new() { Name = "Archer" };
        Console.WriteLine(profile.Name);
    }
}
public class Profile { public required string Name { get; init; } }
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
        Item item = new() { Code = 12, Label = "Ore" };
        Console.WriteLine($"{item.Code}:{item.Label}");
    }
}
public class Item { public required int Code { get; init; } public required string Label { get; init; } }
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/required).
