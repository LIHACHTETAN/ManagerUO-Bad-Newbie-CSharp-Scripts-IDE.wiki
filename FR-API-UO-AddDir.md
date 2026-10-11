[Українська](API-UO-AddDir) · [Русский](RU-API-UO-AddDir) · [English](EN-API-UO-AddDir) · [Deutsch](DE-API-UO-AddDir) · [Français](FR-API-UO-AddDir) · [Italiano](IT-API-UO-AddDir) · [Español](ES-API-UO-AddDir) · [繁體中文](ZH-TW-API-UO-AddDir) · [日本語](JA-API-UO-AddDir) · [한국어](KO-API-UO-AddDir)

# UO.AddDir

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.AddDir(object? arg0);
```

## Paramètres

- `directions` est une chaîne enregistrée dans la liste héritée. La signification et le format de la valeur dépendent du script compatible qui l'utilise.

## Valeur de retour

`void`. L'entrée ajoutée ne constitue pas une confirmation du mouvement.

## Comportement

- La valeur est ajoutée à la liste `AddDir` de l'état d'exécution actuel. L'appel lui-même ne transmet pas de paquet de mouvement, ne déplace pas le personnage et ne dispose pas d'un getter public documenté pour lire cette liste.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Enregistrez la direction en tant qu'entrée compatible avec l'héritage sans déplacer le personnage. - scénario direct

**Paramètres et déroulement de l’exécution :**

- Enregistrez la direction en tant qu'entrée compatible avec l'héritage sans déplacer le personnage.

```csharp
UO.AddDir("E");
```

### 2. Transmettez la valeur de la variable à l'ancienne liste AddDir. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Transmettez la valeur de la variable à l'ancienne liste AddDir.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var directionEntry = "north-east";
    UO.AddDir(directionEntry);
    return null;
}
```

### 3. Chaque appel ajoute une autre entrée de chaîne à l'état d'exécution. - cours de script

**Paramètres et déroulement de l’exécution :**

- Chaque appel ajoute une autre entrée de chaîne à l'état d'exécution.
- La procédure auxiliaire n'envoie pas non plus de commande de mouvement.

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
        AddLegacyDirection("W");
        return null;
    }

    void AddLegacyDirection(dynamic entry)
    {
        UO.AddDir(entry);
    }
}
```
