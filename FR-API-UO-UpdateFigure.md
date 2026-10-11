[Українська](API-UO-UpdateFigure) · [Русский](RU-API-UO-UpdateFigure) · [English](EN-API-UO-UpdateFigure) · [Deutsch](DE-API-UO-UpdateFigure) · [Français](FR-API-UO-UpdateFigure) · [Italiano](IT-API-UO-UpdateFigure) · [Español](ES-API-UO-UpdateFigure) · [繁體中文](ZH-TW-API-UO-UpdateFigure) · [日本語](JA-API-UO-UpdateFigure) · [한국어](KO-API-UO-UpdateFigure)

# UO.UpdateFigure

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.UpdateFigure(object? arg0, object? arg1);
```

Remplace la description d'une figure de carte locale existante.

## Paramètres

- `FigureID` - int ID dans l'état. MapFigures reçu par AddFigure. Inconnu ID donne 0.
- `figure` — Tableau ou chaîne avec | : [kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]. Premiers champs numériques 9 minimum ; worldNum est la carte actuelle par défaut, le texte est vide par défaut.
- `figure[0] (kind)` - le type doit être 0..4, coord - 0..1, FigureID - positif. WorldMapGump.SetYokoMapFigure renvoie 0 lorsque ces limites sont violées.
- `figure[1] (coord)` - le type doit être 0..4, coord - 0..1, FigureID - positif. WorldMapGump.SetYokoMapFigure renvoie 0 lorsque ces limites sont violées.

## Valeur de retour

Indicateur numérique int : 1 - l'analyse a réussi et le pont a été établi. SetMapFigure a renvoyé un résultat non nul, après quoi l'enregistrement a été mis à jour ; 0 - non ID, erreur de structure/champ de texte numérique ou échec du pont.

## Comportement

- TryMapFigureArg accepte Array ou |string. Les premiers champs 9 sont convertis ; le texte numérique est vérifié par TryStr2Int. Vue/notation courte non prise en charge - 0, d'autres erreurs de conversion de vue peuvent interrompre le script.
- Si le pont échoue, l'entrée d'exécution existante n'est pas remplacée. En cas de succès, enregistre SerializeMapFigure avec les champs numériques et le texte 10. La figure est locale uniquement et ne constitue pas un élément de serveur.
- genre : 0 ligne, 1 ellipse (32 segment de contour), 2 contour rectangle, 3 flèche, 4 texte. coord=0 — coordonnées mondiales avec conversion en carte, coord=1 — pixels relatifs à la zone de dessin de la carte. x1/y1 et x2/y2 - extrémités/limites ; pour le monde, la flèche x2=y2=0 définit le début du joueur et l'objectif de x1/y1. couleur — 0x00BBGGRR (rouge mineur byte), couleur du contour. brushColor/brushStyle sont sauvegardés, mais le rendu ne les lit pas : il n'y a pas de remplissage. worldNum<0 s'affiche sur n'importe quelle carte, sinon uniquement celle spécifiée. Le texte est dessiné au premier point (+3 pixels pour les formes non textuelles) dans la police de la carte, et non dans la couleur du contour.
- WorldMapGump stocke les images dans le dictionnaire statique du processus. Les scripts/chats/macros réguliers d'un monde/profil utilisent un GetPersistentState commun et un compteur ID ; Les processus Individual Manager ne partagent pas de dessins. World.Clear/YokoScripts.Clear et l'état du profil de chargement n'effacent ni ne restaurent ce dictionnaire (le chargeur restaure uniquement UserStatics). Par conséquent, les dessins peuvent survivre à un changement de monde/de profil dans le même processus, en tenant compte de worldNum ; le nouvel état peut mettre à nouveau l'accent sur un dessin ID déjà existant. ClearFigures efface explicitement les dessins et les enregistrements d'état actuel. Succès - écriture/suppression de données, pas de preuve d'affichage.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Remplace la description d'une figure de carte locale existante.

```csharp
dynamic[] figure = new dynamic[checked((int)(8) + 1)];
figure[0] = 0;
figure[1] = 0;
figure[2] = 100;
figure[3] = 100;
figure[4] = 101;
figure[5] = 101;
figure[6] = 0;
figure[7] = 0;
figure[8] = 0;
UO.Print(UO.UpdateFigure(1, figure));
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- TryMapFigureArg accepte Array ou |string. Les premiers champs 9 sont convertis ; le texte numérique est vérifié par TryStr2Int. Vue/notation courte non prise en charge - 0, d'autres erreurs de conversion de vue peuvent interrompre le script.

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
        UO.Print(UO.UpdateFigure(id, figure));
        UO.RemoveFigure(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Si le pont échoue, l'entrée d'exécution existante n'est pas remplacée. En cas de succès, enregistre SerializeMapFigure avec les champs numériques et le texte 10. La figure est locale uniquement et ne constitue pas un élément de serveur.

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
        var figure = "0|0|100|100|101|101|0|0|0";
        UO.Print(UO.UpdateFigure(1, figure));
        return null;
    }
}
```
