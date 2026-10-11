[Українська](API-UO-GetStaticTilesArrayEx) · [Русский](RU-API-UO-GetStaticTilesArrayEx) · [English](EN-API-UO-GetStaticTilesArrayEx) · [Deutsch](DE-API-UO-GetStaticTilesArrayEx) · [Français](FR-API-UO-GetStaticTilesArrayEx) · [Italiano](IT-API-UO-GetStaticTilesArrayEx) · [Español](ES-API-UO-GetStaticTilesArrayEx) · [繁體中文](ZH-TW-API-UO-GetStaticTilesArrayEx) · [日本語](JA-API-UO-GetStaticTilesArrayEx) · [한국어](KO-API-UO-GetStaticTilesArrayEx)

# UO.GetStaticTilesArrayEx

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.GetStaticTilesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Recherche les entrées Statique/Multi/Item par graphic/type dans un rectangle.

## Paramètres

- `Xmin` — Coordonnées mondiales de deux angles inclus ; 0..65535. Les angles réarrangés sont normalisés. Zone ne dépassant pas les cellules 1 000 000 ; des limites non valides provoquent une erreur de script avant la lecture de la carte.
- `Ymin` — Coordonnées mondiales de deux angles inclus ; 0..65535. Les angles réarrangés sont normalisés. Zone ne dépassant pas les cellules 1 000 000 ; des limites non valides provoquent une erreur de script avant la lecture de la carte.
- `Xmax` — Coordonnées mondiales de deux angles inclus ; 0..65535. Les angles réarrangés sont normalisés. Zone ne dépassant pas les cellules 1 000 000 ; des limites non valides provoquent une erreur de script avant la lecture de la carte.
- `Ymax` — Coordonnées mondiales de deux angles inclus ; 0..65535. Les angles réarrangés sont normalisés. Zone ne dépassant pas les cellules 1 000 000 ; des limites non valides provoquent une erreur de script avant la lecture de la carte.
- `WorldNum` — Carte/facette 0..255 ; utilisez UO.WorldNum(). Une autre carte donne un tableau vide. Si la carte change entre les morceaux, le résultat partiel est ignoré.
- `TileTypes` — Tableau de graphic/type numériques ; chaque type correspondant est activé. La répétition de type ne duplique pas les entrées. Le scalaire est également considéré comme un type. Un tableau vide signifie tout type ; un tableau d'un 0 recherche uniquement 0.

## Valeur de retour

Entrées du tableau [graphic, X, Y, Z, hue] ; tous les champs int. graphic - type, Z - base, hue - couleur. Plusieurs entrées de cellule restent séparées. Aucune correspondance : tableau vide. La quantité est ArrayLength(résultat), pas le résultat lui-même. Les indices commencent par 0. Il ne s'agit pas d'un enregistrement bool, serial ou Pascal ; il n'y a pas de septième paramètre de sortie.

## Comportement

- Les données locales sont lues. La recherche ne modifie pas FindItem/FindCount et n'effectue pas de commande de déplacement, de cible ou de réseau.
- Ordre : X ascendant, dans X - Y ascendant. Les enregistrements d'une cellule préservent l'ordre du pont ; il n'est pas trié par distance ou par hauteur.
- La recherche est traitée par morceaux allant jusqu'à 32 cellules avec un budget souple d'environ 1 ms. L'annulation est vérifiée entre les portions. Une cellule complexe ou une lecture à froid peut dépasser le budget. Il est préférable de diviser une grande surface ; le monde peut changer en lisant.
- La branche Statique du client actuel comprend Statique, Multi et Objet de la cellule, y compris les objets chargés au sol ; Les services terrestres et mobiles ne sont pas inclus. Elle est plus large que la sélection classique de fichiers statiques uniquement.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Rechercher à proximité d'un personnage - script direct

**Paramètres et déroulement de l’exécution :**

- x/y — position self, carte — carte actuelle. La région 3×3 comprend les limites. Dans Ex, deux type sont transmis, sous forme normale un. Modifiez les échantillons en fonction de vos ressources ; c'est un objet graphic, pas un objet ID.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0CCA;
types[1] = 0x0CCB;
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArrayEx(x, y, x + 2, y + 2, map, types);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Angles réorganisés et sortie de tous les champs - fonction script

**Paramètres et déroulement de l’exécution :**

- La région 2×2 est transférée du plus grand angle au plus petit. L'algorithme lui-même normalise les limites. ligne - un enregistrement ; PrintTile est déclaré dans son intégralité et ne formate que les nombres, sans rien déplacer. graphic - type, x/y - coordonnées, z - hauteur, hue - couleur. Pour les terrains, un conditionnel hue=0 est passé : il n'y a pas de champ de couleur dans le registre foncier.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] types = new dynamic[checked((int)(1) + 1)];
    types[0] = 0x0CCA;
    types[1] = 0x0CCB;
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArrayEx(x + 1, y + 1, x, y, map, types);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], row[4]);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Ré-interrogation avec limite de tentatives - Classe de script

**Paramètres et déroulement de l’exécution :**

- Pas plus de trois recherches pour une cellule ; entre les tentatives WaitAsync(250). Chaque appel crée un nouveau résultat. Une longueur nulle signifie qu'il n'y a aucune correspondance maintenant, plutôt que l'objet est définitivement absent du serveur.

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
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0CCA;
        types[1] = 0x0CCB;
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArrayEx(x, y, x, y, map, types);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
