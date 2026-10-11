[Українська](CSharp-Keyword-namespace) · [Русский](RU-CSharp-Keyword-namespace) · [English](EN-CSharp-Keyword-namespace) · [Deutsch](DE-CSharp-Keyword-namespace) · [Français](FR-CSharp-Keyword-namespace) · [Italiano](IT-CSharp-Keyword-namespace) · [Español](ES-CSharp-Keyword-namespace) · [繁體中文](ZH-TW-CSharp-Keyword-namespace) · [日本語](JA-CSharp-Keyword-namespace) · [한국어](KO-CSharp-Keyword-namespace)

# C#: `namespace`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Organise les types et évite les conflits de noms. Vous pouvez utiliser une déclaration de type bloc ou fichier.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
namespace MyTools;
class Item { public string Name => "Ore"; }
```

Déclaration uniquement : ce code se compile comme bibliothèque ; appelez-le depuis Main pour l’exécuter.

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
namespace Name { ... } / namespace Name;
```

## Exemple 1 : formulaire de base

```csharp
using System; namespace GameTools { public static class Program { public static void Main() { Console.WriteLine(typeof(Program).FullName); } } }
```

## Exemple 2 : une autre forme pratique

```csharp
using System; namespace MyTools; public static class Program { public static void Main() { Console.WriteLine(typeof(Program).Namespace); } }
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/namespace).
