[Українська](API-UO-TicksTarget) · [Русский](RU-API-UO-TicksTarget) · [English](EN-API-UO-TicksTarget) · [Deutsch](DE-API-UO-TicksTarget) · [Français](FR-API-UO-TicksTarget) · [Italiano](IT-API-UO-TicksTarget) · [Español](ES-API-UO-TicksTarget) · [繁體中文](ZH-TW-API-UO-TicksTarget) · [日本語](JA-API-UO-TicksTarget) · [한국어](KO-API-UO-TicksTarget)

# UO.TicksTarget

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.TicksTarget();
```

Lit le dernier horodatage de provisionnement de la cible via WaitTargetObject/WaitTargetTile et leurs shells appelants.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

int — la valeur de UO.Timer au moment de la préparation, en dixièmes de seconde à partir du début de l'exécution. Avant la première formation de ce type - 0. Il s'agit d'une marque, pas d'une durée d'attente, pas d'une milliseconde, ni d'un objectif ID.

## Comportement

- Immédiat TargetToObject/TargetToTile/TargetToXYZ ne prépare pas la file d'attente et ne met pas à jour cette marque.
- Certaines commandes de recherche transmettent la réponse directement via le pont ; TicksTarget n'est pas le temps universel de tout changement de cible.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Rappelez-vous le moment de la préparation - script direct

**Paramètres et déroulement de l’exécution :**

- Il n’y a pas d’arguments ; WaitTargetSelf met à jour l'élévation.
- le timbre se mesure en dixièmes de seconde.

```csharp
UO.WaitTargetSelf();
var stamp = UO.TicksTarget();
UO.Print(Convert.ToString(stamp));
UO.CancelWaitTarget();
```

### 2. Calculer le temps écoulé - Fonction de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait=250 millisecondes.
- En raison de la nature discrète de la marque, le temps écoulé est généralement 2 ou 3 plutôt que 250.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetObject("self");
    await Delay(250);
    var elapsed = UO.Timer() - UO.TicksTarget();
    UO.Print("Tenths: " + Convert.ToString(elapsed));
    UO.CancelWaitTarget();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3. Assurez-vous de la même heure pour le numérique serial - classe de scénario

**Paramètres et déroulement de l’exécution :**

- selfId - int serial de votre personnage.
- La forme numérique met à jour la marque comme la forme chaîne ; TicksTarget n'a aucun paramètre.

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
        var selfId = UO.Hex2Int(UO.GetSerial("self"));
        UO.WaitTargetObject(selfId);
        UO.Print(Convert.ToString(UO.TicksTarget()));
        UO.CancelWaitTarget();
        return null;
    }
}
```
