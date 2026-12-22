[Українська](API-UO-InfoGumps) · [Русский](RU-API-UO-InfoGumps) · [English](EN-API-UO-InfoGumps) · [Deutsch](DE-API-UO-InfoGumps) · [Français](FR-API-UO-InfoGumps) · [Italiano](IT-API-UO-InfoGumps) · [Español](ES-API-UO-InfoGumps) · [繁體中文](ZH-TW-API-UO-InfoGumps) · [日本語](JA-API-UO-InfoGumps) · [한국어](KO-API-UO-InfoGumps)

# UO.InfoGumps

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-infogumps)

## Signatures C#

```csharp
string UO.InfoGumps();
string UO.InfoGumps(object? gump);
```

## Comportement et résultat

Le contexte décide de l’affichage : les commandes du chat graphique ouvrent un tableau avec champs, valeurs, Ctrl+C et défilement. Un script C# reçoit du texte sans fenêtre ni cible, même si le jeu est affiché. Seules les données connues du client sont accessibles.

InfoGump() lit la dernière fenêtre active du serveur ou du client. ID ou index sélectionne une fenêtre ; last, LastGump et Last Gump désignent la dernière. InfoGumps fournit la liste sans les inspecteurs. Seule une commande graphique ouvre le tableau.

## Paramètres

- `gump` — ID ou index de fenêtre serveur ; -1 choisit la dernière active.

Configurez le préfixe dans C# Scripts IDE ; # est un exemple. Séparez les paramètres par des espaces, utilisez des guillemets pour un texte unique. id désigne serial, type désigne graphic. xy x y [z] choisit le premier objet chargé à cet endroit ; type seul choisit le premier résultat. Dans InfoTile(x,y,map), le troisième argument est la carte, pas Z.

## Commandes de discussion

```text
#infogumps
```

## Exemples C# complets

Chaque bloc est un .csx complet. Remplacez les serials, types et coordonnées de démonstration. L’ordre et les arguments C# nommés suivent la signature.

### 1

```csharp
UO.Print(UO.InfoGumps());
```

### 2

```csharp
string report = UO.InfoGumps(0x12345678);
UO.Print(report);
```

### 3

```csharp
string ReadAllWindows() => UO.InfoGumps();
UO.Print(ReadAllWindows());
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoGumps());
    }
}
```

## Appels internes

```text
CSharpGameApi.InfoGumps
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoGumps
```

```text
ClassicUOInjectionApiBridge -> BadNewbieInfoReport -> BadNewbieInfoGump
```
