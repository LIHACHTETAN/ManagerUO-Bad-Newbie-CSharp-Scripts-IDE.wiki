[Українська](API-UO-Sound) · [Русский](RU-API-UO-Sound) · [English](EN-API-UO-Sound) · [Deutsch](DE-API-UO-Sound) · [Français](FR-API-UO-Sound) · [Italiano](IT-API-UO-Sound) · [Español](ES-API-UO-Sound) · [繁體中文](ZH-TW-API-UO-Sound) · [日本語](JA-API-UO-Sound) · [한국어](KO-API-UO-Sound)

# UO.Sound

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.Sound(object? arg0);
```

Lit le son sur ID à partir des ressources client.

## Paramètres

- `soundId` - int ID son de ressource UO; pas le chemin vers WAV ni la durée.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteLegacyManualAlias appelle bridge.PlaySound, où RequireGameView("PlaySound").Audio.PlaySound(sound) est exécuté sur le thread de jeu.
- Nécessite une fenêtre graphique ouverte avec audio. Une erreur manquante GUI peut mettre fin à l'appel ; Cette commande void ne renvoie pas de résultat de lecture. Pour un fichier local, utilisez PlayWav.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit le son sur ID à partir des ressources client.

```csharp
UO.Sound(0x0040);
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteLegacyManualAlias appelle bridge.PlaySound, où RequireGameView("PlaySound").Audio.PlaySound(sound) est exécuté sur le thread de jeu.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var soundId = 0x0040;
    UO.Sound(soundId);
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Nécessite une fenêtre graphique ouverte avec audio. Une erreur manquante GUI peut mettre fin à l'appel ; Cette commande Unit ne renvoie pas de résultat de lecture. Pour un fichier local, utilisez PlayWav.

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
        UO.Sound(0x0040);
        UO.Wait(250);
        UO.Print("Sound request made");
        return null;
    }
}
```
