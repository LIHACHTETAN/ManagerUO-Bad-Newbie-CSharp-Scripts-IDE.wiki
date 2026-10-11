[Українська](API-UO-FilterWeather) · [Русский](RU-API-UO-FilterWeather) · [English](EN-API-UO-FilterWeather) · [Deutsch](DE-API-UO-FilterWeather) · [Français](FR-API-UO-FilterWeather) · [Italiano](IT-API-UO-FilterWeather) · [Español](ES-API-UO-FilterWeather) · [繁體中文](ZH-TW-API-UO-FilterWeather) · [日本語](JA-API-UO-FilterWeather) · [한국어](KO-API-UO-FilterWeather)

# UO.FilterWeather

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.FilterWeather();
void UO.FilterWeather(object? arg0);
```

Active ou désactive le filtre météo client.

## Paramètres

- `enabled` — Valeur facultative : sans argument, le filtre est activé ; 0 s'éteint, int non nul s'allume.

## Valeur de retour

void - aucune valeur de retour.

## Comportement

- Écrit l'indicateur normalisé dans l'état d'exécution et le transmet au gestionnaire. Le filtre affecte le traitement du client ; les événements du serveur et les autres paramètres de journal restent séparés.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Activer sans argument - script direct

**Paramètres et déroulement de l’exécution :**

- Un nombre nul d’arguments signifie inclure et non lire.

```csharp
UO.FilterWeather();
```

### 2. Désactiver - fonction de script

**Paramètres et déroulement de l’exécution :**

- Un 0 explicite désactive le filtre client.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FilterWeather(0);
    return null;
}
```

### 3. Allumer puis éteindre - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le filtre s'allume et revient clairement à l'état éteint.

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
        UO.FilterWeather(1);
        UO.FilterWeather(0);
        return null;
    }
}
```
