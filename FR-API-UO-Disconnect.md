[Українська](API-UO-Disconnect) · [Русский](RU-API-UO-Disconnect) · [English](EN-API-UO-Disconnect) · [Deutsch](DE-API-UO-Disconnect) · [Français](FR-API-UO-Disconnect) · [Italiano](IT-API-UO-Disconnect) · [Español](ES-API-UO-Disconnect) · [繁體中文](ZH-TW-API-UO-Disconnect) · [日本語](JA-API-UO-Disconnect) · [한국어](KO-API-UO-Disconnect)

# UO.Disconnect

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.Disconnect();
```

Déconnecte le transport client actuel ou installé et prépare les scripts pour la reconnexion.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur de retour.

## Comportement

- Si la reconnexion automatique est désactivée, BeginScriptControlledDisconnect enregistre le travailleur qui effectue l'appel pour plus tard UO.Connect. La session gestionnaire reçoit RequestDisconnect.
- Le client autonome appelle Socket.Disconnect et PrepareForReconnect. Lorsque la reconnexion globale est activée, elle planifie explicitement la transition de scène enregistrée. Dans LoginScene efface la fenêtre contextuelle et renvoie Main.
- Le retour de void ne rapporte pas le résultat de la reconnexion. L'état de la connexion est lu séparément ; Les paramètres de reconnexion automatique peuvent lancer une nouvelle connexion.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Déconnecter la session - script direct

**Paramètres et déroulement de l’exécution :**

- La commande annule à la fois le transport actif et installé.

```csharp
UO.Disconnect();
```

### 2. Reconnexion explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Avec AR désactivé, le travailleur appelant peut atteindre Connect lui-même.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Disconnect();
    await Delay(1000);
    UO.Connect();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3. Désactiver la session connectée uniquement - classe de script

**Paramètres et déroulement de l’exécution :**

- La condition utilise un indicateur local pour la session en cours.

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
        if (Truth(UO.Connected()))
        {
            UO.Disconnect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
