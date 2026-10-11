[Українська](API-UO-AddStep) · [Русский](RU-API-UO-AddStep) · [English](EN-API-UO-AddStep) · [Deutsch](DE-API-UO-AddStep) · [Français](FR-API-UO-AddStep) · [Italiano](IT-API-UO-AddStep) · [Español](ES-API-UO-AddStep) · [繁體中文](ZH-TW-API-UO-AddStep) · [日本語](JA-API-UO-AddStep) · [한국어](KO-API-UO-AddStep)

# UO.AddStep

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.AddStep(object? arg0);
```

## Paramètres

- `directions` est la valeur que le runtime convertit en texte et ajoute à la liste de compatibilité `AddStep`. La direction elle-même n’est pas interprétable.

## Valeur de retour

`void`. L'appel ne renvoie pas de valeur et ne confirme pas le déplacement.

## Comportement

- Chaque appel ajoute une représentation sous forme de chaîne de l'argument à la liste `AddStep` de l'état d'exécution actuel. Cette entrée héritée n'envoie pas de commande de mouvement et n'a pas de getter public dans l'implémentation actuelle.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Écrivez la valeur dans la liste héritée ; le personnage ne bouge pas. - scénario direct

**Paramètres et déroulement de l’exécution :**

- Écrivez la valeur dans la liste héritée ; le personnage ne bouge pas.

```csharp
UO.AddStep(2);
```

### 2. Valeur du texte de transmission : elle est stockée sous forme d'enregistrement plutôt que exécutée sous forme de direction. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Passer la valeur du texte : elle est stockée sous forme d'enregistrement plutôt que exécutée sous forme de direction.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var legacyValue = "east";
    UO.AddStep(legacyValue);
    return null;
}
```

### 3. Chaque appel ajoute une entrée distincte à AddStep du runtime actuel. - cours de script

**Paramètres et déroulement de l’exécution :**

- Chaque appel ajoute une entrée distincte à AddStep du runtime actuel.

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
        UO.AddStep(1);
        UO.AddStep(2);
        return null;
    }
}
```
