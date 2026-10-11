[Українська](API-UO-RDblClick) · [Русский](RU-API-UO-RDblClick) · [English](EN-API-UO-RDblClick) · [Deutsch](DE-API-UO-RDblClick) · [Français](FR-API-UO-RDblClick) · [Italiano](IT-API-UO-RDblClick) · [Español](ES-API-UO-RDblClick) · [繁體中文](ZH-TW-API-UO-RDblClick) · [日本語](JA-API-UO-RDblClick) · [한국어](KO-API-UO-RDblClick)

# UO.RDblClick

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.RDblClick(object? arg0, object? arg1);
```

Synthétise un double clic de souris : bouton droit.

## Paramètres

- `x` — int X dans les pixels de la fenêtre ClassicUO, pas les coordonnées mondiales.
- `y` — int Y dans les pixels de la fenêtre ClassicUO, pas les coordonnées mondiales.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Bridge appelle WarpMouse(x,y), met à jour Mouse.Position et SDL_WarpMouseInWindow, puis MouseButton vers le bas/vers le haut deux fois. Il n'y a pas de pause entre les doubles clics.
- Nécessite une fenêtre graphique ClassicUO ouverte avec le focus d'entrée ; sinon RequireGameInput lance InvalidOperationException. user32 mouse_event est disponible sous Windows. Le bouton/objet sous le point dépend de l'interface actuelle.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Synthétise un double clic de souris : bouton droit.

```csharp
UO.RDblClick(100, 100);
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge appelle WarpMouse(x,y), met à jour Mouse.Position et SDL_WarpMouseInWindow, puis MouseButton vers le bas/vers le haut deux fois. Il n'y a pas de pause entre les doubles clics.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 120;
    var y = 140;
    UO.RDblClick(x, y);
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Nécessite une fenêtre graphique ClassicUO ouverte avec le focus d'entrée ; sinon RequireGameInput lance InvalidOperationException. user32 mouse_event est disponible sous Windows. Le bouton/objet sous le point dépend de l'interface actuelle.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.RDblClick(x, y);
    }
}
```
