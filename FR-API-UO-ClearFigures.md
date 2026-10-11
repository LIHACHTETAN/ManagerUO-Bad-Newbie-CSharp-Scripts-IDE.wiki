[Українська](API-UO-ClearFigures) · [Русский](RU-API-UO-ClearFigures) · [English](EN-API-UO-ClearFigures) · [Deutsch](DE-API-UO-ClearFigures) · [Français](FR-API-UO-ClearFigures) · [Italiano](IT-API-UO-ClearFigures) · [Español](ES-API-UO-ClearFigures) · [繁體中文](ZH-TW-API-UO-ClearFigures) · [日本語](JA-API-UO-ClearFigures) · [한국어](KO-API-UO-ClearFigures)

# UO.ClearFigures

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.ClearFigures();
```

Supprime toutes les formes de carte personnalisées et leurs entrées d'exécution.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur de retour.

## Comportement

- Efface WorldMapGump.ClearYokoMapFigures et state.MapFigures. La carte de base et UserStatics ne sont pas modifiés.
- ClearYokoMapFigures efface la collection statique de WorldMapGump en cours, puis la commande efface MapFigures de son état d'exécution. Cette étendue de nettoyage est déterminée par la collection globale de clients, et pas seulement par le nom du script appelant.
- Les étiquettes de carte personnalisées habituelles (userMarkers.usr) sont conservées.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. État clair - script direct

**Paramètres et déroulement de l’exécution :**

- Supprime toutes les formes de carte personnalisées et leurs entrées d'exécution.

```csharp
UO.ClearFigures();
```

### 2. Effacer après l'installation - fonction de script

**Paramètres et déroulement de l’exécution :**

- Créez une forme locale pour la carte actuelle, puis supprimez toutes les formes personnalisées.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] figure = new dynamic[checked((int)(9) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = figure[2] + 1;
    figure[5] = figure[3] + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    var figureId = UO.AddFigure(figure);
    UO.ClearFigures();
    return null;
}
```

### 3. Re-Purge - Classe de script

**Paramètres et déroulement de l’exécution :**

- Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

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
        UO.ClearFigures();
        UO.ClearFigures();
        return null;
    }
}
```
