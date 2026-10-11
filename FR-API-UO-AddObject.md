[Українська](API-UO-AddObject) · [Русский](RU-API-UO-AddObject) · [English](EN-API-UO-AddObject) · [Deutsch](DE-API-UO-AddObject) · [Français](FR-API-UO-AddObject) · [Italiano](IT-API-UO-AddObject) · [Español](ES-API-UO-AddObject) · [繁體中文](ZH-TW-API-UO-AddObject) · [日本語](JA-API-UO-AddObject) · [한국어](KO-API-UO-AddObject)

# UO.AddObject

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.AddObject(object? arg0);
void UO.AddObject(object? arg0, object? arg1);
```

Stocke un objet nommé serial pour une utilisation ultérieure par les scripts. La forme à deux arguments spécifie l'objet immédiatement ; un seul argument déclenche la sélection d'un objet par le curseur.

## Paramètres

- `name` est un nom non vide sous lequel l'objet sera disponible au moment de l'exécution.
- `objectRawId` - serial ou un nom d'objet déjà enregistré. La surcharge à un argument n'accepte pas ce paramètre, mais demande à la place la sélection d'un objet.

## Valeur de retour

`void`. Vérifiez la liaison enregistrée en lisant l'objet par son nom ; l'appel ne renvoie pas serial.

## Comportement

- Étant donné deux arguments, le runtime résout `objectRawId` et stocke serial sous `name`. Avec un argument, le client demande une sélection d'objet : l'élément ou mobile est sélectionné, mais pas la cellule de la carte. Avant la sélection, la liaison précédente portant le même nom est supprimée ; l'annulation/la perte du curseur ne le restaure pas.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Enregistrez serial d'un élément connu sous un nom pratique. - scénario direct

**Paramètres et déroulement de l’exécution :**

- Enregistrez serial d'un élément connu sous un nom pratique.

```csharp
UO.AddObject("supplyBox", "0x40012345");
```

### 2. Demandez la sélection d'un élément ou d'un mobile avec le curseur et nommez-le cible. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Demandez la sélection d'un élément ou d'un mobile avec le curseur et nommez-le cible.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("target");
    return null;
}
```

### 3. Enregistrer à nouveau le nom remplace la liaison par un nouveau serial. - cours de script

**Paramètres et déroulement de l’exécution :**

- Enregistrer à nouveau le nom remplace la liaison par un nouveau serial.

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
        var selectedSerial = "0x40012345";
        UO.AddObject("supplyBox", selectedSerial);
        return null;
    }
}
```
