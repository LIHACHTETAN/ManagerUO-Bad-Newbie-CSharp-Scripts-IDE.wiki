[Українська](API-UO-WaitingMenu) · [Русский](RU-API-UO-WaitingMenu) · [English](EN-API-UO-WaitingMenu) · [Deutsch](DE-API-UO-WaitingMenu) · [Français](FR-API-UO-WaitingMenu) · [Italiano](IT-API-UO-WaitingMenu) · [Español](ES-API-UO-WaitingMenu) · [繁體中文](ZH-TW-API-UO-WaitingMenu) · [日本語](JA-API-UO-WaitingMenu) · [한국어](KO-API-UO-WaitingMenu)

# UO.WaitingMenu

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.WaitingMenu();
```

Lit _world.ServerMenus.Snapshot().Length != 0.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

Indicateur numérique int : 1 - ServerMenus a au moins un menu, 0 - n'en a pas. C'est avoir un menu, pas attendre un script.

## Comportement

- Lit _world.ServerMenus.Snapshot().Length != 0. Les menus du serveur hérité sont distincts des menus contextuels et des menus contextuels du serveur classiques.
- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit _world.ServerMenus.Snapshot().Length != 0.

```csharp
UO.Print(UO.WaitingMenu());
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Lit _world.ServerMenus.Snapshot().Length != 0. Les menus du serveur hérité sont distincts des menus contextuels et des menus contextuels du serveur classiques.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.WaitingMenu()))
    {
        UO.Print(UO.GetLastMenuItems());
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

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
        var before = UO.WaitingMenu();
        UO.Wait(500);
        var after = UO.WaitingMenu();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
