[Українська](CSharp-Keyword-readonly) · [Русский](RU-CSharp-Keyword-readonly) · [English](EN-CSharp-Keyword-readonly) · [Deutsch](DE-CSharp-Keyword-readonly) · [Français](FR-CSharp-Keyword-readonly) · [Italiano](IT-CSharp-Keyword-readonly) · [Español](ES-CSharp-Keyword-readonly) · [繁體中文](ZH-TW-CSharp-Keyword-readonly) · [日本語](JA-CSharp-Keyword-readonly) · [한국어](KO-CSharp-Keyword-readonly)

# C#: `readonly`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Interdit le remplacement de champ après l'initialisation ou le constructeur ; décrit également les structures immuables et l'accès aux références en lecture seule.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(new Item(7).Count);
class Item { public readonly int Count; public Item(int count) { Count = count; } }
```

Résultat:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
readonly Type field; / readonly struct Type / ref readonly Type
```

une référence en lecture seule à une liste ne rend pas les éléments de la liste immuables. Pour const, la valeur doit être connue au moment de la compilation.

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
        Settings settings = new("profile");
        Console.WriteLine(settings.Name);
    }
}
public class Settings(string name) { public readonly string Name = name; }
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
        Position position = new(2, 3);
        Console.WriteLine(position.Sum);
    }
}
public readonly struct Position(int x, int y) { public int X { get; } = x; public int Y { get; } = y; public int Sum => X + Y; }
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/readonly).
