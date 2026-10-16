[Українська](API-UO-InfoColor) · [Русский](RU-API-UO-InfoColor) · [English](EN-API-UO-InfoColor) · [Deutsch](DE-API-UO-InfoColor) · [Français](FR-API-UO-InfoColor) · [Italiano](IT-API-UO-InfoColor) · [Español](ES-API-UO-InfoColor) · [繁體中文](ZH-TW-API-UO-InfoColor) · [日本語](JA-API-UO-InfoColor) · [한국어](KO-API-UO-InfoColor)

# UO.InfoColor

## Signatures C#

```csharp
string UO.InfoColor();
string UO.InfoColor(object? serial);
```

## Comportement et résultat

Les requêtes Info retournent les données au script et ouvrent aussi, si la fenêtre de jeu est attachée, un tableau avec champs et valeurs séparés, séparateurs, sélection, Ctrl+C et défilement. Sans rendu graphique, aucun contrôle n’est créé. Seules les données connues du client sont disponibles.

Info inspecte un objet ou personnage ; InfoTile le terrain et les statiques ; InfoGump une fenêtre serveur ; InfoGumps toutes les fenêtres serveur actives. Sans argument, Info et InfoTile proposent une cible graphique. Sans fenêtre, indiquez serial ou coordonnées ; le texte sans argument est une invitation à cibler.

## Paramètres

- `serial` — Numéro de série ou alias enregistré.

Configurez le préfixe dans C# Scripts IDE ; # est un exemple. Séparez les paramètres par des espaces, utilisez des guillemets pour un texte unique. id désigne serial, type désigne graphic. xy x y [z] choisit le premier objet chargé à cet endroit ; type seul choisit le premier résultat. Dans InfoTile(x,y,map), le troisième argument est la carte, pas Z.

## Commandes de discussion

```text
#infocolor 0x40001234
```

## Exemples C# complets

Chaque bloc est un .csx complet. Remplacez les serials, types et coordonnées de démonstration. L’ordre et les arguments C# nommés suivent la signature.

### 1

```csharp
UO.Print(UO.InfoColor(0x40001234));
```

### 2

```csharp
string report = UO.InfoColor();
UO.Print(report);
```

### 3

```csharp
foreach (int serial in new[] { 0x40001234, 0x40005678 })
    UO.Print(UO.InfoColor(serial));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoColor(0x40001234));
    }
}
```

## Appels internes

```text
CSharpGameApi.InfoColor
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoColor
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```
