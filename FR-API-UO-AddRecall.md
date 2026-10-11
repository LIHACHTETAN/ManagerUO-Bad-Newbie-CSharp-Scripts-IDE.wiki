[Українська](API-UO-AddRecall) · [Русский](RU-API-UO-AddRecall) · [English](EN-API-UO-AddRecall) · [Deutsch](DE-API-UO-AddRecall) · [Français](FR-API-UO-AddRecall) · [Italiano](IT-API-UO-AddRecall) · [Español](ES-API-UO-AddRecall) · [繁體中文](ZH-TW-API-UO-AddRecall) · [日本語](JA-API-UO-AddRecall) · [한국어](KO-API-UO-AddRecall)

# UO.AddRecall

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.AddRecall(object? arg0);
```

## Paramètres

- `bookSerial` est une valeur d'identifiant que le script compatible enregistre en tant qu'entrée de liste héritée. Le runtime sérialise la valeur transmise dans une chaîne.

## Valeur de retour

`void`. L'appel ne renvoie aucun résultat et ne confirme pas la présence du livre.

## Comportement

- La valeur est ajoutée à la liste `AddRecall` de l'état d'exécution actuel. Dans ClassicUO, cette liste de compatibilité elle-même n'envoie pas de commandes de jeu et n'a pas de getter public documenté à lire.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Enregistrez la valeur en tant que données de compatibilité, n'exécutez pas Recall. - scénario direct

**Paramètres et déroulement de l’exécution :**

- Enregistrez la valeur en tant que données de compatibilité, n'exécutez pas Recall.

```csharp
UO.AddRecall("0x40012345");
```

### 2. Passez l'identifiant via une variable chaîne. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Passez l'identifiant via une variable chaîne.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bookSerial = "0x40012345";
    UO.AddRecall(bookSerial);
    return null;
}
```

### 3. Chaque appel ajoute une entrée distincte à AddRecall du runtime actuel. - cours de script

**Paramètres et déroulement de l’exécution :**

- Chaque appel ajoute une entrée distincte à AddRecall du runtime actuel.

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
        UO.AddRecall("0x40012345");
        UO.AddRecall("0x40012346");
        return null;
    }
}
```
