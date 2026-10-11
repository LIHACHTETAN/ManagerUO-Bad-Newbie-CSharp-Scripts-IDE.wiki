[Українська](API-UO-RemoveFigure) · [Русский](RU-API-UO-RemoveFigure) · [English](EN-API-UO-RemoveFigure) · [Deutsch](DE-API-UO-RemoveFigure) · [Français](FR-API-UO-RemoveFigure) · [Italiano](IT-API-UO-RemoveFigure) · [Español](ES-API-UO-RemoveFigure) · [繁體中文](ZH-TW-API-UO-RemoveFigure) · [日本語](JA-API-UO-RemoveFigure) · [한국어](KO-API-UO-RemoveFigure)

# UO.RemoveFigure

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.RemoveFigure(object? arg0);
```

Supprime une figure de carte locale par son ID.

## Paramètres

- `FigureID` - int ID, renvoyé AddFigure. Ce n'est pas un article serial ni un idiot ID.

## Valeur de retour

int — le résultat de bridge.RemoveMapFigure : 1/0 par la présence d'une figure supprimée. L'entrée d'exécution est supprimée quel que soit le résultat du pont.

## Comportement

- Appelle d'abord bridge.RemoveMapFigure, puis state.MapFigures.Remove(id), puis renvoie le résultat du pont. Inconnu ID ne crée pas de forme et ne déclenche pas d'action du serveur.
- La figure locale de la carte n'est pas un objet du monde. Les autres formes et géométries du serveur ne changent pas.
- WorldMapGump stocke les images dans le dictionnaire statique du processus. Les scripts/chats/macros réguliers d'un monde/profil utilisent un GetPersistentState commun et un compteur ID ; Les processus Individual Manager ne partagent pas de dessins. World.Clear/YokoScripts.Clear et l'état du profil de chargement n'effacent ni ne restaurent ce dictionnaire (le chargeur restaure uniquement UserStatics). Par conséquent, les dessins peuvent survivre à un changement de monde/de profil dans le même processus, en tenant compte de worldNum ; le nouvel état peut mettre à nouveau l'accent sur un dessin ID déjà existant. ClearFigures efface explicitement les dessins et les enregistrements d'état actuel. Succès - écriture/suppression de données, pas de preuve d'affichage.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Supprime une figure de carte locale par son ID.

```csharp
UO.Print(UO.RemoveFigure(1));
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Appelle d'abord bridge.RemoveMapFigure, puis state.MapFigures.Remove(id), puis renvoie le résultat du pont. Inconnu ID ne crée pas de forme et ne déclenche pas d'action du serveur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] figure = new dynamic[checked((int)(10) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = UO.GetX() + 1;
    figure[5] = UO.GetY() + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    figure[10] = "Example";
    var id = UO.AddFigure(figure);
    if (Truth(id > 0))
    {
        UO.Print(UO.RemoveFigure(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La figure locale de la carte n'est pas un objet du monde. Les autres formes et géométries du serveur ne changent pas.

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
        var id = 1;
        var first = UO.RemoveFigure(id);
        var second = UO.RemoveFigure(id);
        UO.Print(Convert.ToString(first) + " " + Convert.ToString(second));
        return null;
    }
}
```
