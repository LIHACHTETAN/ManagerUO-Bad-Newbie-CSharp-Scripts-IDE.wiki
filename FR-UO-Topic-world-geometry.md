[Українська](UO-Topic-world-geometry) · [Русский](RU-UO-Topic-world-geometry) · [English](EN-UO-Topic-world-geometry) · [Deutsch](DE-UO-Topic-world-geometry) · [Français](FR-UO-Topic-world-geometry) · [Italiano](IT-UO-Topic-world-geometry) · [Español](ES-UO-Topic-world-geometry) · [繁體中文](ZH-TW-UO-Topic-world-geometry) · [日本語](JA-UO-Topic-world-geometry) · [한국어](KO-UO-Topic-world-geometry)

# Monde et géométrie

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Coordonnées, distances, ligne de vue, capacité de cross-country et données cartographiques. L'obtention d'un itinéraire est décrite séparément dans Mouvement.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| X / Y / Z | [UO.GetX](FR-UO-Topic-world-geometry#uo-getx) · [UO.GetY](FR-UO-Topic-world-geometry#uo-gety) · [UO.GetZ](FR-UO-Topic-world-geometry#uo-getz) |
| Distance | [UO.GetDistance](FR-UO-Topic-world-geometry#uo-getdistance) · [UO.Dist](FR-UO-Topic-world-geometry#uo-dist) |
| LOS | [UO.CheckLOS](FR-UO-Topic-world-geometry#uo-checklos) · [UO.LOSOptions](FR-UO-Topic-world-geometry#uo-losoptions) |
| World Number | [UO.WorldNum](FR-UO-Topic-world-geometry-Part-2#uo-worldnum) |
| World Cells | [UO.GetWorldCell](FR-UO-Topic-world-geometry#uo-getworldcell) · [UO.GetWorldTilesArray](FR-UO-Topic-world-geometry#uo-getworldtilesarray) |
| Passability | [UO.IsWorldCellPassable](FR-UO-Topic-world-geometry#uo-isworldcellpassable) · [UO.GetNextStepZ](FR-UO-Topic-world-geometry#uo-getnextstepz) |
| Surface Z | [UO.GetSurfaceZ](FR-UO-Topic-world-geometry#uo-getsurfacez) |
| Map Cells | [UO.GetMapCell](FR-UO-Topic-world-geometry#uo-getmapcell) |
| Land Tiles | [UO.GetLandTileAt](FR-UO-Topic-world-geometry#uo-getlandtileat) · [UO.GetLandTileData](FR-UO-Topic-world-geometry#uo-getlandtiledata) · [UO.GetLandTilesArray](FR-UO-Topic-world-geometry#uo-getlandtilesarray) · [UO.GetLandTilesArrayEx](FR-UO-Topic-world-geometry#uo-getlandtilesarrayex) |
| Static Tiles | [UO.GetStaticTileAt](FR-UO-Topic-world-geometry#uo-getstatictileat) · [UO.GetStaticTileData](FR-UO-Topic-world-geometry#uo-getstatictiledata) · [UO.GetStaticTiles](FR-UO-Topic-world-geometry#uo-getstatictiles) · [UO.GetStaticTilesArray](FR-UO-Topic-world-geometry#uo-getstatictilesarray) · [UO.GetStaticTilesArrayEx](FR-UO-Topic-world-geometry#uo-getstatictilesarrayex) |
| Tile Flags | [UO.GetTileFlags](FR-UO-Topic-world-geometry#uo-gettileflags) · [UO.ConvertIntegerToFlags](FR-UO-Topic-world-geometry#uo-convertintegertoflags) |
| Tile Height | [UO.GetTileHeight](FR-UO-Topic-world-geometry#uo-gettileheight) |
| Tile Layer | [UO.GetTileLayer](FR-UO-Topic-world-geometry#uo-gettilelayer) |
| Tile Name | [UO.GetTileName](FR-UO-Topic-world-geometry#uo-gettilename) |
| Water Tiles | [UO.IsWaterTile](FR-UO-Topic-world-geometry#uo-iswatertile) |
| Tree Tiles | [UO.IsTreeTile](FR-UO-Topic-world-geometry#uo-istreetile) |
| Mine Tiles | [UO.IsMineTile](FR-UO-Topic-world-geometry#uo-isminetile) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### X / Y / Z

[UO.X](FR-UO-Topic-world-geometry-Part-2#uo-x) · [UO.Y](FR-UO-Topic-world-geometry-Part-2#uo-y) · [UO.Z](FR-UO-Topic-world-geometry-Part-2#uo-z) · [UO.GetX](FR-UO-Topic-world-geometry#uo-getx) · [UO.GetY](FR-UO-Topic-world-geometry#uo-gety) · [UO.GetZ](FR-UO-Topic-world-geometry#uo-getz)

### Distance

[UO.Dist](FR-UO-Topic-world-geometry#uo-dist) · [UO.GetDistance](FR-UO-Topic-world-geometry#uo-getdistance)

### LOS

[UO.CheckLOS](FR-UO-Topic-world-geometry#uo-checklos) · [UO.LOSOptions](FR-UO-Topic-world-geometry#uo-losoptions)

### Numéro mondial

[UO.WorldNum](FR-UO-Topic-world-geometry-Part-2#uo-worldnum) · [UO.GetWorldNum](FR-UO-Topic-world-geometry#uo-getworldnum)

### Cellules du monde / Passabilité

[UO.GetWorldCell](FR-UO-Topic-world-geometry#uo-getworldcell) · [UO.GetMapCell](FR-UO-Topic-world-geometry#uo-getmapcell) · [UO.IsWorldCellPassable](FR-UO-Topic-world-geometry#uo-isworldcellpassable) · [UO.GetSurfaceZ](FR-UO-Topic-world-geometry#uo-getsurfacez) · [UO.GetNextStepZ](FR-UO-Topic-world-geometry#uo-getnextstepz) · [UO.GetWorldTilesArray](FR-UO-Topic-world-geometry#uo-getworldtilesarray)

### Tuiles de terrain

[UO.GetLandscapeTile](FR-UO-Topic-world-geometry#uo-getlandscapetile) · [UO.GetLandTileAt](FR-UO-Topic-world-geometry#uo-getlandtileat) · [UO.GetLandTileData](FR-UO-Topic-world-geometry#uo-getlandtiledata) · [UO.GetLandTilesArray](FR-UO-Topic-world-geometry#uo-getlandtilesarray) · [UO.GetLandTilesArrayEx](FR-UO-Topic-world-geometry#uo-getlandtilesarrayex)

### Tuiles statiques

[UO.GetStaticArt](FR-UO-Topic-world-geometry#uo-getstaticart) · [UO.GetStaticTileAt](FR-UO-Topic-world-geometry#uo-getstatictileat) · [UO.GetStaticTileData](FR-UO-Topic-world-geometry#uo-getstatictiledata) · [UO.GetStaticTiles](FR-UO-Topic-world-geometry#uo-getstatictiles) · [UO.GetStaticTilesArray](FR-UO-Topic-world-geometry#uo-getstatictilesarray) · [UO.GetStaticTilesArrayEx](FR-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [UO.ReadStaticsXY](FR-UO-Topic-world-geometry#uo-readstaticsxy) · [UO.PrivateGetTile](FR-UO-Topic-world-geometry#uo-privategettile) · [UO.GetTileXYM](FR-UO-Topic-world-geometry#uo-gettilexym) · [UO.GetLayerCount](FR-UO-Topic-world-geometry#uo-getlayercount)

### Propriétés des tuiles

[UO.GetTileFlags](FR-UO-Topic-world-geometry#uo-gettileflags) · [UO.GetTileHeight](FR-UO-Topic-world-geometry#uo-gettileheight) · [UO.GetTileLayer](FR-UO-Topic-world-geometry#uo-gettilelayer) · [UO.GetTileName](FR-UO-Topic-world-geometry#uo-gettilename) · [UO.IsWaterTile](FR-UO-Topic-world-geometry#uo-iswatertile) · [UO.IsTreeTile](FR-UO-Topic-world-geometry#uo-istreetile) · [UO.IsMineTile](FR-UO-Topic-world-geometry#uo-isminetile) · [UO.ConvertIntegerToFlags](FR-UO-Topic-world-geometry#uo-convertintegertoflags)

### Statistiques des clients

[UO.AddUserStatic](FR-UO-Topic-world-geometry#uo-adduserstatic) · [UO.ClearUserStatics](FR-UO-Topic-world-geometry#uo-clearuserstatics) · [UO.GetUserStatic](FR-UO-Topic-world-geometry#uo-getuserstatic) · [UO.GetUserStatics](FR-UO-Topic-world-geometry#uo-getuserstatics) · [UO.RemoveUserStatic](FR-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) · [UO.UserStaticExists](FR-UO-Topic-world-geometry-Part-2#uo-userstaticexists)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.GetDistance

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-world-geometry#uo-getdistance)

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(target)))
{
    var distance = UO.GetDistance(target);
    if (Truth(distance <= 2))
    {
        UO.Print("Target is within two tiles");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.IsWorldCellPassable

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-world-geometry#uo-isworldcellpassable)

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

## Parties de la référence

[1](FR-UO-Topic-world-geometry) · [2](FR-UO-Topic-world-geometry-Part-2)

## Référence complète des commandes

---

<a name="uo-adduserstatic"></a>
## UO.AddUserStatic

[Українська](UO-Topic-world-geometry#uo-adduserstatic) · [Русский](RU-UO-Topic-world-geometry#uo-adduserstatic) · [English](EN-UO-Topic-world-geometry#uo-adduserstatic) · [Deutsch](DE-UO-Topic-world-geometry#uo-adduserstatic) · [Français](FR-UO-Topic-world-geometry#uo-adduserstatic) · [Italiano](IT-UO-Topic-world-geometry#uo-adduserstatic) · [Español](ES-UO-Topic-world-geometry#uo-adduserstatic) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-adduserstatic) · [日本語](JA-UO-Topic-world-geometry#uo-adduserstatic) · [한국어](KO-UO-Topic-world-geometry#uo-adduserstatic)

<a name="uo-adduserstatic-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.AddUserStatic(object? arg0, object? arg1);
int UO.AddUserStatic(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Ajoute une entrée statique personnalisée à l'état du script local. Le numérique graphic est utilisé pour la vérification des obstacles locaux par Pathfinder ; l'objet n'est pas créé sur le serveur. Un appel à deux arguments avec du texte non numéroté préserve les valeurs héritées et n'ajoute pas de statique au pathfinder.

<a name="uo-adduserstatic-paramètres"></a>
### Paramètres

- `StaticItem` — valeur numérique graphic ou texte hérité.
- `WorldNum` - index de la carte pour enregistrement ou statique locale.
- `graphic` — ID statique de `0` à `65535`.
- `z` — hauteur. Lorsqu'elle est ajoutée à Pathfinder, la valeur est limitée à la plage signée byte.
- `hue` - hue ; une fois ajouté, limité à la plage de `0` à `65535`.
- `map` — index de la carte ; pour le traitement du gestionnaire, la plage est limitée à `0`–`255`.
- `x` — Statistiques personnalisées du monde X ; int. Le gestionnaire accepte les coordonnées dans la carte actuellement chargée.
- `y` — Statistiques personnalisées du monde Y ; int. Le gestionnaire accepte les coordonnées dans la carte actuellement chargée.

<a name="uo-adduserstatic-valeur-de-retour"></a>
### Valeur de retour

Positif ID de l'entrée créée. Pour la forme à six paramètres, `graphic` négatif, `x`, `y` ou `map`, ainsi que `graphic` au-dessus de `65535` donnent `-1`. ID peut être transmis à `UO.UserStaticExists`, `UO.RemoveUserStatic` ou utilisé pour vérifier/supprimer un enregistrement hérité. Le ID renvoyé en lui-même ne confirme pas que le statique sera visible ou appliqué sur le serveur.

<a name="uo-adduserstatic-comportement"></a>
### Comportement

- - `UO.AddUserStatic('tree', 0)` - puisque `tree` n'est pas un nombre, enregistre une paire de valeurs d'origine en tant qu'enregistrement hérité dans l'état d'exécution ; Pathfinder ne l'utilise pas.
- Un appel à deux paramètres avec le numérique graphic ajoute la statique de ce graphic aux coordonnées actuelles du personnage, avec les caractères `z` et hue `0`.
- L'appel à six paramètres ajoute une statique avec le graphic donné, les coordonnées, l'altitude, hue et la carte. Pathfinding n'en tient compte que sur la carte active et selon les flags graphic dans les données de la tuile client.

Ces entrées sont locales au client de script : elles ne créent pas d'objet de jeu, ne font pas de requête réseau et ne modifient pas les données de fragment.

<a name="uo-adduserstatic-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-adduserstatic-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-adduserstatic-1-enregistrez-la-paire-en-tant-que-données-héritées--le-texte-staticitem-ne-crée-pas-dobstacle-au-pathfinder---scénario-direct"></a>
#### 1. Enregistrez la paire en tant que données héritées ; le texte StaticItem ne crée pas d'obstacle au pathfinder. - scénario direct

**Paramètres et déroulement de l’exécution :**

- Enregistrez la paire en tant que données héritées ; le texte StaticItem ne crée pas d'obstacle au pathfinder.

```csharp
var legacyId = UO.AddUserStatic("tree", 0);
UO.Print(Convert.ToString(legacyId));
```

<a name="uo-adduserstatic-2-le-numérique-graphic-est-ajouté-à-la-position-du-personnage-sur-la-carte-actuelle---fonction-de-script"></a>
#### 2. Le numérique graphic est ajouté à la position du personnage sur la carte actuelle. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le numérique graphic est ajouté à la position du personnage sur la carte actuelle.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
    UO.Print(Convert.ToString(staticId));
    return null;
}
```

<a name="uo-adduserstatic-3-ajoutez-explicitement-le-statique-local-graphic-à-la-position-spécifiée-et-à-la-carte-spécifiée---cours-de-script"></a>
#### 3. Ajoutez explicitement le statique local graphic à la position spécifiée et à la carte spécifiée. - cours de script

**Paramètres et déroulement de l’exécution :**

- Ajoutez explicitement le statique local graphic à la position spécifiée et à la carte spécifiée.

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
        var staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum());
        UO.Print(Convert.ToString(staticId));
        return null;
    }
}
```

---

<a name="uo-checklos"></a>
## UO.CheckLOS

[Українська](UO-Topic-world-geometry#uo-checklos) · [Русский](RU-UO-Topic-world-geometry#uo-checklos) · [English](EN-UO-Topic-world-geometry#uo-checklos) · [Deutsch](DE-UO-Topic-world-geometry#uo-checklos) · [Français](FR-UO-Topic-world-geometry#uo-checklos) · [Italiano](IT-UO-Topic-world-geometry#uo-checklos) · [Español](ES-UO-Topic-world-geometry#uo-checklos) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-checklos) · [日本語](JA-UO-Topic-world-geometry#uo-checklos) · [한국어](KO-UO-Topic-world-geometry#uo-checklos)

<a name="uo-checklos-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.CheckLOS(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Vérifie la praticabilité locale d'une ligne entre deux points de la carte via CheckPortableLineOfSight.

<a name="uo-checklos-paramètres"></a>
### Paramètres

- `Xfrom` — Source X : 0..65535.
- `Yfrom` — Source Y : 0..65535.
- `Zfrom` — Z initial, int.
- `Xto` - Fin X : 0..65535.
- `Yto` - Fin Y : 0..65535.
- `Zto` — Z final, int.
- `WorldNum` - 0..255. Un faisceau de longueur non nulle lit uniquement le _world.Map/World.Map actuellement chargé : via CheckWorldStep vous avez besoin de WorldNum == _world.MapIndex et d'un Player.Pathfinder en direct. Une autre facette n'est pas chargée ou demandée ; il n'y a pas de carte/personnage/éclaireur ou l'étape n'est pas disponible - 0. L'exclusion de X/Y identiques ignore tout le cycle de cellules : avec X/Y dans 0..65535, WorldNum dans 0..255 et abs(Zfrom-Zto)<=20 renvoie 1 même sans carte chargée ou avec un numéro de carte différent. Ceci n’est pas une preuve de géométrie ou d’accessibilité. Le résultat est local, pas une solution serveur LOS.

<a name="uo-checklos-valeur-de-retour"></a>
### Valeur de retour

int 1 — le rayon local a atteint X/Y et la hauteur finale ne diffère de Zto que de 20 ; 0—coordonnées, obstacle ou limite de contrôle invalides.

<a name="uo-checklos-comportement"></a>
### Comportement

- Le faisceau se déplace selon l'algorithme de Bresenham, avec un maximum de pas 4096. Sur chaque cellule, BadLocations, CheckWorldStep et la hauteur renvoyée sont pris en compte.
- Lorsque LosOptions != 0 en plus CheckLosCell est utilisé ; le bit 0x100 vérifie les deux carrés latéraux de la diagonale. La vérification de la géométrie locale ne valide pas les règles LOS spécifiques au serveur et ne déplace rien.
- Le mineur byte (valeur & 0xFF) sélectionne l'algorithme 1..4 ; les autres valeurs du mineur byte dans CheckLosCell utilisent l'algorithme 3. Les algorithmes 1/2 bloquent les murs et les impraticables, 3 en plus NoShoot et 4 activent NoShoot uniquement avec 0x200 et autorisent les obstacles de fenêtre uniquement avec 0x400. Le bit 0x100 vérifie en outre les deux cellules latérales de chaque pas de faisceau diagonal pour tout algorithme sélectionné. value=0 désactive les vérifications supplémentaires CheckLosCell/diagonale, mais BadLocations et CheckWorldStep restent. Par exemple 4+0x100+0x200+0x400 sélectionne personnalisé avec trois indicateurs ; setter préserve l'algorithme int original et non normalisé.
- Un faisceau de longueur non nulle lit uniquement le _world.Map/World.Map actuellement chargé : via CheckWorldStep vous avez besoin de WorldNum == _world.MapIndex et d'un Player.Pathfinder en direct. Une autre facette n'est pas chargée ou demandée ; il n'y a pas de carte/personnage/pathfinder ou l'étape n'est pas disponible - 0. L'exclusion de X/Y identiques ignore tout le cycle de cellules : avec X/Y dans 0..65535, WorldNum dans 0..255 et abs(Zfrom-Zto)<=20 renvoie 1 même sans carte chargée ou avec un numéro de carte différent. Ceci n’est pas une preuve de géométrie ou d’accessibilité. Le résultat est local, pas une solution serveur LOS.
- CheckLosCell contourne le Land/Static/Multi/Item chargé d'une cellule. Blocs de terrain infranchissables avec abs(rayZ-land.Z)<=20. Les drapeaux Statique/Multi/Item ne sont valables que dans la plage tuile.Z-2 .. tuile.Z+max(1,Hauteur)+2; La fenêtre personnalisée autorisée est ignorée jusqu'à ce que Wall/Impassable/NoShoot soit coché. Le faisceau X/Y utilise Bresenham, pas maximum de 4096 ; Z est pris à partir des surfaces CheckWorldStep, non interpolé à Zto, la tolérance de hauteur finale est 20.

<a name="uo-checklos-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-checklos-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.CheckLOS(UO.X(), UO.Y(), UO.Z(), UO.X() + 1, UO.Y(), UO.Z(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-checklos-1-ligne-sur-la-cellule-actuelle---script-direct"></a>
#### 1. Ligne sur la cellule actuelle - script direct

**Paramètres et déroulement de l’exécution :**

- Des points identiques passent dans des limites X/Y/carte acceptables.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var visible = UO.CheckLOS(x,y,z,x,y,z,UO.WorldNum());
UO.Print(Convert.ToString(visible));
```

<a name="uo-checklos-2-vérification-de-la-cellule-adjacente---fonction-de-script"></a>
#### 2. Vérification de la cellule adjacente - fonction de script

**Paramètres et déroulement de l’exécution :**

- La hauteur et la perméabilité de la cellule voisine sont lues sur la carte locale.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var clear = UO.CheckLOS(x, y, z, x + 1, y, z, UO.WorldNum());
    UO.Print(Convert.ToString(clear));
    return null;
}
```

<a name="uo-checklos-3-coordonnée-invalide--classe-de-script"></a>
#### 3. Coordonnée invalide – classe de script

**Paramètres et déroulement de l’exécution :**

- Un X négatif est rejeté avec un résultat de 0 sans passer par la carte.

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
        var clear = UO.CheckLOS(-1, 0, 0, 0, 0, 0, 0);
        UO.Print(Convert.ToString(clear));
        return null;
    }
}
```

---

<a name="uo-clearuserstatics"></a>
## UO.ClearUserStatics

[Українська](UO-Topic-world-geometry#uo-clearuserstatics) · [Русский](RU-UO-Topic-world-geometry#uo-clearuserstatics) · [English](EN-UO-Topic-world-geometry#uo-clearuserstatics) · [Deutsch](DE-UO-Topic-world-geometry#uo-clearuserstatics) · [Français](FR-UO-Topic-world-geometry#uo-clearuserstatics) · [Italiano](IT-UO-Topic-world-geometry#uo-clearuserstatics) · [Español](ES-UO-Topic-world-geometry#uo-clearuserstatics) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-clearuserstatics) · [日本語](JA-UO-Topic-world-geometry#uo-clearuserstatics) · [한국어](KO-UO-Topic-world-geometry#uo-clearuserstatics)

<a name="uo-clearuserstatics-signatures-c"></a>
### Signatures C#

```csharp
void UO.ClearUserStatics();
```

Supprime toutes les entrées d’exécution statique utilisateur et les objets du gestionnaire statique local.

<a name="uo-clearuserstatics-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-clearuserstatics-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-clearuserstatics-comportement"></a>
### Comportement

- State.UserStatics et les objets gestionnaire sont effacés. Les fichiers de carte téléchargés et les éléments réels du serveur ne sont pas supprimés.

<a name="uo-clearuserstatics-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-clearuserstatics-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClearUserStatics");
UO.ClearUserStatics();
```

<a name="uo-clearuserstatics-1-état-clair---script-direct"></a>
#### 1. État clair - script direct

**Paramètres et déroulement de l’exécution :**

- Supprime toutes les entrées d’exécution statique utilisateur et les objets du gestionnaire statique local.

```csharp
UO.ClearUserStatics();
```

<a name="uo-clearuserstatics-2-effacer-après-linstallation---fonction-de-script"></a>
#### 2. Effacer après l'installation - fonction de script

**Paramètres et déroulement de l’exécution :**

- Ajoutez une statique locale sur la cellule actuelle, puis supprimez toutes les statiques personnalisées.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var localStatic = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.WorldNum());
    UO.ClearUserStatics();
    return null;
}
```

<a name="uo-clearuserstatics-3-re-purge---classe-de-script"></a>
#### 3. Re-Purge - Classe de script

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
        UO.ClearUserStatics();
        UO.ClearUserStatics();
        return null;
    }
}
```

---

<a name="uo-convertintegertoflags"></a>
## UO.ConvertIntegerToFlags

[Українська](UO-Topic-world-geometry#uo-convertintegertoflags) · [Русский](RU-UO-Topic-world-geometry#uo-convertintegertoflags) · [English](EN-UO-Topic-world-geometry#uo-convertintegertoflags) · [Deutsch](DE-UO-Topic-world-geometry#uo-convertintegertoflags) · [Français](FR-UO-Topic-world-geometry#uo-convertintegertoflags) · [Italiano](IT-UO-Topic-world-geometry#uo-convertintegertoflags) · [Español](ES-UO-Topic-world-geometry#uo-convertintegertoflags) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-convertintegertoflags) · [日本語](JA-UO-Topic-world-geometry#uo-convertintegertoflags) · [한국어](KO-UO-Topic-world-geometry#uo-convertintegertoflags)

<a name="uo-convertintegertoflags-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.ConvertIntegerToFlags(object? arg0, object? arg1);
```

Analyse un masque numérique d'indicateurs de tuiles en un tableau de noms d'énumération TileFlag.

<a name="uo-convertintegertoflags-paramètres"></a>
### Paramètres

- `Group` - int : seuls 1 ou 2 activent la conversion ; toute autre valeur donne un tableau vide.
- `Value` — Un masque qu'Arg convertit en un bit 32 signé int, puis le pont aboutit à ulong. Pour les indicateurs de bits 64 élevés, cette forme ne préserve pas le masque complet.

<a name="uo-convertintegertoflags-valeur-de-retour"></a>
### Valeur de retour

Tableau de chaînes nommées non nulles TileFlag dont les bits sont entièrement présents dans le masque. Le masque 0 produit un tableau vide.

<a name="uo-convertintegertoflags-comportement"></a>
### Comportement

- Les groupes 1 et 2 utilisent le même Enum.GetValues<TileFlag> plutôt que des répertoires différents. Il s'agit d'une transformation de masque locale ; Les données de tuile ne sont pas demandées.
- L'enregistrement API utilise object?, mais le répartiteur Arg(1) envoie int. Le signe négatif int s'étend lorsqu'il est converti en ulong. GetTileFlags renvoie également uniquement les bits faibles 32 tels que signés int : cette paire compatible ne fournit pas le contrat complet de données de tuiles 64 bits.

<a name="uo-convertintegertoflags-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-convertintegertoflags-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.ConvertIntegerToFlags(1, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-convertintegertoflags-1-masque-nul---script-direct"></a>
#### 1. Masque nul - script direct

**Paramètres et déroulement de l’exécution :**

- Aucun flag non nul n'est présent dans le masque 0.

```csharp
var flags = UO.ConvertIntegerToFlags(1,0);
UO.Print(Convert.ToString(ArrayLength(flags)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-convertintegertoflags-2-masque-de-bits-bas---fonction-de-script"></a>
#### 2. Masque de bits bas - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Le tableau contient les vrais noms TileFlag du masque sélectionné.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var flags = UO.ConvertIntegerToFlags(2, 1);
    for (int i = (int)(0); i <= ArrayLength(flags) - 1; i += (int)(1))
    {
        UO.Print(flags[i]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-convertintegertoflags-3-groupe-invalide--classe-de-script"></a>
#### 3. Groupe invalide – Classe de script

**Paramètres et déroulement de l’exécution :**

- Le groupe 0 n'est pas accepté par cette commande et renvoie un tableau vide.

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
        var flags = UO.ConvertIntegerToFlags(0, 1);
        UO.Print(Convert.ToString(ArrayLength(flags)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-dist"></a>
## UO.Dist

[Українська](UO-Topic-world-geometry#uo-dist) · [Русский](RU-UO-Topic-world-geometry#uo-dist) · [English](EN-UO-Topic-world-geometry#uo-dist) · [Deutsch](DE-UO-Topic-world-geometry#uo-dist) · [Français](FR-UO-Topic-world-geometry#uo-dist) · [Italiano](IT-UO-Topic-world-geometry#uo-dist) · [Español](ES-UO-Topic-world-geometry#uo-dist) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-dist) · [日本語](JA-UO-Topic-world-geometry#uo-dist) · [한국어](KO-UO-Topic-world-geometry#uo-dist)

<a name="uo-dist-signatures-c"></a>
### Signatures C#

```csharp
int UO.Dist(object? arg0, object? arg1, object? arg2, object? arg3);
```

Calcule la distance en cellules entre deux points du monde : la plus grande des différences absolues entre X et Y.

<a name="uo-dist-paramètres"></a>
### Paramètres

- `Xfrom` — Coordonnée X du point de départ.
- `Yfrom` — Coordonnée Y du point de départ.
- `Xto` — La coordonnée d'affectation X.
- `Yto` — La coordonnée d'affectation Y.

<a name="uo-dist-valeur-de-retour"></a>
### Valeur de retour

int — distance en cellules, non négative pour les coordonnées valides. 0 signifie le même XY, 1 - une cellule. C'est une quantité, pas un signe de réussite. Une distance de comparaison distincte <= 2 renvoie bool true ou false ; la distance elle-même reste int.

<a name="uo-dist-comportement"></a>
### Comportement

- Calculez uniquement les coordonnées : pas de lots, pas d'attente, pas de chargement de carte, pas de vérification d'obstacles, pas de Z, pas de carte du monde. L'équipe ne recherche pas de parcours praticable et ne garantit pas la réalisation de l'objectif. Les points doivent appartenir au même système de coordonnées ; éviter les obstacles peut allonger le chemin.
- Les quatre paramètres sont nécessaires. Envoyez les coordonnées mondiales int dans la plage documentée 0..65535. object ? dans la signature indique un adaptateur universel, pas le ID de l'article. Ces commandes n'ont pas de valeurs par défaut, de coordonnées à l'intérieur du coffre, de cinquième Z et de surcharge avec un seul objet.
- Formule : Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Lorsque vous réorganisez les points, le résultat est le même. Ce n'est pas la distance euclidienne, ni la somme des différences, ni le nombre de pas pour contourner un obstacle.

<a name="uo-dist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-dist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Dist(100, 100, 103, 104);
UO.Print("Dist: " + Convert.ToString(result));
```

<a name="uo-dist-1-calcul-direct---script-direct"></a>
#### 1. Calcul direct - script direct

**Paramètres et déroulement de l’exécution :**

- De (100,100) à (103,104) : les différences absolues sont 3 et 4, avec un maximum de 4. Les retours principaux int 4.
- int — distance en cellules, non négative pour les coordonnées valides. 0 signifie le même XY, 1 - une cellule. C'est une quantité, pas un signe de réussite. Une distance de comparaison distincte <= 2 renvoie bool true ou false ; la distance elle-même reste int.
- Formule : Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Lorsque vous réorganisez les points, le résultat est le même. Ce n'est pas la distance euclidienne, ni la somme des différences, ni le nombre de pas pour contourner un obstacle.

```csharp
return UO.Dist(100,100,103,104);
```

<a name="uo-dist-2-vérifier-correctement-le-résultat-est-une-fonction-du-script"></a>
#### 2. Vérifier correctement le résultat est une fonction du script

**Paramètres et déroulement de l’exécution :**

- De (100,100) à (101,99) la distance est de 1. Une comparaison distincte de la distance <=2 donne true=1. Main renvoie "1:1" : la première unité est la distance, la seconde est le résultat logique de la comparaison.
- int — distance en cellules, non négative pour les coordonnées valides. 0 signifie le même XY, 1 - une cellule. C'est une quantité, pas un signe de réussite. Une distance de comparaison distincte <= 2 renvoie bool true ou false ; la distance elle-même reste int.
- Formule : Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Lorsque vous réorganisez les points, le résultat est le même. Ce n'est pas la distance euclidienne, ni la somme des différences, ni le nombre de pas pour contourner un obstacle.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var distance = UO.Dist(100, 100, 101, 99);
    var close = distance <= 2;
    return Convert.ToString(distance) + ":" + Convert.ToString(close);
    return null;
}
```

<a name="uo-dist-3-analyse-complète-du-script---classe-de-script"></a>
#### 3. Analyse complète du script - classe de script

**Paramètres et déroulement de l’exécution :**

- UO.Dist renvoie 4. RebuildTileDistance calcule les différences via Abs, les compare et renvoie la plus grande, tout comme 4. Principal renvoie "4:4". L'assistant est entièrement représenté dans l'exemple et n'est pas une autre commande moteur.
- int — distance en cellules, non négative pour les coordonnées valides. 0 signifie le même XY, 1 - une cellule. C'est une quantité, pas un signe de réussite. Une distance de comparaison distincte <= 2 renvoie bool true ou false ; la distance elle-même reste int.
- Formule : Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Lorsque vous réorganisez les points, le résultat est le même. Ce n'est pas la distance euclidienne, ni la somme des différences, ni le nombre de pas pour contourner un obstacle.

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
        var actual = UO.Dist(100, 100, 103, 104);
        var rebuilt = RebuildTileDistance(100, 100, 103, 104);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildTileDistance(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Math.Abs(Xto - Xfrom);
        var dy = Math.Abs(Yto - Yfrom);
        if (Truth(dx > dy))
        {
            return dx;
        }

        return dy;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getdistance"></a>
## UO.GetDistance

[Українська](UO-Topic-world-geometry#uo-getdistance) · [Русский](RU-UO-Topic-world-geometry#uo-getdistance) · [English](EN-UO-Topic-world-geometry#uo-getdistance) · [Deutsch](DE-UO-Topic-world-geometry#uo-getdistance) · [Français](FR-UO-Topic-world-geometry#uo-getdistance) · [Italiano](IT-UO-Topic-world-geometry#uo-getdistance) · [Español](ES-UO-Topic-world-geometry#uo-getdistance) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getdistance) · [日本語](JA-UO-Topic-world-geometry#uo-getdistance) · [한국어](KO-UO-Topic-world-geometry#uo-getdistance)

<a name="uo-getdistance-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetDistance(object? arg0);
int UO.GetDistance(object? arg0, object? arg1);
int UO.GetDistance(object? arg0, object? arg1, object? arg2);
int UO.GetDistance(object? arg0, object? arg1, object? arg2, object? arg3);
```

Mesure la distance dans les cellules en fonction des différences X/Y maximales. Il s’agit d’une estimation géométrique sans recherche de chemin.

<a name="uo-getdistance-paramètres"></a>
### Paramètres

- `id` — Un argument : serial ou l'alias de l'objet chargé, la distance à laquelle vous souhaitez accéder.
- `ObjID` — Un argument : serial ou l'alias de l'objet chargé, la distance à laquelle vous souhaitez accéder.
- `x` — Deux arguments : destination mondiale. Le début est GetX(self), GetY(self).
- `y` — Deux arguments : destination mondiale. Le début est GetX(self), GetY(self).
- `id1` - Sous forme de trois arguments - serial/alias de l'objet dont les coordonnées servent d'origine.
- `x1` — Sous forme de quatre arguments, les coordonnées de l'origine. Aucun objet n'est nécessaire pour ce formulaire.
- `y1` — Sous forme de quatre arguments, les coordonnées de l'origine. Aucun objet n'est nécessaire pour ce formulaire.
- `x2` — Dans les formulaires avec trois/quatre arguments, les coordonnées de fin. Ne les confondez pas avec serial du deuxième objet.
- `y2` — Dans les formulaires avec trois/quatre arguments, les coordonnées de fin. Ne les confondez pas avec serial du deuxième objet.

<a name="uo-getdistance-valeur-de-retour"></a>
### Valeur de retour

int - max(abs(x2-x1), abs(y2-y1)) : horizontale, verticale et diagonale par rapport à une cellule adjacente ont une distance 1. La hauteur Z et les obstacles ne sont pas pris en compte. Pour l'inconnu serial, la forme à un argument renvoie 0 ; pour un objet existant en l'absence de caractère - 65535. Pour l'id1 inconnu, la forme à trois arguments utilise (0,0), alors vérifiez d'abord Exists(id1).

<a name="uo-getdistance-comportement"></a>
### Comportement

- La forme d'objet unique utilise le centre de portée World.RangeSize actuel et la dernière position dans la file d'attente des pas de la foule en mouvement. Lors du déplacement, le résultat peut différer du calcul via GetX/GetY.
- Les formulaires de coordonnées fonctionnent avec les numéros transmis. Pour les coordonnées du jeu, utilisez la plage 0..65535 ; les valeurs int extrêmes et le dépassement de différence ne sont pas des coordonnées prises en charge.
- L'équipe ne promet pas que l'objectif sera réalisable. Pour vous déplacer, vous avez besoin de MoveXY/NewMoveXY et de vérifier son résultat ; les murs peuvent allonger le chemin réel.

<a name="uo-getdistance-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getdistance-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetDistance("lasttarget");
UO.Print("GetDistance: " + Convert.ToString(result));
```

<a name="uo-getdistance-1-vérifier-la-plage-par-rapport-à-la-cible---script-direct"></a>
#### 1. Vérifier la plage par rapport à la cible - script direct

**Paramètres et déroulement de l’exécution :**

- la cible est serial, pas type. La vérification Exists empêche que le zéro d'un objet inconnu soit confondu avec une cible proche.
- distance<=2 vérifie la plage X/Y. La visibilité et la praticabilité sont vérifiées séparément.

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(target)))
{
    var distance = UO.GetDistance(target);
    if (Truth(distance <= 2))
    {
        UO.Print("Target is within two tiles");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getdistance-2-distance-entre-deux-points---fonction-script"></a>
#### 2. Distance entre deux points - fonction script

**Paramètres et déroulement de l’exécution :**

- x1=100, y1=200, x2=103, y2=204. Les différences sont 3 et 4.
- Le résultat est 4, pas 7 et non pas l'euclidien 5.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var distance = UO.GetDistance(100, 200, 103, 204);
    UO.Print(Convert.ToString(distance));
    return null;
}
```

<a name="uo-getdistance-3-partez-dun-objet-et-de-votre-personnage---classe-de-script"></a>
#### 3. Partez d'un objet et de votre personnage - classe de script

**Paramètres et déroulement de l’exécution :**

- Les deux arguments x/y utilisent la position actuelle self. Les trois arguments id1/x2/y2 vous permettent de spécifier explicitement l'objet de départ.
- A position constante, les deux quantités sont égales à 3. Les coordonnées doivent rester dans les limites de la carte.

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
        var x = UO.GetX() + 3;
        var y = UO.GetY() + 1;
        var fromSelf = UO.GetDistance(x, y);
        var fromObject = UO.GetDistance("self", x, y);
        UO.Print(Convert.ToString(fromSelf) + " / " + Convert.ToString(fromObject));
        return null;
    }
}
```

---

<a name="uo-getlandtileat"></a>
## UO.GetLandTileAt

[Українська](UO-Topic-world-geometry#uo-getlandtileat) · [Русский](RU-UO-Topic-world-geometry#uo-getlandtileat) · [English](EN-UO-Topic-world-geometry#uo-getlandtileat) · [Deutsch](DE-UO-Topic-world-geometry#uo-getlandtileat) · [Français](FR-UO-Topic-world-geometry#uo-getlandtileat) · [Italiano](IT-UO-Topic-world-geometry#uo-getlandtileat) · [Español](ES-UO-Topic-world-geometry#uo-getlandtileat) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getlandtileat) · [日本語](JA-UO-Topic-world-geometry#uo-getlandtileat) · [한국어](KO-UO-Topic-world-geometry#uo-getlandtileat)

<a name="uo-getlandtileat-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetLandTileAt(object? arg0, object? arg1);
dynamic UO.GetLandTileAt(object? arg0, object? arg1, object? arg2);
```

Renvoie l'enregistrement foncier étendu de la cellule sélectionnée.

<a name="uo-getlandtileat-paramètres"></a>
### Paramètres

- `x` — Cellule X de la carte actuellement chargée ; coordonnée mondiale, pas position à l'intérieur du gump.
- `y` — Cellule Y de la carte actuellement chargée ; coordonnée mondiale, pas position à l'intérieur du gump.
- `map` — Numéro de carte. Si cet argument n'est pas présent dans le formulaire sélectionné, la carte actuelle est utilisée. Le vrai client lit uniquement les tuiles de la carte actuellement chargée.

<a name="uo-getlandtileat-valeur-de-retour"></a>
### Valeur de retour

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

Un tableau vide `[]` signifie aucune entrée ou une carte/cellule inaccessible. Pour GetStaticTileAt, un indice négatif/trop grand produit également `[]` ; Le dépassement d'index ne sélectionne pas l'entrée de quelqu'un d'autre.

<a name="uo-getlandtileat-comportement"></a>
### Comportement

- Les données font référence à la carte actuellement chargée. Une autre carte ou une cellule inaccessible entraîne un tableau vide. Les requêtes directes de tuiles peuvent en outre signaler des discordances de carte ; GetWorldCell et GetWorldTilesArray renvoient immédiatement un tableau vide sans un tel message.
- Les indices de tableau commencent par 0. Vérifiez ArrayLength avant de lire le champ. Z représente l'altitude du monde ; layer est la propriété d'équipement de TileData et Index est le numéro de série de l'entrée de cellule.

<a name="uo-getlandtileat-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getlandtileat-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetLandTileAt(UO.GetX(), UO.GetY());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlandtileat-1-lire-le-type-z-et-le-calque-séparément---script-direct"></a>
#### 1. Lire le type, Z et le calque séparément - script direct

**Paramètres et déroulement de l’exécution :**

- x/y — position du caractère ; la carte est abaissée et sélectionnée automatiquement. Pour GetStaticTileAt index=0 signifie la première entrée.
- Les champs [2], [5], [9] ont des significations différentes ; tous sont lus uniquement après avoir vérifié la longueur de 11.

```csharp
var tile = UO.GetLandTileAt(UO.GetX(), UO.GetY());
if (Truth(ArrayLength(tile) == 11))
{
    UO.Print("Type: " + Convert.ToString(tile[2]));
    UO.Print("World Z: " + Convert.ToString(tile[5]));
    UO.Print("Equipment layer: " + Convert.ToString(tile[9]));
}
else
{
    UO.Print("Tile is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandtileat-2-obtenir-le-nom-et-la-hauteur-graphic---fonction-de-script"></a>
#### 2. Obtenir le nom et la hauteur graphic - fonction de script

**Paramètres et déroulement de l’exécution :**

- Les mêmes coordonnées sont utilisées ; GetStaticTileAt lit index=0.
- Tile[8] est la chaîne de nom, Tile[10] est la dimension de hauteur de TileData, pas la base Z.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tile = UO.GetLandTileAt(UO.GetX(), UO.GetY());
    if (Truth(ArrayLength(tile) == 11))
    {
        UO.Print(tile[8]);
        UO.Print("Graphic height: " + Convert.ToString(tile[10]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandtileat-3-préparer-la-cible-par-type-et-coordonnées---classe-de-script"></a>
#### 3. Préparer la cible par type et coordonnées - classe de script

**Paramètres et déroulement de l’exécution :**

- WaitTargetTile reçoit graphic, x, y, z des champs 2…5.
- Ce n'est qu'une préparation pour le prochain objectif. L'exemple ne déclenche pas d'outil ou de sort. serial=0 pour la statique ne doit pas être transmis comme ID de l'élément.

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
        var tile = UO.GetLandTileAt(UO.GetX(), UO.GetY());
        if (Truth(ArrayLength(tile) == 11))
        {
            UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5]);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getlandtiledata"></a>
## UO.GetLandTileData

[Українська](UO-Topic-world-geometry#uo-getlandtiledata) · [Русский](RU-UO-Topic-world-geometry#uo-getlandtiledata) · [English](EN-UO-Topic-world-geometry#uo-getlandtiledata) · [Deutsch](DE-UO-Topic-world-geometry#uo-getlandtiledata) · [Français](FR-UO-Topic-world-geometry#uo-getlandtiledata) · [Italiano](IT-UO-Topic-world-geometry#uo-getlandtiledata) · [Español](ES-UO-Topic-world-geometry#uo-getlandtiledata) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getlandtiledata) · [日本語](JA-UO-Topic-world-geometry#uo-getlandtiledata) · [한국어](KO-UO-Topic-world-geometry#uo-getlandtiledata)

<a name="uo-getlandtiledata-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetLandTileData(object? arg0);
```

Lit l'enregistrement de référence foncière étendu à partir des données de tuiles.

<a name="uo-getlandtiledata-paramètres"></a>
### Paramètres

- `Tile` est une entrée Graphique/type, pas serial et pas un index dans une cellule. La table des terrains est choisie par le nom de l'équipe lui-même.

<a name="uo-getlandtiledata-valeur-de-retour"></a>
### Valeur de retour

Tableau de champs 7 pour un graphic valide. Tous les champs int sauf nom (string) :

- `[0] graphic` — Enregistrements graphic/type.
- `[1] flags` — bits d'indicateur 32 d'ordre inférieur.
- `[2] name` - nom de Tiledata (string).
- `[3] texId` - ID textures de sol.
- `[4] wet` — 1 si humide est installé, sinon 0.
- `[5] impassable` — 1 si infranchissable, sinon 0.
- `[6] noDiagonal` — 1 si noDiagonal, sinon 0.

Pour un graphic invalide, il n'y a pas de propriétés de référence : un court tableau `[переданный graphic, 0, ""]` est renvoyé. Vérifiez toute la longueur avant de lire les propriétés. Ce n'est pas un enregistrement Pascal ou une liste d'objets.

<a name="uo-getlandtiledata-comportement"></a>
### Comportement

- La commande lit les données des tuiles et ne nécessite aucun élément avec ce graphic dans le monde. Les indicateurs décrivent la ressource ; le résultat ne remplace pas une vérification complète de l'itinéraire.

<a name="uo-getlandtiledata-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getlandtiledata-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetLandTileData(0x0003);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlandtiledata-1-lire-le-nom-de-lentrée---script-direct"></a>
#### 1. Lire le nom de l'entrée - script direct

**Paramètres et déroulement de l’exécution :**

- Tile est le graphic numérique de la table sélectionnée.
- data[2] contient le nom. La vérification de la longueur sépare une entrée complète d'une entrée courte d'un graphic invalide.

```csharp
var data = UO.GetLandTileData(0x0003);
if (Truth(ArrayLength(data) == 7))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandtiledata-2-vérifier-lindicateur-booléen-individuel---fonction-de-script"></a>
#### 2. Vérifier l'indicateur booléen individuel - Fonction de script

**Paramètres et déroulement de l’exécution :**

- data[5] est un champ infranchissable distinct : 1 (condition remplie), 0 (condition non remplie).
- Ce test ne prend pas en compte les autres objets de la cellule ni les capacités du personnage.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var data = UO.GetLandTileData(0x0003);
    if (Truth(ArrayLength(data) == 7))
    {
        if (Truth(data[5]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandtiledata-3-imprimer-graphic-et-le-masque-de-drapeau-général---classe-de-script"></a>
#### 3. Imprimer graphic et le masque de drapeau général - classe de script

**Paramètres et déroulement de l’exécution :**

- data[0] répète le graphic transmis, data[1] est un masque de drapeau général.
- Le masque peut contenir plusieurs bits à la fois ; sa valeur numérique n'est pas serial.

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
        var data = UO.GetLandTileData(0x0003);
        if (Truth(ArrayLength(data) == 7))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getlandtilesarray"></a>
## UO.GetLandTilesArray

[Українська](UO-Topic-world-geometry#uo-getlandtilesarray) · [Русский](RU-UO-Topic-world-geometry#uo-getlandtilesarray) · [English](EN-UO-Topic-world-geometry#uo-getlandtilesarray) · [Deutsch](DE-UO-Topic-world-geometry#uo-getlandtilesarray) · [Français](FR-UO-Topic-world-geometry#uo-getlandtilesarray) · [Italiano](IT-UO-Topic-world-geometry#uo-getlandtilesarray) · [Español](ES-UO-Topic-world-geometry#uo-getlandtilesarray) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getlandtilesarray) · [日本語](JA-UO-Topic-world-geometry#uo-getlandtilesarray) · [한국어](KO-UO-Topic-world-geometry#uo-getlandtilesarray)

<a name="uo-getlandtilesarray-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetLandTilesArray(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Recherche les tuiles de terrain à graphic/type dans un rectangle.

<a name="uo-getlandtilesarray-paramètres"></a>
### Paramètres

- `Xmin` — Coordonnées mondiales de deux angles inclus ; 0..65535. Les angles réarrangés sont normalisés. Zone ne dépassant pas les cellules 1 000 000 ; des limites non valides provoquent une erreur de script avant la lecture de la carte.
- `Ymin` — Coordonnées mondiales de deux angles inclus ; 0..65535. Les angles réarrangés sont normalisés. Zone ne dépassant pas les cellules 1 000 000 ; des limites non valides provoquent une erreur de script avant la lecture de la carte.
- `Xmax` — Coordonnées mondiales de deux angles inclus ; 0..65535. Les angles réarrangés sont normalisés. Zone ne dépassant pas les cellules 1 000 000 ; des limites non valides provoquent une erreur de script avant la lecture de la carte.
- `Ymax` — Coordonnées mondiales de deux angles inclus ; 0..65535. Les angles réarrangés sont normalisés. Zone ne dépassant pas les cellules 1 000 000 ; des limites non valides provoquent une erreur de script avant la lecture de la carte.
- `WorldNum` — Carte/facette 0..255 ; utilisez UO.WorldNum(). Une autre carte donne un tableau vide. Si la carte change entre les morceaux, le résultat partiel est ignoré.
- `TileType` - Une tuile graphic/type, généralement 0..65535 ; ce n'est pas serial. 0 est l'exact graphic 0, -1 ne signifie aucun type. Un type incompatible donne un résultat vide.

<a name="uo-getlandtilesarray-valeur-de-retour"></a>
### Valeur de retour

Tableau d'entrées [graphic, X, Y, Z] ; tous les champs int. graphic - type de la terre, Z - sa fondation. Aucune correspondance : tableau vide. La quantité est ArrayLength(résultat), pas le résultat lui-même. Les indices commencent par 0. Il ne s'agit pas d'un enregistrement bool, serial ou Pascal ; il n'y a pas de septième paramètre de sortie.

<a name="uo-getlandtilesarray-comportement"></a>
### Comportement

- Les données locales sont lues. La recherche ne modifie pas FindItem/FindCount et n'effectue pas de commande de déplacement, de cible ou de réseau.
- Ordre : X ascendant, dans X - Y ascendant. Les enregistrements d'une cellule préservent l'ordre du pont ; il n'est pas trié par distance ou par hauteur.
- La recherche est traitée par morceaux allant jusqu'à 32 cellules avec un budget souple d'environ 1 ms. L'annulation est vérifiée entre les portions. Une cellule complexe ou une lecture à froid peut dépasser le budget. Il est préférable de diviser une grande surface ; le monde peut changer en lisant.

<a name="uo-getlandtilesarray-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getlandtilesarray-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetLandTilesArray(UO.GetX(), UO.GetY(), UO.GetX() + 2, UO.GetY() + 2, UO.WorldNum(), 0x0003);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlandtilesarray-1-rechercher-à-proximité-dun-personnage---script-direct"></a>
#### 1. Rechercher à proximité d'un personnage - script direct

**Paramètres et déroulement de l’exécution :**

- x/y — position self, carte — carte actuelle. La région 3×3 comprend les limites. Dans Ex, deux type sont transmis, sous forme normale un. Modifiez les échantillons en fonction de vos ressources ; c'est un objet graphic, pas un objet ID.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetLandTilesArray(x, y, x + 2, y + 2, map, 0x0003);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getlandtilesarray-2-angles-réorganisés-et-sortie-de-tous-les-champs---fonction-script"></a>
#### 2. Angles réorganisés et sortie de tous les champs - fonction script

**Paramètres et déroulement de l’exécution :**

- La région 2×2 est transférée du plus grand angle au plus petit. L'algorithme lui-même normalise les limites. ligne - un enregistrement ; PrintTile est déclaré dans son intégralité et ne formate que les nombres, sans rien déplacer. graphic - type, x/y - coordonnées, z - hauteur, hue - couleur. Pour les terrains, un conditionnel hue=0 est passé : il n'y a pas de champ de couleur dans le registre foncier.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetLandTilesArray(x + 1, y + 1, x, y, map, 0x0003);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], 0);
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

<a name="uo-getlandtilesarray-3-ré-interrogation-avec-limite-de-tentatives---classe-de-script"></a>
#### 3. Ré-interrogation avec limite de tentatives - Classe de script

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
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetLandTilesArray(x, y, x, y, map, 0x0003);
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

---

<a name="uo-getlandtilesarrayex"></a>
## UO.GetLandTilesArrayEx

[Українська](UO-Topic-world-geometry#uo-getlandtilesarrayex) · [Русский](RU-UO-Topic-world-geometry#uo-getlandtilesarrayex) · [English](EN-UO-Topic-world-geometry#uo-getlandtilesarrayex) · [Deutsch](DE-UO-Topic-world-geometry#uo-getlandtilesarrayex) · [Français](FR-UO-Topic-world-geometry#uo-getlandtilesarrayex) · [Italiano](IT-UO-Topic-world-geometry#uo-getlandtilesarrayex) · [Español](ES-UO-Topic-world-geometry#uo-getlandtilesarrayex) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getlandtilesarrayex) · [日本語](JA-UO-Topic-world-geometry#uo-getlandtilesarrayex) · [한국어](KO-UO-Topic-world-geometry#uo-getlandtilesarrayex)

<a name="uo-getlandtilesarrayex-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetLandTilesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Recherche les tuiles de terrain à graphic/type dans un rectangle.

<a name="uo-getlandtilesarrayex-paramètres"></a>
### Paramètres

- `Xmin` — Coordonnées mondiales de deux angles inclus ; 0..65535. Les angles réarrangés sont normalisés. Zone ne dépassant pas les cellules 1 000 000 ; des limites non valides provoquent une erreur de script avant la lecture de la carte.
- `Ymin` — Coordonnées mondiales de deux angles inclus ; 0..65535. Les angles réarrangés sont normalisés. Zone ne dépassant pas les cellules 1 000 000 ; des limites non valides provoquent une erreur de script avant la lecture de la carte.
- `Xmax` — Coordonnées mondiales de deux angles inclus ; 0..65535. Les angles réarrangés sont normalisés. Zone ne dépassant pas les cellules 1 000 000 ; des limites non valides provoquent une erreur de script avant la lecture de la carte.
- `Ymax` — Coordonnées mondiales de deux angles inclus ; 0..65535. Les angles réarrangés sont normalisés. Zone ne dépassant pas les cellules 1 000 000 ; des limites non valides provoquent une erreur de script avant la lecture de la carte.
- `WorldNum` — Carte/facette 0..255 ; utilisez UO.WorldNum(). Une autre carte donne un tableau vide. Si la carte change entre les morceaux, le résultat partiel est ignoré.
- `TileTypes` — Tableau de graphic/type numériques ; chaque type correspondant est activé. La répétition de type ne duplique pas les entrées. Le scalaire est également considéré comme un type. Un tableau vide signifie tout type ; un tableau d'un 0 recherche uniquement 0.

<a name="uo-getlandtilesarrayex-valeur-de-retour"></a>
### Valeur de retour

Tableau d'entrées [graphic, X, Y, Z] ; tous les champs int. graphic - type de la terre, Z - sa fondation. Aucune correspondance : tableau vide. La quantité est ArrayLength(résultat), pas le résultat lui-même. Les indices commencent par 0. Il ne s'agit pas d'un enregistrement bool, serial ou Pascal ; il n'y a pas de septième paramètre de sortie.

<a name="uo-getlandtilesarrayex-comportement"></a>
### Comportement

- Les données locales sont lues. La recherche ne modifie pas FindItem/FindCount et n'effectue pas de commande de déplacement, de cible ou de réseau.
- Ordre : X ascendant, dans X - Y ascendant. Les enregistrements d'une cellule préservent l'ordre du pont ; il n'est pas trié par distance ou par hauteur.
- La recherche est traitée par morceaux allant jusqu'à 32 cellules avec un budget souple d'environ 1 ms. L'annulation est vérifiée entre les portions. Une cellule complexe ou une lecture à froid peut dépasser le budget. Il est préférable de diviser une grande surface ; le monde peut changer en lisant.

<a name="uo-getlandtilesarrayex-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getlandtilesarrayex-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetLandTilesArrayEx(UO.X(), UO.Y(), UO.X() + 1, UO.Y() + 1, UO.WorldNum(), new[] { 0x0003 });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlandtilesarrayex-1-rechercher-à-proximité-dun-personnage---script-direct"></a>
#### 1. Rechercher à proximité d'un personnage - script direct

**Paramètres et déroulement de l’exécution :**

- x/y — position self, carte — carte actuelle. La région 3×3 comprend les limites. Dans Ex, deux type sont transmis, sous forme normale un. Modifiez les échantillons en fonction de vos ressources ; c'est un objet graphic, pas un objet ID.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0003;
types[1] = 0x0004;
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetLandTilesArrayEx(x, y, x + 2, y + 2, map, types);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getlandtilesarrayex-2-angles-réorganisés-et-sortie-de-tous-les-champs---fonction-script"></a>
#### 2. Angles réorganisés et sortie de tous les champs - fonction script

**Paramètres et déroulement de l’exécution :**

- La région 2×2 est transférée du plus grand angle au plus petit. L'algorithme lui-même normalise les limites. ligne - un enregistrement ; PrintTile est déclaré dans son intégralité et ne formate que les nombres, sans rien déplacer. graphic - type, x/y - coordonnées, z - hauteur, hue - couleur. Pour les terrains, un conditionnel hue=0 est passé : il n'y a pas de champ de couleur dans le registre foncier.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] types = new dynamic[checked((int)(1) + 1)];
    types[0] = 0x0003;
    types[1] = 0x0004;
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetLandTilesArrayEx(x + 1, y + 1, x, y, map, types);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], 0);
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

<a name="uo-getlandtilesarrayex-3-ré-interrogation-avec-limite-de-tentatives---classe-de-script"></a>
#### 3. Ré-interrogation avec limite de tentatives - Classe de script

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
        types[0] = 0x0003;
        types[1] = 0x0004;
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetLandTilesArrayEx(x, y, x, y, map, types);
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

---

<a name="uo-getlandscapetile"></a>
## UO.GetLandscapeTile

[Українська](UO-Topic-world-geometry#uo-getlandscapetile) · [Русский](RU-UO-Topic-world-geometry#uo-getlandscapetile) · [English](EN-UO-Topic-world-geometry#uo-getlandscapetile) · [Deutsch](DE-UO-Topic-world-geometry#uo-getlandscapetile) · [Français](FR-UO-Topic-world-geometry#uo-getlandscapetile) · [Italiano](IT-UO-Topic-world-geometry#uo-getlandscapetile) · [Español](ES-UO-Topic-world-geometry#uo-getlandscapetile) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getlandscapetile) · [日本語](JA-UO-Topic-world-geometry#uo-getlandscapetile) · [한국어](KO-UO-Topic-world-geometry#uo-getlandscapetile)

<a name="uo-getlandscapetile-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetLandscapeTile(object? arg0, object? arg1, object? arg2);
```

Lit le terrain d'une cellule de la carte actuelle.

<a name="uo-getlandscapetile-paramètres"></a>
### Paramètres

- `x` — Cellule X de la carte actuellement chargée ; coordonnée mondiale, pas position à l'intérieur du gump.
- `y` — Cellule Y de la carte actuellement chargée ; coordonnée mondiale, pas position à l'intérieur du gump.
- `map` — Numéro de carte. Si cet argument n'est pas présent dans le formulaire sélectionné, la carte actuelle est utilisée. Le vrai client lit uniquement les tuiles de la carte actuellement chargée.

<a name="uo-getlandscapetile-valeur-de-retour"></a>
### Valeur de retour

Tableau de trois terrains int : `[0] graphic` - type ; `[1] z` — altitude mondiale de la terre ; `[2] flags` — bits faibles 32 des indicateurs de données de tuile. Si la carte/tuile n'est pas disponible ou s'il n'y a pas de terrain, un tableau vide `[]` est renvoyé. Il s'agit d'un enregistrement plat, pas d'une liste de trois tuiles.

<a name="uo-getlandscapetile-comportement"></a>
### Comportement

- Les données font référence à la carte actuellement chargée. Une autre carte ou une cellule inaccessible entraîne un tableau vide. Les requêtes directes de tuiles peuvent en outre signaler des discordances de carte ; GetWorldCell et GetWorldTilesArray renvoient immédiatement un tableau vide sans un tel message.
- Les indices de tableau commencent par 0. Vérifiez ArrayLength avant de lire le champ. Z représente l'altitude du monde ; layer est la propriété d'équipement de TileData et Index est le numéro de série de l'entrée de cellule.

<a name="uo-getlandscapetile-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getlandscapetile-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlandscapetile-1-montrer-le-sol-sous-le-personnage---script-direct"></a>
#### 1. Montrer le sol sous le personnage - script direct

**Paramètres et déroulement de l’exécution :**

- x/y sont pris à partir de la position du personnage ; map=WorldNum() sélectionne la carte actuelle.
- La présence de trois champs est vérifiée avant indexation ; terrain[0] - graphic, terrain[1] - Z.

```csharp
var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
if (Truth(ArrayLength(land) >= 3))
{
    UO.Print("Graphic: " + Convert.ToString(land[0]));
    UO.Print("Ground Z: " + Convert.ToString(land[1]));
}
else
{
    UO.Print("Land is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandscapetile-2-comparer-la-hauteur-de-la-cellule-voisine---fonction-de-script"></a>
#### 2. Comparer la hauteur de la cellule voisine - fonction de script

**Paramètres et déroulement de l’exécution :**

- x+1 est une cellule voisine, y et map sont conservés.
- deltaZ compare le terrain et le caractère. Il ne s'agit pas d'un test de réussite : les ponts et la statique sont comptés séparément.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var land = UO.GetLandscapeTile(UO.GetX() + 1, UO.GetY(), UO.WorldNum());
    if (Truth(ArrayLength(land) >= 3))
    {
        var deltaZ = land[1] - UO.GetZ();
        UO.Print("Ground height difference: " + Convert.ToString(deltaZ));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandscapetile-3-lire-le-nom-du-terrain-trouvé---classe-de-scénario"></a>
#### 3. Lire le nom du terrain trouvé - classe de scénario

**Paramètres et déroulement de l’exécution :**

- group=0 sélectionne le terrain ; terrain[0] — graphic.
- GetTileName renvoie du texte, tandis que GetLandscapeTile renvoie un tableau.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var name = UO.GetTileName(0, land[0]);
            UO.Print(name);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getlayercount"></a>
## UO.GetLayerCount

[Українська](UO-Topic-world-geometry#uo-getlayercount) · [Русский](RU-UO-Topic-world-geometry#uo-getlayercount) · [English](EN-UO-Topic-world-geometry#uo-getlayercount) · [Deutsch](DE-UO-Topic-world-geometry#uo-getlayercount) · [Français](FR-UO-Topic-world-geometry#uo-getlayercount) · [Italiano](IT-UO-Topic-world-geometry#uo-getlayercount) · [Español](ES-UO-Topic-world-geometry#uo-getlayercount) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getlayercount) · [日本語](JA-UO-Topic-world-geometry#uo-getlayercount) · [한국어](KO-UO-Topic-world-geometry#uo-getlayercount)

<a name="uo-getlayercount-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetLayerCount(object? arg0, object? arg1, object? arg2);
```

Compte les enregistrements de géométrie non terrestre dans une cellule.

<a name="uo-getlayercount-paramètres"></a>
### Paramètres

- `X` — Coordonnée mondiale X de la cellule de la carte actuelle, pas la position dans le Gump.
- `Y` — Coordonnée mondiale Y de la cellule actuelle de la carte.
- `WorldNum` — Numéro de carte/facette ; utilisez UO.WorldNum(). Seule la carte actuellement chargée est lue.

<a name="uo-getlayercount-valeur-de-retour"></a>
### Valeur de retour

int — nombre de triples graphic/Z/hue reçus par GetStaticTiles. Dans le client actuel, Static, Multi et Item sont pris en compte : plusieurs enregistrements de même hauteur sont comptés séparément. Une case vide/une autre carte donne 0. Il ne s'agit pas du numéro de couche d'équipement, du nombre d'étages, du nombre de hauteurs uniques ou de bool.

<a name="uo-getlayercount-comportement"></a>
### Comportement

- La commande lit la carte locale et ne déclenche ni mouvement ni cible. Une cellule en dehors de la taille de la carte n'est pas remplacée par une cellule dans une colonne adjacente.
- La hauteur de Z, graphic/type, la couleur de hue, les drapeaux et la couche d'équipement ont des significations différentes. Null graphic ou Z=0 peuvent être des données valides ; vérifiez le formulaire de résultat.
- La composition correspond à ReadStaticsXY, pas à GetLayer ou ObjAtLayer. Ce client comprend des éléments dynamiques et des pièces multiples.

<a name="uo-getlayercount-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getlayercount-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlayercount-1-compter-les-enregistrements-sous-un-caractère---script-direct"></a>
#### 1. Compter les enregistrements sous un caractère - script direct

**Paramètres et déroulement de l’exécution :**

- count — nombre d'enregistrements de cellules ; 1 signifie une entrée, pas un succès logique.

```csharp
var count = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print("Tile records: " + Convert.ToString(count));
```

<a name="uo-getlayercount-2-vérifier-la-cellule-adjacente---fonction-de-script"></a>
#### 2. Vérifier la cellule adjacente - fonction de script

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

<a name="uo-getlayercount-3-comparer-le-contenu-de-deux-couches-cartographiques---classe-de-script"></a>
#### 3. Comparer le contenu de deux couches cartographiques - classe de script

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

---

<a name="uo-getmapcell"></a>
## UO.GetMapCell

[Українська](UO-Topic-world-geometry#uo-getmapcell) · [Русский](RU-UO-Topic-world-geometry#uo-getmapcell) · [English](EN-UO-Topic-world-geometry#uo-getmapcell) · [Deutsch](DE-UO-Topic-world-geometry#uo-getmapcell) · [Français](FR-UO-Topic-world-geometry#uo-getmapcell) · [Italiano](IT-UO-Topic-world-geometry#uo-getmapcell) · [Español](ES-UO-Topic-world-geometry#uo-getmapcell) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getmapcell) · [日本語](JA-UO-Topic-world-geometry#uo-getmapcell) · [한국어](KO-UO-Topic-world-geometry#uo-getmapcell)

<a name="uo-getmapcell-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetMapCell(object? arg0, object? arg1, object? arg2);
```

Lit graphic, les drapeaux de hauteur et de terre dans une case de la carte.

<a name="uo-getmapcell-paramètres"></a>
### Paramètres

- `X` — Coordonnée mondiale X de la cellule de la carte actuelle, pas la position dans le Gump.
- `Y` — Coordonnée mondiale Y de la cellule actuelle de la carte.
- `WorldNum` — Numéro de carte/facette ; utilisez UO.WorldNum(). Seule la carte actuellement chargée est lue.

<a name="uo-getmapcell-valeur-de-retour"></a>
### Valeur de retour

Tableau de trois terrains int : [0] graphic/type, [1] terrains de bases mondiales Z, [2] bits mineurs 32 de drapeaux de données de tuiles. Une cellule ou une autre carte inaccessible entraîne un tableau vide. Il ne s'agit pas d'un enregistrement serial, bool ou Pascal ; n'utilisez pas les champs .Tile/.Z. Pour le nombre de champs, appelez ArrayLength(cellule).

<a name="uo-getmapcell-comportement"></a>
### Comportement

- La commande lit la carte locale et ne déclenche ni mouvement ni cible. Une cellule en dehors de la taille de la carte n'est pas remplacée par une cellule dans une colonne adjacente.
- La hauteur de Z, graphic/type, la couleur de hue, les drapeaux et la couche d'équipement ont des significations différentes. Null graphic ou Z=0 peuvent être des données valides ; vérifiez le formulaire de résultat.

<a name="uo-getmapcell-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getmapcell-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmapcell-1-lire-le-sol-sous-le-personnage---script-direct"></a>
#### 1. Lire le sol sous le personnage - script direct

**Paramètres et déroulement de l’exécution :**

- X/Y sont extraits de self, WorldNum est la carte actuelle. la cellule stocke tous les champs d’un appel.
- Les indices commencent par 0. cell[1] est la hauteur, pas le signe d'une recherche réussie ; un tableau vide est vérifié avant l'indexation.

```csharp
var cell = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum());
if (Truth(ArrayLength(cell) == 3))
{
    UO.Print("Type: " + Convert.ToString(cell[0]));
    UO.Print("Land Z: " + Convert.ToString(cell[1]));
    UO.Print("Flags: " + Convert.ToString(cell[2]));
}
else
{
    UO.Print("Map cell unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmapcell-2-comparez-deux-cellules-adjacentes---fonction-de-script"></a>
#### 2. Comparez deux cellules adjacentes - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le deuxième appel lit la case à l’est, tous deux utilisant la même carte.
- La différence de hauteur du sol ne prouve pas la praticabilité : les murs, la statique et autres objets sont vérifiés séparément.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var here = UO.GetMapCell(x, y, map);
    var east = UO.GetMapCell(x + 1, y, map);
    if (Truth(ArrayLength(here) == 3) && Truth(ArrayLength(east) == 3))
    {
        UO.Print("Land difference: " + Convert.ToString(east[1] - here[1]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmapcell-3-comparer-la-base-de-la-terre-à-la-surface-moyenne---classe-de-script"></a>
#### 3. Comparer la base de la Terre à la surface moyenne - Classe de script

**Paramètres et déroulement de l’exécution :**

- GetMapCell lit Land.Z ; GetSurfaceZ lit Land.AverageZ.
- Les deux valeurs sont la hauteur. Sur terrain en pente, ils peuvent varier ; Ce n'est pas la hauteur du sol de la maison.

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
        var map = UO.WorldNum();
        var cell = UO.GetMapCell(x, y, map);
        if (Truth(ArrayLength(cell) == 3))
        {
            var average = UO.GetSurfaceZ(x, y, map);
            UO.Print("Base: " + Convert.ToString(cell[1]) + ", average: " + Convert.ToString(average));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getnextstepz"></a>
## UO.GetNextStepZ

[Українська](UO-Topic-world-geometry#uo-getnextstepz) · [Русский](RU-UO-Topic-world-geometry#uo-getnextstepz) · [English](EN-UO-Topic-world-geometry#uo-getnextstepz) · [Deutsch](DE-UO-Topic-world-geometry#uo-getnextstepz) · [Français](FR-UO-Topic-world-geometry#uo-getnextstepz) · [Italiano](IT-UO-Topic-world-geometry#uo-getnextstepz) · [Español](ES-UO-Topic-world-geometry#uo-getnextstepz) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getnextstepz) · [日本語](JA-UO-Topic-world-geometry#uo-getnextstepz) · [한국어](KO-UO-Topic-world-geometry#uo-getnextstepz)

<a name="uo-getnextstepz-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetNextStepZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Calcule la hauteur estimée de la prochaine marche dans la direction spécifiée.

<a name="uo-getnextstepz-paramètres"></a>
### Paramètres

- `CurrX` — Monde initial X, généralement UO.GetX().
- `CurrY` — Monde initial Y, généralement UO.GetY().
- `DestX` — Destination X. Pour vérifier une étape spécifique, passez une cellule adjacente.
- `DestY` — Destination Y ; avec DestX, il définit la direction d'une étape plutôt que l'itinéraire complet.
- `WorldNum` — Numéro de carte/facette ; utilisez UO.WorldNum(). Seule la carte actuellement chargée est lue.
- `CurrZ` — Hauteur initiale Z, généralement UO.GetZ() ; le calcul géométrique utilise la plage -128..127.

<a name="uo-getnextstepz-valeur-de-retour"></a>
### Valeur de retour

int — Z calculé de l'étape suivante ; 0 et les nombres négatifs sont des hauteurs valides. Lorsqu'un personnage ou une autre carte 0 est désactivé. La méthode renvoie le composant Z de la vérification même en cas d'échec ; le numéro lui-même ne constitue pas une confirmation de passage. Pour le drapeau et la hauteur ensemble, utilisez IsWorldCellPassable et lisez [0]/[1].

<a name="uo-getnextstepz-comportement"></a>
### Comportement

- La commande lit la carte locale et ne déclenche ni mouvement ni cible. Une cellule en dehors de la taille de la carte n'est pas remplacée par une cellule dans une colonne adjacente.
- La hauteur de Z, graphic/type, la couleur de hue, les drapeaux et la couche d'équipement ont des significations différentes. Null graphic ou Z=0 peuvent être des données valides ; vérifiez le formulaire de résultat.
- Le calcul ne fait pas un pas et n’ouvre pas la porte. Il vérifie la géométrie locale ; le serveur peut rejeter le mouvement réel. Si le pont ne renvoie pas Z, CurrZ est utilisé.

<a name="uo-getnextstepz-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getnextstepz-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetNextStepZ(UO.GetX(), UO.GetY(), UO.GetX() + 1, UO.GetY(), UO.WorldNum(), UO.GetZ());
UO.Print("GetNextStepZ: " + Convert.ToString(result));
```

<a name="uo-getnextstepz-1-découvrez-la-hauteur-estimée-de-la-marche-est---script-direct"></a>
#### 1. Découvrez la hauteur estimée de la marche est - script direct

**Paramètres et déroulement de l’exécution :**

- Six paramètres : original X/Y, adjacent X/Y, carte et original Z. nextZ est la hauteur, pas true/false.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
UO.Print("Candidate Z: " + Convert.ToString(nextZ));
```

<a name="uo-getnextstepz-2-voyage-séparé-de-laltitude-réelle-0---fonction-script"></a>
#### 2. Voyage séparé de l'altitude réelle 0 - fonction script

**Paramètres et déroulement de l’exécution :**

- L'appel est effectué uniquement lorsqu'il existe une connexion connue. Entre la vérification et la lecture, la connexion peut être perdue ; Z=0 n'est toujours pas un code de réussite.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(Truth(UO.Connected()) == true))
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetNextStepZ(x, y, x, y + 1, UO.WorldNum(), UO.GetZ());
        UO.Print("South candidate Z: " + Convert.ToString(z));
    }
    else
    {
        UO.Print("Character disconnected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getnextstepz-3-vérifier-létape-suivante-à-partir-de-la-hauteur-actuelle---classe-de-script"></a>
#### 3. Vérifier l'étape suivante à partir de la hauteur actuelle - classe de script

**Paramètres et déroulement de l’exécution :**

- Les coordonnées des cellules source et cible sont transmises séparément. Le résultat est la hauteur attendue, même en cas d'obstruction ; le drapeau de passe donne séparément IsWorldCellPassable.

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
        int z = UO.GetZ();
        int nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
        UO.Print($"Current height: {z}; next-step result: {nextZ}");
        return null;
    }
}
```

---

<a name="uo-getstaticart"></a>
## UO.GetStaticArt

[Українська](UO-Topic-world-geometry#uo-getstaticart) · [Русский](RU-UO-Topic-world-geometry#uo-getstaticart) · [English](EN-UO-Topic-world-geometry#uo-getstaticart) · [Deutsch](DE-UO-Topic-world-geometry#uo-getstaticart) · [Français](FR-UO-Topic-world-geometry#uo-getstaticart) · [Italiano](IT-UO-Topic-world-geometry#uo-getstaticart) · [Español](ES-UO-Topic-world-geometry#uo-getstaticart) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getstaticart) · [日本語](JA-UO-Topic-world-geometry#uo-getstaticart) · [한국어](KO-UO-Topic-world-geometry#uo-getstaticart)

<a name="uo-getstaticart-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetStaticArt(object? arg0, object? arg1);
```

Obtient une seule image graphique à partir des fichiers graphiques Ultima Online installés et la renvoie en mémoire au format BMP. Utile pour vérifier vos ressources de jeu, la taille des icônes, lire la couleur des pixels et comparer les versions colorées d'un élément. La commande elle-même n'ouvre pas de fenêtre, n'enregistre pas de fichier et ne recherche pas d'éléments dans le monde.

<a name="uo-getstaticart-paramètres"></a>
### Paramètres

- `ObjType` — Graphique obligatoire/type de la section d'art statique : entier 0..65535, une chaîne avec ce numéro ou un nom stocké AddType. Par exemple, 0x0EED est un art pour une pile d'or. Il ne s'agit pas du serial de l'élément, des coordonnées de la carte/tuile ou du numéro d'animation du corps. Pour obtenir l'illustration d'un élément chargé, passez UO.GetType(item), où l'élément est son serial. Lorsque le numérique type est hors plage, le résultat est un tableau vide ; un nom de chaîne inconnu provoque une erreur de conversion.
- `Hue` — Valeur de couleur entière obligatoire : 0 — couleurs originales de l'art ; une valeur positive est hue issue des fichiers clients. Les chaînes numériques sont acceptables, y compris le résultat UO.GetColor(item). La valeur est limitée à la plage 0..65535 : le négatif devient 0, trop grand devient 65535. Ici -1 ne signifie AUCUNE couleur. L'art du drapeau PartialHue utilise une coloration partielle ; pour d'autres - complet. Le résultat d'un hue particulier dépend de la table des couleurs chargée.

<a name="uo-getstaticart-valeur-de-retour"></a>
### Valeur de retour

Le tableau est un tableau unidimensionnel int, chaque élément 0..255 représente un octet du fichier BMP complet, en commençant par l'en-tête. Indexation avec 0. Ce n'est pas bool, ni ID, ni un chemin, ni un objet Bitmap, ni un tableau de couleurs RGB. Un tableau vide signifie que le numérique type n'est pas valide, que l'illustration est manquante ou que les fichiers de jeu requis ne sont pas chargés. Avant de lire le titre, cochez ArrayLength ; le tableau vide n'est pas égal au nombre 0.

<a name="uo-getstaticart-comportement"></a>
### Comportement

- Exactement deux arguments sont requis. La lecture s'effectue depuis les ressources locales du client, sans requête au serveur. L'existence d'un objet dans le monde n'est pas requise. Pour mobile, un nombre de GetType signifie body ; ici, le même numéro concerne une section de ressources différente et ne fournit pas d'image de l'animation du personnage.
- Format du résultat : 24-bit BMP non compressé. Octets [0]=66 et [1]=77 - BM ; [2..5] - size of the entire file; [10..13] - le début des pixels, maintenant 54 ; [14..17] - taille de l'en-tête DIB, maintenant 40 ; [18..21] - width; [22..25] - positive height; [26..27] - 1 plane; [28..29] - 24 bit. Multibyte numbers are written little-endian.
- Chaque pixel occupe trois octets dans l'ordre B, G, R. Les lignes vont de bas en haut et sont complétées par zéro octet jusqu'à un multiple de 4. Longueur de la chaîne = Int((largeur * 3 + 3) / 4) * 4. Pour les coordonnées x,y à partir du coin supérieur gauche, décalage = 54 + (hauteur - 1 - y) * foulée + x * 3. Vérifiez les limites et la taille du tableau avant d'y accéder.
- La transparence de l'illustration originale n'est pas préservée : BMP ne contient pas d'alpha ici. Le fond transparent devient noir, et il est impossible de le distinguer du pixel noir d'origine par le résultat. La capture d'écran, la mise à l'échelle de la fenêtre de jeu, la lumière, la plage de visibilité et les coordonnées de l'objet ne sont pas impliqués.
- Pour chaque appel, un tableau d'images est généré. Si vous avez besoin d'art plusieurs fois, enregistrez le résultat dans une variable et traitez-le à nouveau. N'appelez pas le chargement/coloration pour chaque pixel à l'intérieur de la boucle. Les mêmes paramètres et fichiers inchangés donnent le même résultat ; différents hue ne sont pas nécessaires pour changer chaque pixel, surtout avec PartialHue.
- Un vrai .bmp nécessite une sortie binaire des octets exacts sans encodage de texte. Un File.WriteLine ou JsonSave normal ne crée pas BMP. Les exemples ci-dessous traitent le tableau en mémoire et ne promettent pas la présence d'un File.WriteBytes inexistant.

<a name="uo-getstaticart-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getstaticart-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetStaticArt(0x0EED, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getstaticart-1-vérifiez-la-taille-de-licône-avant-de-la-traiter-vous-même---script-direct"></a>
#### 1. Vérifiez la taille de l'icône avant de la traiter vous-même - script direct

**Paramètres et déroulement de l’exécution :**

- ObjType=0x0EED sélectionne la ressource, Hue=0 laisse les couleurs d'origine. Le tableau est vérifié avant de lire les offsets 18 et 22. 64 est la propre limite de l'exemple, pas une limite de commande.
- ArtSizeField est une fonction C# définie par l'utilisateur, pas une commande UO. Ajoute quatre octets avec les poids 1, 256, 65536, 16777216. Le script vous aide à choisir la taille de votre cellule ; Ne crée pas automatiquement de gump.

```csharp
var bmp = UO.GetStaticArt(0x0EED, 0);
if (Truth(ArrayLength(bmp) < 54))
{
    UO.Print("Gold art is unavailable");
    return null;
}
var width = ArtSizeField(bmp, 18);
var height = ArtSizeField(bmp, 22);
if (Truth(width > 64) || Truth(height > 64))
{
    UO.Print("Use a larger cell for this icon");
    return null;
}
UO.Print("Icon fits: " + Convert.ToString(width) + " x " + Convert.ToString(height));

dynamic ArtSizeField(dynamic bytes, dynamic offset)
{
    return bytes[offset] + bytes[offset+1]*256 + bytes[offset+2]*65536 + bytes[offset+3]*16777216;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstaticart-2-calculer-rgb-dun-pixel-en-tenant-compte-des-lignes-inversées-bmp---fonction-script"></a>
#### 2. Calculer RGB d'un pixel en tenant compte des lignes inversées BMP - fonction script

**Paramètres et déroulement de l’exécution :**

- GetStaticArt renvoie BMP ; ArtPixelRGB est un exemple de fonction distinct pour ce format. x=0,y=0 signifie le pixel supérieur gauche de l'image, pas les coordonnées du monde. La hauteur de remplacement-1-y est requise en raison de l'ordre des lignes de bas en haut.
- La fonction renvoie RGB int 0..16777215, et utilise -1 uniquement comme indicateur de l'absence de pixel. Le noir 0 est une couleur valide, pas false et ce n'est pas une erreur. Par conséquent, le test pour savoir si rgb < 0 est distinct de si rgb = 0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bmp = UO.GetStaticArt(0x0EED, 0);
    var rgb = ArtPixelRGB(bmp, 0, 0);
    if (Truth(rgb < 0))
    {
        UO.Print("No pixel at this position");
        return null;
    }

    if (Truth(rgb == 0))
    {
        UO.Print("Black pixel: may also be the original transparent background");
    }

    return null;
}

dynamic ArtPixelRGB(dynamic bmp, dynamic x, dynamic y)
{
    if (Truth(ArrayLength(bmp) < 54))
    {
        return -1;
    }

    var width = bmp[18] + bmp[19] * 256 + bmp[20] * 65536 + bmp[21] * 16777216;
    var height = bmp[22] + bmp[23] * 256 + bmp[24] * 65536 + bmp[25] * 16777216;
    if (Truth(x < 0) || Truth(y < 0) || Truth(x >= width) || Truth(y >= height))
    {
        return -1;
    }

    var stride = Math.Floor((width * 3 + 3) / 4) * 4;
    var offset = 54 + (height - 1 - y) * stride + x * 3;
    if (Truth(offset + 2 >= ArrayLength(bmp)))
    {
        return -1;
    }

    return bmp[offset + 2] * 65536 + bmp[offset + 1] * 256 + bmp[offset];
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstaticart-3-comparez-les-versions-originales-et-colorées-du-même-cours-dart-et-de-script"></a>
#### 3. Comparez les versions originales et colorées du même cours d'art et de script

**Paramètres et déroulement de l’exécution :**

- 0x1F03 — Robes graphiques ; 0 et 0x0044 sont les hue originaux et sélectionnés. Le même graphique donne les mêmes dimensions. Si le résultat est vide, la comparaison ne démarre pas.
- modifié compte différents octets de canaux de couleur, pas les objets ou le nombre de pixels. Un pixel peut changer jusqu'à trois octets. PartialHue, la table des couleurs et les couleurs originales peuvent laisser une partie ou la totalité de l'image identique ; ce n’est pas la preuve d’une erreur d’équipe.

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
        var original = UO.GetStaticArt(0x1F03, 0);
        var colored = UO.GetStaticArt(0x1F03, 0x0044);
        var size = ArrayLength(original);
        if (Truth(size < 54) || Truth(size != ArrayLength(colored)))
        {
            UO.Print("Cannot compare these art resources");
            return null;
        }

        var changed = 0;
        for (int offset = (int)(54); offset <= size - 1; offset += (int)(1))
        {
            if (Truth(original[offset] != colored[offset]))
            {
                changed = changed + 1;
            }
        }

        if (Truth(changed == 0))
        {
            UO.Print("This hue did not change the exported bytes");
        }
        else
        {
            UO.Print("Changed color bytes: " + Convert.ToString(changed));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getstatictileat"></a>
## UO.GetStaticTileAt

[Українська](UO-Topic-world-geometry#uo-getstatictileat) · [Русский](RU-UO-Topic-world-geometry#uo-getstatictileat) · [English](EN-UO-Topic-world-geometry#uo-getstatictileat) · [Deutsch](DE-UO-Topic-world-geometry#uo-getstatictileat) · [Français](FR-UO-Topic-world-geometry#uo-getstatictileat) · [Italiano](IT-UO-Topic-world-geometry#uo-getstatictileat) · [Español](ES-UO-Topic-world-geometry#uo-getstatictileat) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getstatictileat) · [日本語](JA-UO-Topic-world-geometry#uo-getstatictileat) · [한국어](KO-UO-Topic-world-geometry#uo-getstatictileat)

<a name="uo-getstatictileat-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetStaticTileAt(object? arg0, object? arg1, object? arg2);
dynamic UO.GetStaticTileAt(object? arg0, object? arg1, object? arg2, object? arg3);
```

Renvoie un enregistrement étendu d'un enregistrement au-dessus du sol de la cellule sélectionnée.

<a name="uo-getstatictileat-paramètres"></a>
### Paramètres

- `x` — Cellule X de la carte actuellement chargée ; coordonnée mondiale, pas position à l'intérieur du gump.
- `y` — Cellule Y de la carte actuellement chargée ; coordonnée mondiale, pas position à l'intérieur du gump.
- `map` — Numéro de carte. Si cet argument n'est pas présent dans le formulaire sélectionné, la carte actuelle est utilisée. Le vrai client lit uniquement les tuiles de la carte actuellement chargée.
- `index` — Le numéro de séquence de l'enregistrement dans les résultats GetStaticTiles, commençant par 0. Ce n'est pas graphic, ni Z, ni une couche d'équipement. Sous la forme d'arguments 3, l'index arrive en troisième position ; sous la forme de la carte des arguments 4 troisième, index quatrième.

<a name="uo-getstatictileat-valeur-de-retour"></a>
### Valeur de retour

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

Un tableau vide `[]` signifie aucune entrée ou une carte/cellule inaccessible. Pour GetStaticTileAt, un indice négatif/trop grand produit également `[]` ; Le dépassement d'index ne sélectionne pas l'entrée de quelqu'un d'autre.

<a name="uo-getstatictileat-comportement"></a>
### Comportement

- Les données font référence à la carte actuellement chargée. Une autre carte ou une cellule inaccessible entraîne un tableau vide. Les requêtes directes de tuiles peuvent en outre signaler des discordances de carte ; GetWorldCell et GetWorldTilesArray renvoient immédiatement un tableau vide sans un tel message.
- Les indices de tableau commencent par 0. Vérifiez ArrayLength avant de lire le champ. Z représente l'altitude du monde ; layer est la propriété d'équipement de TileData et Index est le numéro de série de l'entrée de cellule.

<a name="uo-getstatictileat-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getstatictileat-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getstatictileat-1-lire-le-type-z-et-le-calque-séparément---script-direct"></a>
#### 1. Lire le type, Z et le calque séparément - script direct

**Paramètres et déroulement de l’exécution :**

- x/y — position du caractère ; la carte est abaissée et sélectionnée automatiquement. Pour GetStaticTileAt index=0 signifie la première entrée.
- Les champs [2], [5], [9] ont des significations différentes ; tous sont lus uniquement après avoir vérifié la longueur de 11.

```csharp
var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
if (Truth(ArrayLength(tile) == 11))
{
    UO.Print("Type: " + Convert.ToString(tile[2]));
    UO.Print("World Z: " + Convert.ToString(tile[5]));
    UO.Print("Equipment layer: " + Convert.ToString(tile[9]));
}
else
{
    UO.Print("Tile is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatictileat-2-obtenir-le-nom-et-la-hauteur-graphic---fonction-de-script"></a>
#### 2. Obtenir le nom et la hauteur graphic - fonction de script

**Paramètres et déroulement de l’exécution :**

- Les mêmes coordonnées sont utilisées ; GetStaticTileAt lit index=0.
- Tile[8] est la chaîne de nom, Tile[10] est la dimension de hauteur de TileData, pas la base Z.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
    if (Truth(ArrayLength(tile) == 11))
    {
        UO.Print(tile[8]);
        UO.Print("Graphic height: " + Convert.ToString(tile[10]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatictileat-3-préparer-la-cible-par-type-et-coordonnées---classe-de-script"></a>
#### 3. Préparer la cible par type et coordonnées - classe de script

**Paramètres et déroulement de l’exécution :**

- WaitTargetTile reçoit graphic, x, y, z des champs 2…5.
- Ce n'est qu'une préparation pour le prochain objectif. L'exemple ne déclenche pas d'outil ou de sort. serial=0 pour la statique ne doit pas être transmis comme ID de l'élément.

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
        var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
        if (Truth(ArrayLength(tile) == 11))
        {
            UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5]);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getstatictiledata"></a>
## UO.GetStaticTileData

[Українська](UO-Topic-world-geometry#uo-getstatictiledata) · [Русский](RU-UO-Topic-world-geometry#uo-getstatictiledata) · [English](EN-UO-Topic-world-geometry#uo-getstatictiledata) · [Deutsch](DE-UO-Topic-world-geometry#uo-getstatictiledata) · [Français](FR-UO-Topic-world-geometry#uo-getstatictiledata) · [Italiano](IT-UO-Topic-world-geometry#uo-getstatictiledata) · [Español](ES-UO-Topic-world-geometry#uo-getstatictiledata) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getstatictiledata) · [日本語](JA-UO-Topic-world-geometry#uo-getstatictiledata) · [한국어](KO-UO-Topic-world-geometry#uo-getstatictiledata)

<a name="uo-getstatictiledata-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetStaticTileData(object? arg0);
```

Lit l'entrée de référence étendue statique graphic à partir de TileData.

<a name="uo-getstatictiledata-paramètres"></a>
### Paramètres

- `Tile` est une entrée Graphique/type, pas serial et pas un index dans une cellule. La table statique est sélectionnée par le nom de la commande lui-même.

<a name="uo-getstatictiledata-valeur-de-retour"></a>
### Valeur de retour

Tableau de champs 17 pour un graphic valide. Tous les champs int sauf nom (string) :

- `[0] graphic` — Enregistrements graphic/type.
- `[1] flags` — bits d'indicateur 32 d'ordre inférieur.
- `[2] name` - nom de Tiledata (string).
- `[3] weight` — poids des données de tuile.
- `[4] layer` — numéro de couche d'équipement.
- `[5] count` est le champ Count de TileData, pas le nombre d'éléments dans le monde.
- Animations `[6] animId` - ID.
- `[7] hue` — hue à partir des données de tuile.
- `[8] lightIndex` — indice de la source lumineuse.
- `[9] height` — hauteur graphic, pas hauteur mondiale Z.
- `[10] wet` — 1 si humide est installé, sinon 0.
- `[11] impassable` — 1 si infranchissable, sinon 0.
- `[12] surface` — 1 si surface, sinon 0.
- `[13] foliage` — 1 si feuillage, sinon 0.
- `[14] door` — 1 si porte, sinon 0.
- `[15] wall` — 1 si mur, sinon 0.
- `[16] container` — 1 si conteneur, sinon 0.

Pour un graphic invalide, il n'y a pas de propriétés de référence : un court tableau `[переданный graphic, 0, ""]` est renvoyé. Vérifiez toute la longueur avant de lire les propriétés. Ce n'est pas un enregistrement Pascal ou une liste d'objets.

<a name="uo-getstatictiledata-comportement"></a>
### Comportement

- La commande lit les données des tuiles et ne nécessite aucun élément avec ce graphic dans le monde. Les indicateurs décrivent la ressource ; le résultat ne remplace pas une vérification complète de l'itinéraire.

<a name="uo-getstatictiledata-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getstatictiledata-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetStaticTileData(0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getstatictiledata-1-lire-le-nom-de-lentrée---script-direct"></a>
#### 1. Lire le nom de l'entrée - script direct

**Paramètres et déroulement de l’exécution :**

- Tile est le graphic numérique de la table sélectionnée.
- data[2] contient le nom. La vérification de la longueur sépare une entrée complète d'une entrée courte d'un graphic invalide.

```csharp
var data = UO.GetStaticTileData(0x0CCA);
if (Truth(ArrayLength(data) == 17))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatictiledata-2-vérifier-lindicateur-booléen-individuel---fonction-de-script"></a>
#### 2. Vérifier l'indicateur booléen individuel - Fonction de script

**Paramètres et déroulement de l’exécution :**

- data[11] est un champ infranchissable distinct : 1 (condition remplie), 0 (condition non remplie).
- Ce test ne prend pas en compte les autres objets de la cellule ni les capacités du personnage.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var data = UO.GetStaticTileData(0x0CCA);
    if (Truth(ArrayLength(data) == 17))
    {
        if (Truth(data[11]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatictiledata-3-imprimer-graphic-et-le-masque-de-drapeau-général---classe-de-script"></a>
#### 3. Imprimer graphic et le masque de drapeau général - classe de script

**Paramètres et déroulement de l’exécution :**

- data[0] répète le graphic transmis, data[1] est un masque de drapeau général.
- Le masque peut contenir plusieurs bits à la fois ; sa valeur numérique n'est pas serial.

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
        var data = UO.GetStaticTileData(0x0CCA);
        if (Truth(ArrayLength(data) == 17))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getstatictiles"></a>
## UO.GetStaticTiles

[Українська](UO-Topic-world-geometry#uo-getstatictiles) · [Русский](RU-UO-Topic-world-geometry#uo-getstatictiles) · [English](EN-UO-Topic-world-geometry#uo-getstatictiles) · [Deutsch](DE-UO-Topic-world-geometry#uo-getstatictiles) · [Français](FR-UO-Topic-world-geometry#uo-getstatictiles) · [Italiano](IT-UO-Topic-world-geometry#uo-getstatictiles) · [Español](ES-UO-Topic-world-geometry#uo-getstatictiles) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getstatictiles) · [日本語](JA-UO-Topic-world-geometry#uo-getstatictiles) · [한국어](KO-UO-Topic-world-geometry#uo-getstatictiles)

<a name="uo-getstatictiles-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetStaticTiles(object? arg0, object? arg1, object? arg2);
```

Lit les entrées au-dessus du sol dans une cellule de la carte actuelle.

<a name="uo-getstatictiles-paramètres"></a>
### Paramètres

- `x` — Cellule X de la carte actuellement chargée ; coordonnée mondiale, pas position à l'intérieur du gump.
- `y` — Cellule Y de la carte actuellement chargée ; coordonnée mondiale, pas position à l'intérieur du gump.
- `map` — Numéro de carte. Si cet argument n'est pas présent dans le formulaire sélectionné, la carte actuelle est utilisée. Le vrai client lit uniquement les tuiles de la carte actuellement chargée.

<a name="uo-getstatictiles-valeur-de-retour"></a>
### Valeur de retour

Le tableau est une séquence plate de int-triples `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. Le nombre d'entrées est égal à la longueur du tableau / 3. Pour la notation i, graphic est dans `[i*3]`, Z est dans `[i*3+1]`, hue est dans `[i*3+2]`. Un tableau vide signifie aucune entrée ou une carte/cellule inaccessible. Les numéros de série et de couche ne sont pas renvoyés ici.

<a name="uo-getstatictiles-comportement"></a>
### Comportement

- Les données font référence à la carte actuellement chargée. Une autre carte ou une cellule inaccessible entraîne un tableau vide. Les requêtes directes de tuiles peuvent en outre signaler des discordances de carte ; GetWorldCell et GetWorldTilesArray renvoient immédiatement un tableau vide sans un tel message.
- Les indices de tableau commencent par 0. Vérifiez ArrayLength avant de lire le champ. Z représente l'altitude du monde ; layer est la propriété d'équipement de TileData et Index est le numéro de série de l'entrée de cellule.
- Le pont actuel répertorie les éléments statiques, multiples et mondiaux dans la chaîne cellulaire. Le nom de la commande ne limite pas le résultat uniquement aux entrées statics.mul. L'ordre en chaîne ne garantit pas le tri Z.

<a name="uo-getstatictiles-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getstatictiles-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getstatictiles-1-compter-les-enregistrements-de-cellules---script-direct"></a>
#### 1. Compter les enregistrements de cellules - script direct

**Paramètres et déroulement de l’exécution :**

- x/y/map sélectionne la cellule actuelle.
- La longueur du tableau correspond au nombre de champs. Diviser par 3 donne le nombre d'entrées.

```csharp
var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
var count = ArrayLength(tiles) / 3;
UO.Print("Tile records: " + Convert.ToString(count));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getstatictiles-2-parcourez-graphic-et-la-hauteur-de-toutes-les-entrées---fonction-de-script"></a>
#### 2. Parcourez graphic et la hauteur de toutes les entrées - fonction de script

**Paramètres et déroulement de l’exécution :**

- offset est l'indice du premier champ du triplet suivant, augmenté de 3.
- La vérification offset+2 protège l'intégralité de l'enregistrement contre la lecture.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
    var offset = 0;
    while (Truth(offset + 2 < ArrayLength(tiles)))
    {
        UO.Print("Type: " + Convert.ToString(tiles[offset]) + ", Z: " + Convert.ToString(tiles[offset + 1]));
        offset = offset + 3;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatictiles-3-lire-hue-de-la-première-entrée---classe-de-script"></a>
#### 3. Lire hue de la première entrée - classe de script

**Paramètres et déroulement de l’exécution :**

- x+1 sélectionne une cellule adjacente.
- tuiles[2] — couleur de la première entrée ; Ce n'est pas la troisième tuile.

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
        var tiles = UO.GetStaticTiles(UO.GetX() + 1, UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(tiles) >= 3))
        {
            var hue = tiles[2];
            UO.Print("First tile hue: " + Convert.ToString(hue));
        }
        else
        {
            UO.Print("No tile records");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getstatictilesarray"></a>
## UO.GetStaticTilesArray

[Українська](UO-Topic-world-geometry#uo-getstatictilesarray) · [Русский](RU-UO-Topic-world-geometry#uo-getstatictilesarray) · [English](EN-UO-Topic-world-geometry#uo-getstatictilesarray) · [Deutsch](DE-UO-Topic-world-geometry#uo-getstatictilesarray) · [Français](FR-UO-Topic-world-geometry#uo-getstatictilesarray) · [Italiano](IT-UO-Topic-world-geometry#uo-getstatictilesarray) · [Español](ES-UO-Topic-world-geometry#uo-getstatictilesarray) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getstatictilesarray) · [日本語](JA-UO-Topic-world-geometry#uo-getstatictilesarray) · [한국어](KO-UO-Topic-world-geometry#uo-getstatictilesarray)

<a name="uo-getstatictilesarray-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetStaticTilesArray(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Recherche les entrées Statique/Multi/Item par graphic/type dans un rectangle.

<a name="uo-getstatictilesarray-paramètres"></a>
### Paramètres

- `Xmin` — Coordonnées mondiales de deux angles inclus ; 0..65535. Les angles réarrangés sont normalisés. Zone ne dépassant pas les cellules 1 000 000 ; des limites non valides provoquent une erreur de script avant la lecture de la carte.
- `Ymin` — Coordonnées mondiales de deux angles inclus ; 0..65535. Les angles réarrangés sont normalisés. Zone ne dépassant pas les cellules 1 000 000 ; des limites non valides provoquent une erreur de script avant la lecture de la carte.
- `Xmax` — Coordonnées mondiales de deux angles inclus ; 0..65535. Les angles réarrangés sont normalisés. Zone ne dépassant pas les cellules 1 000 000 ; des limites non valides provoquent une erreur de script avant la lecture de la carte.
- `Ymax` — Coordonnées mondiales de deux angles inclus ; 0..65535. Les angles réarrangés sont normalisés. Zone ne dépassant pas les cellules 1 000 000 ; des limites non valides provoquent une erreur de script avant la lecture de la carte.
- `WorldNum` — Carte/facette 0..255 ; utilisez UO.WorldNum(). Une autre carte donne un tableau vide. Si la carte change entre les morceaux, le résultat partiel est ignoré.
- `TileType` - Une tuile graphic/type, généralement 0..65535 ; ce n'est pas serial. 0 est l'exact graphic 0, -1 ne signifie aucun type. Un type incompatible donne un résultat vide.

<a name="uo-getstatictilesarray-valeur-de-retour"></a>
### Valeur de retour

Entrées du tableau [graphic, X, Y, Z, hue] ; tous les champs int. graphic - type, Z - base, hue - couleur. Plusieurs entrées de cellule restent séparées. Aucune correspondance : tableau vide. La quantité est ArrayLength(résultat), pas le résultat lui-même. Les indices commencent par 0. Il ne s'agit pas d'un enregistrement bool, serial ou Pascal ; il n'y a pas de septième paramètre de sortie.

<a name="uo-getstatictilesarray-comportement"></a>
### Comportement

- Les données locales sont lues. La recherche ne modifie pas FindItem/FindCount et n'effectue pas de commande de déplacement, de cible ou de réseau.
- Ordre : X ascendant, dans X - Y ascendant. Les enregistrements d'une cellule préservent l'ordre du pont ; il n'est pas trié par distance ou par hauteur.
- La recherche est traitée par morceaux allant jusqu'à 32 cellules avec un budget souple d'environ 1 ms. L'annulation est vérifiée entre les portions. Une cellule complexe ou une lecture à froid peut dépasser le budget. Il est préférable de diviser une grande surface ; le monde peut changer en lisant.
- La branche Statique du client actuel comprend Statique, Multi et Objet de la cellule, y compris les objets chargés au sol ; Les services terrestres et mobiles ne sont pas inclus. Elle est plus large que la sélection classique de fichiers statiques uniquement.

<a name="uo-getstatictilesarray-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getstatictilesarray-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetStaticTilesArray(UO.GetX(), UO.GetY(), UO.GetX() + 2, UO.GetY() + 2, UO.WorldNum(), 0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getstatictilesarray-1-rechercher-à-proximité-dun-personnage---script-direct"></a>
#### 1. Rechercher à proximité d'un personnage - script direct

**Paramètres et déroulement de l’exécution :**

- x/y — position self, carte — carte actuelle. La région 3×3 comprend les limites. Dans Ex, deux type sont transmis, sous forme normale un. Modifiez les échantillons en fonction de vos ressources ; c'est un objet graphic, pas un objet ID.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArray(x, y, x + 2, y + 2, map, 0x0CCA);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getstatictilesarray-2-angles-réorganisés-et-sortie-de-tous-les-champs---fonction-script"></a>
#### 2. Angles réorganisés et sortie de tous les champs - fonction script

**Paramètres et déroulement de l’exécution :**

- La région 2×2 est transférée du plus grand angle au plus petit. L'algorithme lui-même normalise les limites. ligne - un enregistrement ; PrintTile est déclaré dans son intégralité et ne formate que les nombres, sans rien déplacer. graphic - type, x/y - coordonnées, z - hauteur, hue - couleur. Pour les terrains, un conditionnel hue=0 est passé : il n'y a pas de champ de couleur dans le registre foncier.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArray(x + 1, y + 1, x, y, map, 0x0CCA);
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

<a name="uo-getstatictilesarray-3-ré-interrogation-avec-limite-de-tentatives---classe-de-script"></a>
#### 3. Ré-interrogation avec limite de tentatives - Classe de script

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
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArray(x, y, x, y, map, 0x0CCA);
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

---

<a name="uo-getstatictilesarrayex"></a>
## UO.GetStaticTilesArrayEx

[Українська](UO-Topic-world-geometry#uo-getstatictilesarrayex) · [Русский](RU-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [English](EN-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [Deutsch](DE-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [Français](FR-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [Italiano](IT-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [Español](ES-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [日本語](JA-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [한국어](KO-UO-Topic-world-geometry#uo-getstatictilesarrayex)

<a name="uo-getstatictilesarrayex-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetStaticTilesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Recherche les entrées Statique/Multi/Item par graphic/type dans un rectangle.

<a name="uo-getstatictilesarrayex-paramètres"></a>
### Paramètres

- `Xmin` — Coordonnées mondiales de deux angles inclus ; 0..65535. Les angles réarrangés sont normalisés. Zone ne dépassant pas les cellules 1 000 000 ; des limites non valides provoquent une erreur de script avant la lecture de la carte.
- `Ymin` — Coordonnées mondiales de deux angles inclus ; 0..65535. Les angles réarrangés sont normalisés. Zone ne dépassant pas les cellules 1 000 000 ; des limites non valides provoquent une erreur de script avant la lecture de la carte.
- `Xmax` — Coordonnées mondiales de deux angles inclus ; 0..65535. Les angles réarrangés sont normalisés. Zone ne dépassant pas les cellules 1 000 000 ; des limites non valides provoquent une erreur de script avant la lecture de la carte.
- `Ymax` — Coordonnées mondiales de deux angles inclus ; 0..65535. Les angles réarrangés sont normalisés. Zone ne dépassant pas les cellules 1 000 000 ; des limites non valides provoquent une erreur de script avant la lecture de la carte.
- `WorldNum` — Carte/facette 0..255 ; utilisez UO.WorldNum(). Une autre carte donne un tableau vide. Si la carte change entre les morceaux, le résultat partiel est ignoré.
- `TileTypes` — Tableau de graphic/type numériques ; chaque type correspondant est activé. La répétition de type ne duplique pas les entrées. Le scalaire est également considéré comme un type. Un tableau vide signifie tout type ; un tableau d'un 0 recherche uniquement 0.

<a name="uo-getstatictilesarrayex-valeur-de-retour"></a>
### Valeur de retour

Entrées du tableau [graphic, X, Y, Z, hue] ; tous les champs int. graphic - type, Z - base, hue - couleur. Plusieurs entrées de cellule restent séparées. Aucune correspondance : tableau vide. La quantité est ArrayLength(résultat), pas le résultat lui-même. Les indices commencent par 0. Il ne s'agit pas d'un enregistrement bool, serial ou Pascal ; il n'y a pas de septième paramètre de sortie.

<a name="uo-getstatictilesarrayex-comportement"></a>
### Comportement

- Les données locales sont lues. La recherche ne modifie pas FindItem/FindCount et n'effectue pas de commande de déplacement, de cible ou de réseau.
- Ordre : X ascendant, dans X - Y ascendant. Les enregistrements d'une cellule préservent l'ordre du pont ; il n'est pas trié par distance ou par hauteur.
- La recherche est traitée par morceaux allant jusqu'à 32 cellules avec un budget souple d'environ 1 ms. L'annulation est vérifiée entre les portions. Une cellule complexe ou une lecture à froid peut dépasser le budget. Il est préférable de diviser une grande surface ; le monde peut changer en lisant.
- La branche Statique du client actuel comprend Statique, Multi et Objet de la cellule, y compris les objets chargés au sol ; Les services terrestres et mobiles ne sont pas inclus. Elle est plus large que la sélection classique de fichiers statiques uniquement.

<a name="uo-getstatictilesarrayex-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getstatictilesarrayex-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetStaticTilesArrayEx(UO.X(), UO.Y(), UO.X() + 1, UO.Y() + 1, UO.WorldNum(), new[] { 0x0CCA });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getstatictilesarrayex-1-rechercher-à-proximité-dun-personnage---script-direct"></a>
#### 1. Rechercher à proximité d'un personnage - script direct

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

<a name="uo-getstatictilesarrayex-2-angles-réorganisés-et-sortie-de-tous-les-champs---fonction-script"></a>
#### 2. Angles réorganisés et sortie de tous les champs - fonction script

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

<a name="uo-getstatictilesarrayex-3-ré-interrogation-avec-limite-de-tentatives---classe-de-script"></a>
#### 3. Ré-interrogation avec limite de tentatives - Classe de script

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

---

<a name="uo-getsurfacez"></a>
## UO.GetSurfaceZ

[Українська](UO-Topic-world-geometry#uo-getsurfacez) · [Русский](RU-UO-Topic-world-geometry#uo-getsurfacez) · [English](EN-UO-Topic-world-geometry#uo-getsurfacez) · [Deutsch](DE-UO-Topic-world-geometry#uo-getsurfacez) · [Français](FR-UO-Topic-world-geometry#uo-getsurfacez) · [Italiano](IT-UO-Topic-world-geometry#uo-getsurfacez) · [Español](ES-UO-Topic-world-geometry#uo-getsurfacez) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getsurfacez) · [日本語](JA-UO-Topic-world-geometry#uo-getsurfacez) · [한국어](KO-UO-Topic-world-geometry#uo-getsurfacez)

<a name="uo-getsurfacez-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetSurfaceZ(object? arg0, object? arg1, object? arg2);
```

Lit la hauteur moyenne de la surface du sol dans une cellule.

<a name="uo-getsurfacez-paramètres"></a>
### Paramètres

- `X` — Coordonnée mondiale X de la cellule de la carte actuelle, pas la position dans le Gump.
- `Y` — Coordonnée mondiale Y de la cellule actuelle de la carte.
- `WorldNum` — Numéro de carte/facette ; utilisez UO.WorldNum(). Seule la carte actuellement chargée est lue.

<a name="uo-getsurfacez-valeur-de-retour"></a>
### Valeur de retour

int — Land.AverageZ, y compris la hauteur négative et 0. S'il n'y a pas de carte/sol ou une incompatibilité de carte, 0 est renvoyé, donc cette valeur ne distingue pas les données manquantes de la vraie hauteur 0. Ce n'est pas bool, le sol ou la hauteur du statique le plus proche.

<a name="uo-getsurfacez-comportement"></a>
### Comportement

- La commande lit la carte locale et ne déclenche ni mouvement ni cible. Une cellule en dehors de la taille de la carte n'est pas remplacée par une cellule dans une colonne adjacente.
- La hauteur de Z, graphic/type, la couleur de hue, les drapeaux et la couche d'équipement ont des significations différentes. Null graphic ou Z=0 peuvent être des données valides ; vérifiez le formulaire de résultat.

<a name="uo-getsurfacez-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getsurfacez-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetSurfaceZ(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getsurfacez-1-taille-moyenne-sous-caractère---écriture-directe"></a>
#### 1. Taille moyenne sous caractère - écriture directe

**Paramètres et déroulement de l’exécution :**

- Les trois paramètres concernent la cellule actuelle de la carte. z est une hauteur numérique et non le résultat d'un mouvement.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var z = UO.GetSurfaceZ(x, y, map);
UO.Print("Average land Z: " + Convert.ToString(z));
```

<a name="uo-getsurfacez-2-vérifier-la-disponibilité-du-terrain-avant-de-lire---fonction-script"></a>
#### 2. Vérifier la disponibilité du terrain avant de lire - fonction script

**Paramètres et déroulement de l’exécution :**

- GetMapCell est nécessaire pour distinguer les données manquantes de la hauteur 0. La carte peut encore changer entre deux appels.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    var map = UO.WorldNum();
    var cell = UO.GetMapCell(x, y, map);
    if (Truth(ArrayLength(cell) == 3))
    {
        UO.Print("Average: " + Convert.ToString(UO.GetSurfaceZ(x, y, map)));
    }
    else
    {
        UO.Print("No land data");
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getsurfacez-3-afficher-le-changement-de-hauteur-moyenne-vers-lest---classe-de-scénario"></a>
#### 3. Afficher le changement de hauteur moyenne vers l'est - Classe de scénario

**Paramètres et déroulement de l’exécution :**

- La différence montre la pente de la terre. Cet exemple ne déplace rien et ne calcule pas l'itinéraire.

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
        var map = UO.WorldNum();
        var a = UO.GetMapCell(x, y, map);
        var b = UO.GetMapCell(x + 1, y, map);
        if (Truth(ArrayLength(a) == 3) && Truth(ArrayLength(b) == 3))
        {
            var difference = UO.GetSurfaceZ(x + 1, y, map) - UO.GetSurfaceZ(x, y, map);
            UO.Print("Average difference: " + Convert.ToString(difference));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gettileflags"></a>
## UO.GetTileFlags

[Українська](UO-Topic-world-geometry#uo-gettileflags) · [Русский](RU-UO-Topic-world-geometry#uo-gettileflags) · [English](EN-UO-Topic-world-geometry#uo-gettileflags) · [Deutsch](DE-UO-Topic-world-geometry#uo-gettileflags) · [Français](FR-UO-Topic-world-geometry#uo-gettileflags) · [Italiano](IT-UO-Topic-world-geometry#uo-gettileflags) · [Español](ES-UO-Topic-world-geometry#uo-gettileflags) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-gettileflags) · [日本語](JA-UO-Topic-world-geometry#uo-gettileflags) · [한국어](KO-UO-Topic-world-geometry#uo-gettileflags)

<a name="uo-gettileflags-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetTileFlags(object? arg0, object? arg1);
```

Lit le masque de bits de propriété graphic à partir de l'entrée de données de tuile.

<a name="uo-gettileflags-paramètres"></a>
### Paramètres

- `group` - 0 - table des terrains ; 1 — table de graphic statique. L'implémentation considère tout groupe non nul comme une seconde table ; utilisez 0 ou 1.
- `tileId` — Entrées graphiques/type dans les données de tuile, généralement l'entier 0…65535. Ce n'est pas le serial d'un objet ou un indice de statique à l'intérieur d'une cellule.

<a name="uo-gettileflags-valeur-de-retour"></a>
### Valeur de retour

int — bits faibles 32 des indicateurs de données de tuile. L’ensemble de bits le plus significatif donne un nombre de signe négatif. 0 signifie l'absence de ces drapeaux ou un tileId invalide ; Ce n'est pas un signe indépendant d'erreur et non bool. Multiple properties can be set at the same time.

<a name="uo-gettileflags-comportement"></a>
### Comportement

- Cette commande lit l'entrée de référence graphic ; les coordonnées mondiales ne sont pas nécessaires. group=0 et group=1 sélectionnent des tables différentes même si tileId est le même.
- La propriété est lue à partir des données graphic, et non à partir de l'état actuel d'un élément particulier.

<a name="uo-gettileflags-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-gettileflags-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetTileFlags(1, 0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettileflags-1-lire-la-propriété-du-statique-connu-graphic---script-direct"></a>
#### 1. Lire la propriété du statique connu graphic - script direct

**Paramètres et déroulement de l’exécution :**

- group=1 sélectionne les données de tuiles statiques ; tileId=0x0CCA - graphic arbre.
- value contient le résultat décrit dans la section Retours ; sa signification ne coïncide pas avec serial.

```csharp
var value = UO.GetTileFlags(1, 0x0CCA);
if (Truth((Convert.ToUInt64(value) & 0x40UL) != 0))
{
    UO.Print("Impassable flag is set");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettileflags-2-lire-la-propriété-graphic-dun-élément-trouvé---fonction-de-script"></a>
#### 2. Lire la propriété graphic d'un élément trouvé - fonction de script

**Paramètres et déroulement de l’exécution :**

- FindType renvoie serial. GetType le transforme en graphic numérique.
- group=1 est utilisé pour les éléments ; dans tileId graphic est transmis, pas l'élément.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileFlags(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettileflags-3-lire-la-propriété-du-sol-sous-le-personnage---classe-scénario"></a>
#### 3. Lire la propriété du sol sous le personnage - classe scénario

**Paramètres et déroulement de l’exécution :**

- Les deux premiers arguments GetLandscapeTile sont le monde actuel X/Y ; la troisième est la carte actuelle.
- land[0] contient des terrains graphic. group=0 sélectionne les données des tuiles de terrain. Pour GetTileLayer/GetTileHeight le sol donne 0.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileFlags(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gettileheight"></a>
## UO.GetTileHeight

[Українська](UO-Topic-world-geometry#uo-gettileheight) · [Русский](RU-UO-Topic-world-geometry#uo-gettileheight) · [English](EN-UO-Topic-world-geometry#uo-gettileheight) · [Deutsch](DE-UO-Topic-world-geometry#uo-gettileheight) · [Français](FR-UO-Topic-world-geometry#uo-gettileheight) · [Italiano](IT-UO-Topic-world-geometry#uo-gettileheight) · [Español](ES-UO-Topic-world-geometry#uo-gettileheight) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-gettileheight) · [日本語](JA-UO-Topic-world-geometry#uo-gettileheight) · [한국어](KO-UO-Topic-world-geometry#uo-gettileheight)

<a name="uo-gettileheight-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetTileHeight(object? arg0, object? arg1);
```

Lit la hauteur graphic à partir de l'entrée de données de tuile.

<a name="uo-gettileheight-paramètres"></a>
### Paramètres

- `group` - 0 - table des terrains ; 1 — table de graphic statique. L'implémentation considère tout groupe non nul comme une seconde table ; utilisez 0 ou 1.
- `tileId` — Entrées graphiques/type dans les données de tuile, généralement l'entier 0…65535. Ce n'est pas le serial d'un objet ou un indice de statique à l'intérieur d'une cellule.

<a name="uo-gettileheight-valeur-de-retour"></a>
### Valeur de retour

int est la hauteur du graphique en unités Z à partir des données de tuile. Il s'agit de la hauteur du graphique, et non de la coordonnée mondiale de sa base Z. Pour le sol, une entrée manquante ou une hauteur nulle, 0 est renvoyé. La hauteur en elle-même ne prouve pas l'aptitude au cross-country.

<a name="uo-gettileheight-comportement"></a>
### Comportement

- Cette commande lit l'entrée de référence graphic ; les coordonnées mondiales ne sont pas nécessaires. group=0 et group=1 sélectionnent des tables différentes même si tileId est le même.
- La propriété est lue à partir des données graphic, et non à partir de l'état actuel d'un élément particulier.

<a name="uo-gettileheight-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-gettileheight-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetTileHeight(1, 0x0CCA);
UO.Print("GetTileHeight: " + Convert.ToString(result));
```

<a name="uo-gettileheight-1-lire-la-propriété-du-statique-connu-graphic---script-direct"></a>
#### 1. Lire la propriété du statique connu graphic - script direct

**Paramètres et déroulement de l’exécution :**

- group=1 sélectionne les données de tuiles statiques ; tileId=0x0CCA - graphic arbre.
- value contient le résultat décrit dans la section Retours ; sa signification ne coïncide pas avec serial.

```csharp
var value = UO.GetTileHeight(1, 0x0CCA);
UO.Print("Tiledata height: " + Convert.ToString(value));
```

<a name="uo-gettileheight-2-lire-la-propriété-graphic-dun-élément-trouvé---fonction-de-script"></a>
#### 2. Lire la propriété graphic d'un élément trouvé - fonction de script

**Paramètres et déroulement de l’exécution :**

- FindType renvoie serial. GetType le transforme en graphic numérique.
- group=1 est utilisé pour les éléments ; dans tileId graphic est transmis, pas l'élément.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileHeight(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettileheight-3-lire-la-propriété-du-sol-sous-le-personnage---classe-scénario"></a>
#### 3. Lire la propriété du sol sous le personnage - classe scénario

**Paramètres et déroulement de l’exécution :**

- Les deux premiers arguments GetLandscapeTile sont le monde actuel X/Y ; la troisième est la carte actuelle.
- land[0] contient des terrains graphic. group=0 sélectionne les données des tuiles de terrain. Pour GetTileLayer/GetTileHeight le sol donne 0.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileHeight(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gettilelayer"></a>
## UO.GetTileLayer

[Українська](UO-Topic-world-geometry#uo-gettilelayer) · [Русский](RU-UO-Topic-world-geometry#uo-gettilelayer) · [English](EN-UO-Topic-world-geometry#uo-gettilelayer) · [Deutsch](DE-UO-Topic-world-geometry#uo-gettilelayer) · [Français](FR-UO-Topic-world-geometry#uo-gettilelayer) · [Italiano](IT-UO-Topic-world-geometry#uo-gettilelayer) · [Español](ES-UO-Topic-world-geometry#uo-gettilelayer) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-gettilelayer) · [日本語](JA-UO-Topic-world-geometry#uo-gettilelayer) · [한국어](KO-UO-Topic-world-geometry#uo-gettilelayer)

<a name="uo-gettilelayer-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetTileLayer(object? arg0, object? arg1);
```

Lit le numéro de couche d'équipement à partir de l'entrée de données de tuile.

<a name="uo-gettilelayer-paramètres"></a>
### Paramètres

- `group` - 0 - table des terrains ; 1 — table de graphic statique. L'implémentation considère tout groupe non nul comme une seconde table ; utilisez 0 ou 1.
- `tileId` — Entrées graphiques/type dans les données de tuile, généralement l'entier 0…65535. Ce n'est pas le serial d'un objet ou un indice de statique à l'intérieur d'une cellule.

<a name="uo-gettilelayer-valeur-de-retour"></a>
### Valeur de retour

int — numéro de la couche d'équipement graphic : par exemple 1=Rhand, 2=Lhand, 21=Backpack. Pour une couche au sol, une entrée manquante ou une couche nulle, 0 est renvoyé. Ce n'est pas l'ordre de la statique dans une cellule, ni un étage, ni Z.

<a name="uo-gettilelayer-comportement"></a>
### Comportement

- Cette commande lit l'entrée de référence graphic ; les coordonnées mondiales ne sont pas nécessaires. group=0 et group=1 sélectionnent des tables différentes même si tileId est le même.
- La propriété est lue à partir des données graphic, et non à partir de l'état actuel d'un élément particulier.

<a name="uo-gettilelayer-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-gettilelayer-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetTileLayer(1, 0x0CCA);
UO.Print("GetTileLayer: " + Convert.ToString(result));
```

<a name="uo-gettilelayer-1-lire-la-propriété-du-statique-connu-graphic---script-direct"></a>
#### 1. Lire la propriété du statique connu graphic - script direct

**Paramètres et déroulement de l’exécution :**

- group=1 sélectionne les données de tuiles statiques ; tileId=0x0CCA - graphic arbre.
- value contient le résultat décrit dans la section Retours ; sa signification ne coïncide pas avec serial.

```csharp
var value = UO.GetTileLayer(1, 0x0CCA);
if (Truth(value == 1))
{
    UO.Print("Right-hand graphic");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettilelayer-2-lire-la-propriété-graphic-dun-élément-trouvé---fonction-de-script"></a>
#### 2. Lire la propriété graphic d'un élément trouvé - fonction de script

**Paramètres et déroulement de l’exécution :**

- FindType renvoie serial. GetType le transforme en graphic numérique.
- group=1 est utilisé pour les éléments ; dans tileId graphic est transmis, pas l'élément.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileLayer(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettilelayer-3-lire-la-propriété-du-sol-sous-le-personnage---classe-scénario"></a>
#### 3. Lire la propriété du sol sous le personnage - classe scénario

**Paramètres et déroulement de l’exécution :**

- Les deux premiers arguments GetLandscapeTile sont le monde actuel X/Y ; la troisième est la carte actuelle.
- land[0] contient des terrains graphic. group=0 sélectionne les données des tuiles de terrain. Pour GetTileLayer/GetTileHeight le sol donne 0.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileLayer(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gettilename"></a>
## UO.GetTileName

[Українська](UO-Topic-world-geometry#uo-gettilename) · [Русский](RU-UO-Topic-world-geometry#uo-gettilename) · [English](EN-UO-Topic-world-geometry#uo-gettilename) · [Deutsch](DE-UO-Topic-world-geometry#uo-gettilename) · [Français](FR-UO-Topic-world-geometry#uo-gettilename) · [Italiano](IT-UO-Topic-world-geometry#uo-gettilename) · [Español](ES-UO-Topic-world-geometry#uo-gettilename) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-gettilename) · [日本語](JA-UO-Topic-world-geometry#uo-gettilename) · [한국어](KO-UO-Topic-world-geometry#uo-gettilename)

<a name="uo-gettilename-signatures-c"></a>
### Signatures C#

```csharp
string UO.GetTileName(object? arg0, object? arg1);
```

Lit le nom graphic à partir de l'entrée de données de tuile.

<a name="uo-gettilename-paramètres"></a>
### Paramètres

- `group` - 0 - table des terrains ; 1 — table de graphic statique. L'implémentation considère tout groupe non nul comme une seconde table ; utilisez 0 ou 1.
- `tileId` — Entrées graphiques/type dans les données de tuile, généralement l'entier 0…65535. Ce n'est pas le serial d'un objet ou un indice de statique à l'intérieur d'une cellule.

<a name="uo-gettilename-valeur-de-retour"></a>
### Valeur de retour

string — nom issu des fichiers de jeu TileData. Une chaîne vide signifie un nom vide ou un tileId invalide. Le nom est tiré des ressources du jeu et n'est pas automatiquement traduit dans la langue de l'interface IDE. Ce n'est pas le nom d'un élément spécifique du serveur.

<a name="uo-gettilename-comportement"></a>
### Comportement

- Cette commande lit l'entrée de référence graphic ; les coordonnées mondiales ne sont pas nécessaires. group=0 et group=1 sélectionnent des tables différentes même si tileId est le même.
- La propriété est lue à partir des données graphic, et non à partir de l'état actuel d'un élément particulier.

<a name="uo-gettilename-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-gettilename-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetTileName(1, 0x0CCA);
UO.Print("GetTileName: " + Convert.ToString(result));
```

<a name="uo-gettilename-1-lire-la-propriété-du-statique-connu-graphic---script-direct"></a>
#### 1. Lire la propriété du statique connu graphic - script direct

**Paramètres et déroulement de l’exécution :**

- group=1 sélectionne les données de tuiles statiques ; tileId=0x0CCA - graphic arbre.
- value contient le résultat décrit dans la section Retours ; sa signification ne coïncide pas avec serial.

```csharp
var value = UO.GetTileName(1, 0x0CCA);
if (Truth(value != ""))
{
    UO.Print(value);
}
else
{
    UO.Print("No tiledata name");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettilename-2-lire-la-propriété-graphic-dun-élément-trouvé---fonction-de-script"></a>
#### 2. Lire la propriété graphic d'un élément trouvé - fonction de script

**Paramètres et déroulement de l’exécution :**

- FindType renvoie serial. GetType le transforme en graphic numérique.
- group=1 est utilisé pour les éléments ; dans tileId graphic est transmis, pas l'élément.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileName(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettilename-3-lire-la-propriété-du-sol-sous-le-personnage---classe-scénario"></a>
#### 3. Lire la propriété du sol sous le personnage - classe scénario

**Paramètres et déroulement de l’exécution :**

- Les deux premiers arguments GetLandscapeTile sont le monde actuel X/Y ; la troisième est la carte actuelle.
- land[0] contient des terrains graphic. group=0 sélectionne les données des tuiles de terrain. Pour GetTileLayer/GetTileHeight le sol donne 0.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileName(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gettilexym"></a>
## UO.GetTileXYM

[Українська](UO-Topic-world-geometry#uo-gettilexym) · [Русский](RU-UO-Topic-world-geometry#uo-gettilexym) · [English](EN-UO-Topic-world-geometry#uo-gettilexym) · [Deutsch](DE-UO-Topic-world-geometry#uo-gettilexym) · [Français](FR-UO-Topic-world-geometry#uo-gettilexym) · [Italiano](IT-UO-Topic-world-geometry#uo-gettilexym) · [Español](ES-UO-Topic-world-geometry#uo-gettilexym) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-gettilexym) · [日本語](JA-UO-Topic-world-geometry#uo-gettilexym) · [한국어](KO-UO-Topic-world-geometry#uo-gettilexym)

<a name="uo-gettilexym-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetTileXYM(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Lit le graphic ID correspondant à partir de la chaîne d'objets de la cellule de la carte de jeu actuellement chargée.

<a name="uo-gettilexym-paramètres"></a>
### Paramètres

- `x` — Coordonner les cellules X, int.
- `y` — Coordonner les cellules Y, int.
- `map` — Numéro de carte ; doit correspondre à World.MapIndex et World.Map doit exister.
- `tileStart` — Bordure graphique inférieure activée.
- `tileEnd` — La bordure supérieure incluse du graphique. La plage inversée n'est pas réorganisée et ne produit pas de correspondances.
- `uoPath` - Le paramètre de compatibilité est converti en string, mais le pont actuel ne l'utilise pas et ne charge pas l'autre dossier de fichiers UO.

<a name="uo-gettilexym-valeur-de-retour"></a>
### Valeur de retour

Tableau int avec des quads plats [graphic,x,y,z,graphic,x,y,z,...]. L'erreur de mappage donne un tableau vide et un message ; aucune correspondance n'entraîne également un tableau vide.

<a name="uo-gettilexym-comportement"></a>
### Comportement

- Suit World.Map.GetTile(x,y).TNext et vérifie tileStart<=Graphic<=tileEnd. Les types d'objets ne sont pas filtrés séparément : il s'agit d'une chaîne de cellules, pas seulement de données statiques.
- La commande lit la géométrie chargée du client. Les données d'une autre carte/facette ne sont pas chargées. Le paramètre uoPath n'est pas utilisé pour télécharger des fichiers ; le nombre d'entrées est égal à la longueur du tableau/4.

<a name="uo-gettilexym-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-gettilexym-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 0, 65535, "");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettilexym-1-tous-les-graphiques-de-la-cellule-actuelle-sont-un-script-direct"></a>
#### 1. Tous les graphiques de la cellule actuelle sont un script direct

**Paramètres et déroulement de l’exécution :**

- Chaque entrée occupe quatre int.

```csharp
var tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,"");
UO.Print(Convert.ToString(ArrayLength(tiles)/4));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-gettilexym-2-imprimer-graphic-et-hauteur---fonction-script"></a>
#### 2. Imprimer graphic et hauteur - fonction script

**Paramètres et déroulement de l’exécution :**

- Les indices i et i+3 correspondent à graphic et z du même enregistrement.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 0, 65535, "");
    for (int i = (int)(0); i <= ArrayLength(tiles) - 1; i += (int)(4))
    {
        UO.Print(Convert.ToString(tiles[i]) + " " + Convert.ToString(tiles[i + 3]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-gettilexym-3-plage-inversée---classe-de-script"></a>
#### 3. Plage inversée - Classe de script

**Paramètres et déroulement de l’exécution :**

- La plage 100..99 ne contient aucun graphic et produit un tableau vide.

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
        var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 100, 99, "");
        UO.Print(Convert.ToString(ArrayLength(tiles)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-getuserstatic"></a>
## UO.GetUserStatic

[Українська](UO-Topic-world-geometry#uo-getuserstatic) · [Русский](RU-UO-Topic-world-geometry#uo-getuserstatic) · [English](EN-UO-Topic-world-geometry#uo-getuserstatic) · [Deutsch](DE-UO-Topic-world-geometry#uo-getuserstatic) · [Français](FR-UO-Topic-world-geometry#uo-getuserstatic) · [Italiano](IT-UO-Topic-world-geometry#uo-getuserstatic) · [Español](ES-UO-Topic-world-geometry#uo-getuserstatic) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getuserstatic) · [日本語](JA-UO-Topic-world-geometry#uo-getuserstatic) · [한국어](KO-UO-Topic-world-geometry#uo-getuserstatic)

<a name="uo-getuserstatic-signatures-c"></a>
### Signatures C#

```csharp
string UO.GetUserStatic(object? arg0);
```

Lit un enregistrement statique utilisateur enregistré.

<a name="uo-getuserstatic-paramètres"></a>
### Paramètres

- `id` - int ID, obtenu par AddUserStatic ; pas le graphic/type et pas le serial du monde.

<a name="uo-getuserstatic-valeur-de-retour"></a>
### Valeur de retour

string — enregistrement sérialisé enregistré ; inconnu ID donne une chaîne vide.

<a name="uo-getuserstatic-comportement"></a>
### Comportement

- state.UserStatics.TryGetValue renvoie la chaîne sans l'analyser. Notation géométrique - "graphic|x|y|z|hue|map" ; les anciennes entrées de texte peuvent être un texte différent.
- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

<a name="uo-getuserstatic-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getuserstatic-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetUserStatic(1);
UO.Print("GetUserStatic: " + Convert.ToString(result));
```

<a name="uo-getuserstatic-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit un enregistrement statique utilisateur enregistré.

```csharp
UO.Print(UO.GetUserStatic(1));
```

<a name="uo-getuserstatic-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- state.UserStatics.TryGetValue renvoie la chaîne sans l'analyser. Notation géométrique - "graphic|x|y|z|hue|map" ; les anciennes entrées de texte peuvent être un texte différent.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.GetUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getuserstatic-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            UO.Print(UO.GetUserStatic(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getuserstatics"></a>
## UO.GetUserStatics

[Українська](UO-Topic-world-geometry#uo-getuserstatics) · [Русский](RU-UO-Topic-world-geometry#uo-getuserstatics) · [English](EN-UO-Topic-world-geometry#uo-getuserstatics) · [Deutsch](DE-UO-Topic-world-geometry#uo-getuserstatics) · [Français](FR-UO-Topic-world-geometry#uo-getuserstatics) · [Italiano](IT-UO-Topic-world-geometry#uo-getuserstatics) · [Español](ES-UO-Topic-world-geometry#uo-getuserstatics) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getuserstatics) · [日本語](JA-UO-Topic-world-geometry#uo-getuserstatics) · [한국어](KO-UO-Topic-world-geometry#uo-getuserstatics)

<a name="uo-getuserstatics-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetUserStatics();
```

Lit l'état.UserStatics.

<a name="uo-getuserstatics-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getuserstatics-valeur-de-retour"></a>
### Valeur de retour

Tableau de chaînes [id, serializedText], triées par identifiant. Chaque identifiant est int, serializedText - string ; un dictionnaire vide donne un tableau vide.

<a name="uo-getuserstatics-comportement"></a>
### Comportement

- Lit l'état.UserStatics. La notation géométrique est stockée sous la forme « graphic|x|y|z|hue|map » ; les entrées de texte plus anciennes AddUserStatic peuvent avoir un format différent. Il s'agit d'entrées d'utilisateurs locaux, et non de toutes les cartes statiques.
- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

<a name="uo-getuserstatics-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getuserstatics-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetUserStatics();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getuserstatics-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit l'état.UserStatics.

```csharp
var records = UO.GetUserStatics();
UO.Print(UO.GetArrayLength(records));
```

<a name="uo-getuserstatics-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Lit l'état.UserStatics. La notation géométrique est stockée sous la forme « graphic|x|y|z|hue|map » ; les entrées de texte plus anciennes AddUserStatic peuvent avoir un format différent. Il s'agit d'entrées d'utilisateurs locaux, et non de toutes les cartes statiques.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var records = UO.GetUserStatics();
    if (Truth(UO.GetArrayLength(records) > 0))
    {
        UO.Print(records[0][0]);
        UO.Print(records[0][1]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getuserstatics-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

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
        var before = UO.GetUserStatics();
        UO.Wait(500);
        var after = UO.GetUserStatics();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

---

<a name="uo-getworldcell"></a>
## UO.GetWorldCell

[Українська](UO-Topic-world-geometry#uo-getworldcell) · [Русский](RU-UO-Topic-world-geometry#uo-getworldcell) · [English](EN-UO-Topic-world-geometry#uo-getworldcell) · [Deutsch](DE-UO-Topic-world-geometry#uo-getworldcell) · [Français](FR-UO-Topic-world-geometry#uo-getworldcell) · [Italiano](IT-UO-Topic-world-geometry#uo-getworldcell) · [Español](ES-UO-Topic-world-geometry#uo-getworldcell) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getworldcell) · [日本語](JA-UO-Topic-world-geometry#uo-getworldcell) · [한국어](KO-UO-Topic-world-geometry#uo-getworldcell)

<a name="uo-getworldcell-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetWorldCell(object? arg0, object? arg1);
dynamic UO.GetWorldCell(object? arg0, object? arg1, object? arg2);
```

Lit les enregistrements au sol étendus, les enregistrements en surface et les éléments du monde chargés dans la zone sélectionnée.

<a name="uo-getworldcell-paramètres"></a>
### Paramètres

- `x` — Cellule X de la carte actuellement chargée ; coordonnée mondiale, pas position à l'intérieur du gump.
- `y` — Cellule Y de la carte actuellement chargée ; coordonnée mondiale, pas position à l'intérieur du gump.
- `map` — Numéro de carte. Si cet argument n'est pas présent dans le formulaire sélectionné, la carte actuelle est utilisée. Le vrai client lit uniquement les tuiles de la carte actuellement chargée.

<a name="uo-getworldcell-valeur-de-retour"></a>
### Valeur de retour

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

<a name="uo-getworldcell-comportement"></a>
### Comportement

- Les données font référence à la carte actuellement chargée. Une autre carte ou une cellule inaccessible entraîne un tableau vide. Les requêtes directes de tuiles peuvent en outre signaler des discordances de carte ; GetWorldCell et GetWorldTilesArray renvoient immédiatement un tableau vide sans un tel message.
- Les indices de tableau commencent par 0. Vérifiez ArrayLength avant de lire le champ. Z représente l'altitude du monde ; layer est la propriété d'équipement de TileData et Index est le numéro de série de l'entrée de cellule.
- La partie statique utilise GetStaticTiles : sa sélection actuelle inclut également Multi/Item. Un objet mondial peut en outre apparaître sous la forme « object » avec serial ; Ne traitez pas chaque entrée comme un élément unique.
- GetWorldTilesArray limite la région des cellules 1 000 000. Le dépassement de coordonnées en dehors de 0…65535/map en dehors de 0…255 provoque une erreur de commande plutôt qu'un tableau partiel. Pour des sondages fréquents, choisissez une petite zone.

<a name="uo-getworldcell-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getworldcell-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetWorldCell(UO.GetX(), UO.GetY());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getworldcell-1-compter-et-lister-les-enregistrements---script-direct"></a>
#### 1. Compter et lister les enregistrements - script direct

**Paramètres et déroulement de l’exécution :**

- GetWorldCell lit une cellule ; GetWorldTilesArray dans cet exemple lit le carré 3×3 avec les bordures activées.
- cell[i] est un tableau imbriqué. tuile[0] - catégorie, [2] - graphic, [5] - Z.

```csharp
var cells = UO.GetWorldCell(UO.GetX(), UO.GetY());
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

<a name="uo-getworldcell-2-afficher-uniquement-les-entrées-avec-lélément-serial---fonction-de-script"></a>
#### 2. Afficher uniquement les entrées avec l'élément serial - fonction de script

**Paramètres et déroulement de l’exécution :**

- La zone est sélectionnée par coordonnées et non par conteneur.
- La vérification kind="object" sépare les éléments en série des éléments terrestres/statiques ; [1] contient serial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cells = UO.GetWorldCell(UO.GetX(), UO.GetY());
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

<a name="uo-getworldcell-3-sélectionner-des-enregistrements-à-hauteur-de-caractère---classe-de-script"></a>
#### 3. Sélectionner des enregistrements à hauteur de caractère - Classe de script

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
        var cells = UO.GetWorldCell(UO.GetX(), UO.GetY());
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

---

<a name="uo-getworldnum"></a>
## UO.GetWorldNum

[Українська](UO-Topic-world-geometry#uo-getworldnum) · [Русский](RU-UO-Topic-world-geometry#uo-getworldnum) · [English](EN-UO-Topic-world-geometry#uo-getworldnum) · [Deutsch](DE-UO-Topic-world-geometry#uo-getworldnum) · [Français](FR-UO-Topic-world-geometry#uo-getworldnum) · [Italiano](IT-UO-Topic-world-geometry#uo-getworldnum) · [Español](ES-UO-Topic-world-geometry#uo-getworldnum) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getworldnum) · [日本語](JA-UO-Topic-world-geometry#uo-getworldnum) · [한국어](KO-UO-Topic-world-geometry#uo-getworldnum)

<a name="uo-getworldnum-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetWorldNum();
```

Lit le numéro de carte actuel à partir du modèle client.

<a name="uo-getworldnum-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getworldnum-valeur-de-retour"></a>
### Valeur de retour

int — index de la carte actuelle du client, généralement 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur. Le serveur utilisateur peut utiliser un jeu de cartes différent. 0 est une carte à part entière, pas le signe d'une erreur.

<a name="uo-getworldnum-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

<a name="uo-getworldnum-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getworldnum-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetWorldNum();
UO.Print("GetWorldNum: " + Convert.ToString(result));
```

<a name="uo-getworldnum-1-afficher-la-valeur-actuelle-de-votre-personnage---script-direct"></a>
#### 1. Afficher la valeur actuelle de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments fait référence à self. Le numéro de carte actuel est stocké en valeur.
- Convert.ToString convertit le nombre à sortir et ne change pas la signification du résultat.

```csharp
var value = UO.GetWorldNum();
UO.Print("GetWorldNum: " + Convert.ToString(value));
```

<a name="uo-getworldnum-2-utiliser-la-valeur-dans-la-validation-de-lapplication---fonction-de-script"></a>
#### 2. Utiliser la valeur dans la validation de l'application - Fonction de script

**Paramètres et déroulement de l’exécution :**

- La valeur est lue une fois sans aucun argument. Le numéro de carte actuel est utilisé dans le calcul ou la condition indiquée.
- Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetWorldNum();
    var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), value);
    UO.Print("Land record length: " + Convert.ToString(ArrayLength(land)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getworldnum-3-regardez-le-changement-en-une-seconde---cours-de-script"></a>
#### 3. Regardez le changement en une seconde - cours de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels sans argument lisent leur valeur actuelle. UO.Wait(1000) donne une pause en millisecondes entre les prises de vue.
- Le changement comparé est le numéro de la carte actuelle. Un exemple ne change rien au monde et n’attend pas indéfiniment. Les événements au cours de cette seconde peuvent être manqués.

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
        var before = UO.GetWorldNum();
        await Delay(1000);
        var after = UO.GetWorldNum();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getworldtilesarray"></a>
## UO.GetWorldTilesArray

[Українська](UO-Topic-world-geometry#uo-getworldtilesarray) · [Русский](RU-UO-Topic-world-geometry#uo-getworldtilesarray) · [English](EN-UO-Topic-world-geometry#uo-getworldtilesarray) · [Deutsch](DE-UO-Topic-world-geometry#uo-getworldtilesarray) · [Français](FR-UO-Topic-world-geometry#uo-getworldtilesarray) · [Italiano](IT-UO-Topic-world-geometry#uo-getworldtilesarray) · [Español](ES-UO-Topic-world-geometry#uo-getworldtilesarray) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getworldtilesarray) · [日本語](JA-UO-Topic-world-geometry#uo-getworldtilesarray) · [한국어](KO-UO-Topic-world-geometry#uo-getworldtilesarray)

<a name="uo-getworldtilesarray-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetWorldTilesArray(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Lit les enregistrements au sol étendus, les enregistrements en surface et les éléments du monde chargés dans la zone sélectionnée.

<a name="uo-getworldtilesarray-paramètres"></a>
### Paramètres

- `minX` — La première bordure X du rectangle, incluse ; 0…65535.
- `minY` — La première bordure Y du rectangle, incluse ; 0…65535.
- `maxX` — Deuxième limite incluse X ; le plus petit/plus grand des deux X est sélectionné automatiquement.
- `maxY` — Deuxième limite incluse Y ; le plus petit/plus grand des deux Y est sélectionné automatiquement.
- `map` — Numéro de carte. Si cet argument n'est pas présent dans le formulaire sélectionné, la carte actuelle est utilisée. Le vrai client lit uniquement les tuiles de la carte actuellement chargée.

<a name="uo-getworldtilesarray-valeur-de-retour"></a>
### Valeur de retour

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

<a name="uo-getworldtilesarray-comportement"></a>
### Comportement

- Les données font référence à la carte actuellement chargée. Une autre carte ou une cellule inaccessible entraîne un tableau vide. Les requêtes directes de tuiles peuvent en outre signaler des discordances de carte ; GetWorldCell et GetWorldTilesArray renvoient immédiatement un tableau vide sans un tel message.
- Les indices de tableau commencent par 0. Vérifiez ArrayLength avant de lire le champ. Z représente l'altitude du monde ; layer est la propriété d'équipement de TileData et Index est le numéro de série de l'entrée de cellule.
- La partie statique utilise GetStaticTiles : sa sélection actuelle inclut également Multi/Item. Un objet mondial peut en outre apparaître sous la forme « object » avec serial ; Ne traitez pas chaque entrée comme un élément unique.
- GetWorldTilesArray limite la région des cellules 1 000 000. Le dépassement de coordonnées en dehors de 0…65535/map en dehors de 0…255 provoque une erreur de commande plutôt qu'un tableau partiel. Pour des sondages fréquents, choisissez une petite zone.

<a name="uo-getworldtilesarray-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getworldtilesarray-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getworldtilesarray-1-compter-et-lister-les-enregistrements---script-direct"></a>
#### 1. Compter et lister les enregistrements - script direct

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

<a name="uo-getworldtilesarray-2-afficher-uniquement-les-entrées-avec-lélément-serial---fonction-de-script"></a>
#### 2. Afficher uniquement les entrées avec l'élément serial - fonction de script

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

<a name="uo-getworldtilesarray-3-sélectionner-des-enregistrements-à-hauteur-de-caractère---classe-de-script"></a>
#### 3. Sélectionner des enregistrements à hauteur de caractère - Classe de script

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

---

<a name="uo-getx"></a>
## UO.GetX

[Українська](UO-Topic-world-geometry#uo-getx) · [Русский](RU-UO-Topic-world-geometry#uo-getx) · [English](EN-UO-Topic-world-geometry#uo-getx) · [Deutsch](DE-UO-Topic-world-geometry#uo-getx) · [Français](FR-UO-Topic-world-geometry#uo-getx) · [Italiano](IT-UO-Topic-world-geometry#uo-getx) · [Español](ES-UO-Topic-world-geometry#uo-getx) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getx) · [日本語](JA-UO-Topic-world-geometry#uo-getx) · [한국어](KO-UO-Topic-world-geometry#uo-getx)

<a name="uo-getx-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetX();
int UO.GetX(object? arg0);
```

Lit le champ X de l'objet chargé ou du caractère actuel.

<a name="uo-getx-paramètres"></a>
### Paramètres

- `id` est le Serial/ID de l'objet, pas graphic/type. Numéro, chaîne hexadécimale, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self.
- `ObjID` est le Serial/ID de l'objet, pas graphic/type. Numéro, chaîne hexadécimale, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self.

<a name="uo-getx-valeur-de-retour"></a>
### Valeur de retour

int est la coordonnée X. Pour un objet inconnu, 0 est renvoyé. Zéro est également une coordonnée valide. Mesuré en cellules pour les objets du monde ; Ce ne sont pas des pixels d'écran.

<a name="uo-getx-comportement"></a>
### Comportement

- Les dernières données déjà connues du client sont lues ; la demande de mise à jour n'est pas envoyée au serveur.
- Un objet inconnu et une propriété qui n'a pas encore été récupérée peuvent avoir une valeur nulle/vide. Vérifiez Exists et les conditions d'une action particulière.
- Pour un personnage ou un objet au sol, il s'agit de la coordonnée mondiale. L'article à l'intérieur du conteneur a une position X/Y à l'intérieur de la gomme ; la commande ne les traduit pas dans les coordonnées mondiales du propriétaire.
- La coordonnée actuelle de l'objet est lue. Les étapes en attente ne sont pas converties en calculs d'itinéraire par cette commande.

<a name="uo-getx-exemple-csx"></a>
### Exemple .csx

```csharp
int x = UO.GetX();
UO.Print($"X = {x}");
```

<a name="uo-getx-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getx-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetX();
UO.Print("GetX: " + Convert.ToString(result));
```

<a name="uo-getx-1-lisez-vos-coordonnées---script-direct"></a>
#### 1. Lisez vos coordonnées - script direct

**Paramètres et déroulement de l’exécution :**

- La forme sans argument sélectionne self, le caractère actuel.
- la position contient la coordonnée X, pas serial.

```csharp
var position = UO.GetX();
UO.Print("X: " + Convert.ToString(position));
```

<a name="uo-getx-2-comparer-avec-le-caractère-sélectionné---fonction-de-script"></a>
#### 2. Comparer avec le caractère sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- lasttarget doit pointer vers le personnage ou l'objet chargé au sol.
- delta — différence le long d'un axe. Ce n’est pas la longueur du parcours qui compte ; la valeur peut être négative.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetX(other) - UO.GetX();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getx-3-rappelez-vous-le-point-et-comparez-plus-tard---classe-de-script"></a>
#### 3. Rappelez-vous le point et comparez plus tard - classe de script

**Paramètres et déroulement de l’exécution :**

- id="self" est une forme explicite de sélection de caractères. UO.Wait=500 millisecondes.
- La comparaison montre uniquement la modification de l'axe X. Les changements dans l'autre axe ou la rotation ne sont pas pris en compte ici.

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
        var before = UO.GetX("self");
        await Delay(500);
        var after = UO.GetX("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gety"></a>
## UO.GetY

[Українська](UO-Topic-world-geometry#uo-gety) · [Русский](RU-UO-Topic-world-geometry#uo-gety) · [English](EN-UO-Topic-world-geometry#uo-gety) · [Deutsch](DE-UO-Topic-world-geometry#uo-gety) · [Français](FR-UO-Topic-world-geometry#uo-gety) · [Italiano](IT-UO-Topic-world-geometry#uo-gety) · [Español](ES-UO-Topic-world-geometry#uo-gety) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-gety) · [日本語](JA-UO-Topic-world-geometry#uo-gety) · [한국어](KO-UO-Topic-world-geometry#uo-gety)

<a name="uo-gety-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetY();
int UO.GetY(object? arg0);
```

Lit le champ Y de l'objet chargé ou du caractère actuel.

<a name="uo-gety-paramètres"></a>
### Paramètres

- `id` est le Serial/ID de l'objet, pas graphic/type. Numéro, chaîne hexadécimale, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self.
- `ObjID` est le Serial/ID de l'objet, pas graphic/type. Numéro, chaîne hexadécimale, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self.

<a name="uo-gety-valeur-de-retour"></a>
### Valeur de retour

int est la coordonnée Y. Pour un objet inconnu, 0 est renvoyé. Zéro est également une coordonnée valide. Mesuré en cellules pour les objets du monde ; Ce ne sont pas des pixels d'écran.

<a name="uo-gety-comportement"></a>
### Comportement

- Les dernières données déjà connues du client sont lues ; la demande de mise à jour n'est pas envoyée au serveur.
- Un objet inconnu et une propriété qui n'a pas encore été récupérée peuvent avoir une valeur nulle/vide. Vérifiez Exists et les conditions d'une action particulière.
- Pour un personnage ou un objet au sol, il s'agit de la coordonnée mondiale. L'article à l'intérieur du conteneur a une position X/Y à l'intérieur de la gomme ; la commande ne les traduit pas dans les coordonnées mondiales du propriétaire.
- La coordonnée actuelle de l'objet est lue. Les étapes en attente ne sont pas converties en calculs d'itinéraire par cette commande.

<a name="uo-gety-exemple-csx"></a>
### Exemple .csx

```csharp
int y = UO.GetY();
UO.Print($"Y = {y}");
```

<a name="uo-gety-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-gety-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetY();
UO.Print("GetY: " + Convert.ToString(result));
```

<a name="uo-gety-1-lisez-vos-coordonnées---script-direct"></a>
#### 1. Lisez vos coordonnées - script direct

**Paramètres et déroulement de l’exécution :**

- La forme sans argument sélectionne self, le caractère actuel.
- la position contient la coordonnée Y, pas serial.

```csharp
var position = UO.GetY();
UO.Print("Y: " + Convert.ToString(position));
```

<a name="uo-gety-2-comparer-avec-le-caractère-sélectionné---fonction-de-script"></a>
#### 2. Comparer avec le caractère sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- lasttarget doit pointer vers le personnage ou l'objet chargé au sol.
- delta — différence le long d'un axe. Ce n’est pas la longueur du parcours qui compte ; la valeur peut être négative.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetY(other) - UO.GetY();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gety-3-rappelez-vous-le-point-et-comparez-plus-tard---classe-de-script"></a>
#### 3. Rappelez-vous le point et comparez plus tard - classe de script

**Paramètres et déroulement de l’exécution :**

- id="self" est une forme explicite de sélection de caractères. UO.Wait=500 millisecondes.
- La comparaison montre uniquement la modification de l'axe Y. Les changements dans l'autre axe ou la rotation ne sont pas pris en compte ici.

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
        var before = UO.GetY("self");
        await Delay(500);
        var after = UO.GetY("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getz"></a>
## UO.GetZ

[Українська](UO-Topic-world-geometry#uo-getz) · [Русский](RU-UO-Topic-world-geometry#uo-getz) · [English](EN-UO-Topic-world-geometry#uo-getz) · [Deutsch](DE-UO-Topic-world-geometry#uo-getz) · [Français](FR-UO-Topic-world-geometry#uo-getz) · [Italiano](IT-UO-Topic-world-geometry#uo-getz) · [Español](ES-UO-Topic-world-geometry#uo-getz) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getz) · [日本語](JA-UO-Topic-world-geometry#uo-getz) · [한국어](KO-UO-Topic-world-geometry#uo-getz)

<a name="uo-getz-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetZ();
int UO.GetZ(object? arg0);
```

Lit le champ Z de l'objet chargé ou du caractère actuel.

<a name="uo-getz-paramètres"></a>
### Paramètres

- `id` est le Serial/ID de l'objet, pas graphic/type. Numéro, chaîne hexadécimale, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self.
- `ObjID` est le Serial/ID de l'objet, pas graphic/type. Numéro, chaîne hexadécimale, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self.

<a name="uo-getz-valeur-de-retour"></a>
### Valeur de retour

int est la hauteur de Z. Pour un objet inconnu, 0 est renvoyé. Zéro est également une coordonnée valide. La taille peut être négative ; Il ne s’agit pas d’une couche d’équipement ni d’un index statique.

<a name="uo-getz-comportement"></a>
### Comportement

- Les dernières données déjà connues du client sont lues ; la demande de mise à jour n'est pas envoyée au serveur.
- Un objet inconnu et une propriété qui n'a pas encore été récupérée peuvent avoir une valeur nulle/vide. Vérifiez Exists et les conditions d'une action particulière.
- Pour un personnage ou un objet au sol, il s'agit de la coordonnée mondiale. L'article à l'intérieur du conteneur a une position X/Y à l'intérieur de la gomme ; la commande ne les traduit pas dans les coordonnées mondiales du propriétaire.
- La coordonnée actuelle de l'objet est lue. Les étapes en attente ne sont pas converties en calculs d'itinéraire par cette commande.

<a name="uo-getz-exemple-csx"></a>
### Exemple .csx

```csharp
int z = UO.GetZ();
UO.Print($"Z = {z}");
```

<a name="uo-getz-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getz-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetZ();
UO.Print("GetZ: " + Convert.ToString(result));
```

<a name="uo-getz-1-lisez-vos-coordonnées---script-direct"></a>
#### 1. Lisez vos coordonnées - script direct

**Paramètres et déroulement de l’exécution :**

- La forme sans argument sélectionne self, le caractère actuel.
- position contient la hauteur de Z, pas de serial.

```csharp
var position = UO.GetZ();
UO.Print("Z: " + Convert.ToString(position));
```

<a name="uo-getz-2-comparer-avec-le-caractère-sélectionné---fonction-de-script"></a>
#### 2. Comparer avec le caractère sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- lasttarget doit pointer vers le personnage ou l'objet chargé au sol.
- delta — différence le long d'un axe. Ce n’est pas la longueur du parcours qui compte ; la valeur peut être négative.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetZ(other) - UO.GetZ();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getz-3-rappelez-vous-le-point-et-comparez-plus-tard---classe-de-script"></a>
#### 3. Rappelez-vous le point et comparez plus tard - classe de script

**Paramètres et déroulement de l’exécution :**

- id="self" est une forme explicite de sélection de caractères. UO.Wait=500 millisecondes.
- La comparaison montre uniquement la modification de l'axe Z. Les changements dans l'autre axe ou la rotation ne sont pas pris en compte ici.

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
        var before = UO.GetZ("self");
        await Delay(500);
        var after = UO.GetZ("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isminetile"></a>
## UO.IsMineTile

[Українська](UO-Topic-world-geometry#uo-isminetile) · [Русский](RU-UO-Topic-world-geometry#uo-isminetile) · [English](EN-UO-Topic-world-geometry#uo-isminetile) · [Deutsch](DE-UO-Topic-world-geometry#uo-isminetile) · [Français](FR-UO-Topic-world-geometry#uo-isminetile) · [Italiano](IT-UO-Topic-world-geometry#uo-isminetile) · [Español](ES-UO-Topic-world-geometry#uo-isminetile) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-isminetile) · [日本語](JA-UO-Topic-world-geometry#uo-isminetile) · [한국어](KO-UO-Topic-world-geometry#uo-isminetile)

<a name="uo-isminetile-signatures-c"></a>
### Signatures C#

```csharp
int UO.IsMineTile(object? arg0, object? arg1);
```

Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.

<a name="uo-isminetile-paramètres"></a>
### Paramètres

- `x` — int X cellules de la carte actuelle ; coordonnée mondiale, pas un pixel de l'écran.
- `y` — int Y cellules de la carte actuelle ; coordonnée mondiale, pas un pixel de l'écran.

<a name="uo-isminetile-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 — un objet correspondant à la condition a été trouvé ; 0 - il n'y a pas d'objet de ce type ou la cellule/carte est inaccessible.

<a name="uo-isminetile-comportement"></a>
### Comportement

- AnyTileAt contourne la chaîne TNext de la cellule chargée. Condition IsMineTile : Statique/Multi avec StaticFilters.IsRock ou un nom contenant une grotte, une montagne ou un rocher, insensible à la casse.
- La vérification décrit les données/filtres de tuiles locales. Il ne promet pas la disponibilité d'une ressource extraite, la capacité à traverser le pays, la portée ou l'autorisation du serveur pour l'exploitation minière.

<a name="uo-isminetile-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-isminetile-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsMineTile(UO.GetX(), UO.GetY());
UO.Print("IsMineTile: " + Convert.ToString(result));
```

<a name="uo-isminetile-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.

```csharp
UO.Print(UO.IsMineTile(UO.GetX(), UO.GetY()));
```

<a name="uo-isminetile-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- AnyTileAt contourne la chaîne TNext de la cellule chargée. Condition IsMineTile : Statique/Multi avec StaticFilters.IsRock ou un nom contenant une grotte, une montagne ou un rocher, insensible à la casse.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsMineTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isminetile-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La vérification décrit les données/filtres de tuiles locales. Il ne promet pas la disponibilité d'une ressource extraite, la capacité à traverser le pays, la portée ou l'autorisation du serveur pour l'exploitation minière.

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
        var before = UO.IsMineTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsMineTile(x, y));
        return null;
    }
}
```

---

<a name="uo-istreetile"></a>
## UO.IsTreeTile

[Українська](UO-Topic-world-geometry#uo-istreetile) · [Русский](RU-UO-Topic-world-geometry#uo-istreetile) · [English](EN-UO-Topic-world-geometry#uo-istreetile) · [Deutsch](DE-UO-Topic-world-geometry#uo-istreetile) · [Français](FR-UO-Topic-world-geometry#uo-istreetile) · [Italiano](IT-UO-Topic-world-geometry#uo-istreetile) · [Español](ES-UO-Topic-world-geometry#uo-istreetile) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-istreetile) · [日本語](JA-UO-Topic-world-geometry#uo-istreetile) · [한국어](KO-UO-Topic-world-geometry#uo-istreetile)

<a name="uo-istreetile-signatures-c"></a>
### Signatures C#

```csharp
int UO.IsTreeTile(object? arg0, object? arg1);
```

Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.

<a name="uo-istreetile-paramètres"></a>
### Paramètres

- `x` — int X cellules de la carte actuelle ; coordonnée mondiale, pas un pixel de l'écran.
- `y` — int Y cellules de la carte actuelle ; coordonnée mondiale, pas un pixel de l'écran.

<a name="uo-istreetile-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 — un objet correspondant à la condition a été trouvé ; 0 - il n'y a pas d'objet de ce type ou la cellule/carte est inaccessible.

<a name="uo-istreetile-comportement"></a>
### Comportement

- AnyTileAt contourne la chaîne TNext de la cellule chargée. Condition IsTreeTile : Statique/Multi reconnu par StaticFilters.IsTree.
- La vérification décrit les données/filtres de tuiles locales. Il ne promet pas la disponibilité d'une ressource extraite, la capacité à traverser le pays, la portée ou l'autorisation du serveur pour l'exploitation minière.

<a name="uo-istreetile-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-istreetile-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsTreeTile(UO.GetX(), UO.GetY());
UO.Print("IsTreeTile: " + Convert.ToString(result));
```

<a name="uo-istreetile-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.

```csharp
UO.Print(UO.IsTreeTile(UO.GetX(), UO.GetY()));
```

<a name="uo-istreetile-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- AnyTileAt contourne la chaîne TNext de la cellule chargée. Condition IsTreeTile : Statique/Multi reconnu par StaticFilters.IsTree.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsTreeTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-istreetile-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La vérification décrit les données/filtres de tuiles locales. Il ne promet pas la disponibilité d'une ressource extraite, la capacité à traverser le pays, la portée ou l'autorisation du serveur pour l'exploitation minière.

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
        var before = UO.IsTreeTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsTreeTile(x, y));
        return null;
    }
}
```

---

<a name="uo-iswatertile"></a>
## UO.IsWaterTile

[Українська](UO-Topic-world-geometry#uo-iswatertile) · [Русский](RU-UO-Topic-world-geometry#uo-iswatertile) · [English](EN-UO-Topic-world-geometry#uo-iswatertile) · [Deutsch](DE-UO-Topic-world-geometry#uo-iswatertile) · [Français](FR-UO-Topic-world-geometry#uo-iswatertile) · [Italiano](IT-UO-Topic-world-geometry#uo-iswatertile) · [Español](ES-UO-Topic-world-geometry#uo-iswatertile) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-iswatertile) · [日本語](JA-UO-Topic-world-geometry#uo-iswatertile) · [한국어](KO-UO-Topic-world-geometry#uo-iswatertile)

<a name="uo-iswatertile-signatures-c"></a>
### Signatures C#

```csharp
int UO.IsWaterTile(object? arg0, object? arg1);
```

Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.

<a name="uo-iswatertile-paramètres"></a>
### Paramètres

- `x` — int X cellules de la carte actuelle ; coordonnée mondiale, pas un pixel de l'écran.
- `y` — int Y cellules de la carte actuelle ; coordonnée mondiale, pas un pixel de l'écran.

<a name="uo-iswatertile-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 — un objet correspondant à la condition a été trouvé ; 0 - il n'y a pas d'objet de ce type ou la cellule/carte est inaccessible.

<a name="uo-iswatertile-comportement"></a>
### Comportement

- AnyTileAt contourne la chaîne TNext de la cellule chargée. Condition IsWaterTile : Atterrir avec TileData.IsWet ou un objet avec un statique valide graphic et un drapeau IsWet.
- La vérification décrit les données/filtres de tuiles locales. Il ne promet pas la disponibilité d'une ressource extraite, la capacité à traverser le pays, la portée ou l'autorisation du serveur pour l'exploitation minière.

<a name="uo-iswatertile-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-iswatertile-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsWaterTile(UO.GetX(), UO.GetY());
UO.Print("IsWaterTile: " + Convert.ToString(result));
```

<a name="uo-iswatertile-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.

```csharp
UO.Print(UO.IsWaterTile(UO.GetX(), UO.GetY()));
```

<a name="uo-iswatertile-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- AnyTileAt contourne la chaîne TNext de la cellule chargée. Condition IsWaterTile : Atterrir avec TileData.IsWet ou un objet avec un statique valide graphic et un drapeau IsWet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsWaterTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-iswatertile-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La vérification décrit les données/filtres de tuiles locales. Il ne promet pas la disponibilité d'une ressource extraite, la capacité à traverser le pays, la portée ou l'autorisation du serveur pour l'exploitation minière.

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
        var before = UO.IsWaterTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsWaterTile(x, y));
        return null;
    }
}
```

---

<a name="uo-isworldcellpassable"></a>
## UO.IsWorldCellPassable

[Українська](UO-Topic-world-geometry#uo-isworldcellpassable) · [Русский](RU-UO-Topic-world-geometry#uo-isworldcellpassable) · [English](EN-UO-Topic-world-geometry#uo-isworldcellpassable) · [Deutsch](DE-UO-Topic-world-geometry#uo-isworldcellpassable) · [Français](FR-UO-Topic-world-geometry#uo-isworldcellpassable) · [Italiano](IT-UO-Topic-world-geometry#uo-isworldcellpassable) · [Español](ES-UO-Topic-world-geometry#uo-isworldcellpassable) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-isworldcellpassable) · [日本語](JA-UO-Topic-world-geometry#uo-isworldcellpassable) · [한국어](KO-UO-Topic-world-geometry#uo-isworldcellpassable)

<a name="uo-isworldcellpassable-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.IsWorldCellPassable(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Vérifie une transition vers une cellule mondiale adjacente et renvoie le drapeau praticable ainsi que la hauteur.

<a name="uo-isworldcellpassable-paramètres"></a>
### Paramètres

- `CurrX` — Coordonnée mondiale X obligatoire de la cellule source. Entier 0..65535 dans la carte chargée ; ce n'est pas une coordonnée gump.
- `CurrY` — Coordonnée mondiale Y obligatoire de la cellule source. Entier 0..65535 dans la carte chargée ; ce n'est pas une coordonnée gump.
- `CurrZ` — Hauteur initiale obligatoire −128..127. C'est la hauteur du monde, pas le numéro de l'étage. La hauteur non valide est rejetée et non tronquée.
- `DestX` — Coordonnée mondiale X obligatoire de la cellule cible. Entier 0..65535 dans la carte chargée ; ce n'est pas une coordonnée gump.
- `DestY` — Coordonnée mondiale Y obligatoire de la cellule cible. Entier 0..65535 dans la carte chargée ; ce n'est pas une coordonnée gump.
- `DestZ` — Entrée obligatoire Z de rechange, généralement CurrZ. Ce n'est pas une var : la variable ne change pas et ne fixe pas le plancher requis. Lisez la hauteur calculée à partir du résultat [1]. Ce pont rend toujours sa hauteur ; l'argument est nécessaire pour la compatibilité avec la forme Pascal.
- `WorldNum` — Numéro de carte obligatoire : UO.WorldNum(). Seule la carte actuelle aux dimensions connues est vérifiée ; L'autre carte ne se chargera pas.

<a name="uo-isworldcellpassable-valeur-de-retour"></a>
### Valeur de retour

Tableau de deux int : [0] - passabilité, 1 (condition remplie), 0 (condition non remplie) ; [1] - calculé Z. Seul le premier élément est logique. Le tableau lui-même ne peut pas être comparé à true. La taille 0/négatif est acceptable ; pour [0]=0 la hauteur ne prouve pas l'accessibilité. Le rejet des arguments renvoie [0, CurrZ].

<a name="uo-isworldcellpassable-comportement"></a>
### Comportement

- Aucun mouvement, ouverture de porte, réticule ou paquets réseau. La géométrie locale existante est lue ; le serveur peut ultérieurement rejeter l'étape. Deux requêtes peuvent voir des états différents.
- La cellule adjacente est acceptée (la différence X/Y n'est pas supérieure à 1). Une cible plus éloignée, dépassant la carte, absence de personnage/carte et IsDestroyed donnent un refus avant calcul. Pour un itinéraire complet, utilisez GetPathArray ou NewMoveXY.
- Le même X/Y valide donne [1, CurrZ] sans vérification de collision : aucune étape nécessaire. Il ne s’agit pas d’un test de capacité à s’échapper de la cage. L'état du personnage et les règles actuelles de Pathfinder affectent l'étape adjacente ; sans géométrie chargée, il peut être rejeté.

<a name="uo-isworldcellpassable-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-isworldcellpassable-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.IsWorldCellPassable(UO.GetX(), UO.GetY(), UO.GetZ(), UO.GetX() + 1, UO.GetY(), UO.GetZ(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-isworldcellpassable-1-vérifiez-la-cellule-à-lest---script-direct"></a>
#### 1. Vérifiez la cellule à l'est - script direct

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

<a name="uo-isworldcellpassable-2-lire-z-sans-changer-largument-dentrée---fonction-de-script"></a>
#### 2. Lire Z sans changer l'argument d'entrée - fonction de script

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

<a name="uo-isworldcellpassable-3-fonction-complète-iscellopen---classe-de-script"></a>
#### 3. Fonction complète IsCellOpen - classe de script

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

---

<a name="uo-losoptions"></a>
## UO.LOSOptions

[Українська](UO-Topic-world-geometry#uo-losoptions) · [Русский](RU-UO-Topic-world-geometry#uo-losoptions) · [English](EN-UO-Topic-world-geometry#uo-losoptions) · [Deutsch](DE-UO-Topic-world-geometry#uo-losoptions) · [Français](FR-UO-Topic-world-geometry#uo-losoptions) · [Italiano](IT-UO-Topic-world-geometry#uo-losoptions) · [Español](ES-UO-Topic-world-geometry#uo-losoptions) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-losoptions) · [日本語](JA-UO-Topic-world-geometry#uo-losoptions) · [한국어](KO-UO-Topic-world-geometry#uo-losoptions)

<a name="uo-losoptions-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.LOSOptions();
dynamic UO.LOSOptions(object? arg0);
```

Lit ou enregistre le runtime du masque de paramètres local LOS.

<a name="uo-losoptions-paramètres"></a>
### Paramètres

- `value` - Facultatif int ; aucun argument en lecture seule. Dans ce fil, la plage et les bits individuels ne sont pas vérifiés. Le mineur byte (valeur & 0xFF) sélectionne l'algorithme 1..4 ; les autres valeurs du mineur byte dans CheckLosCell utilisent l'algorithme 3. Les algorithmes 1/2 bloquent les murs et les impraticables, 3 bloquent en plus NoShoot et 4 activent NoShoot uniquement avec 0x200 et autorisent les obstacles de fenêtre uniquement avec 0x400. Le bit 0x100 vérifie en outre les deux cellules latérales de chaque pas de faisceau diagonal pour tout algorithme sélectionné. value=0 désactive les vérifications supplémentaires CheckLosCell/diagonale, mais BadLocations et CheckWorldStep restent. Par exemple 4+0x100+0x200+0x400 sélectionne personnalisé avec trois indicateurs ; setter préserve l'algorithme int original et non normalisé.

<a name="uo-losoptions-valeur-de-retour"></a>
### Valeur de retour

int - état.LosOptions après un éventuel enregistrement. Il s'agit d'un code/masque de paramètre, pas de bool et non du résultat d'un contrôle de visibilité.

<a name="uo-losoptions-comportement"></a>
### Comportement

- ExecuteClientApiCompatibility attribue un état. LosOptions reçoit un argument et renvoie le même champ. L'appel n'exécute pas CheckLOS et ne vérifie pas les murs.
- Le paramètre appartient au runtime. Cela ne garantit pas la visibilité du serveur et ne constitue pas un moyen de franchir les obstacles.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.
- Le mineur byte (valeur & 0xFF) sélectionne l'algorithme 1..4 ; les autres valeurs du mineur byte dans CheckLosCell utilisent l'algorithme 3. Les algorithmes 1/2 bloquent les murs et les impraticables, 3 en plus NoShoot et 4 activent NoShoot uniquement avec 0x200 et autorisent les obstacles de fenêtre uniquement avec 0x400. Le bit 0x100 vérifie en outre les deux cellules latérales de chaque pas de faisceau diagonal pour tout algorithme sélectionné. value=0 désactive les vérifications supplémentaires CheckLosCell/diagonale, mais BadLocations et CheckWorldStep restent. Par exemple 4+0x100+0x200+0x400 sélectionne personnalisé avec trois indicateurs ; setter préserve l'algorithme int original et non normalisé.
- Un faisceau de longueur non nulle lit uniquement le _world.Map/World.Map actuellement chargé : via CheckWorldStep vous avez besoin de WorldNum == _world.MapIndex et d'un Player.Pathfinder en direct. Une autre facette n'est pas chargée ou demandée ; il n'y a pas de carte/personnage/pathfinder ou l'étape n'est pas disponible - 0. L'exclusion de X/Y identiques ignore tout le cycle de cellules : avec X/Y dans 0..65535, WorldNum dans 0..255 et abs(Zfrom-Zto)<=20 renvoie 1 même sans carte chargée ou avec un numéro de carte différent. Ceci n’est pas une preuve de géométrie ou d’accessibilité. Le résultat est local, pas une solution serveur LOS.
- CheckLosCell contourne le Land/Static/Multi/Item chargé d'une cellule. Blocs de terrain infranchissables avec abs(rayZ-land.Z)<=20. Les drapeaux Statique/Multi/Item ne sont valables que dans la plage tuile.Z-2 .. tuile.Z+max(1,Hauteur)+2; La fenêtre personnalisée autorisée est ignorée jusqu'à ce que Wall/Impassable/NoShoot soit coché. Le faisceau X/Y utilise Bresenham, pas maximum de 4096 ; Z est pris à partir des surfaces CheckWorldStep, non interpolé à Zto, la tolérance de hauteur finale est 20.

<a name="uo-losoptions-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-losoptions-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.LOSOptions();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-losoptions-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit ou enregistre le runtime du masque de paramètres local LOS.

```csharp
UO.Print(UO.LOSOptions());
```

<a name="uo-losoptions-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteClientApiCompatibility attribue un état. LosOptions reçoit un argument et renvoie le même champ. L'appel n'exécute pas CheckLOS et ne vérifie pas les murs.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.LOSOptions();
    UO.Print(UO.LOSOptions(0));
    UO.LOSOptions(before);
    return null;
}
```

<a name="uo-losoptions-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le paramètre appartient au runtime. Cela ne garantit pas la visibilité du serveur et ne constitue pas un moyen de franchir les obstacles.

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
        var original = UO.LOSOptions();
        UO.LOSOptions(original);
        UO.Print(Convert.ToString(UO.LOSOptions() == original));
        return null;
    }
}
```

---

<a name="uo-privategettile"></a>
## UO.PrivateGetTile

[Українська](UO-Topic-world-geometry#uo-privategettile) · [Русский](RU-UO-Topic-world-geometry#uo-privategettile) · [English](EN-UO-Topic-world-geometry#uo-privategettile) · [Deutsch](DE-UO-Topic-world-geometry#uo-privategettile) · [Français](FR-UO-Topic-world-geometry#uo-privategettile) · [Italiano](IT-UO-Topic-world-geometry#uo-privategettile) · [Español](ES-UO-Topic-world-geometry#uo-privategettile) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-privategettile) · [日本語](JA-UO-Topic-world-geometry#uo-privategettile) · [한국어](KO-UO-Topic-world-geometry#uo-privategettile)

<a name="uo-privategettile-signatures-c"></a>
### Signatures C#

```csharp
string UO.PrivateGetTile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Recherche le premier graphic dans la plage donnée dans la cellule locale.

<a name="uo-privategettile-paramètres"></a>
### Paramètres

- `x` — int coordonnées mondiales de la carte actuelle.
- `y` — int coordonnées mondiales de la carte actuelle.
- `unknown` — L'ancien paramètre int est conservé dans la syntaxe, mais le pont ne l'utilise pas.
- `minTile` - int limites inclusives graphic. L'ordre ne change pas automatiquement ; minTile>maxTile ne correspond pas.
- `maxTile` - int limites inclusives graphic. L'ordre ne change pas automatiquement ; minTile>maxTile ne correspond pas.

<a name="uo-privategettile-valeur-de-retour"></a>
### Valeur de retour

string "0xXXXX" du premier graphic correspondant ; "0x0000" - aucune correspondance ou carte non chargée. Le réel graphic=0 a également cette représentation.

<a name="uo-privategettile-comportement"></a>
### Comportement

- PrivateGetTile parcourt la chaîne TNext de tous les objets de cellule dans l'ordre de la carte et compare graphic>=minTile && graphic<=maxTile. Seul Statique ne filtre pas et ne prend pas en compte hue/hauteur.
- Aucune demande Pathfinder/serveur. Pour une géométrie structurée précise, utilisez GetWorldCell/ReadStaticsXY. Le gardien d'une carte manquante renvoie la sentinelle précédente sans match.

<a name="uo-privategettile-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-privategettile-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
UO.Print("PrivateGetTile: " + Convert.ToString(result));
```

<a name="uo-privategettile-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Recherche le premier graphic dans la plage donnée dans la cellule locale.

```csharp
UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535));
```

<a name="uo-privategettile-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- PrivateGetTile parcourt la chaîne TNext de tous les objets de cellule dans l'ordre de la carte et compare graphic>=minTile && graphic<=maxTile. Seul Statique ne filtre pas et ne prend pas en compte hue/hauteur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21));
    return null;
}
```

<a name="uo-privategettile-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Aucune demande Pathfinder/serveur. Pour une géométrie structurée précise, utilisez GetWorldCell/ReadStaticsXY. Le gardien d'une carte manquante renvoie la sentinelle précédente sans match.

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
        var tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
        if (Truth(tile != "0x0000"))
        {
            UO.Print(tile);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-readstaticsxy"></a>
## UO.ReadStaticsXY

[Українська](UO-Topic-world-geometry#uo-readstaticsxy) · [Русский](RU-UO-Topic-world-geometry#uo-readstaticsxy) · [English](EN-UO-Topic-world-geometry#uo-readstaticsxy) · [Deutsch](DE-UO-Topic-world-geometry#uo-readstaticsxy) · [Français](FR-UO-Topic-world-geometry#uo-readstaticsxy) · [Italiano](IT-UO-Topic-world-geometry#uo-readstaticsxy) · [Español](ES-UO-Topic-world-geometry#uo-readstaticsxy) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-readstaticsxy) · [日本語](JA-UO-Topic-world-geometry#uo-readstaticsxy) · [한국어](KO-UO-Topic-world-geometry#uo-readstaticsxy)

<a name="uo-readstaticsxy-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.ReadStaticsXY(object? arg0, object? arg1, object? arg2);
```

Lit les enregistrements statiques plats de la carte actuelle dans la cellule.

<a name="uo-readstaticsxy-paramètres"></a>
### Paramètres

- `X` — int coordonnées mondiales de la cellule.
- `Y` — int coordonnées mondiales de la cellule.
- `WorldNum` — numéro int de la carte actuelle. Une autre carte ne se charge pas et donne un tableau vide.

<a name="uo-readstaticsxy-valeur-de-retour"></a>
### Valeur de retour

Tableau int, triples [graphic, Z, hue, graphic, Z, hue, ...]. Aucune map/incompatibilité WorldNum est un tableau vide.

<a name="uo-readstaticsxy-comportement"></a>
### Comportement

- Bridge.GetStaticTiles inclut Static, Multi et Item de la chaîne TNext de la cellule ; Le terrain est exclu. Il ne s'agit pas d'un enregistrement Pascal ou d'un tableau d'enregistrements imbriqués à trois éléments.
- Nombre d'enregistrements = ArrayLength(résultat)/3. Seules les données téléchargées sont lues ; il n'y a aucune demande de géométrie inconnue au serveur.

<a name="uo-readstaticsxy-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-readstaticsxy-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-readstaticsxy-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit les enregistrements statiques plats de la carte actuelle dans la cellule.

```csharp
var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(UO.GetArrayLength(records) / 3);
```

<a name="uo-readstaticsxy-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge.GetStaticTiles inclut Static, Multi et Item de la chaîne TNext de la cellule ; Le terrain est exclu. Il ne s'agit pas d'un enregistrement Pascal ou d'un tableau d'enregistrements imbriqués à trois éléments.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
    if (Truth(UO.GetArrayLength(records) >= 3))
    {
        UO.Print(records[0]);
        UO.Print(records[1]);
        UO.Print(records[2]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-readstaticsxy-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Nombre d'enregistrements = ArrayLength(résultat)/3. Seules les données téléchargées sont lues ; il n'y a aucune demande de géométrie inconnue au serveur.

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
        var map = UO.WorldNum();
        var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), map);
        var i = 0;
        while (Truth(i + 2 < UO.GetArrayLength(records)))
        {
            UO.Print(Convert.ToString(records[i]) + " " + Convert.ToString(records[i + 1]) + " " + Convert.ToString(records[i + 2]));
            i = i + 3;
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
