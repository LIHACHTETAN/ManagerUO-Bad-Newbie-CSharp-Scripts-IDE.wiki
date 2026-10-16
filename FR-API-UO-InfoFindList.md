[Українська](API-UO-InfoFindList) · [Русский](RU-API-UO-InfoFindList) · [English](EN-API-UO-InfoFindList) · [Deutsch](DE-API-UO-InfoFindList) · [Français](FR-API-UO-InfoFindList) · [Italiano](IT-API-UO-InfoFindList) · [Español](ES-API-UO-InfoFindList) · [繁體中文](ZH-TW-API-UO-InfoFindList) · [日本語](JA-API-UO-InfoFindList) · [한국어](KO-API-UO-InfoFindList)

# UO.InfoFindList

## Signatures C#

```csharp
string UO.InfoFindList();
```

## Comportement et résultat

Les requêtes Info retournent les données au script et ouvrent aussi, si la fenêtre de jeu est attachée, un tableau avec champs et valeurs séparés, séparateurs, sélection, Ctrl+C et défilement. Sans rendu graphique, aucun contrôle n’est créé. Seules les données connues du client sont disponibles.

Info inspecte un objet ou personnage ; InfoTile le terrain et les statiques ; InfoGump une fenêtre serveur ; InfoGumps toutes les fenêtres serveur actives. Sans argument, Info et InfoTile proposent une cible graphique. Sans fenêtre, indiquez serial ou coordonnées ; le texte sans argument est une invitation à cibler.

## Paramètres

Aucun paramètre.

Configurez le préfixe dans C# Scripts IDE ; # est un exemple. Séparez les paramètres par des espaces, utilisez des guillemets pour un texte unique. id désigne serial, type désigne graphic. xy x y [z] choisit le premier objet chargé à cet endroit ; type seul choisit le premier résultat. Dans InfoTile(x,y,map), le troisième argument est la carte, pas Z.

## Commandes de discussion

```text
#infofindlist
```

## Exemples C# complets

Chaque bloc est un .csx complet. Remplacez les serials, types et coordonnées de démonstration. L’ordre et les arguments C# nommés suivent la signature.

### 1

```csharp
UO.Print(UO.InfoFindList());
```

### 2

```csharp
string ReadDefinitions() => UO.InfoFindList();
UO.Print(ReadDefinitions());
```

### 3

```csharp
string report = UO.InfoFindList();
foreach (string line in report.Split('\n'))
    UO.Print(line);
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoFindList());
    }
}
```

## Appels internes

```text
CSharpGameApi.InfoFindList
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoFindList
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```
