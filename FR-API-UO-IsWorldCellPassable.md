[Українська](API-UO-IsWorldCellPassable) · [Русский](RU-API-UO-IsWorldCellPassable) · [English](EN-API-UO-IsWorldCellPassable) · [Deutsch](DE-API-UO-IsWorldCellPassable) · [Français](FR-API-UO-IsWorldCellPassable) · [Italiano](IT-API-UO-IsWorldCellPassable) · [Español](ES-API-UO-IsWorldCellPassable) · [繁體中文](ZH-TW-API-UO-IsWorldCellPassable) · [日本語](JA-API-UO-IsWorldCellPassable) · [한국어](KO-API-UO-IsWorldCellPassable)

# UO.IsWorldCellPassable

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.IsWorldCellPassable(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Vérifie une transition vers une cellule mondiale adjacente et renvoie le drapeau praticable ainsi que la hauteur.

## Paramètres

- `CurrX` — Coordonnée mondiale X obligatoire de la cellule source. Entier 0..65535 dans la carte chargée ; ce n'est pas une coordonnée gump.
- `CurrY` — Coordonnée mondiale Y obligatoire de la cellule source. Entier 0..65535 dans la carte chargée ; ce n'est pas une coordonnée gump.
- `CurrZ` — Hauteur initiale obligatoire −128..127. C'est la hauteur du monde, pas le numéro de l'étage. La hauteur non valide est rejetée et non tronquée.
- `DestX` — Coordonnée mondiale X obligatoire de la cellule cible. Entier 0..65535 dans la carte chargée ; ce n'est pas une coordonnée gump.
- `DestY` — Coordonnée mondiale Y obligatoire de la cellule cible. Entier 0..65535 dans la carte chargée ; ce n'est pas une coordonnée gump.
- `DestZ` — Entrée obligatoire Z de rechange, généralement CurrZ. Ce n'est pas une var : la variable ne change pas et ne fixe pas le plancher requis. Lisez la hauteur calculée à partir du résultat [1]. Ce pont rend toujours sa hauteur ; l'argument est nécessaire pour la compatibilité avec la forme Pascal.
- `WorldNum` — Numéro de carte obligatoire : UO.WorldNum(). Seule la carte actuelle aux dimensions connues est vérifiée ; L'autre carte ne se chargera pas.

## Valeur de retour

Tableau de deux int : [0] - passabilité, 1 (condition remplie), 0 (condition non remplie) ; [1] - calculé Z. Seul le premier élément est logique. Le tableau lui-même ne peut pas être comparé à true. La taille 0/négatif est acceptable ; pour [0]=0 la hauteur ne prouve pas l'accessibilité. Le rejet des arguments renvoie [0, CurrZ].

## Comportement

- Aucun mouvement, ouverture de porte, réticule ou paquets réseau. La géométrie locale existante est lue ; le serveur peut ultérieurement rejeter l'étape. Deux requêtes peuvent voir des états différents.
- La cellule adjacente est acceptée (la différence X/Y n'est pas supérieure à 1). Une cible plus éloignée, dépassant la carte, absence de personnage/carte et IsDestroyed donnent un refus avant calcul. Pour un itinéraire complet, utilisez GetPathArray ou NewMoveXY.
- Le même X/Y valide donne [1, CurrZ] sans vérification de collision : aucune étape nécessaire. Il ne s’agit pas d’un test de capacité à s’échapper de la cage. L'état du personnage et les règles actuelles de Pathfinder affectent l'étape adjacente ; sans géométrie chargée, il peut être rejeté.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Vérifiez la cellule à l'est - script direct

**Paramètres et déroulement de l’exécution :**

- x/y/z est la position de départ, x+1/y est la cellule adjacente, le sixième paramètre z est le Z de rechange, le dernier est la carte actuelle. result[0] est vérifié avant d'utiliser result[1].

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var result = UO.IsWorldCellPassable(x,y,z,x+1,y,z,UO.WorldNum());
if (Truth(Truth(result[0]) == true))
{
    UO.Print("Passable, Z=" + Convert.ToString(result[1]));
}
else
{
    UO.Print("Blocked");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Lire Z sans changer l'argument d'entrée - fonction de script

**Paramètres et déroulement de l’exécution :**

- proposedZ reste 0 après l'appel. targetZ est extrait du résultat[1], pas de l'argument. En cas d'échec, l'exemple ne fait aucune déduction sur la hauteur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var proposedZ = 0;
    var result = UO.IsWorldCellPassable(x, y, z, x, y + 1, proposedZ, UO.WorldNum());
    if (Truth(result[0] == 1))
    {
        var targetZ = result[1];
        UO.Print("Input=" + Convert.ToString(proposedZ) + "; result=" + Convert.ToString(targetZ));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction complète IsCellOpen - classe de script

**Paramètres et déroulement de l’exécution :**

- L'assistant complet ci-dessous Main accepte la source X/Y/Z, la cible X/Y et la carte. Il ajoute le sixième argument requis et renvoie uniquement int 1/0, pas un tableau. Par conséquent, le résultat de IsCellOpen peut être comparé à true. Le code ne déplace pas le caractère.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var openCell = IsCellOpen(x, y, UO.GetZ(), x + 1, y + 1, UO.WorldNum());
        if (Truth(Truth(openCell) == true))
        {
            UO.Print("Diagonal cell is locally passable");
        }

        return null;
    }

    dynamic IsCellOpen(dynamic x, dynamic y, dynamic z, dynamic toX, dynamic toY, dynamic map)
    {
        var cellResult = UO.IsWorldCellPassable(x, y, z, toX, toY, z, map);
        if (Truth(ArrayLength(cellResult) != 2))
        {
            return 0;
        }

        return cellResult[0];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
