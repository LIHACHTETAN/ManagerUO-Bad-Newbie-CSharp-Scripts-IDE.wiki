[Українська](API-UO-CancelAllMenuHooks) · [Русский](RU-API-UO-CancelAllMenuHooks) · [English](EN-API-UO-CancelAllMenuHooks) · [Deutsch](DE-API-UO-CancelAllMenuHooks) · [Français](FR-API-UO-CancelAllMenuHooks) · [Italiano](IT-API-UO-CancelAllMenuHooks) · [Español](ES-API-UO-CancelAllMenuHooks) · [繁體中文](ZH-TW-API-UO-CancelAllMenuHooks) · [日本語](JA-API-UO-CancelAllMenuHooks) · [한국어](KO-API-UO-CancelAllMenuHooks)

# UO.CancelAllMenuHooks

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.CancelAllMenuHooks();
```

Supprime tous les hooks automatiques enregistrés des anciens menus du serveur client.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur de retour.

## Comportement

- Appelle le responsable ClearMenuHooks. Les règles de sélection uniques et persistantes sont supprimées, notamment AutoMenu et WaitMenu. Cette commande ne ferme pas les menus déjà ouverts ; CloseMenu est utilisé pour cela.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Supprimer tous les hooks - script direct

**Paramètres et déroulement de l’exécution :**

- La suppression s’applique à l’ensemble des hooks de menu client.

```csharp
UO.CancelAllMenuHooks();
```

### 2. Restreindre l'action AutoMenu - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le crochet est immédiatement retiré ; les futurs menus correspondants ne sont plus automatiquement sélectionnés.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelAllMenuHooks();
    return null;
}
```

### 3. Arrêter la sélection automatique et fermer le menu - classe de script

**Paramètres et déroulement de l’exécution :**

- La première commande supprime les hooks ; le second annule séparément les anciens menus ouverts.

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
        UO.CancelAllMenuHooks();
        UO.CloseMenu();
        return null;
    }
}
```
