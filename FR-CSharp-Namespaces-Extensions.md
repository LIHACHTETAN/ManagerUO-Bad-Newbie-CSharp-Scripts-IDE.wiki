[Українська](CSharp-Namespaces-Extensions) · [Русский](RU-CSharp-Namespaces-Extensions) · [English](EN-CSharp-Namespaces-Extensions) · [Deutsch](DE-CSharp-Namespaces-Extensions) · [Français](FR-CSharp-Namespaces-Extensions) · [Italiano](IT-CSharp-Namespaces-Extensions) · [Español](ES-CSharp-Namespaces-Extensions) · [繁體中文](ZH-TW-CSharp-Namespaces-Extensions) · [日本語](JA-CSharp-Namespaces-Extensions) · [한국어](KO-CSharp-Namespaces-Extensions)

# Espaces de noms, méthodes d'utilisation et d'extension

[Manuel C#](FR-CSharp-Language-Manual) · [Exemples UO](FR-Runtime-API-Alphabetical-Index)

`namespace` regroupe les types et permet d'éviter les noms en double. `using` inclut un espace de noms, alias spécifie un nom différent pour le type, `using static` inclut des membres statiques. `global using` est valable dans tous les fichiers d'un projet normal.




<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
using System;
Console.WriteLine("ore".Twice());
static class TextTools { public static string Twice(this string value) => value + value; }
```

Résultat:

```text
oreore
```

<!-- SIMPLE-CSharp-END -->

```csharp
// PROJECT-EXAMPLE
using System;
using Number = System.Int32;
using static System.Math;

namespace UserTools;

public static class Calculation
{
    public static Number Clamp(Number value) => Max(0, Min(100, value));
}
```

La méthode d'extension est déclarée dans un type statique approprié du projet `.cs` régulier. Il permet d'appeler une méthode statique en tant que membre d'un objet sans modifier la déclaration de type d'origine. Le code d'extension peut changer l'état de l'objet passé si son API permet un tel changement. Dans `.csx`, vous pouvez utiliser des extensions déjà connectées, par exemple LINQ ; Concevez des déclarations d'espace de noms et des extensions de bibliothèque dans des sources régulières.

```csharp
// PROJECT-EXAMPLE
using System;

namespace UserTools;

public static class NumberExtensions
{
    public static bool IsPositive(this int value) => value > 0;
}

public static class Example
{
    public static bool Run() => (3).IsPositive();
}
```

Documentation officielle : [Espaces de noms, méthodes d'utilisation et d'extension - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/extension-methods).

