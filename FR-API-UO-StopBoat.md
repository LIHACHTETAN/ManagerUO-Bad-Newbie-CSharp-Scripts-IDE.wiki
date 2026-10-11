[Українська](API-UO-StopBoat) · [Русский](RU-API-UO-StopBoat) · [English](EN-API-UO-StopBoat) · [Deutsch](DE-API-UO-StopBoat) · [Français](FR-API-UO-StopBoat) · [Italiano](IT-API-UO-StopBoat) · [Español](ES-API-UO-StopBoat) · [繁體中文](ZH-TW-API-UO-StopBoat) · [日本語](JA-API-UO-StopBoat) · [한국어](KO-API-UO-StopBoat)

# UO.StopBoat

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.StopBoat();
```

Demande au bateau de s'arrêter.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- StopBoat appelle BoatMovingManager.MoveRequest avec Player.Direction (ou Nord sans Player) et speed=0. La requête ne renvoie pas la position serveur du bateau.
- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Demande au bateau de s'arrêter.

```csharp
UO.StopBoat();
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- StopBoat appelle BoatMovingManager.MoveRequest avec Player.Direction (ou Nord sans Player) et speed=0. La requête ne renvoie pas la position serveur du bateau.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsOnline()))
    {
        UO.StopBoat();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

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
        UO.StopBoat();
        UO.Wait(250);
        UO.Print(UO.GetX());
        return null;
    }
}
```
