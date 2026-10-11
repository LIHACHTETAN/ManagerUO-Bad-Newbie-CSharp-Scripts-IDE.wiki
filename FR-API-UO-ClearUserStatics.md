[Українська](API-UO-ClearUserStatics) · [Русский](RU-API-UO-ClearUserStatics) · [English](EN-API-UO-ClearUserStatics) · [Deutsch](DE-API-UO-ClearUserStatics) · [Français](FR-API-UO-ClearUserStatics) · [Italiano](IT-API-UO-ClearUserStatics) · [Español](ES-API-UO-ClearUserStatics) · [繁體中文](ZH-TW-API-UO-ClearUserStatics) · [日本語](JA-API-UO-ClearUserStatics) · [한국어](KO-API-UO-ClearUserStatics)

# UO.ClearUserStatics

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.ClearUserStatics();
```

Supprime toutes les entrées d’exécution statique utilisateur et les objets du gestionnaire statique local.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur de retour.

## Comportement

- State.UserStatics et les objets gestionnaire sont effacés. Les fichiers de carte téléchargés et les éléments réels du serveur ne sont pas supprimés.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. État clair - script direct

**Paramètres et déroulement de l’exécution :**

- Supprime toutes les entrées d’exécution statique utilisateur et les objets du gestionnaire statique local.

```csharp
UO.ClearUserStatics();
```

### 2. Effacer après l'installation - fonction de script

**Paramètres et déroulement de l’exécution :**

- Ajoutez une statique locale sur la cellule actuelle, puis supprimez toutes les statiques personnalisées.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var localStatic = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.WorldNum());
    UO.ClearUserStatics();
    return null;
}
```

### 3. Re-Purge - Classe de script

**Paramètres et déroulement de l’exécution :**

- Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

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
        UO.ClearUserStatics();
        UO.ClearUserStatics();
        return null;
    }
}
```
