[Українська](API-UO-BandageSelf) · [Русский](RU-API-UO-BandageSelf) · [English](EN-API-UO-BandageSelf) · [Deutsch](DE-API-UO-BandageSelf) · [Français](FR-API-UO-BandageSelf) · [Italiano](IT-API-UO-BandageSelf) · [Español](ES-API-UO-BandageSelf) · [繁體中文](ZH-TW-API-UO-BandageSelf) · [日本語](JA-API-UO-BandageSelf) · [한국어](KO-API-UO-BandageSelf)

# UO.BandageSelf

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.BandageSelf();
```

Place le personnage comme cible UO.Wait et utilise un bandage de type `0x0E21` sélectionné dans le sac à dos. L'opération est envoyée par le client et exécutée de manière asynchrone par le serveur.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

`void`. La méthode ne renvoie pas l'état du traitement et n'attend pas la fin du bandage.

## Comportement

- Le runtime définit la cible `Self`, puis recherche dans le sac à dos l'élément correspondant le plus proche de type `0x0E21` à n'importe quel hue et l'utilise. Si le pansement n'est pas trouvé, la recherche le signale dans le journal système ; le résultat de la recherche n'est pas renvoyé au script appelant. La possibilité et le résultat du traitement dépendent de l'état du serveur sur le personnage.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Utilisez le bandage trouvé dans le sac à dos sur vous-même une fois. - scénario direct

**Paramètres et déroulement de l’exécution :**

- Utilisez le bandage trouvé dans le sac à dos sur vous-même une fois.

```csharp
UO.BandageSelf();
```

### 2. Vérifiez d’abord la connexion, puis envoyez l’action ; l'appel n'attend pas la fin du traitement. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Vérifiez d’abord la connexion, puis envoyez l’action ; l'appel n'attend pas la fin du traitement.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.BandageSelf();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. La procédure rapporte uniquement l’utilisation du bandage et ne rend pas compte du succès du traitement. - cours de script

**Paramètres et déroulement de l’exécution :**

- La procédure rapporte uniquement l’utilisation du bandage et ne rend pas compte du succès du traitement.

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
        ApplyBandage();
        return null;
    }

    void ApplyBandage()
    {
        UO.BandageSelf();
    }
}
```
