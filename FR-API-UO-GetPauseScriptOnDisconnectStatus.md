[Українська](API-UO-GetPauseScriptOnDisconnectStatus) · [Русский](RU-API-UO-GetPauseScriptOnDisconnectStatus) · [English](EN-API-UO-GetPauseScriptOnDisconnectStatus) · [Deutsch](DE-API-UO-GetPauseScriptOnDisconnectStatus) · [Français](FR-API-UO-GetPauseScriptOnDisconnectStatus) · [Italiano](IT-API-UO-GetPauseScriptOnDisconnectStatus) · [Español](ES-API-UO-GetPauseScriptOnDisconnectStatus) · [繁體中文](ZH-TW-API-UO-GetPauseScriptOnDisconnectStatus) · [日本語](JA-API-UO-GetPauseScriptOnDisconnectStatus) · [한국어](KO-API-UO-GetPauseScriptOnDisconnectStatus)

# UO.GetPauseScriptOnDisconnectStatus

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.GetPauseScriptOnDisconnectStatus();
```

Lit le paramètre de pause du script lorsque le gestionnaire est désactivé.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

int 1 — PauseScriptsOnDisconnect activé ; 0 - désactivé.

## Comportement

- Lit l'indicateur du gestionnaire, pas la pause actuelle d'un script individuel. L'appel lui-même ne se met pas en pause ou ne reprend pas la pause.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Paramètres de lecture - script direct

**Paramètres et déroulement de l’exécution :**

- La valeur décrit le paramètre du gestionnaire.

```csharp
var enabled = UO.GetPauseScriptOnDisconnectStatus();
UO.Print(Convert.ToString(enabled));
```

### 2. Vérifiez séparément la connexion - fonction de script

**Paramètres et déroulement de l’exécution :**

- L'indicateur de configuration et la connexion sont lus indépendamment.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var pauseOnDisconnect = UO.GetPauseScriptOnDisconnectStatus();
    var online = UO.Connected();
    UO.Print(Convert.ToString(pauseOnDisconnect) + " " + Convert.ToString(online));
    return null;
}
```

### 3. Enregistrer la valeur - Classe de script

**Paramètres et déroulement de l’exécution :**

- La variable contient un instantané du paramètre au moment de la lecture.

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
        var saved = UO.GetPauseScriptOnDisconnectStatus();
        await Delay(100);
        UO.Print(Convert.ToString(saved));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
