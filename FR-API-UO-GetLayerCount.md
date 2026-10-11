[Українська](API-UO-GetLayerCount) · [Русский](RU-API-UO-GetLayerCount) · [English](EN-API-UO-GetLayerCount) · [Deutsch](DE-API-UO-GetLayerCount) · [Français](FR-API-UO-GetLayerCount) · [Italiano](IT-API-UO-GetLayerCount) · [Español](ES-API-UO-GetLayerCount) · [繁體中文](ZH-TW-API-UO-GetLayerCount) · [日本語](JA-API-UO-GetLayerCount) · [한국어](KO-API-UO-GetLayerCount)

# UO.GetLayerCount

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.GetLayerCount(object? arg0, object? arg1, object? arg2);
```

Compte les enregistrements de géométrie non terrestre dans une cellule.

## Paramètres

- `X` — Coordonnée mondiale X de la cellule de la carte actuelle, pas la position dans le Gump.
- `Y` — Coordonnée mondiale Y de la cellule actuelle de la carte.
- `WorldNum` — Numéro de carte/facette ; utilisez UO.WorldNum(). Seule la carte actuellement chargée est lue.

## Valeur de retour

int — nombre de triples graphic/Z/hue reçus par GetStaticTiles. Dans le client actuel, Static, Multi et Item sont pris en compte : plusieurs enregistrements de même hauteur sont comptés séparément. Une case vide/une autre carte donne 0. Il ne s'agit pas du numéro de couche d'équipement, du nombre d'étages, du nombre de hauteurs uniques ou de bool.

## Comportement

- La commande lit la carte locale et ne déclenche ni mouvement ni cible. Une cellule en dehors de la taille de la carte n'est pas remplacée par une cellule dans une colonne adjacente.
- La hauteur de Z, graphic/type, la couleur de hue, les drapeaux et la couche d'équipement ont des significations différentes. Null graphic ou Z=0 peuvent être des données valides ; vérifiez le formulaire de résultat.
- La composition correspond à ReadStaticsXY, pas à GetLayer ou ObjAtLayer. Ce client comprend des éléments dynamiques et des pièces multiples.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Compter les enregistrements sous un caractère - script direct

**Paramètres et déroulement de l’exécution :**

- count — nombre d'enregistrements de cellules ; 1 signifie une entrée, pas un succès logique.

```csharp
var count = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print("Tile records: " + Convert.ToString(count));
```

### 2. Vérifier la cellule adjacente - fonction de script

**Paramètres et déroulement de l’exécution :**

- L'absence de registres ne prouve pas le passage des terres. La présence d’un enregistrement ne prouve pas non plus qu’il s’agit d’un mur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    var count = UO.GetLayerCount(x, y, UO.WorldNum());
    if (Truth(count > 0))
    {
        UO.Print("Non-land geometry exists: " + Convert.ToString(count));
    }
    else
    {
        UO.Print("No loaded non-land records");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Comparer le contenu de deux couches cartographiques - classe de script

**Paramètres et déroulement de l’exécution :**

- Les cellules actuelles et voisines du même monde sont vérifiées. Le nombre de couches n'est pas leur hauteur ou graphic.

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
        int x = UO.GetX();
        int y = UO.GetY();
        int world = UO.WorldNum();
        int land = UO.GetLayerCount(x, y, world);
        int nearby = UO.GetLayerCount(x + 1, y, world);
        UO.Print($"Layers here: {land}; adjacent tile: {nearby}");
        return null;
    }
}
```
