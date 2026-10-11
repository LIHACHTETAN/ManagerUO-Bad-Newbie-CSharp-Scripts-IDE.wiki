[Українська](API-UO-ClearShopList) · [Русский](RU-API-UO-ClearShopList) · [English](EN-API-UO-ClearShopList) · [Deutsch](DE-API-UO-ClearShopList) · [Français](FR-API-UO-ClearShopList) · [Italiano](IT-API-UO-ClearShopList) · [Español](ES-API-UO-ClearShopList) · [繁體中文](ZH-TW-API-UO-ClearShopList) · [日本語](JA-API-UO-ClearShopList) · [한국어](KO-API-UO-ClearShopList)

# UO.ClearShopList

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.ClearShopList();
```

Supprime les règles d'achat et de vente automatiques du profil actif.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur de retour.

## Comportement

- Efface BackNewbieAutoBuyRules et BackNewbieAutoSellRules, désactive les AutoBuy/AutoSell partagés, met à jour OptionsGump et enregistre le profil. La liste du butin ne change pas ; l'absence de profil donne une action vide.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. État clair - script direct

**Paramètres et déroulement de l’exécution :**

- Supprime les règles d'achat et de vente automatiques du profil actif.

```csharp
UO.ClearShopList();
```

### 2. Effacer après l'installation - fonction de script

**Paramètres et déroulement de l’exécution :**

- Supprimez la règle d'achat de bandages ainsi que le reste des règles commerciales.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AutoBuy(0x0E21, -1, 10);
    UO.ClearShopList();
    return null;
}
```

### 3. Re-Purge - Classe de script

**Paramètres et déroulement de l’exécution :**

- Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

## Listes Shop / Listes d'achat et de vente

[Listes Shop / Listes d'achat et de vente](FR-Shop-Lists)

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.ClearShopList();
        UO.ClearShopList();
        return null;
    }
}
```
