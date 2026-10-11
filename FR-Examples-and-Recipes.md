[Українська](Examples-and-Recipes) · [Русский](RU-Examples-and-Recipes) · [English](EN-Examples-and-Recipes) · [Deutsch](DE-Examples-and-Recipes) · [Français](FR-Examples-and-Recipes) · [Italiano](IT-Examples-and-Recipes) · [Español](ES-Examples-and-Recipes) · [繁體中文](ZH-TW-Examples-and-Recipes) · [日本語](JA-Examples-and-Recipes) · [한국어](KO-Examples-and-Recipes)

# Exemples de scripts C#

Tous les exemples sont enregistrés sous `.csx`. Ils utilisent les données de jeu de la session en cours.

## Message local

```csharp
UO.Print("Hello from C#!");
await WaitAsync(100);
```

## Plusieurs contrôles de coordonnées

```csharp
for (int i = 0; i < 3; i++)
{
    UO.Print($"Position: {UO.GetX()}, {UO.GetY()}, {UO.GetZ()}");
    await WaitAsync(500);
}
```

## Collectes et calculs

```csharp
var values = new List<int> { 2, 3, 4 };
int total = values.Sum();
UO.Print($"Total = {total}");
```

## Arguments de lancement

```csharp
string message = Args.Length > 0 ? Args[0] : "No arguments";
UO.Print(message);
```

La syntaxe, les appels asynchrones, UO et le fractionnement des arguments sont vérifiés par la sonde automatique C#. La réponse réelle du serveur est vérifiée séparément.
