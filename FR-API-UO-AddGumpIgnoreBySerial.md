[Українська](API-UO-AddGumpIgnoreBySerial) · [Русский](RU-API-UO-AddGumpIgnoreBySerial) · [English](EN-API-UO-AddGumpIgnoreBySerial) · [Deutsch](DE-API-UO-AddGumpIgnoreBySerial) · [Français](FR-API-UO-AddGumpIgnoreBySerial) · [Italiano](IT-API-UO-AddGumpIgnoreBySerial) · [Español](ES-API-UO-AddGumpIgnoreBySerial) · [繁體中文](ZH-TW-API-UO-AddGumpIgnoreBySerial) · [日本語](JA-API-UO-AddGumpIgnoreBySerial) · [한국어](KO-API-UO-AddGumpIgnoreBySerial)

# UO.AddGumpIgnoreBySerial

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.AddGumpIgnoreBySerial(object? arg0);
```

Ajoute serial gump à la liste d'exceptions locales utilisée par `UO.GetGumpInfo`.

## Paramètres

- `Serial` est un Gump numérique serial qui renvoie `UO.GetGumpInfo`.

## Valeur de retour

`void`. L'ajout de serial ne ferme pas la fenêtre et ne confirme pas que le serveur l'a traité.

## Comportement

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Éliminez le gump avec serial 1073741824 du résultat UO.GetGumpInfo. - scénario direct

**Paramètres et déroulement de l’exécution :**

- Éliminez le gump avec serial 1073741824 du résultat UO.GetGumpInfo.

```csharp
UO.AddGumpIgnoreBySerial(1073741824);
```

### 2. Passez serial de la variable. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Passez serial de la variable.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ignoredSerial = 1073741824;
    UO.AddGumpIgnoreBySerial(ignoredSerial);
    return null;
}
```

### 3. Éliminez deux gumps serial de la sortie de GetGumpInfo. - cours de script

**Paramètres et déroulement de l’exécution :**

- Éliminez deux gumps serial de la sortie de GetGumpInfo.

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
        UO.AddGumpIgnoreBySerial(1073741824);
        UO.AddGumpIgnoreBySerial(1073741825);
        return null;
    }
}
```
