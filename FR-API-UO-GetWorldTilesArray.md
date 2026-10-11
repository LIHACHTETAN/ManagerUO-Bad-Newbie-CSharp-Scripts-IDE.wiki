[Українська](API-UO-GetWorldTilesArray) · [Русский](RU-API-UO-GetWorldTilesArray) · [English](EN-API-UO-GetWorldTilesArray) · [Deutsch](DE-API-UO-GetWorldTilesArray) · [Français](FR-API-UO-GetWorldTilesArray) · [Italiano](IT-API-UO-GetWorldTilesArray) · [Español](ES-API-UO-GetWorldTilesArray) · [繁體中文](ZH-TW-API-UO-GetWorldTilesArray) · [日本語](JA-API-UO-GetWorldTilesArray) · [한국어](KO-API-UO-GetWorldTilesArray)

# UO.GetWorldTilesArray

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.GetWorldTilesArray(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Lit les enregistrements au sol étendus, les enregistrements en surface et les éléments du monde chargés dans la zone sélectionnée.

## Paramètres

- `minX` — La première bordure X du rectangle, incluse ; 0…65535.
- `minY` — La première bordure Y du rectangle, incluse ; 0…65535.
- `maxX` — Deuxième limite incluse X ; le plus petit/plus grand des deux X est sélectionné automatiquement.
- `maxY` — Deuxième limite incluse Y ; le plus petit/plus grand des deux Y est sélectionné automatiquement.
- `map` — Numéro de carte. Si cet argument n'est pas présent dans le formulaire sélectionné, la carte actuelle est utilisée. Le vrai client lit uniquement les tuiles de la carte actuellement chargée.

## Valeur de retour

Tableau d'enregistrements. Chaque élément result[i] a le format suivant :

Tableau de champs 11 d'un enregistrement ; les indices commencent par 0 :

- `[0] kind` — string : "terre", "statique" ou "object".
- `[1] serial` - int : serial élément dynamique ; pour la terre/statique est 0.
- `[2] graphic` — int : type graphique.
- `[3] x`, `[4] y` - int : coordonnées mondiales de la cellule.
- `[5] z` - int : la hauteur de la base dans le monde.
- `[6] hue` - int : couleur, près du sol 0.
- `[7] flags` - int : bits 32 faibles des indicateurs de données de tuile.
- `[8] name` - string : nom issu des données de tuile.
- `[9] layer` - int : couche d'équipement issue des tuiles, proche du sol 0 ; pas un index statique.
- `[10] height` - int : hauteur graphic à partir des données de tuile, près du sol 0 ; pas la coordonnée Z.

ArrayLength(résultat) - le nombre d'enregistrements, pas le nombre de cellules ni le nombre d'étapes de routage. Le résultat peut être vide. Un x/y peut avoir plusieurs entrées avec différents Z. L'entrée "object" a serial ; l'entrée "static" n'a pas de serial utilisable.

## Comportement

- Les données font référence à la carte actuellement chargée. Une autre carte ou une cellule inaccessible entraîne un tableau vide. Les requêtes directes de tuiles peuvent en outre signaler des discordances de carte ; GetWorldCell et GetWorldTilesArray renvoient immédiatement un tableau vide sans un tel message.
- Les indices de tableau commencent par 0. Vérifiez ArrayLength avant de lire le champ. Z représente l'altitude du monde ; layer est la propriété d'équipement de TileData et Index est le numéro de série de l'entrée de cellule.
- La partie statique utilise GetStaticTiles : sa sélection actuelle inclut également Multi/Item. Un objet mondial peut en outre apparaître sous la forme « object » avec serial ; Ne traitez pas chaque entrée comme un élément unique.
- GetWorldTilesArray limite la région des cellules 1 000 000. Le dépassement de coordonnées en dehors de 0…65535/map en dehors de 0…255 provoque une erreur de commande plutôt qu'un tableau partiel. Pour des sondages fréquents, choisissez une petite zone.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Compter et lister les enregistrements - script direct

**Paramètres et déroulement de l’exécution :**

- GetWorldCell lit une cellule ; GetWorldTilesArray dans cet exemple lit le carré 3×3 avec les bordures activées.
- cell[i] est un tableau imbriqué. tuile[0] - catégorie, [2] - graphic, [5] - Z.

```csharp
var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
var i = 0;
while (Truth(i < ArrayLength(cells)))
{
    var tile = cells[i];
    UO.Print(tile[0] + ": " + Convert.ToString(tile[2]) + ", Z=" + Convert.ToString(tile[5]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Afficher uniquement les entrées avec l'élément serial - fonction de script

**Paramètres et déroulement de l’exécution :**

- La zone est sélectionnée par coordonnées et non par conteneur.
- La vérification kind="object" sépare les éléments en série des éléments terrestres/statiques ; [1] contient serial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
    var i = 0;
    while (Truth(i < ArrayLength(cells)))
    {
        var tile = cells[i];
        if (Truth(tile[0] == "object"))
        {
            UO.Print("Object serial: " + Convert.ToString(tile[1]));
        }

        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Sélectionner des enregistrements à hauteur de caractère - Classe de script

**Paramètres et déroulement de l’exécution :**

- Tile[5] et GetZ() sont comparés dans les mêmes unités de hauteur mondiale.
- L'égalité Z filtre la base, mais ne signifie pas la praticabilité ou l'adéquation de l'ensemble du sol.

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
        var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
        var i = 0;
        while (Truth(i < ArrayLength(cells)))
        {
            var tile = cells[i];
            if (Truth(tile[5] == UO.GetZ()))
            {
                UO.Print(tile[8]);
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
