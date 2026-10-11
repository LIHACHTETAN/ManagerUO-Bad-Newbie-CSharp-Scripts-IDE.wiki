[Українська](API-UO-ClearGumpsIgnore) · [Русский](RU-API-UO-ClearGumpsIgnore) · [English](EN-API-UO-ClearGumpsIgnore) · [Deutsch](DE-API-UO-ClearGumpsIgnore) · [Français](FR-API-UO-ClearGumpsIgnore) · [Italiano](IT-API-UO-ClearGumpsIgnore) · [Español](ES-API-UO-ClearGumpsIgnore) · [繁體中文](ZH-TW-API-UO-ClearGumpsIgnore) · [日本語](JA-API-UO-ClearGumpsIgnore) · [한국어](KO-API-UO-ClearGumpsIgnore)

# UO.ClearGumpsIgnore

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.ClearGumpsIgnore();
```

Efface les deux ensembles de runtime gump ID et gump serial ignorés.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur de retour.

## Comportement

- Ne ferme pas les fenêtres. Une fois effacé, GetGumpInfo peut à nouveau renvoyer un instantané du gump précédemment ignoré.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. État clair - script direct

**Paramètres et déroulement de l’exécution :**

- Efface les deux ensembles de runtime gump ID et gump serial ignorés.

```csharp
UO.ClearGumpsIgnore();
```

### 2. Effacer après l'installation - fonction de script

**Paramètres et déroulement de l’exécution :**

- Supprimez la règle d'ignorance ajoutée.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddGumpIgnoreByID(0x1234);
    UO.ClearGumpsIgnore();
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
        UO.ClearGumpsIgnore();
        UO.ClearGumpsIgnore();
        return null;
    }
}
```
