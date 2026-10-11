[Українська](API-UO-AddFigure) · [Русский](RU-API-UO-AddFigure) · [English](EN-API-UO-AddFigure) · [Deutsch](DE-API-UO-AddFigure) · [Français](FR-API-UO-AddFigure) · [Italiano](IT-API-UO-AddFigure) · [Español](ES-API-UO-AddFigure) · [繁體中文](ZH-TW-API-UO-AddFigure) · [日本語](JA-API-UO-AddFigure) · [한국어](KO-API-UO-AddFigure)

# UO.AddFigure

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.AddFigure(object? arg0);
```

Ajoute une figure locale à la carte du monde ClassicUO et renvoie son identifiant. Le chiffre est stocké côté client, le serveur de jeu n'est pas averti.

## Paramètres

## Valeur de retour

`int` est le positif ID du chiffre ajouté. `0` est renvoyé si les données du chiffre sont incorrectes ou si la carte refuse de les ajouter. Transférez le ID reçu vers `UO.UpdateFigure` ou `UO.RemoveFigure`.

## Comportement

- Crée une figure locale pour `WorldMapGump`. Les lignes, les ellipses, les rectangles, les flèches directionnelles et le texte sont pris en charge. Les coordonnées `fcWorld` suivent la transformation et l'échelle de la carte ; `fcScreen` sont mesurés par rapport à la fenêtre de la carte. Les formes de la facette sélectionnée s'affichent.

Format du tableau : `[kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text]`. `kind` : `0` ligne, `1` ellipse, `2` rectangle, `3` flèche directionnelle, `4` texte. `coord` : `0` world, `1` écran. `color` utilise l'ordre des octets Delphi `TColor` (`0x00BBGGRR`). Pour une flèche avec des coordonnées mondiales et `x2=0,y2=0`, le point de départ est le caractère actuel. Les historiques `brushColor` et `brushStyle` sont adoptés pour des raisons de compatibilité ; l'ombrage visuel ne garantit pas une correspondance complète avec Delphi.

La figure reste dans la collection client jusqu'à ce qu'elle soit supprimée/purgée ou que le processus se termine. Changer de facette masque uniquement les figures appartenant à une autre facette.
- Un minimum de champs 9 est accepté. Si worldNum manque, la carte actuelle est utilisée ; sans texte, une chaîne vide est prise. le type est limité à 0..4, coord - 0..1 ; d'autres significations donnent 0. Le négatif worldNum permet l'affichage sur n'importe quelle facette. Le compteur ID est incrémenté avant la vérification de SetYokoMapFigure, donc une pièce rejetée peut laisser un vide dans ID. Collecte WorldMapGump statique en cours ; les scripts réguliers d'un gestionnaire utilisent un état d'exécution persistant commun.
- brushColor et brushStyle sont enregistrés dans l'entrée, mais le moteur de rendu actuel ne les utilise pas. La ligne et le rectangle sont dessinés comme un contour ; l'ellipse est constituée de segments 32. La signature textuelle est dessinée uniquement pour kind=4 ; les autres types ne le produisent pas. color spécifie le contour au format COLORREF 0x00BBGGRR.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Contour rouge d'un rectangle sur la carte du jeu - script direct

**Paramètres et déroulement de l’exécution :**

- kind=2 dessine un contour rouge. Le champ de texte avec la valeur Area est enregistré, mais pour ce type, l'étiquette n'est pas dessinée ; le texte affiche kind=4.

```csharp
dynamic[] fig = new dynamic[checked((int)(11) + 1)];
fig[0] = 2;
fig[1] = 0;
fig[2] = UO.GetX("self")-3;
fig[3] = UO.GetY("self")-3;
fig[4] = UO.GetX("self")+3;
fig[5] = UO.GetY("self")+3;
fig[6] = 0;
fig[7] = 1;
fig[8] = 255;
fig[9] = UO.WorldNum();
fig[10] = "Area";
var figureId = UO.AddFigure(fig);
```

### 2. Une flèche d'un personnage vers un point de la carte du jeu - une fonction de script

**Paramètres et déroulement de l’exécution :**

- Avec les coordonnées world et x2=0,y2=0 l'origine de la flèche est prise à partir de la position du personnage lorsqu'il est dessiné. le texte avec la valeur Est pour kind=3 n'est pas affiché.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] dirFig = new dynamic[checked((int)(11) + 1)];
    dirFig[0] = 3;
    dirFig[1] = 0;
    dirFig[2] = UO.GetX("self") + 10;
    dirFig[3] = UO.GetY("self");
    dirFig[4] = 0;
    dirFig[5] = 0;
    dirFig[6] = 0;
    dirFig[7] = 1;
    dirFig[8] = 65280;
    dirFig[9] = UO.WorldNum();
    dirFig[10] = "East";
    var arrowId = UO.AddFigure(dirFig);
    return null;
}
```

### 3. Créez une ligne bleue entre deux points de la facette actuelle. - cours de script

**Paramètres et déroulement de l’exécution :**

- Créez une ligne bleue entre deux points de la facette actuelle.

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
        dynamic[] lineFig = new dynamic[checked((int)(11) + 1)];
        lineFig[0] = 0;
        lineFig[1] = 0;
        lineFig[2] = UO.GetX("self");
        lineFig[3] = UO.GetY("self");
        lineFig[4] = UO.GetX("self") + 8;
        lineFig[5] = UO.GetY("self");
        lineFig[6] = 0;
        lineFig[7] = 1;
        lineFig[8] = 16711680;
        lineFig[9] = UO.WorldNum();
        lineFig[10] = "";
        var lineId = UO.AddFigure(lineFig);
        return null;
    }
}
```
