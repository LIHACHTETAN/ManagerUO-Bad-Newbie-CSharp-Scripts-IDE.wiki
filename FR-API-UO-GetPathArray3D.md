[Українська](API-UO-GetPathArray3D) · [Русский](RU-API-UO-GetPathArray3D) · [English](EN-API-UO-GetPathArray3D) · [Deutsch](DE-API-UO-GetPathArray3D) · [Français](FR-API-UO-GetPathArray3D) · [Italiano](IT-API-UO-GetPathArray3D) · [Español](ES-API-UO-GetPathArray3D) · [繁體中文](ZH-TW-API-UO-GetPathArray3D) · [日本語](JA-API-UO-GetPathArray3D) · [한국어](KO-API-UO-GetPathArray3D)

# UO.GetPathArray3D

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
```

Calcule un tableau du chemin complet entre deux points dans le monde avec contrôle de la hauteur et filtres supplémentaires.

## Paramètres

- `startX` — Monde initial X, 0..65535.
- `startY` — Monde initial Y, 0..65535.
- `startZ` — Hauteur initiale -128..127.
- `finishX` — Ciblez le monde X, 0..65535.
- `finishY` — Ciblez le monde Y, 0..65535.
- `finishZ` — Hauteur cible -128..127.
- `map` — Numéro de la carte actuellement chargée, par exemple UO.WorldNum(). L'autre carte donne un tableau vide comprenant la correspondance X/Y/Z.
- `accuracyXY` — Tolérance pour X et Y dans les cellules : les deux écarts doivent s'y adapter. La valeur est limitée à la plage 0..20 ; 0 nécessite un X/Y précis.
- `accuracyZ` — Tolérance de hauteur : abs (Z réel - Z requis), limité par 0..255. Zéro nécessite une altitude précise ; 255 désactive virtuellement la limite Z.
- `run` - Indicateur d'exécution compatible requis. La requête ne bouge rien ; sous cette forme, Optimisé est toujours true, donc l'exécution ne modifie pas la séquence de cellules ni le nombre d'étapes.
- `maxSteps` — Limite facultative du nombre de bords de chemin, sans point de départ. 0/négatif/absent utilise la limite générale 4096. Les cellules sont considérées ici, contrairement aux changements observés dans NewMoveXY.
- `maxDistance` — Limite facultative de la distance initiale max(abs(dx),abs(dy)) jusqu'à la cible. 0/absence le désactive. Il ne s'agit pas de l'écart autorisé lors du parcours ni de la longueur du chemin trouvé.
- `avoidMobiles` - true exclut les caractères chargés X/Y, sauf self, par instantané au début de l'appel ; La hauteur de ce filtre n'est pas prise en compte. La valeur par défaut est false. Le contrôle normal de dédouanement du client s’applique toujours.
- `avoidStatics` - true exclut une cellule avec toute entrée statique, même traversable ou à une hauteur différente. La valeur par défaut est false. Il s’agit d’un filtre strict, et pas seulement d’une interdiction des murs infranchissables.
- `allowDoors` - true permet un chemin provisoire à travers une tuile de porte trouvée, même si la porte fermée échoue au contrôle normal. La valeur par défaut est false. La porte ne s'ouvre pas ; l'accès, le Z et la perméabilité doivent être à nouveau vérifiés en cours d'exécution.
- `allowDiagonal` - true/absent autorise huit directions avec vérification d'angle ; false - seulement quatre directions vers l'avant.

## Valeur de retour

Tableau d'enregistrements `[x,y,z]`, chaque champ est int. `[0]` du tableau externe est le point de départ ; la dernière entrée se situe dans la tolérance cible spécifiée. Le nombre d'étapes est ArrayLength(path)-1 uniquement pour un tableau non vide. Un tableau vide `[]` signifie que le chemin valide complet n'est pas obtenu (cible/carte inaccessible, restrictions ou limite de recherche). Si le point de départ convient déjà, un enregistrement est renvoyé et le nombre d'étapes est 0. Le chemin partiel n'est pas renvoyé.

## Comportement

- L'équipe calcule uniquement l'itinéraire ; il ne démarre pas le mouvement et n'ouvre pas les portes. Pour exécuter, utilisez NewMoveXY/MoveXYZ et vérifiez leur propre résultat.
- La recherche évite les obstacles en considérant que les mouvements adjacents ont le même coût ; sur une carte constante, on recherche le chemin comportant le moins de pas. La perméabilité réelle de chaque côte est vérifiée, y compris la hauteur et les limites des diagonales du client.
- Pas plus de 4096 nœuds ouverts et pas plus de 4096 étapes. La limite de travail peut aboutir à un tableau vide même s'il existe un chemin long et complexe ; diviser les longs itinéraires en sections.
- Dans le client, le calcul est divisé en parties allant jusqu'à 32 nœuds avec une vérification budgétaire d'environ 1 ms entre les nœuds. L'annulation est vérifiée entre les portions. La lecture de la carte reste sur le fil du jeu ; ce n'est pas une promesse d'un temps de lecture de disque individuel fixe.
- La carte peut changer après vérification : les personnages bougent, les portes se ferment, le serveur corrige la situation. Le tableau résultant est un plan pour les données locales disponibles, et non une confirmation du serveur.
- SetBadLocation exclut les cellules, SetBadObject exclut les zones autour des objets du monde chargés appropriés. Un instantané de vos listes d'exécution au moment de la demande est utilisé ; les interdictions d'un autre lancement ne sont pas héritées. La cellule de départ n'est pas vérifiée pour son statut : elle est précisée par le code appelant. Vous ne pouvez pas utiliser un Z arbitraire à l’intérieur d’un mur comme position de départ valide.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Chemin à même hauteur avec tolérance précise - script direct

**Paramètres et déroulement de l’exécution :**

- Les trois premières valeurs sont les X/Y/Z d'origine ; les trois suivants sont le but.
- map=WorldNum(), accuracyXY=0, accuracyZ=0 nécessitent une position précise. run=false ne déclenche pas la marche.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, false);
if (Truth(ArrayLength(path) > 0))
{
    UO.Print("Steps: " + Convert.ToString(ArrayLength(path) - 1));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Tous les paramètres avec des filtres sont une fonction de script

**Paramètres et déroulement de l’exécution :**

- Cible 1445/1690/20 ; accuracyXY=1, accuracyZ=2; run=true reste un indicateur de compatibilité.
- maxSteps=80, maxDistance=30; avoidMobiles=true, avoidStatics=false, allowDoors=true, allowDiagonal=false. Le tableau est peut-être vide.
- Le dégagement des portes est une hypothèse de planification ; il n'y a aucune garantie d'ouverture et de passage.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 20, UO.WorldNum(), 1, 2, true, 80, 30, true, false, true, false);
    UO.Print("Points: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. Lire le dernier point atteint - Classe de script

**Paramètres et déroulement de l’exécution :**

- accuracyXY=2/accuracyZ=5 résolvent le point approprié le plus proche ; maxSteps=100.
- last est la dernière entrée du plan, pas la position actuelle du personnage. L'équipe ne le bouge pas.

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
        var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 0, UO.WorldNum(), 2, 5, false, 100);
        var count = ArrayLength(path);
        if (Truth(count > 0))
        {
            var last = path[count - 1];
            UO.Print("X=" + Convert.ToString(last[0]) + " Y=" + Convert.ToString(last[1]) + " Z=" + Convert.ToString(last[2]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
