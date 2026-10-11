[Українська](API-UO-SetSeason) · [Русский](RU-API-UO-SetSeason) · [English](EN-API-UO-SetSeason) · [Deutsch](DE-API-UO-SetSeason) · [Français](FR-API-UO-SetSeason) · [Italiano](IT-API-UO-SetSeason) · [Español](ES-API-UO-SetSeason) · [繁體中文](ZH-TW-API-UO-SetSeason) · [日本語](JA-API-UO-SetSeason) · [한국어](KO-API-UO-SetSeason)

# UO.SetSeason

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.SetSeason(object? arg0);
```

Modifie localement la saison affichée.

## Paramètres

- `season` — int : 0..4; les valeurs inférieures à 0/au-dessus de 4 sont limitées à la limite la plus proche. Le numéro correspond à l'énumération Saison du client.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Bridge.SetSeason appelle _world.ChangeSeason((Season)clamp(season,0,4), -1). Il s'agit d'une présentation du monde du client et non d'une demande de changement de saison du serveur.
- Les données du serveur peuvent ultérieurement modifier à nouveau la saison. La commande ne modifie pas la carte, la météo du serveur ou la date du calendrier.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Modifie localement la saison affichée.

```csharp
UO.SetSeason(0);
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge.SetSeason appelle _world.ChangeSeason((Season)clamp(season,0,4), -1). Il s'agit d'une présentation du monde du client et non d'une demande de changement de saison du serveur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSeason(4);
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Les données du serveur peuvent ultérieurement modifier à nouveau la saison. La commande ne modifie pas la carte, la météo du serveur ou la date du calendrier.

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
        UO.SetSeason(99);
        UO.Print("Season clamped to 4");
        return null;
    }
}
```
