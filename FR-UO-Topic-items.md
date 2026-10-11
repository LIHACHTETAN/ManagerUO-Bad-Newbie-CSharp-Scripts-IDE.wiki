[Українська](UO-Topic-items) · [Русский](RU-UO-Topic-items) · [English](EN-UO-Topic-items) · [Deutsch](DE-UO-Topic-items) · [Français](FR-UO-Topic-items) · [Italiano](IT-UO-Topic-items) · [Español](ES-UO-Topic-items) · [繁體中文](ZH-TW-UO-Topic-items) · [日本語](JA-UO-Topic-items) · [한국어](KO-UO-Topic-items)

# Objets

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Propriétés, utilisation et transfert des objets. Serial sélectionne un élément spécifique ; type/graphic sélectionne la vue. Le transfert d'unités de pile et le nombre d'éléments transférés ont des paramètres différents.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Item Properties | [UO.GetSerial](FR-UO-Topic-items#uo-getserial) · [UO.GetType](FR-UO-Topic-items#uo-gettype) · [UO.GetGraphic](FR-UO-Topic-items#uo-getgraphic) · [UO.GetColor](FR-UO-Topic-items#uo-getcolor) · [UO.GetQuantity](FR-UO-Topic-items#uo-getquantity) · [UO.GetName](FR-UO-Topic-items#uo-getname) · [UO.GetTooltip](FR-UO-Topic-items#uo-gettooltip) · [UO.ContainerOf](FR-UO-Topic-containers#uo-containerof) · [UO.GetParent](FR-UO-Topic-containers#uo-getparent) · [UO.GetLayer](FR-UO-Topic-items#uo-getlayer) · [UO.IsMovable](FR-UO-Topic-items#uo-ismovable) · [UO.GetX](FR-UO-Topic-world-geometry#uo-getx) · [UO.GetY](FR-UO-Topic-world-geometry#uo-gety) · [UO.GetZ](FR-UO-Topic-world-geometry#uo-getz) |
| Trouver des objets | [UO.FindType](FR-UO-Topic-search#uo-findtype) · [UO.FindTypeEx](FR-UO-Topic-search#uo-findtypeex) · [UO.FindTypesArrayEx](FR-UO-Topic-search#uo-findtypesarrayex) · [UO.FindItem](FR-UO-Topic-search#uo-finditem) · [UO.FindAnyType](FR-UO-Topic-search#uo-findanytype) · [UO.FindAtCoord](FR-UO-Topic-search#uo-findatcoord) · [UO.FindList](FR-UO-Topic-search#uo-findlist) · [UO.FindDistance](FR-UO-Topic-search#uo-finddistance) · [UO.FindVertical](FR-UO-Topic-search#uo-findvertical) |
| Utiliser des éléments | [UO.UseObject](FR-UO-Topic-items-Part-2#uo-useobject) · [UO.UseType](FR-UO-Topic-items-Part-2#uo-usetype) · [UO.UseFromGround](FR-UO-Topic-items#uo-usefromground) · [UO.UseWorldObject](FR-UO-Topic-items-Part-2#uo-useworldobject) · [UO.UseItemOnMobile](FR-UO-Topic-items-Part-2#uo-useitemonmobile) |
| Moving Articles | [UO.Grab](FR-UO-Topic-items#uo-grab) · [UO.Drag](FR-UO-Topic-items#uo-drag) · [UO.Drop](FR-UO-Topic-items#uo-drop) · [UO.MoveItem](FR-UO-Topic-items#uo-moveitem) · [UO.MoveItems](FR-UO-Topic-items#uo-moveitems) · [UO.MassMove](FR-UO-Topic-items#uo-massmove) · [UO.EmptyContainer](FR-UO-Topic-items#uo-emptycontainer) |
| Ground Articles | [UO.GetWorldItems](FR-UO-Topic-search#uo-getworlditems) · [UO.FindType](FR-UO-Topic-search#uo-findtype) · [UO.CountGround](FR-UO-Topic-search#uo-countground) · [UO.MoveItem](FR-UO-Topic-items#uo-moveitem) |
| Articles de conteneur | [UO.GetContent](FR-UO-Topic-containers#uo-getcontent) · [UO.FindTypeEx](FR-UO-Topic-search#uo-findtypeex) · [UO.OpenContainer](FR-UO-Topic-containers#uo-opencontainer) |
| Articles contrefaits/clients | [UO.MakeFakeItem](FR-UO-Topic-items#uo-makefakeitem) · [UO.DeleteObject](FR-UO-Topic-items#uo-deleteobject) |
| Dye | [UO.Dye](FR-UO-Topic-items#uo-dye) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Propriétés de l'élément

[UO.Exists](FR-UO-Topic-items#uo-exists) · [UO.IsObjectExists](FR-UO-Topic-items#uo-isobjectexists) · [UO.GetSerial](FR-UO-Topic-items#uo-getserial) · [UO.GetType](FR-UO-Topic-items#uo-gettype) · [UO.GetGraphic](FR-UO-Topic-items#uo-getgraphic) · [UO.GetColor](FR-UO-Topic-items#uo-getcolor) · [UO.GetQuantity](FR-UO-Topic-items#uo-getquantity) · [UO.Name](FR-UO-Topic-items#uo-name) · [UO.GetName](FR-UO-Topic-items#uo-getname) · [UO.GetAltName](FR-UO-Topic-items#uo-getaltname) · [UO.GetTooltip](FR-UO-Topic-items#uo-gettooltip) · [UO.GetTooltipRec](FR-UO-Topic-items#uo-gettooltiprec) · [UO.GetLayer](FR-UO-Topic-items#uo-getlayer) · [UO.GetLocked](FR-UO-Topic-items#uo-getlocked) · [UO.IsMovable](FR-UO-Topic-items#uo-ismovable) · [UO.GetFlags](FR-UO-Topic-items#uo-getflags) · [UO.ReceiveObjectName](FR-UO-Topic-items#uo-receiveobjectname) · [UO.UpdateObject](FR-UO-Topic-items#uo-updateobject)

### Utiliser des objets

[UO.UseObject](FR-UO-Topic-items-Part-2#uo-useobject) · [UO.UseType](FR-UO-Topic-items-Part-2#uo-usetype) · [UO.UseFromGround](FR-UO-Topic-items#uo-usefromground) · [UO.UseWorldObject](FR-UO-Topic-items-Part-2#uo-useworldobject) · [UO.UseItemOnMobile](FR-UO-Topic-items-Part-2#uo-useitemonmobile) · [UO.ClickOnObject](FR-UO-Topic-items#uo-clickonobject) · [UO.TicksUse](FR-UO-Topic-items#uo-ticksuse)

### Moving Articles

[UO.Grab](FR-UO-Topic-items#uo-grab) · [UO.Drag](FR-UO-Topic-items#uo-drag) · [UO.DragItem](FR-UO-Topic-items#uo-dragitem) · [UO.Drop](FR-UO-Topic-items#uo-drop) · [UO.DropHere](FR-UO-Topic-items#uo-drophere) · [UO.DropItem](FR-UO-Topic-items#uo-dropitem) · [UO.MoveItem](FR-UO-Topic-items#uo-moveitem) · [UO.MoveItems](FR-UO-Topic-items#uo-moveitems) · [UO.MassMove](FR-UO-Topic-items#uo-massmove) · [UO.EmptyContainer](FR-UO-Topic-items#uo-emptycontainer) · [UO.DropDelay](FR-UO-Topic-items#uo-dropdelay) · [UO.DropCheckCoord](FR-UO-Topic-items#uo-dropcheckcoord) · [UO.Picking](FR-UO-Topic-items#uo-picking)

### Articles contrefaits/clients

[UO.MakeFakeItem](FR-UO-Topic-items#uo-makefakeitem) · [UO.DeleteObject](FR-UO-Topic-items#uo-deleteobject)

### Dye

[UO.Dye](FR-UO-Topic-items#uo-dye)

### Objets stockés

[UO.AddObject](FR-UO-Topic-items#uo-addobject) · [UO.AddType](FR-UO-Topic-items#uo-addtype) · [UO.EasyObject](FR-UO-Topic-items#uo-easyobject) · [UO.UserObject](FR-UO-Topic-items-Part-2#uo-userobject) · [UO.LastObject](FR-UO-Topic-items#uo-lastobject) · [UO.Forget](FR-UO-Topic-items#uo-forget)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.MoveItem

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-items#uo-moveitem)

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

### UO.MassMove

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-items#uo-massmove)

```csharp
UO.MassMove(350, 0);
UO.Print("Drag one sample item to the destination container");
```

## Parties de la référence

[1](FR-UO-Topic-items) · [2](FR-UO-Topic-items-Part-2)

## Référence complète des commandes

---

<a name="uo-addobject"></a>
## UO.AddObject

[Українська](UO-Topic-items#uo-addobject) · [Русский](RU-UO-Topic-items#uo-addobject) · [English](EN-UO-Topic-items#uo-addobject) · [Deutsch](DE-UO-Topic-items#uo-addobject) · [Français](FR-UO-Topic-items#uo-addobject) · [Italiano](IT-UO-Topic-items#uo-addobject) · [Español](ES-UO-Topic-items#uo-addobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-addobject) · [日本語](JA-UO-Topic-items#uo-addobject) · [한국어](KO-UO-Topic-items#uo-addobject)

<a name="uo-addobject-signatures-c"></a>
### Signatures C#

```csharp
void UO.AddObject(object? arg0);
void UO.AddObject(object? arg0, object? arg1);
```

Stocke un objet nommé serial pour une utilisation ultérieure par les scripts. La forme à deux arguments spécifie l'objet immédiatement ; un seul argument déclenche la sélection d'un objet par le curseur.

<a name="uo-addobject-paramètres"></a>
### Paramètres

- `name` est un nom non vide sous lequel l'objet sera disponible au moment de l'exécution.
- `objectRawId` - serial ou un nom d'objet déjà enregistré. La surcharge à un argument n'accepte pas ce paramètre, mais demande à la place la sélection d'un objet.

<a name="uo-addobject-valeur-de-retour"></a>
### Valeur de retour

`void`. Vérifiez la liaison enregistrée en lisant l'objet par son nom ; l'appel ne renvoie pas serial.

<a name="uo-addobject-comportement"></a>
### Comportement

- Étant donné deux arguments, le runtime résout `objectRawId` et stocke serial sous `name`. Avec un argument, le client demande une sélection d'objet : l'élément ou mobile est sélectionné, mais pas la cellule de la carte. Avant la sélection, la liaison précédente portant le même nom est supprimée ; l'annulation/la perte du curseur ne le restaure pas.

<a name="uo-addobject-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-addobject-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.AddObject");
UO.AddObject("target");
```

<a name="uo-addobject-1-enregistrez-serial-dun-élément-connu-sous-un-nom-pratique---scénario-direct"></a>
#### 1. Enregistrez serial d'un élément connu sous un nom pratique. - scénario direct

**Paramètres et déroulement de l’exécution :**

- Enregistrez serial d'un élément connu sous un nom pratique.

```csharp
UO.AddObject("supplyBox", "0x40012345");
```

<a name="uo-addobject-2-demandez-la-sélection-dun-élément-ou-dun-mobile-avec-le-curseur-et-nommez-le-cible---fonction-de-script"></a>
#### 2. Demandez la sélection d'un élément ou d'un mobile avec le curseur et nommez-le cible. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Demandez la sélection d'un élément ou d'un mobile avec le curseur et nommez-le cible.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("target");
    return null;
}
```

<a name="uo-addobject-3-enregistrer-à-nouveau-le-nom-remplace-la-liaison-par-un-nouveau-serial---cours-de-script"></a>
#### 3. Enregistrer à nouveau le nom remplace la liaison par un nouveau serial. - cours de script

**Paramètres et déroulement de l’exécution :**

- Enregistrer à nouveau le nom remplace la liaison par un nouveau serial.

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
        var selectedSerial = "0x40012345";
        UO.AddObject("supplyBox", selectedSerial);
        return null;
    }
}
```

---

<a name="uo-addtype"></a>
## UO.AddType

[Українська](UO-Topic-items#uo-addtype) · [Русский](RU-UO-Topic-items#uo-addtype) · [English](EN-UO-Topic-items#uo-addtype) · [Deutsch](DE-UO-Topic-items#uo-addtype) · [Français](FR-UO-Topic-items#uo-addtype) · [Italiano](IT-UO-Topic-items#uo-addtype) · [Español](ES-UO-Topic-items#uo-addtype) · [繁體中文](ZH-TW-UO-Topic-items#uo-addtype) · [日本語](JA-UO-Topic-items#uo-addtype) · [한국어](KO-UO-Topic-items#uo-addtype)

<a name="uo-addtype-signatures-c"></a>
### Signatures C#

```csharp
void UO.AddType(object? arg0);
void UO.AddType(object? arg0, object? arg1);
```

Stocke un nom convivial pour l'élément ou le type de graphique de corps mobile. Par exemple, après UO.AddType("bandage", 0x0E21), vous pouvez rechercher ou utiliser des bandages via le nom « bandage » sans répéter le chiffre type sur chaque ligne. Il s'agit de définir un nom → Cartographie graphique, de ne pas créer d'élément ni de mémoriser un ID spécifique.

<a name="uo-addtype-paramètres"></a>
### Paramètres

- `name` - Chaîne obligatoire entre guillemets - votre nom de type. Les espaces de bord sont supprimés, la casse n'a pas d'importance : "Bandage" et "bandage" forment une seule entrée. Chaîne vide, nom numérique, mot quelconque, caractère | et les caractères de contrôle sont interdits. Il s'agit de la valeur du paramètre, pas d'une nouvelle variable ou d'une commande UO : les appels ultérieurs nécessitent également des guillemets.
- `type` - Facultatif int 0..65535 : Graphique/type, tel que 0x0E21 ou 3617. Une chaîne avec un nombre décimal/hexadécimal ou le nom d'un type déjà enregistré est acceptable ; ce dernier copie son numéro actuel, ne crée pas de lien entre les noms. ID de la forme 0x40001001, nombre négatif, fraction et nom inconnu ne sont pas acceptés. S'il n'y a pas d'argument, un curseur de sélection apparaît : cliquez sur l'élément chargé, y compris à l'intérieur du conteneur, ou mobile. Le graphique de l'objet sélectionné est enregistré ; la surface au sol et les carreaux statiques ne conviennent pas.

<a name="uo-addtype-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Écrivez sur une ligne séparée, sans résultat var = et sans comparaison avec true/1. La commande ne renvoie pas l'indicateur type, serial ou de réussite sélectionné. Lors de l'annulation avec la souris, l'ancienne entrée est conservée ; s'il n'y avait pas de nom auparavant, il reste indéfini. La ligne suivante du script s'exécute après une annulation normale, donc ne déclenchez pas automatiquement l'action en supposant que l'utilisateur a définitivement sélectionné un nouvel élément.

<a name="uo-addtype-comportement"></a>
### Comportement

- La forme AddType(nom, type) stocke le numéro immédiatement, sans curseur et sans action réseau. Une répétition du même nom remplace son type. Une valeur erronée ne détruit pas l'entrée précédente. Le formulaire AddType(nom) est en attente de sélection ; Echap, le remplacement du curseur par une autre action ou une cible inappropriée laisse l'entrée inchangée. L'arrêt forcé du script interrompt l'attente et libère uniquement le curseur qui lui appartient.
- Les noms de types sont séparés de AddObject : le même mot pourrait représenter type dans FindType et serial dans UseObject. AddType("supply", 0x0E21) ne rend pas en soi UseObject("supply") valide. For a specific item, use AddObject/GetSerial; pour une famille d'items - AddType et paramètre type.
- Les noms sont résolus dans les paramètres de type FindType (toutes les formes), FindTypeEx, FindTypesArrayEx, FindList, FindNotoriety, GetWorldItems, UseType, UseFromGround, Count, CountGround, CountEx, EquipT, WaitTargetType, WaitTargetGround et WaitTargetObjectType. Dans les masques de types GetMobiles/FindAnyType/WaitTarget vous pouvez combiner des noms via | ou tableau ; les règles de notoriété restent distinctes. Les mots humain/proche et autres filtres FindMobile ne sont pas remplacés.
- Seul le graphique est enregistré, sans couleur, quantité, conteneur, nom d'élément, calque ou propriétés. Deux éléments du même type de couleurs différentes nécessitent une couleur distincte dans la recherche. L'entrée ne confirme pas que l'élément existe actuellement, qu'il est disponible ou que le serveur autorisera l'action.

<a name="uo-addtype-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-addtype-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.AddType");
UO.AddType("my_tool");
```

<a name="uo-addtype-1-récupérez-une-pile-dor-trouvée---script-direct"></a>
#### 1. Récupérez une pile d'or trouvée - script direct

**Paramètres et déroulement de l’exécution :**

- gold_stack - nom ; 0x0EED – Or graphique. FindType : -1 - n'importe quelle couleur, ground - terre, 2 - rayon de recherche. La chaîne serial ou une chaîne vide est renvoyée.
- MoveItem reçoit les serial trouvés, 0 pour la pile entière et backpack comme destination. Il s'agit d'une pile, pas de toutes les piles du rayon. La disponibilité du transfert et le résultat réel dépendent du serveur ; la définition de type elle-même ne contient rien.

```csharp
UO.AddType("gold_stack", 0x0EED);
var item = UO.FindType("gold_stack", -1, "ground", 2);
if (Truth(item == ""))
{
    UO.Print("No loaded gold stack within 2 tiles");
    return null;
}
var moved = UO.MoveItem(item, 0, "backpack");
if (Truth(moved == 0))
{
    UO.Print("Move request failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addtype-2-utilisez-un-bandage-uniquement-lorsque-votre-santé-est-faible---fonction-de-script"></a>
#### 2. Utilisez un bandage uniquement lorsque votre santé est faible - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le numéro de chaîne 0x0E21 est stocké sous int Graphic. Life/MaxHP compare le caractère HP. FindType recherche récursivement n'importe quelle couleur dans le sac à dos ; -1 à distance utilise un comportement de recherche standard.
- self est le but de l'application, le bandage après FindType est une variable avec serial. La file d'attente de la cible est préparée avant d'utiliser l'élément. Le script envoie l'utilisation et n'affirme pas que le traitement est déjà terminé ; Le minuteur/les règles de traitement dépendent du serveur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddType("bandage", "0x0E21");
    if (Truth(UO.Life() >= UO.MaxHP()))
    {
        return null;
    }

    var bandage = UO.FindType("bandage", -1, "backpack", -1, true);
    if (Truth(bandage == ""))
    {
        UO.Print("No loaded bandages in backpack");
        return null;
    }

    UO.WaitTargetObject("self");
    UO.UseObject(bandage);
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addtype-3-attribuez-votre-outil-à-la-souris-appliquez-le-en-tant-que-procédure-distincte---classe-de-script"></a>
#### 3. Attribuez votre outil à la souris, appliquez-le en tant que procédure distincte - classe de script

**Paramètres et déroulement de l’exécution :**

- Main ne contient que le nom, donc le curseur s'ouvre. Le type d'outil est enregistré, pas son ID ni sa couleur. UseSavedTool est une procédure autonome normale C#, pas une commande intégrée.
- UseType recherche une instance d'un type enregistré de n'importe quelle couleur dans le sac à dos et l'utilise ; renvoie int serial ou 0 s'il est manquant. Si le nom n'a jamais été défini, c'est une erreur d'argument, pas le résultat de 0. Après la désaffectation, Main n'appelle pas UseSavedTool.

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
        UO.AddType("my_tool");
        return null;
    }

    void UseSavedTool()
    {
        var used = UO.UseType("my_tool", -1, "backpack");
        if (Truth(used == 0))
        {
            UO.Print("No matching loaded tool in backpack");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-clickonobject"></a>
## UO.ClickOnObject

[Українська](UO-Topic-items#uo-clickonobject) · [Русский](RU-UO-Topic-items#uo-clickonobject) · [English](EN-UO-Topic-items#uo-clickonobject) · [Deutsch](DE-UO-Topic-items#uo-clickonobject) · [Français](FR-UO-Topic-items#uo-clickonobject) · [Italiano](IT-UO-Topic-items#uo-clickonobject) · [Español](ES-UO-Topic-items#uo-clickonobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-clickonobject) · [日本語](JA-UO-Topic-items#uo-clickonobject) · [한국어](KO-UO-Topic-items#uo-clickonobject)

<a name="uo-clickonobject-signatures-c"></a>
### Signatures C#

```csharp
void UO.ClickOnObject(object? arg0);
```

Envoie un simple clic sur un objet via GameActions.SingleClick.

<a name="uo-clickonobject-paramètres"></a>
### Paramètres

- `ObjID` — Numéro de série de l'objet ou nom pris en charge de l'objet self/backpack/lasttarget/saved ; les chaînes numériques et les chaînes 0x sont résolues par l'exécution.

<a name="uo-clickonobject-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-clickonobject-comportement"></a>
### Comportement

- Click résout le lien via ObjectChecked. ClickOnObject utilise d'abord Arg pour serial et appelle Click(int). Il s'agit d'une demande de signature/informations sur l'article, et non de DoubleClick ou d'utilisation de l'article. La réponse du serveur arrive de manière asynchrone.

<a name="uo-clickonobject-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-clickonobject-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClickOnObject");
UO.ClickOnObject("self");
```

<a name="uo-clickonobject-1-cliquez-sur-le-personnage---script-direct"></a>
#### 1. Cliquez sur le personnage - script direct

**Paramètres et déroulement de l’exécution :**

- Un simple clic est envoyé à self.

```csharp
UO.ClickOnObject("self");
```

<a name="uo-clickonobject-2-cliquez-sur-la-dernière-cible---fonction-de-script"></a>
#### 2. Cliquez sur la dernière cible - fonction de script

**Paramètres et déroulement de l’exécution :**

- Avant l'envoi, l'existence locale de la cible est vérifiée.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClickOnObject(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clickonobject-3-ils-cliqueront-sur-le-sac-à-dos---classe-de-script"></a>
#### 3. Ils cliqueront sur le sac à dos - classe de script

**Paramètres et déroulement de l’exécution :**

- Un simple clic sur un sac à dos ne l'ouvre pas comme un double-clic dessus.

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
        var bag = UO.Backpack();
        if (Truth(bag != 0))
        {
            UO.ClickOnObject(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-deleteobject"></a>
## UO.DeleteObject

[Українська](UO-Topic-items#uo-deleteobject) · [Русский](RU-UO-Topic-items#uo-deleteobject) · [English](EN-UO-Topic-items#uo-deleteobject) · [Deutsch](DE-UO-Topic-items#uo-deleteobject) · [Français](FR-UO-Topic-items#uo-deleteobject) · [Italiano](IT-UO-Topic-items#uo-deleteobject) · [Español](ES-UO-Topic-items#uo-deleteobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-deleteobject) · [日本語](JA-UO-Topic-items#uo-deleteobject) · [한국어](KO-UO-Topic-items#uo-deleteobject)

<a name="uo-deleteobject-signatures-c"></a>
### Signatures C#

```csharp
void UO.DeleteObject(object? arg0);
```

Supprime le nom de l'objet stocké de la table d'exécution.

<a name="uo-deleteobject-paramètres"></a>
### Paramètres

- `name` - Nom string dans la table Objets ; Seule cette entrée est supprimée.

<a name="uo-deleteobject-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-deleteobject-comportement"></a>
### Comportement

- Lorsqu'un nom est trouvé, supprime l'entrée et imprime une confirmation ; S'il n'y a pas de nom, il imprime le message introuvable. L'objet serveur et son contenu ne sont pas supprimés.

<a name="uo-deleteobject-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-deleteobject-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.DeleteObject");
UO.DeleteObject("temporary");
```

<a name="uo-deleteobject-1-supprimer-le-nom-créé---script-direct"></a>
#### 1. Supprimer le nom créé - script direct

**Paramètres et déroulement de l’exécution :**

- Seule la connexion temporaire avec le serial du personnage est supprimée.

```csharp
UO.AddObject("temporary",UO.Self());
UO.DeleteObject("temporary");
```

<a name="uo-deleteobject-2-nom-manquant--fonction-de-script"></a>
#### 2. Nom manquant – Fonction de script

**Paramètres et déroulement de l’exécution :**

- Un nom manquant provoque un message de diagnostic.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DeleteObject("missing-example-name");
    return null;
}
```

<a name="uo-deleteobject-3-nom-du-magasin-dans-la-variable---classe-de-script"></a>
#### 3. Nom du magasin dans la variable - classe de script

**Paramètres et déroulement de l’exécution :**

- La variable string spécifie l'entrée exacte à supprimer.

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
        var name = "temporary";
        UO.AddObject(name, UO.Self());
        UO.DeleteObject(name);
        return null;
    }
}
```

---

<a name="uo-drag"></a>
## UO.Drag

[Українська](UO-Topic-items#uo-drag) · [Русский](RU-UO-Topic-items#uo-drag) · [English](EN-UO-Topic-items#uo-drag) · [Deutsch](DE-UO-Topic-items#uo-drag) · [Français](FR-UO-Topic-items#uo-drag) · [Italiano](IT-UO-Topic-items#uo-drag) · [Español](ES-UO-Topic-items#uo-drag) · [繁體中文](ZH-TW-UO-Topic-items#uo-drag) · [日本語](JA-UO-Topic-items#uo-drag) · [한국어](KO-UO-Topic-items#uo-drag)

<a name="uo-drag-signatures-c"></a>
### Signatures C#

```csharp
int UO.Drag(object? arg0);
int UO.Drag(object? arg0, object? arg1);
int UO.Drag(object? arg0, object? arg1, object? arg2);
void UO.Drag(object? arg0, object? arg1, object? arg2, object? arg3);
```

Élève un élément spécifique au curseur ; un formulaire distinct à quatre arguments fait glisser la souris dans une fenêtre Windows.

<a name="uo-drag-paramètres"></a>
### Paramètres

- `id` — Série d'un élément/caractère spécifique : numéro, chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; vérifiez Exists avant d'agir.
- `amount` — Nombre d'unités dans une pile. 0 ou une valeur négative signifie la pile entière ; le positif est limité par la quantité disponible. Ce n'est PAS le nombre de stacks qui limite MassMove. S'il est absent, est égal à 0.
- `timeout` - Troisième argument facultatif : attendez le Picking observé jusqu'au nombre de millisecondes spécifié ; la valeur par défaut est 0. Une valeur négative équivaut à 0.
- `fromX` — Quatre formulaires int uniquement : le X initial de la souris en pixels de la fenêtre client.
- `fromY` — Souris initiale Y en pixels de la fenêtre client.
- `toX` — La fin X de la souris en pixels.
- `toY` — La fin Y de la souris en pixels.

<a name="uo-drag-valeur-de-retour"></a>
### Valeur de retour

Avec les arguments 1..3 int : 1 — la demande de levage a été acceptée par le client (avec timeout>0 un curseur occupé a également été observé) ; 0 — levée rejetée ou délai d'attente expiré. Avec quatre arguments null : aucune valeur de retour. Ce n'est pas un élément ID.

<a name="uo-drag-comportement"></a>
### Comportement

- Pour le transfert de jeu, la forme préférée est id[,amount[,timeout]] suivi de DropItem ou d'un simple MoveItem.
- Le formulaire fromX/fromY/toX/toY utilise les événements de la souris Windows : déplacer, appuyer, déplacer, relâcher. Il n'y a pas de confirmation du serveur et dépend du contenu/focus réel de la fenêtre.
- Un curseur occupé n'équivaut pas à un transfert réussi vers la destination. La capture et la libération sont des actions distinctes.

<a name="uo-drag-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-drag-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Drag("lasttarget");
UO.Print("Drag: " + Convert.ToString(result));
```

<a name="uo-drag-1-ramassez-la-pile-entière-et-mettez-la-dans-votre-sac-à-dos---script-direct"></a>
#### 1. Ramassez la pile entière et mettez-la dans votre sac à dos - script direct

**Paramètres et déroulement de l’exécution :**

- butin - serial à AddObject. montant=0 signifie la pile entière ; -1/-1 définit la place automatique dans le gump.
- DropItem termine la capture du même runtime. La première signifie que la demande a été envoyée, pas la confirmation du serveur.

```csharp
if (Truth(UO.Drag("loot", 0)))
{
    var dropped = UO.DropItem("backpack", -1, -1, 0);
    UO.Print("Drop request: " + Convert.ToString(dropped));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-drag-2-participez-à-la-pile-avec-une-attente-limitée---fonction-de-script"></a>
#### 2. Participez à la pile avec une attente limitée - fonction de script

**Paramètres et déroulement de l’exécution :**

- montant=10 — jusqu'à dix unités d'une pile ; timeout=500 ms.
- 44/55 - coordonnées à l'intérieur du sac à dos, pas sur la carte. Si l'élément ne peut pas être pris, DropItem n'est pas appelé.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Drag("loot", 10, 500)))
    {
        var dropped = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-drag-3-vérifiez-les-mains-occupées-avant-de-saisir---cours-de-script"></a>
#### 3. Vérifiez les mains occupées avant de saisir - cours de script

**Paramètres et déroulement de l’exécution :**

- Un argument Drag signifie la pile entière et timeout=0.
- Picking vérifie le curseur partagé du client. N'exécutez pas deux migrations indépendantes en même temps.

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
        if (Truth(UO.Picking() == 0))
        {
            if (Truth(UO.Drag("loot")))
            {
                var dropped = UO.DropItem("backpack", -1, -1, 0);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-drag-4-quatre-coordonnées-de-souris---script-direct"></a>
#### 4. Quatre coordonnées de souris - script direct

**Paramètres et déroulement de l’exécution :**

- Ce sont les pixels de la fenêtre : début (100,120), fin (260,180). Il n'y a pas de serial, de montant ou de délai d'attente.
- À utiliser uniquement lorsque les éléments requis se trouvent à ces endroits ; Pour les objets, l'adressage par serial est plus fiable.

```csharp
UO.Drag(100, 120, 260, 180);
```

---

<a name="uo-dragitem"></a>
## UO.DragItem

[Українська](UO-Topic-items#uo-dragitem) · [Русский](RU-UO-Topic-items#uo-dragitem) · [English](EN-UO-Topic-items#uo-dragitem) · [Deutsch](DE-UO-Topic-items#uo-dragitem) · [Français](FR-UO-Topic-items#uo-dragitem) · [Italiano](IT-UO-Topic-items#uo-dragitem) · [Español](ES-UO-Topic-items#uo-dragitem) · [繁體中文](ZH-TW-UO-Topic-items#uo-dragitem) · [日本語](JA-UO-Topic-items#uo-dragitem) · [한국어](KO-UO-Topic-items#uo-dragitem)

<a name="uo-dragitem-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.DragItem(object? arg0, object? arg1);
```

Récupère un élément spécifique et s'en souvient pour DropItem ce runtime.

<a name="uo-dragitem-paramètres"></a>
### Paramètres

- `ObjID` — Série d'un élément/caractère spécifique : numéro, chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; vérifiez Exists avant d'agir.
- `Count` — Nombre d'unités dans une pile. 0 ou une valeur négative signifie la pile entière ; le positif est limité par la quantité disponible. Ce n'est PAS le nombre de stacks qui limite MassMove.

<a name="uo-dragitem-valeur-de-retour"></a>
### Valeur de retour

int 1 — le client a accepté la hausse ; 0 - article non trouvé ou PickUp refusé. Métadonnées de compatibilité object ? ne signifie pas un type de résultat arbitraire. Ce n'est pas serial.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-dragitem-comportement"></a>
### Comportement

- Les deux arguments sont requis. Il n’y a pas d’attente de confirmation intégrée ; le formulaire Drag(id,amount,timeout) ajoute une attente pour le Picking local.
- Après une capture réussie, terminez l'action DropItem. Un élément récupéré manuellement par la souris ne définit pas la mémoire DragItem de ce runtime.

<a name="uo-dragitem-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-dragitem-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.DragItem("lasttarget", 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dragitem-1-augmenter-la-pile-entière---script-direct"></a>
#### 1. Augmenter la pile entière - script direct

**Paramètres et déroulement de l’exécution :**

- ObjID=loot via AddObject, Count=0 est la pile entière.
- La deuxième équipe laisse tomber le même objet ramassé.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dragitem-2-augmenter-cinq-unités---fonction-de-script"></a>
#### 2. Augmenter cinq unités - fonction de script

**Paramètres et déroulement de l’exécution :**

- Remplacez ObjID par votre serial. Count=5 fait référence aux unités de la même pile.
- L'emplacement 44/55 se trouve à l'intérieur du sac à dos.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.DragItem(0x40001234, 5)))
    {
        var ok = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dragitem-3-afficher-léchec-de-la-capture---classe-de-script"></a>
#### 3. Afficher l'échec de la capture - Classe de script

**Paramètres et déroulement de l’exécution :**

- picked — int 1/0.
- N'appelez pas DropItem après un échec de capture : le curseur peut appartenir à une autre activité.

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
        var picked = UO.DragItem("loot", 0);
        if (Truth(picked == 0))
        {
            UO.Print("Item was not picked up");
        }
        else
        {
            var ok = UO.DropItem("backpack", -1, -1, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-drop"></a>
## UO.Drop

[Українська](UO-Topic-items#uo-drop) · [Русский](RU-UO-Topic-items#uo-drop) · [English](EN-UO-Topic-items#uo-drop) · [Deutsch](DE-UO-Topic-items#uo-drop) · [Français](FR-UO-Topic-items#uo-drop) · [Italiano](IT-UO-Topic-items#uo-drop) · [Español](ES-UO-Topic-items#uo-drop) · [繁體中文](ZH-TW-UO-Topic-items#uo-drop) · [日本語](JA-UO-Topic-items#uo-drop) · [한국어](KO-UO-Topic-items#uo-drop)

<a name="uo-drop-signatures-c"></a>
### Signatures C#

```csharp
int UO.Drop(object? arg0);
int UO.Drop(object? arg0, object? arg1);
int UO.Drop(object? arg0, object? arg1, object? arg2);
dynamic UO.Drop(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Effectue un transfert complet de l'élément spécifié, par défaut au sol sous le personnage.

<a name="uo-drop-paramètres"></a>
### Paramètres

- `object` — Série d'un élément/caractère spécifique : numéro, chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; vérifiez Exists avant d'agir.
- `ObjID` — Série d'un élément/caractère spécifique : numéro, chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; vérifiez Exists avant d'agir.
- `count` — Nombre d'unités dans une pile. 0 ou une valeur négative signifie la pile entière ; le positif est limité par la quantité disponible. Ce n'est PAS le nombre de stacks qui limite MassMove. En abrégé, sans compter, c'est 0.
- `Count` — Nombre d'unités dans une pile. 0 ou une valeur négative signifie la pile entière ; le positif est limité par la quantité disponible. Ce n'est PAS le nombre de stacks qui limite MassMove. En abrégé, sans compter, c'est 0.
- `destination` - Uniquement sous la forme à trois arguments : Numéro de série du conteneur ou nom de l'ensemble AddObject ; backpack/self/my choisissez un sac à dos, receiving/catchbag - SetCatchBag, et sans lui un sac à dos. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sont valides lorsqu'ils sont résolus dans le bon conteneur. ground ou 0 sélectionne explicitement le terrain ; -1—le même sélecteur de sac à dos. Un nom inconnu ou non spécifié provoque une erreur avant que l'élément ne soit capturé. Sans argument de destination, le sac à dos est utilisé.
- `X` - Uniquement sous forme de cinq arguments : destination du monde X sur terre.
- `Y` — Monde Y pour la forme à cinq arguments.
- `Z` — Hauteur du monde pour la forme à cinq arguments.

<a name="uo-drop-valeur-de-retour"></a>
### Valeur de retour

int 1—demande de transfert complet acceptée par le client ; 0 - échec. La forme compatible à cinq arguments a les métadonnées de object?, mais renvoie en réalité également int 1/0. Il ne s'agit pas d'une réinitialisation du DragItem précédemment pris : utilisez DropItem pour cela.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-drop-comportement"></a>
### Comportement

- Les formulaires avec les arguments 1, 2, 3 et 5 sont enregistrés. Il n’existe pas de formulaire à quatre arguments.
- Drop(item) transfère la totalité de la pile au sol en dessous ; Drop(item,count) spécifie les unités ; Drop(item,count,destination) autorise le conteneur.
- Drop(item,count,X,Y,Z) signifie toujours atterrir. Pour un conteneur avec des coordonnées gump, utilisez MoveItem.
- Des restrictions de levage, DropCheckCoord et de vérification du serveur s'appliquent. L'équipe n'attend pas de confirmation séparée de livraison.

<a name="uo-drop-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-drop-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Drop("lasttarget");
UO.Print("Drop: " + Convert.ToString(result));
```

<a name="uo-drop-1-toute-la-pile-est-sous-vos-pieds---un-script-direct"></a>
#### 1. Toute la pile est sous vos pieds - un script direct

**Paramètres et déroulement de l’exécution :**

- object=loot via AddObject, count=0 par défaut.
- Destination - le point actuel du personnage au sol.

```csharp
var ok = UO.Drop("loot");
```

<a name="uo-drop-2-cinq-unités-dans-un-sac-à-dos---fonction-de-script"></a>
#### 2. Cinq unités dans un sac à dos - fonction de script

**Paramètres et déroulement de l’exécution :**

- count=5 unités d'une pile ; destination=backpack.
- Le troisième argument ici est un conteneur, pas X.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.Drop("loot", 5, "backpack");
    return null;
}
```

<a name="uo-drop-3-point-explicite-sur-le-terrain---classe-de-scénario"></a>
#### 3. Point explicite sur le terrain - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Remplacez ObjID par votre serial ; Count=0 pile entière ; X/Y/Z=1445/1690/0.
- Pour ce formulaire, la troisième valeur est X. Le Drag préliminaire n'est pas nécessaire.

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
        var ok = UO.Drop(0x40001234, 0, 1445, 1690, 0);
        return null;
    }
}
```

---

<a name="uo-dropcheckcoord"></a>
## UO.DropCheckCoord

[Українська](UO-Topic-items#uo-dropcheckcoord) · [Русский](RU-UO-Topic-items#uo-dropcheckcoord) · [English](EN-UO-Topic-items#uo-dropcheckcoord) · [Deutsch](DE-UO-Topic-items#uo-dropcheckcoord) · [Français](FR-UO-Topic-items#uo-dropcheckcoord) · [Italiano](IT-UO-Topic-items#uo-dropcheckcoord) · [Español](ES-UO-Topic-items#uo-dropcheckcoord) · [繁體中文](ZH-TW-UO-Topic-items#uo-dropcheckcoord) · [日本語](JA-UO-Topic-items#uo-dropcheckcoord) · [한국어](KO-UO-Topic-items#uo-dropcheckcoord)

<a name="uo-dropcheckcoord-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.DropCheckCoord();
dynamic UO.DropCheckCoord(object? arg0);
```

Lit ou modifie la vérification de la plage de coordonnées lors du dépôt d'objets au sol.

<a name="uo-dropcheckcoord-paramètres"></a>
### Paramètres

- `value` — Valeur facultative : 0 désactive, int non nul est activé. Sans argument, l'état est seulement lu.

<a name="uo-dropcheckcoord-valeur-de-retour"></a>
### Valeur de retour

int 0/1 — état actuel après un éventuel enregistrement ; les deux formes renvoient un nombre.

<a name="uo-dropcheckcoord-comportement"></a>
### Comportement

- MoveItemChecked lorsqu'il est attribué à un terrain et que le drapeau est allumé, rejette la distance Chebyshev X/Y supérieure aux cellules 2 du personnage. La vérification ne modifie pas les coordonnées et ne vérifie pas l'autorisation de transfert du serveur. Les affectations de conteneurs ne se limitent pas à cet indicateur.

<a name="uo-dropcheckcoord-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-dropcheckcoord-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.DropCheckCoord();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dropcheckcoord-1-indicateur-de-lecture---script-direct"></a>
#### 1. Indicateur de lecture - script direct

**Paramètres et déroulement de l’exécution :**

- Read renvoie le paramètre normalisé actuel.

```csharp
var enabled = UO.DropCheckCoord();
UO.Print(Convert.ToString(enabled));
```

<a name="uo-dropcheckcoord-2-activer-la-protection-de-plage---fonction-de-script"></a>
#### 2. Activer la protection de plage - fonction de script

**Paramètres et déroulement de l’exécution :**

- Les transferts terrestres via MoveItemChecked sont désormais limités à deux cases.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var enabled = UO.DropCheckCoord(1);
    UO.Print(Convert.ToString(enabled));
    return null;
}
```

<a name="uo-dropcheckcoord-3-restaurer-les-paramètres---classe-de-script"></a>
#### 3. Restaurer les paramètres - Classe de script

**Paramètres et déroulement de l’exécution :**

- La valeur d'origine est enregistrée et restaurée explicitement.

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
        var old = UO.DropCheckCoord();
        var temporary = UO.DropCheckCoord(0);
        var restored = UO.DropCheckCoord(old);
        return null;
    }
}
```

---

<a name="uo-dropdelay"></a>
## UO.DropDelay

[Українська](UO-Topic-items#uo-dropdelay) · [Русский](RU-UO-Topic-items#uo-dropdelay) · [English](EN-UO-Topic-items#uo-dropdelay) · [Deutsch](DE-UO-Topic-items#uo-dropdelay) · [Français](FR-UO-Topic-items#uo-dropdelay) · [Italiano](IT-UO-Topic-items#uo-dropdelay) · [Español](ES-UO-Topic-items#uo-dropdelay) · [繁體中文](ZH-TW-UO-Topic-items#uo-dropdelay) · [日本語](JA-UO-Topic-items#uo-dropdelay) · [한국어](KO-UO-Topic-items#uo-dropdelay)

<a name="uo-dropdelay-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.DropDelay();
dynamic UO.DropDelay(object? arg0);
```

Lit ou modifie le délai d'exécution GrabDelay utilisé par les transferts d'éléments.

<a name="uo-dropdelay-paramètres"></a>
### Paramètres

- `value` — Délai facultatif en millisecondes ; les limites du pont à 50..10000.

<a name="uo-dropdelay-valeur-de-retour"></a>
### Valeur de retour

Sans argument int avec le courant GrabDelay. Le formulaire de saisie renvoie null, bien que les métadonnées des deux formulaires contiennent object?.

<a name="uo-dropdelay-comportement"></a>
### Comportement

- SetDropDelay et GetDropDelay utilisent State. GrabDelay. Le paramètre spécifie le délai client des transferts, plutôt que la confirmation de leur achèvement par le serveur.

<a name="uo-dropdelay-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-dropdelay-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.DropDelay();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dropdelay-1-délai-de-lecture---script-direct"></a>
#### 1. Délai de lecture - script direct

**Paramètres et déroulement de l’exécution :**

- Read renvoie des millisecondes.

```csharp
var ms = UO.DropDelay();
UO.Print(Convert.ToString(ms));
```

<a name="uo-dropdelay-2-définir-le-délai---fonction-de-script"></a>
#### 2. Définir le délai - Fonction de script

**Paramètres et déroulement de l’exécution :**

- L'entrée définit 250 ms.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DropDelay(250);
    return null;
}
```

<a name="uo-dropdelay-3-bordure-inférieure---classe-de-script"></a>
#### 3. Bordure inférieure - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le zéro est limité à 50 ms, après quoi il revient à sa valeur précédente.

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
        var previous = UO.DropDelay();
        UO.DropDelay(0);
        UO.Print(Convert.ToString(UO.DropDelay()));
        UO.DropDelay(previous);
        return null;
    }
}
```

---

<a name="uo-drophere"></a>
## UO.DropHere

[Українська](UO-Topic-items#uo-drophere) · [Русский](RU-UO-Topic-items#uo-drophere) · [English](EN-UO-Topic-items#uo-drophere) · [Deutsch](DE-UO-Topic-items#uo-drophere) · [Français](FR-UO-Topic-items#uo-drophere) · [Italiano](IT-UO-Topic-items#uo-drophere) · [Español](ES-UO-Topic-items#uo-drophere) · [繁體中文](ZH-TW-UO-Topic-items#uo-drophere) · [日本語](JA-UO-Topic-items#uo-drophere) · [한국어](KO-UO-Topic-items#uo-drophere)

<a name="uo-drophere-signatures-c"></a>
### Signatures C#

```csharp
int UO.DropHere(object? arg0);
```

Transfère l'intégralité de l'élément/de la pile spécifié au sol au point actuel du personnage.

<a name="uo-drophere-paramètres"></a>
### Paramètres

- `object` — Série d'un élément/caractère spécifique : numéro, chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; vérifiez Exists avant d'agir.

<a name="uo-drophere-valeur-de-retour"></a>
### Valeur de retour

int 1 — la demande de transfert a été acceptée par le client ; 0 - non terminé. Ce n'est pas serial ou une confirmation du serveur.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-drophere-comportement"></a>
### Comportement

- Un formulaire a été enregistré avec exactement un argument. Pour une partie de la pile, utilisez Drop(item,count) ou MoveItem.
- X/Y/Z sont extraits du personnage lors de l'appel. Aucun DragItem préalable n'est requis.

<a name="uo-drophere-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-drophere-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.DropHere(UO.LastTarget());
UO.Print("DropHere: " + Convert.ToString(result));
```

<a name="uo-drophere-1-lancer-un-objet-connu---script-direct"></a>
#### 1. Lancer un objet connu - script direct

**Paramètres et déroulement de l’exécution :**

- object - serial, remplacer par réel.
- La pile entière est transférée au personnage.

```csharp
var ok = UO.DropHere(0x40001234);
```

<a name="uo-drophere-2-utiliser-le-nom-enregistré---fonction-de-script"></a>
#### 2. Utiliser le nom enregistré - Fonction de script

**Paramètres et déroulement de l’exécution :**

- le butin est spécifié via AddObject.
- Exists vérifie la disponibilité plutôt que l'autorisation du serveur à migrer.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("loot")))
    {
        var ok = UO.DropHere("loot");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-drophere-3-gérer-léchec-du-client---classe-de-script"></a>
#### 3. Gérer l'échec du client - Classe de script

**Paramètres et déroulement de l’exécution :**

- ok — int 1/0.
- Pour confirmer le résultat du serveur, vérifiez séparément la position et le conteneur de l'élément.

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
        var ok = UO.DropHere("loot");
        if (Truth(ok == 0))
        {
            UO.Print("Drop request was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-dropitem"></a>
## UO.DropItem

[Українська](UO-Topic-items#uo-dropitem) · [Русский](RU-UO-Topic-items#uo-dropitem) · [English](EN-UO-Topic-items#uo-dropitem) · [Deutsch](DE-UO-Topic-items#uo-dropitem) · [Français](FR-UO-Topic-items#uo-dropitem) · [Italiano](IT-UO-Topic-items#uo-dropitem) · [Español](ES-UO-Topic-items#uo-dropitem) · [繁體中文](ZH-TW-UO-Topic-items#uo-dropitem) · [日本語](JA-UO-Topic-items#uo-dropitem) · [한국어](KO-UO-Topic-items#uo-dropitem)

<a name="uo-dropitem-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.DropItem(object? arg0, object? arg1, object? arg2, object? arg3);
```

Réinitialise un élément précédemment récupéré avec succès par Drag/DragItem dans le même runtime.

<a name="uo-dropitem-paramètres"></a>
### Paramètres

- `MoveIntoID` — Destination série, backpack ou nom d'ensemble AddObject. Le chiffre 0 signifie terre. Utilisez backpack plutôt que self : cet argument de bas niveau résout self en serial d'un personnage.
- `X` — Pour un récipient — placer à l'intérieur de la gump (-1/65535 automatiquement) ; pour la terre - monde X.
- `Y` — Pour un récipient — placer à l'intérieur de la gump (-1/65535 automatiquement) ; pour la terre - monde Y.
- `Z` — Réinitialiser la hauteur ; dans le conteneur généralement 0, au sol le point Z réel.

<a name="uo-dropitem-valeur-de-retour"></a>
### Valeur de retour

int 1 - la réinitialisation a été envoyée et le curseur est marqué Dropped ; 0 - Il n'y a pas eu de DragItem réussi, le curseur a changé/n'est pas accessible ou l'affectation n'est pas valide. Métadonnées object ? la compatibilité ne change pas ce résultat. Ce n'est pas une quantité ou un serial.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-dropitem-comportement"></a>
### Comportement

- Les quatre arguments sont requis. Cette option ne reprend pas l'élément ; Drop et MoveItem effectuent un report complet serial.
- On vérifie que c'est bien l'élément mémorisé par ce runtime qui est retenu. Un objet pris par quelqu’un d’autre ou pris à la main ne doit pas tomber accidentellement.
- Après l'envoi, la mémoire de capture est effacée. Le paramètre GrabDelay ajoute une pause au flux de script. Une panne de serveur est possible après le retour.

<a name="uo-dropitem-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-dropitem-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.DropItem("backpack", -1, -1, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dropitem-1-espace-sac-à-dos-automatique---script-direct"></a>
#### 1. Espace sac à dos automatique - script direct

**Paramètres et déroulement de l’exécution :**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- La capture réussie est vérifiée avant la publication.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dropitem-2-espace-à-lintérieur-du-coffre---fonction-script"></a>
#### 2. Espace à l'intérieur du coffre - fonction script

**Paramètres et déroulement de l’exécution :**

- la poitrine est spécifiée via AddObject. X=60/Y=70 — coordonnées dans son gump.
- montant=10 fait référence au Drag, DropItem n'a pas son propre montant.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Drag("loot", 10)))
    {
        var ok = UO.DropItem("chest", 60, 70, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dropitem-3-placer-au-sol-sous-le-personnage---classe-scénario"></a>
#### 3. Placer au sol sous le personnage - classe scénario

**Paramètres et déroulement de l’exécution :**

- MoveIntoID=0 sélectionne clairement le terrain.
- X/Y/Z est le point du monde, pas les coordonnées du conteneur.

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
        var z = UO.GetZ();
        if (Truth(UO.DragItem("loot", 0)))
        {
            var ok = UO.DropItem(0, x, y, z);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-dye"></a>
## UO.Dye

[Українська](UO-Topic-items#uo-dye) · [Русский](RU-UO-Topic-items#uo-dye) · [English](EN-UO-Topic-items#uo-dye) · [Deutsch](DE-UO-Topic-items#uo-dye) · [Français](FR-UO-Topic-items#uo-dye) · [Italiano](IT-UO-Topic-items#uo-dye) · [Español](ES-UO-Topic-items#uo-dye) · [繁體中文](ZH-TW-UO-Topic-items#uo-dye) · [日本語](JA-UO-Topic-items#uo-dye) · [한국어](KO-UO-Topic-items#uo-dye)

<a name="uo-dye-signatures-c"></a>
### Signatures C#

```csharp
void UO.Dye(object? arg0);
void UO.Dye(object? arg0, object? arg1);
```

Utilise l'élément de coloration transféré ; le deuxième argument prédéfinit l'objet UO.Wait-target.

<a name="uo-dye-paramètres"></a>
### Paramètres

- `dyeObject` — Numéro de série de l'objet ou nom pris en charge de l'objet self/backpack/lasttarget/saved ; les chaînes numériques et les chaînes 0x sont résolues par l'exécution.
- `target` - Objet facultatif/serial prochaine cible. Sans le deuxième argument, aucun nouvel objectif n’est fixé.

<a name="uo-dye-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-dye-comportement"></a>
### Comportement

- La forme à deux arguments appelle d'abord WaitTargetObject(target), puis UseObject(dyeObject). La forme à un argument utilise uniquement le sujet. Il s'agit d'envoyer des actions ; la couleur, le droit de coloration et le total sont déterminés par le serveur.

<a name="uo-dye-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-dye-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Dye");
UO.Dye(UO.LastObject());
```

<a name="uo-dye-1-utiliser-un-objet-de-teinture--script-direct"></a>
#### 1. Utiliser un objet de teinture – Script direct

**Paramètres et déroulement de l’exécution :**

- Un appel à un argument ne spécifie pas de cible.

```csharp
var dye = UO.LastObject();
if (Truth(UO.Exists(dye)))
{
    UO.Dye(dye);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dye-2-cible-sélectionnée-de-couleur---fonction-de-script"></a>
#### 2. Cible sélectionnée de couleur - fonction de script

**Paramètres et déroulement de l’exécution :**

- Target est placé avant de double-cliquer sur le colorant.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var dye = UO.LastObject();
    var target = UO.LastTarget();
    if (Truth(UO.Exists(dye)) && Truth(UO.Exists(target)))
    {
        UO.Dye(dye, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dye-3-noms-enregistrés---classe-de-script"></a>
#### 3. Noms enregistrés - Classe de script

**Paramètres et déroulement de l’exécution :**

- L'exemple utilise les noms de teinture et de tissu précédemment enregistrés.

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
        if (Truth(UO.Exists("dye")) && Truth(UO.Exists("cloth")))
        {
            UO.Dye("dye", "cloth");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-easyobject"></a>
## UO.EasyObject

[Українська](UO-Topic-items#uo-easyobject) · [Русский](RU-UO-Topic-items#uo-easyobject) · [English](EN-UO-Topic-items#uo-easyobject) · [Deutsch](DE-UO-Topic-items#uo-easyobject) · [Français](FR-UO-Topic-items#uo-easyobject) · [Italiano](IT-UO-Topic-items#uo-easyobject) · [Español](ES-UO-Topic-items#uo-easyobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-easyobject) · [日本語](JA-UO-Topic-items#uo-easyobject) · [한국어](KO-UO-Topic-items#uo-easyobject)

<a name="uo-easyobject-signatures-c"></a>
### Signatures C#

```csharp
void UO.EasyObject(object? arg0);
void UO.EasyObject(object? arg0, object? arg1);
```

Stocke le nom de l'objet sans requête cible interactive.

<a name="uo-easyobject-paramètres"></a>
### Paramètres

- `name` — Le nom de l'entrée Objets d'exécution, qui se résout en string.
- `object` - Facultatif serial/lien. Sans cela, GetLastObject est préservé.

<a name="uo-easyobject-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-easyobject-comportement"></a>
### Comportement

- State.Objects.Set remplace l'entrée de nom. La forme à un argument utilise le dernier objet utilisé plutôt que LastTarget. La présence d'un objet dans le monde n'est pas vérifiée séparément par cette branche.

<a name="uo-easyobject-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-easyobject-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.EasyObject");
UO.EasyObject("last-used");
```

<a name="uo-easyobject-1-enregistrer-le-dernier-objet---script-direct"></a>
#### 1. Enregistrer le dernier objet - script direct

**Paramètres et déroulement de l’exécution :**

- Le nom est donné au LastObject actuel.

```csharp
UO.EasyObject("last-used");
```

<a name="uo-easyobject-2-sauvez-vous---fonction-de-script"></a>
#### 2. Sauvez-vous - fonction de script

**Paramètres et déroulement de l’exécution :**

- La forme à deux arguments préserve le serial passé.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EasyObject("me", UO.Self());
    return null;
}
```

<a name="uo-easyobject-3-supprimer-une-entrée-temporaire---classe-de-script"></a>
#### 3. Supprimer une entrée temporaire - Classe de script

**Paramètres et déroulement de l’exécution :**

- Forget supprime uniquement l'association de nom enregistrée.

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
        UO.EasyObject("temporary", UO.Self());
        UO.Forget("temporary");
        return null;
    }
}
```

---

<a name="uo-emptycontainer"></a>
## UO.EmptyContainer

[Українська](UO-Topic-items#uo-emptycontainer) · [Русский](RU-UO-Topic-items#uo-emptycontainer) · [English](EN-UO-Topic-items#uo-emptycontainer) · [Deutsch](DE-UO-Topic-items#uo-emptycontainer) · [Français](FR-UO-Topic-items#uo-emptycontainer) · [Italiano](IT-UO-Topic-items#uo-emptycontainer) · [Español](ES-UO-Topic-items#uo-emptycontainer) · [繁體中文](ZH-TW-UO-Topic-items#uo-emptycontainer) · [日本語](JA-UO-Topic-items#uo-emptycontainer) · [한국어](KO-UO-Topic-items#uo-emptycontainer)

<a name="uo-emptycontainer-signatures-c"></a>
### Signatures C#

```csharp
int UO.EmptyContainer(object? arg0);
int UO.EmptyContainer(object? arg0, object? arg1);
int UO.EmptyContainer(object? arg0, object? arg1, object? arg2);
```

Transfère tout le contenu direct d'un coffre, d'un sac ou d'un cadavre vers le conteneur spécifié. Le premier paramètre est toujours le délai en millisecondes. Si aucune source n'est spécifiée, une portée locale apparaît : sélectionnez le conteneur source. La destination par défaut est le sac à dos du personnage actuel.

<a name="uo-emptycontainer-paramètres"></a>
### Paramètres

- `delay` — Premier paramètre obligatoire : délai entre les transferts, en millisecondes. Par exemple 350 - 0,35 secondes. Des valeurs entières sont utilisées ; les négatifs sont réduits à 0. GrabDelay n'est pas ajouté séparément à ce délai. La dernière pause est enregistrée afin que la ligne suivante ne dépasse pas la dernière requête.
- `source` — Deuxième paramètre facultatif : serial du conteneur source, une chaîne numérique/hexadécimale ou un nom d'objet enregistré. lastobject, lastcontainer, lasttarget, lastcorpse, backpack/my sont pris en charge. Si le paramètre est manquant ou égal à 0, un réticule apparaît. Sélectionnez un objet conteneur ou un cadavre ; Esc annule l'action.
- `destination` - Le troisième paramètre facultatif est serial ou le nom enregistré du conteneur de destination. backpack/self/my sélectionnez le sac à dos du personnage. receiving/catchbag sélectionnez le conteneur SetCatchBag installé (ou le sac à dos s'il n'est pas installé). lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sont valides s'ils se résolvent en un conteneur accessible. Un alias inconnu ou non défini génère une erreur. Si le paramètre n'est pas précisé, le sac à dos est utilisé ; le paramètre du conteneur receiving ne modifie pas ce choix. La destination doit exister et être différente de la source. Ground/0 n'est pas un conteneur de destination valide ici.

<a name="uo-emptycontainer-valeur-de-retour"></a>
### Valeur de retour

int : 1 si la source n'était pas vide et qu'une demande de transfert pouvait être envoyée pour chaque élément direct sélectionné ; 0 lorsque la source est vide, la portée annulée, la destination est incorrecte, le délai de téléchargement ou l'échec d'envoi partiel/complet. Ceci est le résultat des demandes des clients et non une garantie de vidage confirmé par le serveur.

<a name="uo-emptycontainer-comportement"></a>
### Comportement

- Formes exactes : EmptyContainer(délai), EmptyContainer(délai, source), EmptyContainer(délai, source, destination). Dans le chat en jeu avec le préfixe standard : ,emptycontainer 350 ; du script : UO.EmptyContainer(350).
- Lors de la visée, la commande attend la sélection, l'annulation ou l'arrêt d'urgence. Le client continue de mettre à jour l'image et le réseau. Esc n'envoie aucun report, n'utilise pas l'ancien objet et renvoie 0. Si un autre viseur remplace cette sélection, l'action est également annulée.
- Si le contenu n'a pas encore été téléchargé, le client ouvre la source et attend 3000 ms pour que le serveur réponde. Le contenu masqué au client ne peut pas être transféré sans obtenir les données du serveur. Un coffre inaccessible/trop éloigné ou un bannissement de serveur entraînera un échec plutôt que de sélectionner un autre conteneur.
- Après réception des données, une liste d'éléments directs est créée. Chaque pile est migrée dans son intégralité, avec une demande de capture et de réinitialisation à la fois. Le sac ci-joint est transporté entièrement ; son contenu n'est pas recherché séparément. Les nouveaux éléments ajoutés ultérieurement ne sont pas inclus dans la liste actuelle.
- Avant chaque demande, il est revérifié que l'article est toujours dans le contenant d'origine. Vous ne pouvez pas imbriquer un conteneur dans lui-même ou dans son propre enfant. Si le curseur est occupé par un autre élément, la commande ne le réinitialise pas en votre nom.
- Un conteneur de destination manquant n'est pas remplacé par un sac à dos. Un résultat de 1 ne signifie pas que le serveur a accepté toutes les actions : si nécessaire, vérifiez le contenu après la mise à jour du serveur. Un arrêt d'urgence interrompt l'attente ; Les actions déjà envoyées ne sont pas annulées.
- Un nom stocké inconnu ou un format d'argument invalide provoque une erreur API plutôt qu'un retour 0. Distinguez-le d'un objet manquant serial valide : pour cela, l'opération renvoie 0.

<a name="uo-emptycontainer-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-emptycontainer-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.EmptyContainer(350);
UO.Print("EmptyContainer: " + Convert.ToString(result));
```

<a name="uo-emptycontainer-1-sélectionnez-un-coffre-ou-un-cadavre-avec-un-viseur-et-transférez-le-dans-le-sac-à-dos---script-direct"></a>
#### 1. Sélectionnez un coffre ou un cadavre avec un viseur et transférez-le dans le sac à dos - script direct

**Paramètres et déroulement de l’exécution :**

- Le seul paramètre delay=350 spécifie l'intervalle 350 ms. la source est manquante, donc le réticule apparaît.
- la destination manque également : le contenu va dans le sac à dos du personnage. Choisissez le conteneur/cadavre lui-même, pas seulement un élément à l'intérieur.
- envoyé reçoit 1 ou 0. Le sens de 0 combine annulation, vide et échec ; Voir aussi le magazine pour plus de détails.

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-emptycontainer-2-dun-coffre-célèbre-à-un-sac-à-dos-sans-lunette---fonction-script"></a>
#### 2. D'un coffre célèbre à un sac à dos sans lunette - fonction script

**Paramètres et déroulement de l’exécution :**

- délai=350 ; la source est le vrai serial du coffre, remplacez le ID approximatif par le vôtre. La vue n'apparaît pas.
- Le troisième paramètre n'est pas spécifié, donc destination=backpack. Tous les types d’articles directs et les piles complètes sont inclus dans le report.
- Print affiche le résultat de la soumission du client, pas le nombre d'éléments ou la confirmation du serveur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var source = "0x40001234";
    var sent = UO.EmptyContainer(350, source);
    UO.Print("Client request result: " + Convert.ToString(sent));
    return null;
}
```

<a name="uo-emptycontainer-3-entre-deux-conteneurs-sélectionnés---classe-de-script"></a>
#### 3. Entre deux conteneurs sélectionnés - classe de script

**Paramètres et déroulement de l’exécution :**

- AddObject avec un paramètre vous invite à sélectionner un objet et enregistre son nom. Les deux sélections sont effectuées successivement.
- U EmptyContainer delay=350; source=source_bag; destination=destination_bag. Le troisième paramètre spécifie un sac spécifique au lieu d'un sac à dos.
- Les noms doivent faire référence à des conteneurs différents. Le AddObject annulé supprime la signification précédente de son nom, de sorte que l'ancien sac n'est pas utilisé accidentellement.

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
        UO.Print("Select source");
        UO.AddObject("source_bag");
        UO.Print("Select destination");
        UO.AddObject("destination_bag");
        var sent = UO.EmptyContainer(350, "source_bag", "destination_bag");
        UO.Print("Client request result: " + Convert.ToString(sent));
        return null;
    }
}
```

<a name="uo-emptycontainer-4-du-dernier-conteneur-ouvert-à-un-coffre-donné---script-direct"></a>
#### 4. Du dernier conteneur ouvert à un coffre donné - script direct

**Paramètres et déroulement de l’exécution :**

- delay=500 — intervalle d'une demi-seconde. source=lastcontainer - le dernier conteneur ouvert par le serveur dans ce client.
- destination - ID explicite de votre poitrine ; remplacer l'exemple. lastcontainer et lastobject ont des significations différentes : le dernier conteneur ouvert et le dernier objet utilisé.
- Avant de commencer, assurez-vous que la dernière source que vous avez ouverte est celle dont vous avez besoin. Le carry n'ouvre pas ses sacs imbriqués de manière récursive.

```csharp
var destination = "0x40005678";
UO.EmptyContainer(500, "lastcontainer", destination);
```

<a name="uo-emptycontainer-5-sélectionnez-une-source-à-vue-précisez-la-destination-à-lavance---fonction-script"></a>
#### 5. Sélectionnez une source à vue, précisez la destination à l'avance - fonction script

**Paramètres et déroulement de l’exécution :**

- délai=350 ; source=0 appelle spécifiquement la portée, tout en conservant la possibilité de passer un troisième paramètre.
- destination=storage pointe vers un coffre précédemment enregistré. Une fois que vous avez sélectionné une source, le contenu y est transféré.
- Esc renvoie sent=0 sans emballage. Si le stockage est inconnu ou n'existe pas, un autre conteneur n'est pas automatiquement sélectionné.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("storage", "0x40005678");
    var sent = UO.EmptyContainer(350, 0, "storage");
    return null;
}
```

---

<a name="uo-exists"></a>
## UO.Exists

[Українська](UO-Topic-items#uo-exists) · [Русский](RU-UO-Topic-items#uo-exists) · [English](EN-UO-Topic-items#uo-exists) · [Deutsch](DE-UO-Topic-items#uo-exists) · [Français](FR-UO-Topic-items#uo-exists) · [Italiano](IT-UO-Topic-items#uo-exists) · [Español](ES-UO-Topic-items#uo-exists) · [繁體中文](ZH-TW-UO-Topic-items#uo-exists) · [日本語](JA-UO-Topic-items#uo-exists) · [한국어](KO-UO-Topic-items#uo-exists)

<a name="uo-exists-signatures-c"></a>
### Signatures C#

```csharp
int UO.Exists(object? arg0);
```

Vérifie la présence d'un objet non supprimé dans le monde local du client.

<a name="uo-exists-paramètres"></a>
### Paramètres

- `id` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible.
- `ObjID` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible.

<a name="uo-exists-valeur-de-retour"></a>
### Valeur de retour

int 1 - serial se résout désormais en élément chargé ou mobile. int 0 - l'objet est inconnu du client, supprimé ou l'alias n'est pas défini. Il ne s'agit pas d'une réponse du serveur sur l'existence d'un objet : un élément en dehors de la zone visible peut exister sur le serveur et donner ici 0.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-exists-comportement"></a>
### Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.

<a name="uo-exists-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-exists-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Exists("backpack");
UO.Print("Exists: " + Convert.ToString(result));
```

<a name="uo-exists-1-vérifiez-si-le-sac-à-dos-est-disponible---script-direct"></a>
#### 1. Vérifiez si le sac à dos est disponible - script direct

**Paramètres et déroulement de l’exécution :**

- L'argument backpack est un alias serial du sac à dos de votre propre personnage.
- 1 ne signifie pas que le contenu du sac à dos a déjà été entièrement reçu ou qu'il a été ouvert.

```csharp
var present = UO.Exists("backpack");
if (Truth(present))
{
    UO.Print("Backpack is loaded");
}
else
{
    UO.Print("Backpack is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-exists-2-revérifiez-lenregistrement-serial---fonction-de-script"></a>
#### 2. Revérifiez l'enregistrement serial - fonction de script

**Paramètres et déroulement de l’exécution :**

- target stocke le serial spécifique. La nouvelle valeur lasttarget ne la remplacera pas.
- Après la pause 500 ms, l'objet pourrait avoir disparu de la visibilité, le contrôle est donc effectué à nouveau.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    await Delay(500);
    if (Truth(UO.Exists(target)))
    {
        UO.Print(UO.GetName(target));
    }
    else
    {
        UO.Print("Saved target is no longer loaded");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-exists-3-distinguer-le-formatage-id-de-la-présence-dobjet---classe-de-script"></a>
#### 3. Distinguer le formatage ID de la présence d'objet - classe de script

**Paramètres et déroulement de l’exécution :**

- GetSerial formate le nombre 1073746484 en 0x40001234 même s'il n'y a pas d'objet.
- Seule la vérification suivante rapporte la présence de ce serial dans le monde local actuel.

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
        var serial = UO.GetSerial("1073746484");
        UO.Print("Serial: " + serial);
        var present = UO.Exists(serial);
        UO.Print("Present 1/0: " + Convert.ToString(present));
        return null;
    }
}
```

---

<a name="uo-forget"></a>
## UO.Forget

[Українська](UO-Topic-items#uo-forget) · [Русский](RU-UO-Topic-items#uo-forget) · [English](EN-UO-Topic-items#uo-forget) · [Deutsch](DE-UO-Topic-items#uo-forget) · [Français](FR-UO-Topic-items#uo-forget) · [Italiano](IT-UO-Topic-items#uo-forget) · [Español](ES-UO-Topic-items#uo-forget) · [繁體中文](ZH-TW-UO-Topic-items#uo-forget) · [日本語](JA-UO-Topic-items#uo-forget) · [한국어](KO-UO-Topic-items#uo-forget)

<a name="uo-forget-signatures-c"></a>
### Signatures C#

```csharp
void UO.Forget(object? arg0);
```

Sans message, supprime le nom stocké des objets d'exécution.

<a name="uo-forget-paramètres"></a>
### Paramètres

- `name` — Le nom de l'entrée qui se convertit en string.

<a name="uo-forget-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-forget-comportement"></a>
### Comportement

- La branche appelle state.Objects.Remove. Contrairement à DeleteObject, ce formulaire n'imprime pas de confirmation ni ne signale un nom manquant. L'objet du monde du jeu n'est pas supprimé.

<a name="uo-forget-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-forget-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Forget");
UO.Forget("temporary");
```

<a name="uo-forget-1-supprimer-le-nom-temporaire---script-direct"></a>
#### 1. Supprimer le nom temporaire - script direct

**Paramètres et déroulement de l’exécution :**

- Seule l'association du nom avec serial est supprimée.

```csharp
UO.EasyObject("temporary",UO.Self());
UO.Forget("temporary");
```

<a name="uo-forget-2-nom-manquant--fonction-de-script"></a>
#### 2. Nom manquant – Fonction de script

**Paramètres et déroulement de l’exécution :**

- Un nom manquant est autorisé sans message.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Forget("missing-example-name");
    return null;
}
```

<a name="uo-forget-3-nom-de-la-variable---classe-de-script"></a>
#### 3. Nom de la variable - classe de script

**Paramètres et déroulement de l’exécution :**

- La suppression fait référence à la chaîne de nom exacte.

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
        var name = "temporary";
        UO.EasyObject(name, UO.Self());
        UO.Forget(name);
        return null;
    }
}
```

---

<a name="uo-getaltname"></a>
## UO.GetAltName

[Українська](UO-Topic-items#uo-getaltname) · [Русский](RU-UO-Topic-items#uo-getaltname) · [English](EN-UO-Topic-items#uo-getaltname) · [Deutsch](DE-UO-Topic-items#uo-getaltname) · [Français](FR-UO-Topic-items#uo-getaltname) · [Italiano](IT-UO-Topic-items#uo-getaltname) · [Español](ES-UO-Topic-items#uo-getaltname) · [繁體中文](ZH-TW-UO-Topic-items#uo-getaltname) · [日本語](JA-UO-Topic-items#uo-getaltname) · [한국어](KO-UO-Topic-items#uo-getaltname)

<a name="uo-getaltname-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetAltName(object? arg0);
```

Lit le titre du personnage connu du client : par exemple, profession ou signature après le nom.

<a name="uo-getaltname-paramètres"></a>
### Paramètres

- `ObjID` — Objet serial/ID requis, pas type et pas cliloc. Accepte int, chaîne décimale/hexadécimale, self, backpack, lasttarget, finditem ou nom AddObject. 0 signifie aucun objet.

<a name="uo-getaltname-valeur-de-retour"></a>
### Valeur de retour

string — texte du champ Titre pour Mobile. Chaîne vide si le titre est inconnu, si l'objet n'est pas un caractère ou si ID est manquant. Il ne s'agit pas de serial, d'un nom complet ou d'un tableau de propriétés. GetAltName utilise le même champ que GetTitle.

<a name="uo-getaltname-comportement"></a>
### Comportement

- L'appel lui-même lit les données locales, n'attend pas le serveur et n'envoie pas un seul clic. Pour demander un nom/titre, utilisez ClickOnObject seul ; la réponse arrive de manière asynchrone.
- Une chaîne vide est également acceptable pour un caractère existant. La vérification Exists répond à une autre question : si l'objet est chargé.
- Dans cette implémentation, le nom alternatif est mappé au champ Titre du personnage.

<a name="uo-getaltname-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getaltname-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetAltName("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getaltname-1-titre-de-votre-personnage---script-direct"></a>
#### 1. Titre de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- ObjID=self — caractère du client actuel.
- title contient uniquement le titre ; un champ vide ne signifie pas une erreur de script.

```csharp
var title = UO.GetAltName("self");
UO.Print(title);
```

<a name="uo-getaltname-2-vérifier-le-caractère-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le caractère sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- ObjID=id — serial de la dernière cible. GetName et le titre sont lus séparément.
- La cible de l'élément n'a pas de champ Titre et donnera une chaîne vide.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        var title = UO.GetAltName(id);
        if (Truth(title != ""))
        {
            UO.Print(UO.GetName(id) + " " + title);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getaltname-3-demander-le-nom-avant-de-lire---classe-de-script"></a>
#### 3. Demander le nom avant de lire - classe de script

**Paramètres et déroulement de l’exécution :**

- 350 — exemple de pause en millisecondes après un simple clic ; ce n'est pas un paramètre getter.
- Le serveur peut répondre plus tard ou ne pas transférer le titre. Préserver la gestion des chaînes vides.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ClickOnObject(id);
            UO.Wait(350);
            UO.Print(UO.GetAltName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getcolor"></a>
## UO.GetColor

[Українська](UO-Topic-items#uo-getcolor) · [Русский](RU-UO-Topic-items#uo-getcolor) · [English](EN-UO-Topic-items#uo-getcolor) · [Deutsch](DE-UO-Topic-items#uo-getcolor) · [Français](FR-UO-Topic-items#uo-getcolor) · [Italiano](IT-UO-Topic-items#uo-getcolor) · [Español](ES-UO-Topic-items#uo-getcolor) · [繁體中文](ZH-TW-UO-Topic-items#uo-getcolor) · [日本語](JA-UO-Topic-items#uo-getcolor) · [한국어](KO-UO-Topic-items#uo-getcolor)

<a name="uo-getcolor-signatures-c"></a>
### Signatures C#

```csharp
string UO.GetColor();
string UO.GetColor(object? arg0);
```

Lit l'objet hue et le formate sous forme de chaîne hexadécimale.

<a name="uo-getcolor-paramètres"></a>
### Paramètres

- `id` est le Serial/ID de l'objet, pas graphic/type. Numéro, chaîne hexadécimale, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self.

<a name="uo-getcolor-valeur-de-retour"></a>
### Valeur de retour

string de la forme "0x0481" - code hue/couleur, quatre chiffres hexadécimaux après 0x. Pour un objet manquant, "0x0000" est renvoyé ; le même code se produit pour un élément non peint. La couleur n'est pas graphic/type ou unique serial.

<a name="uo-getcolor-comportement"></a>
### Comportement

- Les dernières données déjà connues du client sont lues ; la demande de mise à jour n'est pas envoyée au serveur.
- Un objet inconnu et une propriété qui n'a pas encore été récupérée peuvent avoir une valeur nulle/vide. Vérifiez Exists et les conditions d'une action particulière.

<a name="uo-getcolor-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getcolor-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetColor("lastobject");
UO.Print("GetColor: " + Convert.ToString(result));
```

<a name="uo-getcolor-1-découvrez-la-couleur-du-dernier-élément---script-direct"></a>
#### 1. Découvrez la couleur du dernier élément - script direct

**Paramètres et déroulement de l’exécution :**

- id=lastobject - dernier objet utilisé.
- Le résultat est déjà une chaîne hexadécimale et ne nécessite pas Int2Hex.

```csharp
var hue = UO.GetColor("lastobject");
UO.Print(hue);
```

<a name="uo-getcolor-2-rechercher-un-objet-de-la-même-couleur---fonction-script"></a>
#### 2. Rechercher un objet de la même couleur - fonction script

**Paramètres et déroulement de l’exécution :**

- type et hue sont des caractéristiques différentes de l'échantillon ; FindType accepte les deux représentations hexadécimales.
- match - trouvé serial ou une chaîne vide. La couleur ne remplace pas type.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sample = UO.GetSerial("lastobject");
    if (Truth(UO.Exists(sample)))
    {
        var type = UO.GetGraphic(sample);
        var hue = UO.GetColor(sample);
        var match = UO.FindType(type, hue, "backpack");
        UO.Print(match);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getcolor-3-convertir-hue-en-entier-pour-comparaison--classe-de-script"></a>
#### 3. Convertir hue en entier pour comparaison – classe de script

**Paramètres et déroulement de l’exécution :**

- GetColor lit self ; Hex2Int convertit le texte hexadécimal en int.
- Le nul hue n'indique pas à lui seul si un personnage est présent dans le monde.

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
        var hue = UO.Hex2Int(UO.GetColor("self"));
        if (Truth(hue == 0))
        {
            UO.Print("Hue is zero");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getflags"></a>
## UO.GetFlags

[Українська](UO-Topic-items#uo-getflags) · [Русский](RU-UO-Topic-items#uo-getflags) · [English](EN-UO-Topic-items#uo-getflags) · [Deutsch](DE-UO-Topic-items#uo-getflags) · [Français](FR-UO-Topic-items#uo-getflags) · [Italiano](IT-UO-Topic-items#uo-getflags) · [Español](ES-UO-Topic-items#uo-getflags) · [繁體中文](ZH-TW-UO-Topic-items#uo-getflags) · [日本語](JA-UO-Topic-items#uo-getflags) · [한국어](KO-UO-Topic-items#uo-getflags)

<a name="uo-getflags-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetFlags(object? arg0);
```

Lit le masque de bits Entity.Flags à partir d’un objet local connu.

<a name="uo-getflags-paramètres"></a>
### Paramètres

- `id` — Numéro de série de l'objet ou nom pris en charge de l'objet self/backpack/lasttarget/saved ; les chaînes numériques et les chaînes 0x sont résolues par l'exécution.

<a name="uo-getflags-valeur-de-retour"></a>
### Valeur de retour

int - Entity.Flags d'origine. L'entité inconnue/manquante renvoie 0 ; c'est un masque, pas un résultat logique.

<a name="uo-getflags-comportement"></a>
### Comportement

- GetObject résout le lien, puis bridge.World.Get lit Entity.Flags sur le flux du jeu. Une valeur nulle peut signifier un objet sans indicateur ou sans modèle ; Exists sépare ces cas. La commande ne demande pas de mise à jour de statut.

<a name="uo-getflags-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getflags-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetFlags("self");
UO.Print("GetFlags: " + Convert.ToString(result));
```

<a name="uo-getflags-1-marquez-vous---script-direct"></a>
#### 1. Marquez-vous - script direct

**Paramètres et déroulement de l’exécution :**

- Le masque du personnage actuel s'affiche.

```csharp
var flags = UO.GetFlags("self");
UO.Print(Convert.ToString(flags));
```

<a name="uo-getflags-2-indicateurs-cibles-connus---fonctionnalité-de-script"></a>
#### 2. Indicateurs cibles connus - Fonctionnalité de script

**Paramètres et déroulement de l’exécution :**

- Le test Exists distingue le modèle manquant.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.LastTarget();
    if (Truth(UO.Exists(id)))
    {
        var flags = UO.GetFlags(id);
        UO.Print(Convert.ToString(flags));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getflags-3-serial-manquant---classe-de-script"></a>
#### 3. serial manquant - classe de script

**Paramètres et déroulement de l’exécution :**

- Un serial nul ne correspond généralement pas à une entité et renvoie 0.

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
        var flags = UO.GetFlags(0);
        UO.Print(Convert.ToString(flags));
        return null;
    }
}
```

---

<a name="uo-getgraphic"></a>
## UO.GetGraphic

[Українська](UO-Topic-items#uo-getgraphic) · [Русский](RU-UO-Topic-items#uo-getgraphic) · [English](EN-UO-Topic-items#uo-getgraphic) · [Deutsch](DE-UO-Topic-items#uo-getgraphic) · [Français](FR-UO-Topic-items#uo-getgraphic) · [Italiano](IT-UO-Topic-items#uo-getgraphic) · [Español](ES-UO-Topic-items#uo-getgraphic) · [繁體中文](ZH-TW-UO-Topic-items#uo-getgraphic) · [日本語](JA-UO-Topic-items#uo-getgraphic) · [한국어](KO-UO-Topic-items#uo-getgraphic)

<a name="uo-getgraphic-signatures-c"></a>
### Signatures C#

```csharp
string UO.GetGraphic();
string UO.GetGraphic(object? arg0);
```

Lit le graphic d'un élément ou le body d'un caractère et le renvoie en texte hexadécimal.

<a name="uo-getgraphic-paramètres"></a>
### Paramètres

- `id` — Série d'un objet spécifique ou d'un alias résoluble, tel que "self", "backpack", "lasttarget" ou le nom stocké par AddObject. Le graphique/type n’est pas transmis ici. La forme sans argument utilise self.

<a name="uo-getgraphic-valeur-de-retour"></a>
### Valeur de retour

string de la forme "0x0EED" - objet graphique type/body. Ce n'est pas un ID/serial unique. Pour un objet inconnu, bridge renvoie graphic 0, qui est formaté comme "0x0000". La commande ne renvoie pas true/false.

<a name="uo-getgraphic-comportement"></a>
### Comportement

- La commande lit les données locales du client. Il n'envoie pas de cible et ne modifie pas l'objet sur le serveur.
- Le nombre 0 peut être une valeur de données valide. Vérifiez l'absence d'un objet par Exists(serial), et pas seulement par la valeur de sa propriété.

<a name="uo-getgraphic-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getgraphic-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetGraphic();
UO.Print("GetGraphic: " + Convert.ToString(result));
```

<a name="uo-getgraphic-1-vérifiez-le-type-délément-trouvé---script-direct"></a>
#### 1. Vérifiez le type d'élément trouvé - script direct

**Paramètres et déroulement de l’exécution :**

- FindType reçoit type d'or et renvoie serial.
- GetGraphic(serial) renvoie le texte "0x0EED" ; les variables item et graphic ont des significations différentes.

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var graphic = UO.GetGraphic(item);
    UO.Print("Graphic: " + graphic);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgraphic-2-lisez-le-body-de-votre-personnage---fonction-de-script"></a>
#### 2. Lisez le body de votre personnage - fonction de script

**Paramètres et déroulement de l’exécution :**

- La forme sans argument utilise self.
- body est le code de l'apparence du personnage, pas son serial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var body = UO.GetGraphic();
    UO.Print("Body graphic: " + body);
    return null;
}
```

<a name="uo-getgraphic-3-passer-la-lecture-graphic-à-une-nouvelle-recherche---classe-de-script"></a>
#### 3. Passer la lecture graphic à une nouvelle recherche - classe de script

**Paramètres et déroulement de l’exécution :**

- lastobject—échantillon ; graphic est une chaîne hexadécimale que FindType accepte comme type.
- -1 autorise n'importe quelle couleur, backpack précise la zone de recherche. sameType est à nouveau serial.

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
        var graphic = UO.GetGraphic("lastobject");
        var sameType = UO.FindType(graphic, -1, "backpack");
        if (Truth(sameType != ""))
        {
            UO.Print("Matching serial: " + sameType);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getlayer"></a>
## UO.GetLayer

[Українська](UO-Topic-items#uo-getlayer) · [Русский](RU-UO-Topic-items#uo-getlayer) · [English](EN-UO-Topic-items#uo-getlayer) · [Deutsch](DE-UO-Topic-items#uo-getlayer) · [Français](FR-UO-Topic-items#uo-getlayer) · [Italiano](IT-UO-Topic-items#uo-getlayer) · [Español](ES-UO-Topic-items#uo-getlayer) · [繁體中文](ZH-TW-UO-Topic-items#uo-getlayer) · [日本語](JA-UO-Topic-items#uo-getlayer) · [한국어](KO-UO-Topic-items#uo-getlayer)

<a name="uo-getlayer-signatures-c"></a>
### Signatures C#

```csharp
string UO.GetLayer();
string UO.GetLayer(object? arg0);
```

<a name="uo-getlayer-paramètres"></a>
### Paramètres

- `id` — Série d'un objet spécifique ou d'un alias résoluble, tel que "self", "backpack", "lasttarget" ou le nom stocké par AddObject. Le graphique/type n’est pas transmis ici. La forme sans argument utilise self.

<a name="uo-getlayer-valeur-de-retour"></a>
### Valeur de retour

string est le nom du calque, tel que "Rhand", "Lhand", "Hat", "Bpack" ou "Mount". Le premier nom canonique du numéro de couche est renvoyé, donc le casque est affiché sous la forme "Hat" et Backpack sous la forme "Bpack". Le calque 0, l'élément inconnu ou self donnent "Invalide". Un nombre inconnu non nul est au format « 0xNN ». Ce n'est pas serial, ni graphic, ni la hauteur Z.

<a name="uo-getlayer-comportement"></a>
### Comportement

- La commande lit les données locales du client. Il n'envoie pas de cible et ne modifie pas l'objet sur le serveur.
- Le nombre 0 peut être une valeur de données valide. Vérifiez l'absence d'un objet par Exists(serial), et pas seulement par la valeur de sa propriété.

<a name="uo-getlayer-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getlayer-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetLayer("backpack");
UO.Print("GetLayer: " + Convert.ToString(result));
```

<a name="uo-getlayer-1-déterminer-le-calque-dun-objet-dans-la-main-droite---script-direct"></a>
#### 1. Déterminer le calque d'un objet dans la main droite - script direct

**Paramètres et déroulement de l’exécution :**

- ObjAtLayer("Rhand") sélectionne un élément dans la main droite ; 0 signifie emplacement vide.
- GetLayer reçoit serial de l'élément trouvé et renvoie la chaîne "Rhand".

```csharp
object? item = UO.ObjAtLayer("Rhand");
if (item is string serial)
{
    var layer = UO.GetLayer(serial);
    UO.Print(layer);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlayer-2-vérifier-le-nom-de-la-couche-du-sac-à-dos---fonction-de-script"></a>
#### 2. Vérifier le nom de la couche du sac à dos - Fonction de script

**Paramètres et déroulement de l’exécution :**

- id="backpack" — serial du sac à dos du personnage actuel.
- Le nom canonique Bpack est coché, pas l'alias Backpack.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var layer = UO.GetLayer("backpack");
    if (Truth(layer == "Bpack"))
    {
        UO.Print("Player backpack layer");
    }
    else
    {
        UO.Print("Layer: " + layer);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlayer-3-gérer-le-manque-déquipement---classe-de-script"></a>
#### 3. Gérer le manque d'équipement - Classe de script

**Paramètres et déroulement de l’exécution :**

- lastobject doit être un véritable alias de l'objet.
- Invalide signifie couche zéro. Cela ne prouve pas en soi que l'article a disparu : l'article dans le sac n'est pas non plus équipé.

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
        var layer = UO.GetLayer("lastobject");
        if (Truth(layer == "Invalid"))
        {
            UO.Print("No equipment layer");
        }
        else
        {
            UO.Print("Equipment layer: " + layer);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getlocked"></a>
## UO.GetLocked

[Українська](UO-Topic-items#uo-getlocked) · [Русский](RU-UO-Topic-items#uo-getlocked) · [English](EN-UO-Topic-items#uo-getlocked) · [Deutsch](DE-UO-Topic-items#uo-getlocked) · [Français](FR-UO-Topic-items#uo-getlocked) · [Italiano](IT-UO-Topic-items#uo-getlocked) · [Español](ES-UO-Topic-items#uo-getlocked) · [繁體中文](ZH-TW-UO-Topic-items#uo-getlocked) · [日本語](JA-UO-Topic-items#uo-getlocked) · [한국어](KO-UO-Topic-items#uo-getlocked)

<a name="uo-getlocked-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetLocked(object? arg0);
```

Vérifie la paralysie mobile.

<a name="uo-getlocked-paramètres"></a>
### Paramètres

- `id` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible. L'argument est requis; pour vous-même, passez self.
- `ObjID` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible. L'argument est requis; pour vous-même, passez self.
- `MobID` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible. L'argument est requis; pour vous-même, passez self.

<a name="uo-getlocked-valeur-de-retour"></a>
### Valeur de retour

int 1 - chargé mobile a l'attribut IsParalyzed. int 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Malgré le nom Locked, il ne s'agit pas d'un verrou de poitrine, d'un objet sécurisé ou d'une raison quelconque pour laquelle il est impossible de bouger. Le même drapeau se lit comme Paralyzed.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-getlocked-comportement"></a>
### Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.
- Malgré le nom Locked, il ne s'agit pas d'un verrou de poitrine, d'un objet sécurisé ou d'une raison quelconque pour laquelle il est impossible de bouger. Le même indicateur que Paralyzed est lu.

<a name="uo-getlocked-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getlocked-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetLocked("self");
UO.Print("GetLocked: " + Convert.ToString(result));
```

<a name="uo-getlocked-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- L'argument self sélectionne explicitement son caractère. état - 1/0 uniquement.
- Malgré le nom Locked, il ne s'agit pas d'un verrou de poitrine, d'un objet sécurisé ou d'une raison quelconque pour laquelle il est impossible de bouger. Le même indicateur que Paralyzed est lu.

```csharp
var state = UO.GetLocked("self");
var paralyzed = UO.Paralyzed();
UO.Print("GetLocked: " + Convert.ToString(state));
UO.Print("Paralyzed: " + Convert.ToString(paralyzed));
```

<a name="uo-getlocked-2-vérifier-le-mobile-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le mobile sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- IsNpc exclut le sujet et l'objet inconnu. target stocke un seul serial plutôt qu'une référence en direct à un lasttarget changeant.
- Le résultat fait référence au champ IsParalyzed. Les données ne sont mises à jour qu'une fois que le client a reçu l'état approprié.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetLocked(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlocked-3-comparez-létat-avant-et-après-la-pause---classe-de-script"></a>
#### 3. Comparez l'état avant et après la pause - classe de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait(500) — pause en millisecondes. Après cela, il est vérifié séparément que mobile existe toujours.
- Deux photographies sont comparées. Des modifications intermédiaires peuvent être manquées, et il ne s'agit pas d'un abonnement continu aux événements du serveur.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.GetLocked(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.GetLocked(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getname"></a>
## UO.GetName

[Українська](UO-Topic-items#uo-getname) · [Русский](RU-UO-Topic-items#uo-getname) · [English](EN-UO-Topic-items#uo-getname) · [Deutsch](DE-UO-Topic-items#uo-getname) · [Français](FR-UO-Topic-items#uo-getname) · [Italiano](IT-UO-Topic-items#uo-getname) · [Español](ES-UO-Topic-items#uo-getname) · [繁體中文](ZH-TW-UO-Topic-items#uo-getname) · [日本語](JA-UO-Topic-items#uo-getname) · [한국어](KO-UO-Topic-items#uo-getname)

<a name="uo-getname-signatures-c"></a>
### Signatures C#

```csharp
string UO.GetName();
string UO.GetName(object? arg0);
```

Lit le nom d'un élément ou d'un personnage connu du client.

<a name="uo-getname-paramètres"></a>
### Paramètres

- `id` est le Serial/ID de l'objet, pas graphic/type. Numéro, chaîne hexadécimale, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self.
- `ObjID` est le Serial/ID de l'objet, pas graphic/type. Numéro, chaîne hexadécimale, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self.

<a name="uo-getname-valeur-de-retour"></a>
### Valeur de retour

string — nom de l'objet. Un objet inconnu ou un nom qui n'a pas encore été obtenu donne la chaîne vide "". Ce n'est pas serial, ni type, ni la liste complète des propriétés de l'info-bulle.

<a name="uo-getname-comportement"></a>
### Comportement

- Les dernières données déjà connues du client sont lues ; la demande de mise à jour n'est pas envoyée au serveur.
- Un objet inconnu et une propriété qui n'a pas encore été récupérée peuvent avoir une valeur nulle/vide. Vérifiez Exists et les conditions d'une action particulière.

<a name="uo-getname-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getname-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetName();
UO.Print("GetName: " + Convert.ToString(result));
```

<a name="uo-getname-1-imprimer-le-nom-du-personnage---script-direct"></a>
#### 1. Imprimer le nom du personnage - script direct

**Paramètres et déroulement de l’exécution :**

- Sans argument, self est utilisé.
- Le résultat est le texte du nom, il peut être affiché directement.

```csharp
var name = UO.GetName();
UO.Print(name);
```

<a name="uo-getname-2-processus-nom-de-cible-inconnu---fonction-de-script"></a>
#### 2. Processus nom de cible inconnu - fonction de script

**Paramètres et déroulement de l’exécution :**

- lasttarget — alias de l'objet. GetName n'ouvre pas de nouvelle cible.
- Un nom vide ne prouve pas l'absence d'un objet : les informations sur serial sans nom auraient pu venir en premier.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var name = UO.GetName("lasttarget");
    if (Truth(name == ""))
    {
        UO.Print("Name is not available");
    }
    else
    {
        UO.Print("Target: " + name);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getname-3-comparer-le-nom-sans-tenir-compte-de-la-casse---classe-de-script"></a>
#### 3. Comparer le nom sans tenir compte de la casse - classe de script

**Paramètres et déroulement de l’exécution :**

- ToLowerInvariant convertit la chaîne en minuscules pour comparaison.
- Le nom est défini par le serveur et peut être localisé. Pour filtrer par type de graphique, utilisez FindType/GetGraphic.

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
        var name = UO.GetName("lastobject");
        if (Truth(Convert.ToString(name) == "gold"))
        {
            UO.Print("Known name matches");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getquantity"></a>
## UO.GetQuantity

[Українська](UO-Topic-items#uo-getquantity) · [Русский](RU-UO-Topic-items#uo-getquantity) · [English](EN-UO-Topic-items#uo-getquantity) · [Deutsch](DE-UO-Topic-items#uo-getquantity) · [Français](FR-UO-Topic-items#uo-getquantity) · [Italiano](IT-UO-Topic-items#uo-getquantity) · [Español](ES-UO-Topic-items#uo-getquantity) · [繁體中文](ZH-TW-UO-Topic-items#uo-getquantity) · [日本語](JA-UO-Topic-items#uo-getquantity) · [한국어](KO-UO-Topic-items#uo-getquantity)

<a name="uo-getquantity-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetQuantity(object? arg0);
```

Lit le nombre d'unités dans une pile d'éléments.

<a name="uo-getquantity-paramètres"></a>
### Paramètres

- `id` est le Serial/ID de l'objet, pas graphic/type. Numéro, chaîne hexadécimale, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self. Pour cette commande, l'identifiant est requis.
- `ObjID` est le Serial/ID de l'objet, pas graphic/type. Numéro, chaîne hexadécimale, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self. Pour cette commande, l'identifiant est requis.

<a name="uo-getquantity-valeur-de-retour"></a>
### Valeur de retour

int — Champ de montant d'un article spécifique. Une pile d'unités 1000 renvoie généralement 1000 ; article unique - 1. Pour l'inconnu serial et pour le personnage, 0 revient. Il ne s'agit pas du nombre d'éléments enfants du coffre ni de la limite d'éléments de la commande MassMove.

<a name="uo-getquantity-comportement"></a>
### Comportement

- Les dernières données déjà connues du client sont lues ; la demande de mise à jour n'est pas envoyée au serveur.
- Un objet inconnu et une propriété qui n'a pas encore été récupérée peuvent avoir une valeur nulle/vide. Vérifiez Exists et les conditions d'une action particulière.

<a name="uo-getquantity-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getquantity-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetQuantity("lastobject");
UO.Print("GetQuantity: " + Convert.ToString(result));
```

<a name="uo-getquantity-1-afficher-la-taille-de-la-pile-trouvée---script-direct"></a>
#### 1. Afficher la taille de la pile trouvée - script direct

**Paramètres et déroulement de l’exécution :**

- FindType recherche un type d'or de n'importe quelle couleur dans un sac à dos.
- l'or contient un serial, donc le montant ne s'applique qu'à une pile trouvée.

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold != ""))
{
    var amount = UO.GetQuantity(gold);
    UO.Print("Units in this stack: " + Convert.ToString(amount));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getquantity-2-vérifier-la-quantité-minimale---fonction-script"></a>
#### 2. Vérifier la quantité minimale - fonction script

**Paramètres et déroulement de l’exécution :**

- id=sample - dernier élément utilisé.
- 50 signifie ceux de la pile donnée. Les éléments individuels 50 ne sont pas comptés ici.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sample = UO.GetSerial("lastobject");
    if (Truth(UO.Exists(sample)))
    {
        if (Truth(UO.GetQuantity(sample) >= 50))
        {
            UO.Print("At least 50 units in this item");
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getquantity-3-distinguer-le-nombre-de-piles-de-celles-ci---classe-de-scénario"></a>
#### 3. Distinguer le nombre de piles de celles-ci - classe de scénario

**Paramètres et déroulement de l’exécution :**

- FindCount fait référence aux résultats de la dernière recherche ; GetQuantity - à un serial.
- Les chiffres peuvent varier considérablement. La quantité MassMove limite les articles entiers, y compris les piles.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        var stacks = UO.FindCount();
        if (Truth(item != ""))
        {
            var units = UO.GetQuantity(item);
            UO.Print("Matching items: " + Convert.ToString(stacks));
            UO.Print("Units in selected item: " + Convert.ToString(units));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getserial"></a>
## UO.GetSerial

[Українська](UO-Topic-items#uo-getserial) · [Русский](RU-UO-Topic-items#uo-getserial) · [English](EN-UO-Topic-items#uo-getserial) · [Deutsch](DE-UO-Topic-items#uo-getserial) · [Français](FR-UO-Topic-items#uo-getserial) · [Italiano](IT-UO-Topic-items#uo-getserial) · [Español](ES-UO-Topic-items#uo-getserial) · [繁體中文](ZH-TW-UO-Topic-items#uo-getserial) · [日本語](JA-UO-Topic-items#uo-getserial) · [한국어](KO-UO-Topic-items#uo-getserial)

<a name="uo-getserial-signatures-c"></a>
### Signatures C#

```csharp
string UO.GetSerial();
string UO.GetSerial(object? arg0);
```

Résout le nom de l'objet en son serial et formate serial sous forme de chaîne hexadécimale.

<a name="uo-getserial-paramètres"></a>
### Paramètres

- `id` - Chaîne facultative : alias standard, nom AddObject ou texte numérique (décimal/hex). Sans argument, le serial du caractère actuel est utilisé.

<a name="uo-getserial-valeur-de-retour"></a>
### Valeur de retour

string de la forme "0x40001234" est un objet serial/ID unique, huit chiffres hexadécimaux après 0x. Le nom non résolu donne "0x00000000". Ce n'est pas type. Le texte numérique est formaté même si aucun objet de ce type n'est chargé ; GetSerial ne vérifie pas lui-même Exists.

<a name="uo-getserial-comportement"></a>
### Comportement

- Les noms d'alias sont lus à partir de l'état actuel du script/client. La chaîne enregistrée serial ne change pas automatiquement si l'alias pointe ensuite vers un objet différent.

<a name="uo-getserial-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getserial-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetSerial();
UO.Print("GetSerial: " + Convert.ToString(result));
```

<a name="uo-getserial-1-obtenez-id-de-votre-personnage---script-direct"></a>
#### 1. Obtenez ID de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a aucun paramètre, self est sélectionné.
- serial — chaîne hexadécimale. La valeur 0x00000000 signifie aucun caractère serial.

```csharp
var serial = UO.GetSerial();
UO.Print(serial);
```

<a name="uo-getserial-2-utiliser-en-toute-sécurité-le-nom-de-famille-sélectionné---fonction-de-script"></a>
#### 2. Utiliser en toute sécurité le nom de famille sélectionné - Fonction de script

**Paramètres et déroulement de l’exécution :**

- id="lasttarget" se résout en serial dernière cible.
- Exists vérifie l'existence d'un objet, GetName lit son nom connu du client.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var serial = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(serial)))
    {
        UO.Print(UO.GetName(serial));
    }
    else
    {
        UO.Print("Target is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getserial-3-comparer-les-représentations-numériques---classe-de-script"></a>
#### 3. Comparer les représentations numériques - Classe de script

**Paramètres et déroulement de l’exécution :**

- id est une chaîne avec le nombre décimal serial 1073746484.
- Le résultat 0x40001234 montre le formatage. Ceci est un exemple de nombre, il ne crée pas d'objet et ne garantit pas son existence.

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
        var serial = UO.GetSerial("1073746484");
        UO.Print(serial);
        return null;
    }
}
```

---

<a name="uo-gettooltip"></a>
## UO.GetTooltip

[Українська](UO-Topic-items#uo-gettooltip) · [Русский](RU-UO-Topic-items#uo-gettooltip) · [English](EN-UO-Topic-items#uo-gettooltip) · [Deutsch](DE-UO-Topic-items#uo-gettooltip) · [Français](FR-UO-Topic-items#uo-gettooltip) · [Italiano](IT-UO-Topic-items#uo-gettooltip) · [Español](ES-UO-Topic-items#uo-gettooltip) · [繁體中文](ZH-TW-UO-Topic-items#uo-gettooltip) · [日本語](JA-UO-Topic-items#uo-gettooltip) · [한국어](KO-UO-Topic-items#uo-gettooltip)

<a name="uo-gettooltip-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetTooltip(object? arg0);
```

Lit le texte des propriétés de l'objet fini à partir de OPL. GetTooltip et GetCliloc sont des synonymes.

<a name="uo-gettooltip-paramètres"></a>
### Paramètres

- `ObjID` — Objet serial/ID requis, pas type et pas cliloc. Accepte int, chaîne décimale/hexadécimale, self, backpack, lasttarget, finditem ou nom AddObject. 0 signifie aucun objet.

<a name="uo-gettooltip-valeur-de-retour"></a>
### Valeur de retour

string — le nom et le texte des propriétés, séparés par une nouvelle ligne, ou uniquement la partie non vide. Chaîne vide si ObjID=0 ou si les propriétés ne sont pas reçues. C'est un texte tout fait ; le cliloc numérique ID et les paramètres sont renvoyés par GetTooltipRec.

<a name="uo-gettooltip-comportement"></a>
### Comportement

- Si l'entrée existe déjà dans OPL, son texte est renvoyé immédiatement. S'il n'y a pas d'entrée, une demande de propriété est envoyée et une réponse est attendue jusqu'à 200 ms avec une vérification toutes les 10 ms. Une pause ne garantit pas une réponse.
- Nous avons besoin d'un objet accessible et d'une prise en charge des propriétés par le serveur. Un résultat vide n'est pas une preuve de l'absence de l'objet : utilisez Exists seul.
- Le texte peut contenir du balisage du serveur. N'analysez pas les propriétés numériques par position de ligne ; utilisez GetTooltipRec pour cela.

<a name="uo-gettooltip-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-gettooltip-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetTooltip("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettooltip-1-propriétés-dun-objet-dans-un-sac-à-dos---script-direct"></a>
#### 1. Propriétés d'un objet dans un sac à dos - script direct

**Paramètres et déroulement de l’exécution :**

- FindType : or 0x0EED, n'importe quel hue=-1, contenu direct backpack. ObjID=élément - trouvé serial.
- Le résultat du getter est le texte, pas la quantité d'or. Pour la quantité, utilisez FindCount(article).

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetTooltip(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettooltip-2-gérer-aucune-réponse---fonction-de-script"></a>
#### 2. Gérer aucune réponse - Fonction de script

**Paramètres et déroulement de l’exécution :**

- ObjID=lasttarget doit pointer vers l'objet souhaité.
- Une chaîne vide est traitée séparément ; Il n’est pas nécessaire de répéter automatiquement la demande dans une boucle sans fin.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.GetTooltip("lasttarget");
    if (Truth(text == ""))
    {
        UO.Print("No properties received");
    }
    else
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettooltip-3-enregistrer-le-texte-jusquà-la-prochaine-action---classe-de-script"></a>
#### 3. Enregistrer le texte jusqu'à la prochaine action - classe de script

**Paramètres et déroulement de l’exécution :**

- id et save sont des variables distinctes : le ID unique de l'objet et un instantané de son texte.
- enregistré ne changera pas automatiquement si les propriétés sur le serveur changent ultérieurement.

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
        var id = UO.GetSerial("lasttarget");
        var saved = UO.GetTooltip(id);
        UO.Print("Object: 0x" + Hex(id));
        UO.Print(saved);
        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

---

<a name="uo-gettooltiprec"></a>
## UO.GetTooltipRec

[Українська](UO-Topic-items#uo-gettooltiprec) · [Русский](RU-UO-Topic-items#uo-gettooltiprec) · [English](EN-UO-Topic-items#uo-gettooltiprec) · [Deutsch](DE-UO-Topic-items#uo-gettooltiprec) · [Français](FR-UO-Topic-items#uo-gettooltiprec) · [Italiano](IT-UO-Topic-items#uo-gettooltiprec) · [Español](ES-UO-Topic-items#uo-gettooltiprec) · [繁體中文](ZH-TW-UO-Topic-items#uo-gettooltiprec) · [日本語](JA-UO-Topic-items#uo-gettooltiprec) · [한국어](KO-UO-Topic-items#uo-gettooltiprec)

<a name="uo-gettooltiprec-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetTooltipRec(object? arg0);
```

Lit les propriétés structurées : cliloc ID et les paramètres de chaque entrée OPL.

<a name="uo-gettooltiprec-paramètres"></a>
### Paramètres

- `ObjID` — Objet serial/ID requis, pas type et pas cliloc. Accepte int, chaîne décimale/hexadécimale, self, backpack, lasttarget, finditem ou nom AddObject. 0 signifie aucun objet.

<a name="uo-gettooltiprec-valeur-de-retour"></a>
### Valeur de retour

Array<Array> est un instantané unique de lignes de propriétés. Chaque ligne est égale à [clilocID:int, settings:Array<string>]. rows[i][0] est le numéro du message localisé, rows[i][1] est un tableau de paramètres. ArrayLength(lignes) — nombre de propriétés ; ArrayLength(paramètres) — le nombre de paramètres pour une propriété. Un tableau vide si ObjID=0 ou aucun enregistrement reçu. Ceci n'est pas une liste d'éléments ID ou un texte terminé.

<a name="uo-gettooltiprec-comportement"></a>
### Comportement

- L'entrée du cache est renvoyée immédiatement. Si OPL est manquant, les propriétés sont interrogées avec une attente pouvant aller jusqu'à 120 ms ; l'annulation de la procédure interrompt l'attente. Le OPL vide connu ne provoque pas d'anticipation.
- Les onglets de service initiaux sont ignorés comme dans ClilocLoader. Les paramètres internes vides enregistrent les positions ; #Le numéro est enregistré sous forme de chaîne pour une localisation ultérieure. Les paramètres inconnus produisent un tableau vide.
- La modification du tableau renvoyé ne modifie pas le cache du client. Pour le texte, utilisez GetTooltip/GetCliloc ; pour traduire une ligne - GetClilocByID(clilocID, paramètres).

<a name="uo-gettooltiprec-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-gettooltiprec-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetTooltipRec("lasttarget");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettooltiprec-1-afficher-tous-les-numéros-de-propriété---script-direct"></a>
#### 1. Afficher tous les numéros de propriété - script direct

**Paramètres et déroulement de l’exécution :**

- ObjID=lasttarget — objet. les lignes contiennent des propriétés, i est l'index de 0. row[0] est cliloc, pas serial.
- La boucle échoue sur un tableau vide. Chaque enregistrement est traité une fois.

```csharp
var rows = UO.GetTooltipRec("lasttarget");
var i = 0;
while (Truth(i < ArrayLength(rows)))
{
    var row = rows[i];
    UO.Print("Cliloc: " + Convert.ToString(row[0]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettooltiprec-2-traduire-chaque-enregistrement-avec-ses-paramètres---fonction-script"></a>
#### 2. Traduire chaque enregistrement avec ses paramètres - fonction script

**Paramètres et déroulement de l’exécution :**

- GetClilocByID reçoit clilocID=row[0] et un tableau de substitution=row[1].
- Les paramètres sont conservés dans l'ordre. Ne transmettez pas la ligne entière au lieu d’un tableau de paramètres.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var rows = UO.GetTooltipRec("lasttarget");
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        var text = UO.GetClilocByID(row[0], row[1]);
        UO.Print(text);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettooltiprec-3-récupère-le-paramètre-numérique-dune-propriété-connue---classe-de-script"></a>
#### 3. Récupère le paramètre numérique d'une propriété connue - classe de script

**Paramètres et déroulement de l’exécution :**

- recherché - exemple de propriété ID ; remplacez-le par le cliloc souhaité. args[0] est le premier paramètre, initialement string.
- Le nombre de paramètres et le format des nombres sont vérifiés avant Val. Le paramètre peut être du texte ou un lien #cliloc.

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
        var rows = UO.GetTooltipRec("lasttarget");
        var wanted = 1060401;
        var i = 0;
        while (Truth(i < ArrayLength(rows)))
        {
            var row = rows[i];
            var args = row[1];
            if (Truth(row[0] == wanted) && Truth(ArrayLength(args) > 0))
            {
                if (Truth(IsNumeric(args[0])))
                {
                    UO.Print("Value: " + Convert.ToString(Val(args[0])));
                }
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```

---

<a name="uo-gettype"></a>
## UO.GetType

[Українська](UO-Topic-items#uo-gettype) · [Русский](RU-UO-Topic-items#uo-gettype) · [English](EN-UO-Topic-items#uo-gettype) · [Deutsch](DE-UO-Topic-items#uo-gettype) · [Français](FR-UO-Topic-items#uo-gettype) · [Italiano](IT-UO-Topic-items#uo-gettype) · [Español](ES-UO-Topic-items#uo-gettype) · [繁體中文](ZH-TW-UO-Topic-items#uo-gettype) · [日本語](JA-UO-Topic-items#uo-gettype) · [한국어](KO-UO-Topic-items#uo-gettype)

<a name="uo-gettype-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetType(object? arg0);
```

Lit le numérique graphic d'un élément ou body d'un caractère.

<a name="uo-gettype-paramètres"></a>
### Paramètres

<a name="uo-gettype-valeur-de-retour"></a>
### Valeur de retour

int - graphic/type d'un objet ou body d'un personnage, par exemple 0x0EED (3821) pour l'or. La valeur 0 est renvoyée si l'objet n'est pas trouvé. GetType ne renvoie pas serial ni le texte "0x..." ; la forme de chaîne est donnée par GetGraphic.

<a name="uo-gettype-comportement"></a>
### Comportement

- La commande lit les données locales du client. Il n'envoie pas de cible et ne modifie pas l'objet sur le serveur.
- Le nombre 0 peut être une valeur de données valide. Vérifiez l'absence d'un objet par Exists(serial), et pas seulement par la valeur de sa propriété.

<a name="uo-gettype-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-gettype-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetType("lastobject");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettype-1-comparez-le-type-numérique-avec-une-constante---script-direct"></a>
#### 1. Comparez le type numérique avec une constante - script direct

**Paramètres et déroulement de l’exécution :**

- ObjID="lastobject" - alias d'un objet spécifique.
- 0x0EED est le nombre de graphic ; La comparaison ne recherche pas d'objet avec un tel serial.

```csharp
var graphic = UO.GetType("lastobject");
if (Truth(graphic == 0x0EED))
{
    UO.Print("Gold graphic");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettype-2-obtenez-le-type-de-votre-propre-sac-à-dos---fonction-de-script"></a>
#### 2. Obtenez le type de votre propre sac à dos - fonction de script

**Paramètres et déroulement de l’exécution :**

- ObjID="backpack" - sac à dos actuel.
- Convert.ToString formate le nombre renvoyé pour la sortie.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var graphic = UO.GetType("backpack");
    UO.Print("Backpack type: " + Convert.ToString(graphic));
    return null;
}
```

<a name="uo-gettype-3-vérifier-lexistence-dun-objet-avant-de-lire-le-type---classe-de-script"></a>
#### 3. Vérifier l'existence d'un objet avant de lire le type - classe de script

**Paramètres et déroulement de l’exécution :**

- La chaîne vide FindType est vérifiée avant Exists.
- Exists renvoie le booléen 1/0 ; GetType renvoie le nombre graphic.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.Exists(item)))
            {
                UO.Print("Type: " + Convert.ToString(UO.GetType(item)));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-grab"></a>
## UO.Grab

[Українська](UO-Topic-items#uo-grab) · [Русский](RU-UO-Topic-items#uo-grab) · [English](EN-UO-Topic-items#uo-grab) · [Deutsch](DE-UO-Topic-items#uo-grab) · [Français](FR-UO-Topic-items#uo-grab) · [Italiano](IT-UO-Topic-items#uo-grab) · [Español](ES-UO-Topic-items#uo-grab) · [繁體中文](ZH-TW-UO-Topic-items#uo-grab) · [日本語](JA-UO-Topic-items#uo-grab) · [한국어](KO-UO-Topic-items#uo-grab)

<a name="uo-grab-signatures-c"></a>
### Signatures C#

```csharp
int UO.Grab();
int UO.Grab(object? arg0);
int UO.Grab(object? arg0, object? arg1);
int UO.Grab(object? arg0, object? arg1, object? arg2);
int UO.Grab(object? arg0, object? arg1, object? arg2, object? arg3);
```

Transfère un élément vers le conteneur spécifié/récepteur ou ouvre la sélection d'éléments.

<a name="uo-grab-paramètres"></a>
### Paramètres

- `id` — Numéro de série/alias de l'article. Sans arguments, la sélection interactive commence ; avec un argument exactement 1 l'unité de cet élément est prise.
- `item` — Numéro de série/alias de l'article. Sans arguments, la sélection interactive commence ; avec un argument exactement 1 l'unité de cet élément est prise.
- `ObjID` — Numéro de série/alias de l'article. Sans arguments, la sélection interactive commence ; avec un argument exactement 1 l'unité de cet élément est prise.
- `amount` - Dans les formulaires 2..4 - quantité comme premier argument, puis article. 0 désigne la pile entière selon les règles MoveItem ; ne modifiez pas l'ordre avec le formulaire Grab(item).
- `Count` - Dans les formulaires 2..4 - quantité comme premier argument, puis article. 0 désigne la pile entière selon les règles MoveItem ; ne modifiez pas l'ordre avec le formulaire Grab(item).
- `container` - Formulaires 3/4 uniquement : Affectation explicite. Sans cela - état.ReceivingContainer, si >0, sinon backpack. Les lignes self/my/backpack dans la destination signifient sac à dos ; ground - masse.
- `timeout` - 4 formulaire uniquement, millisecondes. Envoyé à CompactMoveItem en attente de confirmation ; les coordonnées ground sont tirées de self, conteneur - 0xFFFF/0xFFFF/0.

<a name="uo-grab-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 — sélection interactive acceptée, ou transfert accepté/confirmé selon la forme sélectionnée ; 0 - échec/aucun élément approprié. Un résultat sans argument ne signifie pas que l'élément a déjà été transféré.

<a name="uo-grab-comportement"></a>
### Comportement

- CompactGrab conserve la forme historique Grab(item)=1 unité. Les formulaires sans délai d'attente utilisent CompactMoveItem sans forcer une attente de confirmation ; le formulaire avec timeout précise UO.Wait=true.
- La série 0 donne immédiatement 0. Les objets non résolus/inappropriés sont vérifiés davantage par MoveItem. Les règles du serveur, la quantité de pile et le conteneur actuel affectent le résultat. Trois/quatre arguments ne sont pas des coordonnées de dépôt.
- montant<=0 demande la pile entière. Dans un formulaire avec timeout, une pause négative devient 0, mais au moins une vérification locale est effectuée ; entre les chèques UO.Wait(10). Le transfert partiel est confirmé par une diminution de la quantité initiale, le transfert complet est confirmé par l'affectation et pour ground X/Y/Z. Il s'agit d'une observation de l'état du monde, pas d'une nouvelle réponse protocolaire à la demande ID ; un état déjà adapté peut donner 1 immédiatement. Le délai d'attente donne 0 même si la demande a déjà été envoyée.

<a name="uo-grab-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-grab-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Grab();
UO.Print("Grab: " + Convert.ToString(result));
```

<a name="uo-grab-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Transfère un élément vers le conteneur spécifié/récepteur ou ouvre la sélection d'éléments.

```csharp
var accepted = UO.Grab();
UO.Print(accepted);
```

<a name="uo-grab-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- CompactGrab conserve la forme historique Grab(item)=1 unité. Les formulaires sans délai d'attente utilisent CompactMoveItem sans forcer une attente de confirmation ; le formulaire avec timeout précise UO.Wait=true.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lastobject")))
    {
        UO.Print(UO.Grab("lastobject"));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-grab-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La série 0 donne immédiatement 0. Les objets non résolus/inappropriés sont vérifiés davantage par MoveItem. Les règles du serveur, la quantité de pile et le conteneur actuel affectent le résultat. Trois/quatre arguments ne sont pas des coordonnées de dépôt.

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
        if (Truth(UO.Exists("lastobject")))
        {
            UO.Print(UO.Grab(0, "lastobject", "backpack", 2000));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ismovable"></a>
## UO.IsMovable

[Українська](UO-Topic-items#uo-ismovable) · [Русский](RU-UO-Topic-items#uo-ismovable) · [English](EN-UO-Topic-items#uo-ismovable) · [Deutsch](DE-UO-Topic-items#uo-ismovable) · [Français](FR-UO-Topic-items#uo-ismovable) · [Italiano](IT-UO-Topic-items#uo-ismovable) · [Español](ES-UO-Topic-items#uo-ismovable) · [繁體中文](ZH-TW-UO-Topic-items#uo-ismovable) · [日本語](JA-UO-Topic-items#uo-ismovable) · [한국어](KO-UO-Topic-items#uo-ismovable)

<a name="uo-ismovable-signatures-c"></a>
### Signatures C#

```csharp
int UO.IsMovable(object? arg0);
```

Vérifie les signes locaux de portabilité d'un élément connu à l'aide des règles de sélection Classic UO.

<a name="uo-ismovable-paramètres"></a>
### Paramètres

- `ObjID` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible.

<a name="uo-ismovable-valeur-de-retour"></a>
### Valeur de retour

int 1 - l'article n'est pas retiré, ni multi, et n'est pas bloqué par la règle locale de poids/mobile pour les objets au sol. int 0 - mobile, multi, objet inconnu/supprimé ou objet bloqué au sol. 1 ne garantit pas un Drag/MoveItem réussi : la plage, l'accès, l'état du curseur et la décision finale du serveur sont vérifiés séparément.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-ismovable-comportement"></a>
### Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.
- Au sol, un élément est considéré comme verrouillé lorsque le poids de sa saisie de données de tuile est supérieur à 90 et que le drapeau du serveur mobile est manquant. Les poids 90 et inférieurs ne nécessitent pas ce drapeau.
- A l’intérieur d’un conteneur, la règle du blocage d’un objet au sol ne s’applique pas. Le poids des données de tuile ici est un attribut de service, pas GetQuantity ni le poids actuel du caractère.
- D'autres documents client peuvent avoir des descriptions de poids différentes. Ceci décrit la règle réelle GameActions.PickUp de ce client.

<a name="uo-ismovable-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-ismovable-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsMovable(UO.GetSerial("lastobject"));
UO.Print("IsMovable: " + Convert.ToString(result));
```

<a name="uo-ismovable-1-vérifiez-le-dernier-élément-sans-bouger---script-direct"></a>
#### 1. Vérifiez le dernier élément sans bouger - script direct

**Paramètres et déroulement de l’exécution :**

- item — serial du dernier élément utilisé. Le nombre de biens meubles n'est pas leur quantité.
- L'exemple ne récupère rien et n'envoie rien au serveur.

```csharp
var item = UO.GetSerial("lastobject");
var movable = UO.IsMovable(item);
UO.Print("Locally movable 1/0: " + Convert.ToString(movable));
```

<a name="uo-ismovable-2-estimez-séparément-le-signe-et-la-distance---fonction-de-script"></a>
#### 2. Estimez séparément le signe et la distance - fonction de script

**Paramètres et déroulement de l’exécution :**

- Pour un objet au sol, GetDistance indique la portée connue du client.
- Même avec moving=1, l'élément peut être trop éloigné. Un résultat positif n'indique pas l'autorisation du serveur de transférer.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)))
    {
        var movable = UO.IsMovable(item);
        var distance = UO.GetDistance(item);
        UO.Print("Movable: " + Convert.ToString(movable));
        UO.Print("Distance: " + Convert.ToString(distance));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ismovable-3-vérifiez-toute-la-pile-trouvée---classe-de-script"></a>
#### 3. Vérifiez toute la pile trouvée - classe de script

**Paramètres et déroulement de l’exécution :**

- FindType sélectionne un or serial de n'importe quelle couleur dans le sac à dos.
- IsMovable vérifie l'intégralité de l'élément. GetQuantity lit le nombre d'unités séparément ; le résultat IsMovable ne remplace pas ce compteur.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.IsMovable(item)))
            {
                var units = UO.GetQuantity(item);
                UO.Print("Selected stack units: " + Convert.ToString(units));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isobjectexists"></a>
## UO.IsObjectExists

[Українська](UO-Topic-items#uo-isobjectexists) · [Русский](RU-UO-Topic-items#uo-isobjectexists) · [English](EN-UO-Topic-items#uo-isobjectexists) · [Deutsch](DE-UO-Topic-items#uo-isobjectexists) · [Français](FR-UO-Topic-items#uo-isobjectexists) · [Italiano](IT-UO-Topic-items#uo-isobjectexists) · [Español](ES-UO-Topic-items#uo-isobjectexists) · [繁體中文](ZH-TW-UO-Topic-items#uo-isobjectexists) · [日本語](JA-UO-Topic-items#uo-isobjectexists) · [한국어](KO-UO-Topic-items#uo-isobjectexists)

<a name="uo-isobjectexists-signatures-c"></a>
### Signatures C#

```csharp
int UO.IsObjectExists(object? arg0);
```

Vérifie la présence d'un objet non supprimé dans le monde local du client.

<a name="uo-isobjectexists-paramètres"></a>
### Paramètres

- `id` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible.
- `ObjID` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible.

<a name="uo-isobjectexists-valeur-de-retour"></a>
### Valeur de retour

int 1 - serial se résout désormais en élément chargé ou mobile. int 0 - l'objet est inconnu du client, supprimé ou l'alias n'est pas défini. Il ne s'agit pas d'une réponse du serveur sur l'existence d'un objet : un élément en dehors de la zone visible peut exister sur le serveur et donner ici 0.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-isobjectexists-comportement"></a>
### Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.

<a name="uo-isobjectexists-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-isobjectexists-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsObjectExists("backpack");
UO.Print("IsObjectExists: " + Convert.ToString(result));
```

<a name="uo-isobjectexists-1-vérifiez-si-le-sac-à-dos-est-disponible---script-direct"></a>
#### 1. Vérifiez si le sac à dos est disponible - script direct

**Paramètres et déroulement de l’exécution :**

- L'argument backpack est un alias serial du sac à dos de votre propre personnage.
- 1 ne signifie pas que le contenu du sac à dos a déjà été entièrement reçu ou qu'il a été ouvert.

```csharp
var present = UO.IsObjectExists("backpack");
if (Truth(present))
{
    UO.Print("Backpack is loaded");
}
else
{
    UO.Print("Backpack is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isobjectexists-2-revérifiez-lenregistrement-serial---fonction-de-script"></a>
#### 2. Revérifiez l'enregistrement serial - fonction de script

**Paramètres et déroulement de l’exécution :**

- target stocke le serial spécifique. La nouvelle valeur lasttarget ne la remplacera pas.
- Après la pause 500 ms, l'objet pourrait avoir disparu de la visibilité, le contrôle est donc effectué à nouveau.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    await Delay(500);
    if (Truth(UO.IsObjectExists(target)))
    {
        UO.Print(UO.GetName(target));
    }
    else
    {
        UO.Print("Saved target is no longer loaded");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isobjectexists-3-distinguer-le-formatage-id-de-la-présence-dobjet---classe-de-script"></a>
#### 3. Distinguer le formatage ID de la présence d'objet - classe de script

**Paramètres et déroulement de l’exécution :**

- GetSerial formate le nombre 1073746484 en 0x40001234 même s'il n'y a pas d'objet.
- Seule la vérification suivante rapporte la présence de ce serial dans le monde local actuel.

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
        var serial = UO.GetSerial("1073746484");
        UO.Print("Serial: " + serial);
        var present = UO.IsObjectExists(serial);
        UO.Print("Present 1/0: " + Convert.ToString(present));
        return null;
    }
}
```

---

<a name="uo-lastobject"></a>
## UO.LastObject

[Українська](UO-Topic-items#uo-lastobject) · [Русский](RU-UO-Topic-items#uo-lastobject) · [English](EN-UO-Topic-items#uo-lastobject) · [Deutsch](DE-UO-Topic-items#uo-lastobject) · [Français](FR-UO-Topic-items#uo-lastobject) · [Italiano](IT-UO-Topic-items#uo-lastobject) · [Español](ES-UO-Topic-items#uo-lastobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-lastobject) · [日本語](JA-UO-Topic-items#uo-lastobject) · [한국어](KO-UO-Topic-items#uo-lastobject)

<a name="uo-lastobject-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.LastObject();
```

Lit serial du dernier objet utilisé.

<a name="uo-lastobject-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-lastobject-valeur-de-retour"></a>
### Valeur de retour

int — enregistré serial ; 0 signifie que serial n'est pas installé. Ce n'est pas bool ni graphic/type ; un ID différent de zéro peut ne plus exister dans le monde.

<a name="uo-lastobject-comportement"></a>
### Comportement

- Source du champ : _world.LastObject. La commande ne sélectionne, n’utilise ou n’attaque pas l’objet.
- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

<a name="uo-lastobject-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-lastobject-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.LastObject();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-lastobject-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit serial du dernier objet utilisé.

```csharp
var id = UO.LastObject();
UO.Print(Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-lastobject-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Source du champ : _world.LastObject. La commande ne sélectionne, n’utilise ou n’attaque pas l’objet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.LastObject();
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print(UO.GetName(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lastobject-3-fonction-dassistance-complète---classe-de-script"></a>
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
        var before = UO.LastObject();
        UO.Wait(500);
        var after = UO.LastObject();
        UO.Print(before = after);
        return null;
    }
}
```

---

<a name="uo-makefakeitem"></a>
## UO.MakeFakeItem

[Українська](UO-Topic-items#uo-makefakeitem) · [Русский](RU-UO-Topic-items#uo-makefakeitem) · [English](EN-UO-Topic-items#uo-makefakeitem) · [Deutsch](DE-UO-Topic-items#uo-makefakeitem) · [Français](FR-UO-Topic-items#uo-makefakeitem) · [Italiano](IT-UO-Topic-items#uo-makefakeitem) · [Español](ES-UO-Topic-items#uo-makefakeitem) · [繁體中文](ZH-TW-UO-Topic-items#uo-makefakeitem) · [日本語](JA-UO-Topic-items#uo-makefakeitem) · [한국어](KO-UO-Topic-items#uo-makefakeitem)

<a name="uo-makefakeitem-signatures-c"></a>
### Signatures C#

```csharp
void UO.MakeFakeItem(object? arg0);
void UO.MakeFakeItem(object? arg0, object? arg1);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Crée ou modifie uniquement un élément client local.

<a name="uo-makefakeitem-paramètres"></a>
### Paramètres

- `type` - Obligatoire graphic 1..65535 ; sans nom type à ResolveType : cette branche héritée utilise Arg/int.
- `serial` - Élément serial facultatif. 0 (par défaut) alloue un ID libre à partir de la plage locale autour de 0x7FFEFFFF ; un élément explicite serial peut correspondre à un élément déjà chargé et changer son modèle local.
- `count` - Quantité facultative, par défaut 1. Le non positif devient 1 ; maximum 65535.
- `color` - Facultatif hue, par défaut 0 ; limité à 0..65535.
- `x` — Coordonnées mondiales facultatives, par défaut self ; les négatifs utilisent self, puis se limitent à 0..65535. Z est toujours le joueur actuel.Z.
- `y` — Coordonnées mondiales facultatives, par défaut self ; les négatifs utilisent self, puis se limitent à 0..65535. Z est toujours le joueur actuel.Z.

<a name="uo-makefakeitem-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-makefakeitem-comportement"></a>
### Comportement

- CreateFakeItem nécessite un joueur et un graphic/élément serial valide. GetOrCreateItem renvoie le modèle local ; s'il se trouve dans un conteneur, supprime la connexion. Attribue ground conteneur 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false et IsMulti=false.
- La commande Legacy ignore le serial renvoyé. Lorsque 0 affiche un message d'erreur. Le serveur ne crée pas l'objet : l'action ne fournit pas d'objet réel, de butin ou de droits de transfert. Par exemple, laissez serial=0.

<a name="uo-makefakeitem-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-makefakeitem-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.MakeFakeItem");
UO.MakeFakeItem(0x0E21);
```

<a name="uo-makefakeitem-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Crée ou modifie uniquement un élément client local.

```csharp
UO.MakeFakeItem(0x0E21);
```

<a name="uo-makefakeitem-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- CreateFakeItem nécessite un joueur et un graphic/élément serial valide. GetOrCreateItem renvoie le modèle local ; s'il se trouve dans un conteneur, supprime la connexion. Attribue ground conteneur 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false et IsMulti=false.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MakeFakeItem(0x0E21, 0, 5, 0);
    return null;
}
```

<a name="uo-makefakeitem-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La commande Legacy ignore le serial renvoyé. Lorsque 0 affiche un message d'erreur. Le serveur ne crée pas l'objet : l'action ne fournit pas d'objet réel, de butin ou de droits de transfert. Par exemple, laissez serial=0.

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
        UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY());
        return null;
    }
}
```

---

<a name="uo-massmove"></a>
## UO.MassMove

[Українська](UO-Topic-items#uo-massmove) · [Русский](RU-UO-Topic-items#uo-massmove) · [English](EN-UO-Topic-items#uo-massmove) · [Deutsch](DE-UO-Topic-items#uo-massmove) · [Français](FR-UO-Topic-items#uo-massmove) · [Italiano](IT-UO-Topic-items#uo-massmove) · [Español](ES-UO-Topic-items#uo-massmove) · [繁體中文](ZH-TW-UO-Topic-items#uo-massmove) · [日本語](JA-UO-Topic-items#uo-massmove) · [한국어](KO-UO-Topic-items#uo-massmove)

<a name="uo-massmove-signatures-c"></a>
### Signatures C#

```csharp
void UO.MassMove();
void UO.MassMove(object? arg0);
void UO.MassMove(object? arg0, object? arg1);
void UO.MassMove(object? arg0, object? arg1, object? arg2);
void UO.MassMove(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MassMove(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Permet un transfert de masse unique d'éléments du type sélectionné. Après avoir activé MassMove, faites glisser un élément approprié avec la souris : le conteneur source en est déterminé. D'autres éléments de ce type provenant de la même source suivent automatiquement. Le troisième paramètre est TYPE/Graphic, pas le ID de l'élément. Tous les formulaires incluent l'attente du premier transfert manuel ; la destination explicite précise où il ira.

<a name="uo-massmove-paramètres"></a>
### Paramètres

- `delay` — Le premier paramètre est le délai entre les demandes de transfert en millisecondes, un entier compris entre 0 et 2147483647. 350 signifie 0,35 secondes. Avec 0, pas plus d'un prochain report n'est envoyé par image de jeu. Aucun délai n'est ajouté à GrabDelay. Une valeur négative désactive le mode et efface la file d'attente ; pour l'extinction, une notation claire UO.MassMove() est préférable.
- `quantity` - Le deuxième paramètre est la limite TOTALE des éléments individuels (éléments), y compris le premier transfert manuel. Une pile/pile est considérée comme un article, quelle que soit la quantité à l'intérieur. 50 signifie jusqu'à 50 piles entières ou 50 éléments uniques. La pile n'est PAS divisée à cette limite. 0 ou aucun paramètre - tous les éléments appropriés. Les valeurs négatives ne sont pas autorisées.
- `type` - Le troisième paramètre est le code du type d'élément (Graphique/Type), l'entier 0..65535, par exemple 0x0EED ou la chaîne "0x0EED" pour l'or. Ce n'est PAS serial/ID et PAS le nom AddObject. 0 ou absence détermine le type par le premier transfert manuel. Avec un type explicite, faire glisser un autre type n'active pas la file d'attente ; Le mode continue d'attendre un élément approprié.
- `destination` — Le quatrième paramètre est le but. La série du coffre (numéro/chaîne hexadécimale) ou le nom stocké AddObject sélectionne le conteneur ; X/Y est une place à l'intérieur de sa fenêtre. backpack, self et my sélectionnent le sac à dos du personnage actuel, également avec les coordonnées à l'intérieur du sac à dos. ground ou 0 sélectionne le terrain : X/Y/Z - position absolue sur la carte, les trois paramètres sont requis. lastcontainer — dernier conteneur ouvert ; lastobject, lasttarget, lastcorpse, finditem, laststatus sont valides s'ils pointent vers un conteneur disponible. receiving et catchbag sélectionnent le conteneur SetCatchBag installé, et s'il n'est pas installé, le sac à dos. self/my signifie ici le sac à dos, bien que GetX(self) indique la position du personnage. Les noms sont comparés sans tenir compte de la casse ; un nom inconnu ou pas encore défini donne une erreur plutôt que de laisser tomber l'objet au sol. Sans destination, la localisation est mémorisée dès la première remise à zéro manuelle : vous pouvez déposer l'échantillon soit à l'intérieur du conteneur, soit au sol. Pour la terre, le monde X/Y/Z de la première réinitialisation est mémorisé.
- `x` — Cinquième paramètre. Pour un conteneur, les coordonnées à l'intérieur du conteneur ; -1 ou 65535 signifie placement automatique. Pour les terres, les coordonnées absolues de la carte, de 0 à 65535. Pour un formulaire sans X/Y/Z, -1 est utilisé dans un conteneur explicite.
- `y` — Sixième paramètre. Pour un conteneur - les coordonnées à l'intérieur du conteneur, -1/65535 pour le placement automatique ; pour le sol - la coordonnée absolue de la carte 0..65535. Pour un formulaire sans coordonnées dans un conteneur explicite, utilisez -1.
- `z` — Le septième paramètre est la hauteur de destination, entier -128..127. Le conteneur contient généralement 0 ; au sol indiquent la hauteur réelle. Dans la forme courte, la hauteur et X/Y sont issus du transfert manuel.

<a name="uo-massmove-valeur-de-retour"></a>
### Valeur de retour

void : aucune valeur. Activer MassMove signifie activer l'attente de transfert manuel. La ligne Total indique le nombre d'éléments individuels pour lesquels des demandes ont été envoyées, y compris le premier. Une pile est considérée comme un élément ; le résultat ne confirme pas l'acceptation de chaque demande par le serveur.

<a name="uo-massmove-comportement"></a>
### Comportement

- Les formulaires avec les arguments 0, 1, 2, 3, 4 et 7 sont enregistrés. X/Y/Z sont spécifiés uniquement ensemble. Les formulaires avec les arguments 5, 6 ou 8 ne sont pas pris en charge. Commande : délai, quantité, type, destination, x, y, z.
- Activez le mode de capture de la souris AVANT. Le premier transfert manuel est considéré comme un élément : la pile de 1000 est entièrement transférée et ne consomme qu'un seul espace de la limite 50. Le mode activé prend des piles complètes sans boîte de dialogue fractionnée. Si une partie de la pile a été prélevée avant inclusion, le transfert est refusé : remettez la partie et recommencez.
- Une activation fait référence à un transfert manuel. Après avoir sélectionné un échantillon, le mode de sélection est désactivé ; la file d'attente restante est traitée automatiquement. Un appel normal à MoveItem depuis un autre script ne compte pas comme une sélection manuelle d'échantillons.
- Le type Graphique est comparé. La couleur n'est pas filtrée dans cette commande. Seul le contenu direct du conteneur source est traité ; Les sacs fermés ne s'ouvrent pas. Les nouveaux éléments qui apparaissent après la création de la file d'attente n'y sont pas ajoutés. Si l'échantillon reposait au sol, les objets chargés du même type dans le rayon de capture sont pris en compte.
- La quantité est la limite supérieure des demandes. La commande ne réessaye pas automatiquement les transferts rejetés par le serveur. Si le serveur tombe en panne, la destination n'est pas disponible, le personnage meurt ou s'il est impossible de prendre l'élément suivant, l'opération est terminée. Lorsque le curseur est occupé, la file d'attente attend jusqu'à 5 secondes pour se libérer.
- UO.MassMove() désactive le mode et annule la file d'attente restante. UO.TerminateAll() et quitter le personnage l'annule également. Une demande déjà envoyée n'est pas annulée par annulation. La file d'attente est exécutée par le client après le retour de la commande ; la ligne suivante du script ne signifie pas que le serveur a déjà terminé le transfert.
- Pour migrer complètement différents types de contenu, utilisez EmptyContainer. Pour transporter un objet spécifique - MoveItem. Les huit arguments source, type, couleur, destination, x, y, z, délai font référence à MoveItems, et non à MassMove.
- Appeler correctement et à plusieurs reprises la même commande, alors que le mode attend toujours le premier glissement de la souris, désactive l'attente : Désactiver MassMove/MassPriceMove apparaît directement dans la fenêtre de jeu. L'appel suivant réactive le mode. Après le premier transfert, utilisez le formulaire sans argument pour arrêter la file d'attente restante. Les demandes déjà envoyées ne sont pas annulées.

<a name="uo-massmove-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-massmove-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.MassMove");
UO.MassMove(350, 0);
```

<a name="uo-massmove-1-activer-le-transfert-de-la-souris-sans-limiter-le-nombre---script-direct"></a>
#### 1. Activer le transfert de la souris sans limiter le nombre - script direct

**Paramètres et déroulement de l’exécution :**

- delay=350 : Les requêtes suivantes sont séparées d'au moins 350 ms. quantité=0 : Il n'y a pas de limite supérieure d'utilisateurs.
- type, destination et X/Y/Z ne sont pas transmis. Après avoir activé MassMove, faites glisser l'échantillon du sac vers le coffre : le type et la source en sont extraits, la destination est celle du lieu de dépôt.
- Si l'échantillon est de l'or, les piles d'or chargées du même conteneur d'origine sont déplacées. Les objets d'autres types restent. Print explique uniquement l'action manuelle ultérieure.

```csharp
UO.MassMove(350, 0);
UO.Print("Drag one sample item to the destination container");
```

<a name="uo-massmove-2-transférer-50-des-piles-entières-depuis-100---fonction-de-script"></a>
#### 2. Transférer 50 des piles entières depuis 100 - fonction de script

**Paramètres et déroulement de l’exécution :**

- le délai définit 350 ms. Le total est transmis au deuxième paramètre de quantité et limite l'opération ENTIÈRE 50 aux éléments individuels.
- Si la source contient des 100 piles du même type, des 50 piles entières seront transférées : la première manuelle et une autre 49. Chaque pile peut contenir un montant différent ; cela n'affecte pas le compteur. S'il s'agit d'éléments uniques, les éléments uniques 50 sont transférés.
- Il n'y a pas d'autres options : la première capture et l'affectation sont sélectionnées par la souris après appel.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var delay = 350;
    var total = 50;
    UO.MassMove(delay, total);
    return null;
}
```

<a name="uo-massmove-3-sélectionnez-le-type-dor-et-configurez-le-coffre-à-lavance---classe-de-scénario"></a>
#### 3. Sélectionnez le type d'or et configurez le coffre à l'avance - classe de scénario

**Paramètres et déroulement de l’exécution :**

- goldType - TYPE or, pas ID une pile séparée. AddObject sauvegarde serial du coffre dans le coffre ; remplacez 0x40005678 par votre ID.
- delay=350 ms, quantité=50 articles individuels, type=0x0EED, destination=coffre. La limite inclut la première pile et pas plus de 49 ; le tout.
- x=-1 et y=-1 définissent le placement automatique dans la poitrine, z=0. Ce sont tous les sept paramètres.
- La file d'attente commencera après avoir fait glisser manuellement l'or. Son sac d'origine deviendra la source. Un coffre explicite remplace l'emplacement de réinitialisation de la souris ; un élément d'un autre type ne démarre pas la file d'attente.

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
        var goldType = "0x0EED";
        UO.AddObject("chest", "0x40005678");
        UO.MassMove(350, 50, goldType, "chest", -1, -1, 0);
        UO.Print("Now drag one gold stack from the source bag");
        return null;
    }
}
```

<a name="uo-massmove-4-sélectionnez-un-échantillon-avec-la-souris-mais-définissez-le-terrain-à-lavance---script-direct"></a>
#### 4. Sélectionnez un échantillon avec la souris, mais définissez le terrain à l'avance - script direct

**Paramètres et déroulement de l’exécution :**

- delay=350 ms, quantité=0 — tous les éléments appropriés. type=0 prend le type du futur transfert manuel.
- destination=0 signifie terre, donc le triple complet x, y, z est donné. GetX/GetY/GetZ renvoie ici la position actuelle du personnage.
- Après avoir appelé, récupérez et déposez l'échantillon avec la souris. La commande l'enverra ainsi que les autres éléments correspondants aux coordonnées spécifiées, même si la souris était sur le conteneur. Le serveur vérifie la disponibilité du terrain.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
UO.MassMove(350, 0, 0, 0, x, y, z);
```

<a name="uo-massmove-5-déplacez-jusquà-dix-objets-dun-type-connu-dans-un-sac-à-dos---fonction-de-script"></a>
#### 5. Déplacez jusqu'à dix objets d'un type connu dans un sac à dos - fonction de script

**Paramètres et déroulement de l’exécution :**

- delay=500 — une demi-seconde ; quantité=10 - dix éléments/piles individuels pour l'ensemble de l'opération.
- type=0x0F7A – type graphique de l'élément. Veuillez indiquer votre type ; le numéro de série du formulaire 0x40001234 n'est pas autorisé ici.
- destination=backpack — le sac à dos du personnage. Les coordonnées ne sont pas transmises, donc x=-1, y=-1, z=0 sont utilisés à l'intérieur.
- La source est sélectionnée en transférant d'abord manuellement un élément approprié. Si la source est déjà un sac à dos, choisissez un autre sac source pour un transport utile.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MassMove(500, 10, "0x0F7A", "backpack");
    UO.Print("Drag one matching item from the source chest");
    return null;
}
```

<a name="uo-massmove-6-sélectionner-une-place-à-lintérieur-dun-coffre-en-fonction-dun-objet-déjà-posé---classe-de-scénario"></a>
#### 6. Sélectionner une place à l'intérieur d'un coffre en fonction d'un objet déjà posé - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Tout d’abord, placez manuellement l’objet à l’emplacement souhaité dans le coffre. Le premier AddObject sélectionne le coffre lui-même et le stocke ID dans le coffre. Le second sélectionne l'élément à l'intérieur et stocke ID dans position_sample.
- GetX/GetY pour un élément à l'intérieur d'un conteneur renvoie ses coordonnées à l'intérieur de ce conteneur. Ils ne dépendent pas de l'endroit où se trouve la fenêtre du coffre sur l'écran.
- delay=350 ms, quantité=50 éléments entiers, type=0 déterminé par le futur transfert manuel depuis la source, destination=chest.
- x et y définissent l'emplacement sélectionné à l'intérieur du coffre, le dernier z=0. L'objet position_sample sert uniquement à lire les coordonnées ; la source et le type à migrer sont déterminés par une migration manuelle ultérieure.
- Pour un sac à dos, remplacez le coffre par backpack ou self. Pour le terrain, utilisez ground et les coordonnées cartographiques telles que UO.GetX(), UO.GetY(), UO.GetZ() sans arguments pour la position actuelle du personnage.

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
        UO.Print("Select the destination chest");
        UO.AddObject("chest");
        UO.Print("Select an item already at the desired position inside that chest");
        UO.AddObject("position_sample");
        var x = UO.GetX("position_sample");
        var y = UO.GetY("position_sample");
        UO.MassMove(350, 50, 0, "chest", x, y, 0);
        UO.Print("Drag one source item to start the transfer");
        return null;
    }
}
```

<a name="uo-massmove-7-du-coffre-au-sol--sélectionnez-un-endroit-avec-la-souris---script-direct"></a>
#### 7. Du coffre au sol : sélectionnez un endroit avec la souris - script direct

**Paramètres et déroulement de l’exécution :**

- delay=350 — au moins 350 ms entre les requêtes suivantes. quantité=50 - jusqu'à 50 articles individuels/piles entières, y compris un échantillon ; ce ne sont pas des unités 50 de la même pile.
- Après avoir activé MassMove, récupérez l'objet dans le coffre ouvert et placez-le au sol avec votre souris. Son type et sa poitrine originale sont déterminés par le motif ; Les destinations mondiales X/Y/Z sont mémorisées à l'emplacement de cette réinitialisation.
- Les objets chargés restants du même type dans ce coffre sont envoyés au même point au sol. Le contenu des sacs emboîtés et autres types n'est pas affecté. Pour tous les éléments correspondants, remplacez 50 par 0.
- MassMove n'a pas de valeur de retour. La procédure se termine une fois le mode activé, la file d'attente continue de fonctionner dans le client. Le message final compte les demandes envoyées, pas les confirmations du serveur. Pour annuler la file d'attente restante, appelez UO.MassMove().

```csharp
UO.MassMove(350, 50);
UO.Print("Drag one item from the chest onto the ground");
```

---

<a name="uo-moveitem"></a>
## UO.MoveItem

[Українська](UO-Topic-items#uo-moveitem) · [Русский](RU-UO-Topic-items#uo-moveitem) · [English](EN-UO-Topic-items#uo-moveitem) · [Deutsch](DE-UO-Topic-items#uo-moveitem) · [Français](FR-UO-Topic-items#uo-moveitem) · [Italiano](IT-UO-Topic-items#uo-moveitem) · [Español](ES-UO-Topic-items#uo-moveitem) · [繁體中文](ZH-TW-UO-Topic-items#uo-moveitem) · [日本語](JA-UO-Topic-items#uo-moveitem) · [한국어](KO-UO-Topic-items#uo-moveitem)

<a name="uo-moveitem-signatures-c"></a>
### Signatures C#

```csharp
int UO.MoveItem(object? arg0);
int UO.MoveItem(object? arg0, object? arg1);
int UO.MoveItem(object? arg0, object? arg1, object? arg2);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

Transporte un objet/une pile spécifique par serial : capturé et déposé dans un conteneur ou sur le sol.

<a name="uo-moveitem-paramètres"></a>
### Paramètres

- `id` — Série d'un élément/caractère spécifique : numéro, chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; vérifiez Exists avant d'agir.
- `item` — Série d'un élément/caractère spécifique : numéro, chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; vérifiez Exists avant d'agir.
- `amount` — Nombre d'unités dans une pile. 0 ou une valeur négative signifie la pile entière ; le positif est limité par la quantité disponible. Ce n'est PAS le nombre de stacks qui limite MassMove. La valeur par défaut est 0.
- `targetContainer` — Numéro de série du conteneur ou nom d'ensemble AddObject ; backpack/self/my choisissez un sac à dos, receiving/catchbag - SetCatchBag, et sans lui un sac à dos. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sont valides lorsqu'ils sont résolus dans le bon conteneur. ground ou 0 sélectionne explicitement le terrain ; -1—le même sélecteur de sac à dos. Un nom inconnu ou non spécifié provoque une erreur avant que l'élément ne soit capturé. Sans argument de destination, le sac à dos est utilisé.
- `container` — Numéro de série du conteneur ou nom d'ensemble AddObject ; backpack/self/my choisissez un sac à dos, receiving/catchbag - SetCatchBag, et sans lui un sac à dos. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sont valides lorsqu'ils sont résolus dans le bon conteneur. ground ou 0 sélectionne explicitement le terrain ; -1—le même sélecteur de sac à dos. Un nom inconnu ou non spécifié provoque une erreur avant que l'élément ne soit capturé. Sans argument de destination, le sac à dos est utilisé.
- `x` — Avec un conteneur — X dans le gump, par défaut 65535 (automatique). Au sol - monde X, caractère par défaut X.
- `y` — Y dans le gump ou le monde Y ; la valeur par défaut est 65535 pour le conteneur ou le caractère Y pour le terrain.
- `z` — Hauteur, par défaut 0 dans un conteneur ou Z d'un personnage au sol.
- `timeout` — Septième argument : attente maximale en ms, par défaut 1000 ; une valeur négative équivaut à 0. Utilisé uniquement avec le huitième waitConfirmation=true.
- `waitConfirmation` — Huitième argument : true/1 inclut l'attente d'un changement observé dans le monde ; false/0 (par défaut) renvoie le résultat de l'envoi d'une requête.

<a name="uo-moveitem-valeur-de-retour"></a>
### Valeur de retour

int 1 : le client a accepté la demande de capture et de réinitialisation ; 0—La demande n'a pas pu être complétée. Lorsque waitConfirmation=true on nécessite en plus un changement observable du conteneur/coordonnées ou une diminution de la pile d'origine. Il ne s'agit pas du serial de la nouvelle pile ni du nombre d'éléments transférés. Le serveur peut refuser de fonctionner.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-moveitem-comportement"></a>
### Comportement

- Toutes les longueurs d'argument de 1 à 8 sont prises en charge. Étant donné x, vous pouvez omettre y/z : les valeurs par défaut décrites sont utilisées pour eux.
- Le nom de destination connu est résolu avant la capture. Pour le sol, utilisez explicitement ground/0 ; une faute de frappe dans le nom ne doit pas jeter l'article par terre.
- L'objet peut être dans un coffre, un sac ou un sac à dos : ground fixe la destination au sol, quel que soit le contenant d'origine. Le premier argument spécifie le serial de l'objet lui-même, pas le coffre ou le type. L'équipe effectue elle-même le plaquage ; Il n'est pas nécessaire de saisir au préalable l'élément avec la souris.
- Lorsque DropCheckCoord est activé, le déversement au sol au-delà de deux cellules est rejeté. Le serveur vérifie en outre la disponibilité de l'espace. X/Y sont des cellules de carte, pas des pixels inutiles ; Z : hauteur de la surface sélectionnée, y compris le négatif. Pour un conteneur, X/Y signifie toujours l'emplacement à l'intérieur de sa gump.
- L'attente de confirmation utilise l'état du monde du client : pour une pile partielle - une diminution de quantité, pour un tout - un conteneur, pour le sol un autre X/Y/Z. À l’intérieur du conteneur, l’emplacement exact de la gomme n’est pas confirmé par cette attente ; la disparition/fusion des piles peut compliquer la vérification.
- Il ne s'agit pas d'une confirmation d'une transaction distincte ID. Si l'élément était déjà dans le même conteneur, la correspondance avec le conteneur ne prouve pas un nouveau déplacement dans le gump.

<a name="uo-moveitem-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-moveitem-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.MoveItem("lasttarget");
UO.Print("MoveItem: " + Convert.ToString(result));
```

<a name="uo-moveitem-1-larticle-entier-dans-le-sac-à-dos-est-un-script-direct"></a>
#### 1. L'article entier dans le sac à dos est un script direct

**Paramètres et déroulement de l’exécution :**

- butin - nom AddObject ; le montant est manquant et égal à 0, la destination est le sac à dos.
- Un élément/une pile est transféré, pas tous les éléments d'un type donné.

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

<a name="uo-moveitem-2-une-partie-de-la-pile-vers-un-emplacement-spécifique-du-coffre---fonction-de-script"></a>
#### 2. Une partie de la pile vers un emplacement spécifique du coffre - fonction de script

**Paramètres et déroulement de l’exécution :**

- montant=10 unités d'une pile, coffre est le nom du conteneur, x/y=60/70 à l'intérieur du gump, z=0.
- La quantité n'a pas la valeur « dix piles » adoptée par MassMove.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.MoveItem("loot", 10, "chest", 60, 70, 0);
    return null;
}
```

<a name="uo-moveitem-3-le-terrain-sous-le-personnage-est-une-classe-de-scénario"></a>
#### 3. Le terrain sous le personnage est une classe de scénario

**Paramètres et déroulement de l’exécution :**

- ground sélectionne explicitement le terrain ; les X/Y/Z manquants sont extraits du personnage.
- Pour un autre point, passez ses coordonnées mondiales, en tenant compte de la portée et de DropCheckCoord.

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
        var ok = UO.MoveItem("loot", 0, "ground");
        return null;
    }
}
```

<a name="uo-moveitem-4-de-la-poitrine-au-sol-à-côté-du-personnage---script-direct"></a>
#### 4. De la poitrine au sol à côté du personnage - script direct

**Paramètres et déroulement de l’exécution :**

- ground_item - enregistré serial de l'élément sélectionné dans un coffre ouvert. Le coffre d'origine n'est pas transmis en tant que paramètre distinct. montant=0 prend la totalité de la pile ; par exemple, 10 prendra jusqu'à dix unités de cette pile.
- ground sélectionne explicitement le sol. x/y - coordonnées absolues de la cellule à une cellule de X à partir du caractère ; z est tiré du caractère et convient si la surface adjacente est à la même hauteur. Sur un escalier, une table ou un autre sol, définissez le Z réel de la surface souhaitée.
- sent=1 signifie l'envoi d'une requête par le client ; sans le huitième paramètre, la confirmation du serveur n'est pas attendue. La valeur 0 signifie que la demande a échoué. Il s'agit du flag numérique int 1/0 : chèque envoyé != 0 ou envoyé == 0 ; la comparaison avec bool n'est pas valide.
- Pour se remettre directement à vos pieds, UO.MoveItem('ground_item', 0, 'ground') suffit : les trois coordonnées seront extraites du personnage. Pour le placer à l'intérieur d'un coffre, au lieu de ground, précisez serial/le nom du coffre et les coordonnées de son gump.

```csharp
UO.AddObject("ground_item");
var x = UO.GetX() + 1;
var y = UO.GetY();
var z = UO.GetZ();
var sent = UO.MoveItem("ground_item", 0, "ground", x, y, z);
if (Truth(sent == 1))
{
    UO.Print("Ground move request sent");
}
else
{
    UO.Print("Ground move request was not sent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moveitem-5-demander-une-confirmation-observable---fonction-de-script"></a>
#### 5. Demander une confirmation observable - Fonction de script

**Paramètres et déroulement de l’exécution :**

- timeout=1500 ms est utilisé car waitConfirmation=true. x/y=-1 — placement automatique.
- 0 peut indiquer un délai d'attente pour une demande déjà envoyée. Ne répétez pas le transfert aveuglément ; Veuillez d'abord vérifier l'état actuel de l'article.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.MoveItem("loot", 0, "backpack", -1, -1, 0, 1500, true);
    if (Truth(ok == 0))
    {
        UO.Print("Move was rejected or not confirmed");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-moveitems"></a>
## UO.MoveItems

[Українська](UO-Topic-items#uo-moveitems) · [Русский](RU-UO-Topic-items#uo-moveitems) · [English](EN-UO-Topic-items#uo-moveitems) · [Deutsch](DE-UO-Topic-items#uo-moveitems) · [Français](FR-UO-Topic-items#uo-moveitems) · [Italiano](IT-UO-Topic-items#uo-moveitems) · [Español](ES-UO-Topic-items#uo-moveitems) · [繁體中文](ZH-TW-UO-Topic-items#uo-moveitems) · [日本語](JA-UO-Topic-items#uo-moveitems) · [한국어](KO-UO-Topic-items#uo-moveitems)

<a name="uo-moveitems-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.MoveItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

Transfère tous les éléments appropriés directement d’un conteneur à un autre ou au sol. Les éléments sont sélectionnés par graphic et hue ; chaque pile est transférée entièrement. Il s'agit de transporter des objets, pas de marcher avec un personnage ou d'activer interactivement MassMove.

<a name="uo-moveitems-paramètres"></a>
### Paramètres

- `Container` — Numéro de série du conteneur source, tel que backpack, "backpack", nom AddObject ou hex-ID. Le contenu doit déjà être téléchargé. 0 n'est pas une source valide ; ground ne sélectionne pas les éléments autour du personnage. Pour un sac à dos, utilisez backpack plutôt que self.
- `ItemsType` - Élément graphique, par exemple 0x0EED - or. Pas les choses ID ni le corps mobile. Nombre négatif ou 0xFFFF - tous types. Le masque de tableau/type n’est pas accepté.
- `ItemsColor` — Teinte les choses. -1 (ou autre nombre négatif) et 0xFFFF - n'importe lequel ; 0 - uniquement hue 0. Pas de serial et pas de notoriété.
- `MoveIntoID` — Série du conteneur de destination ou de l'alias de l'objet. Pour votre sac à dos - backpack. Pour les terrains - le numéro 0 (également ground/"ground"/UO.Ground()). La source et la destination doivent être différentes. -1 n'est pas l'abréviation de backpack dans cette commande. Self - serial mobile plutôt que de remplacer automatiquement son sac à dos.
- `X` — Pour un conteneur non nul, la position À L'INTÉRIEUR de sa gomme ; -1,-1 laisse le placement au serveur. Au sol - coordonnées mondiales 0..65535, les deux sont obligatoires et non négatives. Pas les pixels de l'écran du monde du jeu ni le point final du parcours.
- `Y` — Pour un conteneur non nul, la position À L'INTÉRIEUR de sa gomme ; -1,-1 laisse le placement au serveur. Au sol - coordonnées mondiales 0..65535, les deux sont obligatoires et non négatives. Pas les pixels de l'écran du monde du jeu ni le point final du parcours.
- `Z` — Hauteur du monde posé au sol ; utiliser l'altitude réelle du site (plage de protocole -128..127). Dans l'exemple du conteneur, indiquez 0. Il ne s’agit pas d’un index de couche d’équipement.
- `DelayMS` — Délai entre les requêtes acceptées en millisecondes. En réalité, max(GrabDelay, max(0, DelayMS)); il y a aussi une attente après le dernier transfert envoyé. 350 ne signifie pas les articles 350 et ne garantit pas la confirmation dans 350 ms.

<a name="uo-moveitems-valeur-de-retour"></a>
### Valeur de retour

Inscription object ? renvoie en fait int 1/true si au moins une demande de transfert est acceptée, sinon 0/false. Il ne s’agit pas d’un nombre d’éléments ni d’une garantie que TOUS les matchs seront reportés. Vérifiez le contenu une fois que le serveur a répondu. Une annulation d'urgence annule la procédure et n'exige pas le retour du false.

<a name="uo-moveitems-comportement"></a>
### Comportement

- Les huit arguments sont requis. Une liste des enfants directs du conteneur d'origine est créée une seule fois ; Il n’y a pas de parcours récursif. Une fois qu'un sac est inclus dans la liste, il est déplacé comme un seul article avec son contenu, plutôt que d'être déballé.
- Prend la totalité de la pile actuelle de chaque match. La limite du nombre d'éléments ou d'unités n'est pas définie par cette commande ; pour de tels scénarios, voir [UO.MassMove](FR-UO-Topic-items#uo-massmove). Ignore n'est pas utilisé comme filtre supplémentaire pour cet échantillon.
- Avant chaque action, il revérifie que l'élément est toujours dans son contenant d'origine. L'interdiction d'imbriquer un conteneur dans lui-même/descendant et l'indisponibilité de l'article peuvent entraîner un saut. Une file d'attente n'est pas une transaction : les actions déjà soumises ne sont pas annulées.
- Si source=0, source/destination ou masse identique avec X/Y négatif, renvoie 0 et signale une erreur. Le serveur détermine la résolution, la portée, la capacité et le résultat final. N'effectuez pas d'autres opérations avec des objets soulevés en même temps.

<a name="uo-moveitems-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-moveitems-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.MoveItems("lasttarget", 0x0EED, -1, "backpack", -1, -1, 0, 350);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveitems-1-récupérez-lor-dun-coffre-sélectionné-dans-un-sac-à-dos---script-direct"></a>
#### 1. Récupérez l'or d'un coffre sélectionné dans un sac à dos - script direct

**Paramètres et déroulement de l’exécution :**

- 0x0EED - type or ; -1 à ItemsColor - n'importe quel hue. -1,-1 après backpack est la position automatique dans la gump, pas dans le sol. 350 ms - le délai minimum souhaité, en tenant compte de GrabDelay. Toutes les piles d'or droites sont prises entières.

```csharp
var source = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(source == 0) || Truth(source == UO.Backpack()) || !(Truth(UO.Exists(source))))
{
    return null;
}
var sent = UO.MoveItems(source, 0x0EED, -1, "backpack", -1, -1, 0, 350);
if (Truth(Truth(sent) == false))
{
    UO.Print("No gold transfer request was accepted");
}

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moveitems-2-placer-des-bandages-à-lemplacement-spécifié-de-la-gencive-thoracique---fonction-script"></a>
#### 2. Placer des bandages à l'emplacement spécifié de la gencive thoracique - fonction script

**Paramètres et déroulement de l’exécution :**

- 0x0E21 - des bandages, pas le corps humain. backpack est la source, la destination est serial du coffre. Tous les matchs sont dirigés vers un point 30,40 ; le serveur peut fusionner les piles ou ajuster la position.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var destination = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(destination == 0) || Truth(destination == UO.Backpack()) || !(Truth(UO.Exists(destination))))
    {
        return null;
    }

    var sent = UO.MoveItems("backpack", 0x0E21, -1, destination, 30, 40, 0, 350);
    if (Truth(sent != 0))
    {
        UO.Print("Transfer requested; verify the destination contents");
    }

    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moveitems-3-placer-toutes-les-piles-droites-du-type-sélectionné-côte-à-côte-sur-le-sol---classe-de-scénario"></a>
#### 3. Placer toutes les piles droites du type sélectionné côte à côte sur le sol - classe de scénario

**Paramètres et déroulement de l’exécution :**

- itemType spécifie le type, pas la quantité ; toutes ses piles droites sont transportées dans un sac à dos. X+1/Y/Z est un exemple de point adjacent à la même hauteur : pour une pente/un mur, sélectionnez la bonne coordonnée. L'affectation 0 est requise pour le mode monde. true indique uniquement une demande acceptée, pas un sac à dos libéré.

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
        if (!(Truth(DropTypeBesideMe(0x0EED))))
        {
            UO.Print("No ground drop request was accepted");
        }

        return null;
    }

    dynamic DropTypeBesideMe(dynamic itemType)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        var x = UO.GetX() + 1;
        var y = UO.GetY();
        var z = UO.GetZ();
        return UO.MoveItems("backpack", itemType, -1, 0, x, y, z, 350);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-name"></a>
## UO.Name

[Українська](UO-Topic-items#uo-name) · [Русский](RU-UO-Topic-items#uo-name) · [English](EN-UO-Topic-items#uo-name) · [Deutsch](DE-UO-Topic-items#uo-name) · [Français](FR-UO-Topic-items#uo-name) · [Italiano](IT-UO-Topic-items#uo-name) · [Español](ES-UO-Topic-items#uo-name) · [繁體中文](ZH-TW-UO-Topic-items#uo-name) · [日本語](JA-UO-Topic-items#uo-name) · [한국어](KO-UO-Topic-items#uo-name)

<a name="uo-name-signatures-c"></a>
### Signatures C#

```csharp
string UO.Name();
```

Lit le nom du personnage.

<a name="uo-name-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-name-valeur-de-retour"></a>
### Valeur de retour

string est un nom connu du client. Une chaîne vide signifie une valeur vide/inconnue ou aucun objet. Ce n'est pas serial ou un chemin de profil. Le nom/titre du jeu n'est pas traduit par la langue IDE.

<a name="uo-name-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

<a name="uo-name-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-name-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Name();
UO.Print("Name: " + Convert.ToString(result));
```

<a name="uo-name-1-afficher-le-texte-après-la-connexion---script-direct"></a>
#### 1. Afficher le texte après la connexion - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas de paramètres : self est lu.
- La chaîne vide est gérée explicitement ; ce n'est pas le texte "0".

```csharp
var text = UO.Name();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-name-2-ajouter-du-texte-au-message-du-journal---fonction-de-script"></a>
#### 2. Ajouter du texte au message du journal - fonction de script

**Paramètres et déroulement de l’exécution :**

- Votre caractère est lu, la valeur est stockée sous forme de ligne.
- L'opérateur + joint les chaînes ; Convert.ToString n'est pas nécessaire pour ce résultat.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.Name();
    UO.Print("Player имя: " + text);
    return null;
}
```

<a name="uo-name-3-comparer-deux-instantanés---classe-de-scénario"></a>
#### 3. Comparer deux instantanés - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Les deux appels font référence à self ; UO.Wait définit la pause 1000 ms.
- La différence peut signifier mettre à jour les données ou quitter le monde. L'exemple ne change ni le nom ni le titre.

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
        var previous = UO.Name();
        await Delay(1000);
        var current = UO.Name();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-picking"></a>
## UO.Picking

[Українська](UO-Topic-items#uo-picking) · [Русский](RU-UO-Topic-items#uo-picking) · [English](EN-UO-Topic-items#uo-picking) · [Deutsch](DE-UO-Topic-items#uo-picking) · [Français](FR-UO-Topic-items#uo-picking) · [Italiano](IT-UO-Topic-items#uo-picking) · [Español](ES-UO-Topic-items#uo-picking) · [繁體中文](ZH-TW-UO-Topic-items#uo-picking) · [日本語](JA-UO-Topic-items#uo-picking) · [한국어](KO-UO-Topic-items#uo-picking)

<a name="uo-picking-signatures-c"></a>
### Signatures C#

```csharp
int UO.Picking();
```

Vérifie si le curseur du client est occupé par un élément ramassé.

<a name="uo-picking-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-picking-valeur-de-retour"></a>
### Valeur de retour

int 1 - ItemHold.Ensemble activé ; 0 - non installé. Il s'agit d'un état client, pas de ID ou d'une confirmation de livraison par le serveur. Un objet capté par une souris ou autre script est pris en compte.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-picking-comportement"></a>
### Comportement

- La lecture ne ramasse ni ne laisse tomber un objet.
- Pour votre propre transfert, vérifiez également le résultat de Drag/DragItem ; le curseur occupé de quelqu'un d'autre ne signifie pas que l'élément souhaité a été récupéré avec succès.

<a name="uo-picking-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-picking-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Picking();
UO.Print("Picking: " + Convert.ToString(result));
```

<a name="uo-picking-1-afficher-létat---script-direct"></a>
#### 1. Afficher l'état - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments.
- 1 ou 0 s'affiche.

```csharp
UO.Print(Convert.ToString(UO.Picking()));
```

<a name="uo-picking-2-vérifier-les-mains-occupées-avant-la-prise---fonction-script"></a>
#### 2. Vérifier les mains occupées avant la prise - fonction script

**Paramètres et déroulement de l’exécution :**

- Un argument Drag signifie la pile entière et timeout=0.
- Picking vérifie le curseur partagé du client. N'exécutez pas deux migrations indépendantes en même temps.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Picking() == 0))
    {
        if (Truth(UO.Drag("loot")))
        {
            var dropped = UO.DropItem("backpack", -1, -1, 0);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-picking-3-attendez-le-curseur-libre-avec-limite---classe-de-script"></a>
#### 3. Attendez le curseur libre avec limite - classe de script

**Paramètres et déroulement de l’exécution :**

- Le contrôle est répété jusqu'à vingt fois avec des pauses de 50 ms.
- La commande ne libère pas le curseur et n'annule pas le mouvement de quelqu'un d'autre.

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
        var tries = 0;
        while (Truth(UO.Picking()) && Truth(tries < 20))
        {
            await Delay(50);
            tries = tries + 1;
        }

        if (Truth(UO.Picking()))
        {
            UO.Print("Cursor is still occupied");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-receiveobjectname"></a>
## UO.ReceiveObjectName

[Українська](UO-Topic-items#uo-receiveobjectname) · [Русский](RU-UO-Topic-items#uo-receiveobjectname) · [English](EN-UO-Topic-items#uo-receiveobjectname) · [Deutsch](DE-UO-Topic-items#uo-receiveobjectname) · [Français](FR-UO-Topic-items#uo-receiveobjectname) · [Italiano](IT-UO-Topic-items#uo-receiveobjectname) · [Español](ES-UO-Topic-items#uo-receiveobjectname) · [繁體中文](ZH-TW-UO-Topic-items#uo-receiveobjectname) · [日本語](JA-UO-Topic-items#uo-receiveobjectname) · [한국어](KO-UO-Topic-items#uo-receiveobjectname)

<a name="uo-receiveobjectname-signatures-c"></a>
### Signatures C#

```csharp
void UO.ReceiveObjectName(object? arg0);
void UO.ReceiveObjectName(object? arg0, object? arg1);
```

Demande le nom d'un objet avec une requête en un seul clic.

<a name="uo-receiveobjectname-paramètres"></a>
### Paramètres

- `id` — Objet série/ID : int, chaîne numérique/hexadécimale ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `timeout` — Facultatif int, millisecondes ; la valeur par défaut est 0. Une valeur négative n’ajoute pas d’anticipation.

<a name="uo-receiveobjectname-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-receiveobjectname-comportement"></a>
### Comportement

- Bridge.ReceiveObjectName appelle Click(id), puis attend que max(0,timeout) jusqu'à ce que GetName(id) soit vide ; ne faites pas de pause plus de 25 ms. Un nom déjà connu met immédiatement fin à l'attente.
- Sans timeout, seul Click est exécuté. Il n'y a pas de nom de retour : lisez GetName séparément ; la fin de l'attente peut signifier un délai d'attente.

<a name="uo-receiveobjectname-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-receiveobjectname-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ReceiveObjectName");
UO.ReceiveObjectName("lasttarget");
```

<a name="uo-receiveobjectname-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Demande le nom d'un objet avec une requête en un seul clic.

```csharp
UO.ReceiveObjectName("lasttarget");
```

<a name="uo-receiveobjectname-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge.ReceiveObjectName appelle Click(id), puis attend que max(0,timeout) jusqu'à ce que GetName(id) soit vide ; ne faites pas de pause plus de 25 ms. Un nom déjà connu met immédiatement fin à l'attente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.ReceiveObjectName("lasttarget", 1000);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-receiveobjectname-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Sans timeout, seul Click est exécuté. Il n'y a pas de nom de retour : lisez GetName séparément ; la fin de l'attente peut signifier un délai d'attente.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ReceiveObjectName(id, 1000);
            UO.Print(UO.GetName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ticksuse"></a>
## UO.TicksUse

[Українська](UO-Topic-items#uo-ticksuse) · [Русский](RU-UO-Topic-items#uo-ticksuse) · [English](EN-UO-Topic-items#uo-ticksuse) · [Deutsch](DE-UO-Topic-items#uo-ticksuse) · [Français](FR-UO-Topic-items#uo-ticksuse) · [Italiano](IT-UO-Topic-items#uo-ticksuse) · [Español](ES-UO-Topic-items#uo-ticksuse) · [繁體中文](ZH-TW-UO-Topic-items#uo-ticksuse) · [日本語](JA-UO-Topic-items#uo-ticksuse) · [한국어](KO-UO-Topic-items#uo-ticksuse)

<a name="uo-ticksuse-signatures-c"></a>
### Signatures C#

```csharp
int UO.TicksUse();
```

Lit la marque enregistrée TicksUse.

<a name="uo-ticksuse-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-ticksuse-valeur-de-retour"></a>
### Valeur de retour

int — marque UO.Timer en dixièmes de seconde à partir du début de l'exécution. 0 - la marque n'a pas encore été posée ou l'événement s'est produit dans le premier dixième de seconde ; ce ne sont pas des millisecondes ou l’heure du calendrier.

<a name="uo-ticksuse-comportement"></a>
### Comportement

- Renvoie le champ ticksUse. Il est mis à jour par UseObject ; il ne s'agit pas d'une observation automatique de toutes les activités manuelles/serveurs. La commande elle-même ne modifie pas la marque.
- UO.Timer() - la marque calcule l'âge en dixièmes de seconde. Les marques ne sont pas comparées entre les différentes exécutions.

<a name="uo-ticksuse-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-ticksuse-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.TicksUse();
UO.Print("TicksUse: " + Convert.ToString(result));
```

<a name="uo-ticksuse-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit la marque enregistrée TicksUse.

```csharp
var stamp = UO.TicksUse();
UO.Print(stamp);
```

<a name="uo-ticksuse-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Renvoie le champ ticksUse. Il est mis à jour par UseObject ; il ne s'agit pas d'une observation automatique de toutes les activités manuelles/serveurs. La commande elle-même ne modifie pas la marque.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var stamp = UO.TicksUse();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

<a name="uo-ticksuse-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- UO.Timer() - la marque calcule l'âge en dixièmes de seconde. Les marques ne sont pas comparées entre les différentes exécutions.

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
        var before = UO.TicksUse();
        UO.Wait(250);
        var after = UO.TicksUse();
        UO.Print(before = after);
        return null;
    }
}
```

---

<a name="uo-updateobject"></a>
## UO.UpdateObject

[Українська](UO-Topic-items#uo-updateobject) · [Русский](RU-UO-Topic-items#uo-updateobject) · [English](EN-UO-Topic-items#uo-updateobject) · [Deutsch](DE-UO-Topic-items#uo-updateobject) · [Français](FR-UO-Topic-items#uo-updateobject) · [Italiano](IT-UO-Topic-items#uo-updateobject) · [Español](ES-UO-Topic-items#uo-updateobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-updateobject) · [日本語](JA-UO-Topic-items#uo-updateobject) · [한국어](KO-UO-Topic-items#uo-updateobject)

<a name="uo-updateobject-signatures-c"></a>
### Signatures C#

```csharp
void UO.UpdateObject(object? arg0);
```

Demande une mise à jour d'un objet déjà chargé.

<a name="uo-updateobject-paramètres"></a>
### Paramètres

- `id` — Objet série/ID : int, chaîne numérique/hexadécimale ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `ObjID` — Objet série/ID : int, chaîne numérique/hexadécimale ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `serialOrName` — Objet série/ID : int, chaîne numérique/hexadécimale ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.

<a name="uo-updateobject-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-updateobject-comportement"></a>
### Comportement

- Pour Mobile, RequestMobileStatus(..., true) est appelé, pour Item - SingleClick. Si serial n'est pas présent dans les deux tables locales, il n'y a aucune action. Il ne s’agit pas de télécharger un objet inconnu ou de confirmer une mise à jour.
- Bridge envoie la requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

<a name="uo-updateobject-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-updateobject-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.UpdateObject");
UO.UpdateObject(UO.GetSerial("lasttarget"));
```

<a name="uo-updateobject-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Demande une mise à jour d'un objet déjà chargé.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UpdateObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-updateobject-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Pour Mobile, RequestMobileStatus(..., true) est appelé, pour Item - SingleClick. Si serial n'est pas présent dans les deux tables locales, il n'y a aucune action. Il ne s’agit pas de télécharger un objet inconnu ou de confirmer une mise à jour.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UpdateObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-updateobject-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Bridge envoie la requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UpdateObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-usefromground"></a>
## UO.UseFromGround

[Українська](UO-Topic-items#uo-usefromground) · [Русский](RU-UO-Topic-items#uo-usefromground) · [English](EN-UO-Topic-items#uo-usefromground) · [Deutsch](DE-UO-Topic-items#uo-usefromground) · [Français](FR-UO-Topic-items#uo-usefromground) · [Italiano](IT-UO-Topic-items#uo-usefromground) · [Español](ES-UO-Topic-items#uo-usefromground) · [繁體中文](ZH-TW-UO-Topic-items#uo-usefromground) · [日本語](JA-UO-Topic-items#uo-usefromground) · [한국어](KO-UO-Topic-items#uo-usefromground)

<a name="uo-usefromground-signatures-c"></a>
### Signatures C#

```csharp
int UO.UseFromGround(object? arg0);
int UO.UseFromGround(object? arg0, object? arg1);
```

Recherche un objet du graphic donné sur le terrain/dans le monde et appelle immédiatement son application. Généralement utilisé pour les objets à proximité, comme l'ouverture d'un sac à dos. Une fonctionnalité importante de ce runtime : la recherche est basée sur FindType et peut également trouver mobile avec le même body ; Il ne s’agit pas strictement d’une sélection d’éléments uniquement. Pour les éléments avec un rayon explicite et une sélection la plus proche, utilisez UseType(..., ground, ...).

<a name="uo-usefromground-paramètres"></a>
### Paramètres

- `type` - Obligatoire graphic. Par exemple, 0x0E75 est un sac à dos. Nombre ou chaîne hexadécimale numérique ; nombre négatif/0xFFFF — n'importe quel graphic. Les valeurs corporelles telles que 0x0190 (homme) et 0x0191 (femme) peuvent sélectionner mobile ; ne les remplacez pas par l'élément type. Deux types ne sont pas transmis en même temps par ce formulaire.
- `color` - Facultatif hue, par défaut - 1 (n'importe lequel). Nombre négatif/0xFFFF - n'importe lequel, 0 - uniquement hue 0. Il n'y a pas d'autres paramètres : conteneur, distance, plus proche et maxZ ne sont pas ajoutés à cette commande.

<a name="uo-usefromground-valeur-de-retour"></a>
### Valeur de retour

int - serial du premier objet trouvé, passé à UseObject, ou 0. Ce n'est pas le nombre d'objets, ni graphic ni true/false. L'objet peut être trouvé, mais le serveur peut ne pas autoriser son utilisation. Vérifiez id != 0 et l'effet de jeu attendu séparément.

<a name="uo-usefromground-comportement"></a>
### Comportement

- Utilise les courants FindDistance et FindVertical, prend en compte Ignore. Le conteneur de recherche est corrigé comme ground, le contenu imbriqué n'est pas parcouru. Les mobiles excluent self ; il n’y a pas de restriction distincte sur la vie/visibilité/notoriété.
- Met à jour FindItem/FindCount/GetFoundItems avec toutes les correspondances de recherche, mais n'applique que le premier résultat. Le plus proche n’est pas garanti ; les objets du monde sont vérifiés avant les mobiles.
- Ne ramasse pas un objet dans le sac à dos, ne déplace pas le personnage, n'attend pas la réponse du serveur ni la fin de la cible. S'il n'y a pas de correspondance, imprime un message. Pour rechercher sans action, utilisez [UO.FindType](FR-UO-Topic-search#uo-findtype).

<a name="uo-usefromground-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-usefromground-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.UseFromGround(0x0E75);
UO.Print("UseFromGround: " + Convert.ToString(result));
```

<a name="uo-usefromground-1-ouvrir-un-sac-à-dos-couché-dun-type-standard---script-direct"></a>
#### 1. Ouvrir un sac à dos couché d'un type standard - script direct

**Paramètres et déroulement de l’exécution :**

- type uniquement ; n'importe quel hue. Les FindDistance/FindVertical actuels sont utilisés. bag - ID du premier résultat, pas forcément le plus proche. Le contenu ne s'ouvrira que si le serveur le permet.

```csharp
var bag = UO.UseFromGround(0x0E75);
if (Truth(bag != 0))
{
    UO.AddObject("ground_bag", bag);
}
else
{
    UO.Print("No loaded ground backpack matches the search settings");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-usefromground-2-appliquer-un-sac-à-dos-de-la-couleur-souhaitée-à-proximité-à-la-même-hauteur---fonction-script"></a>
#### 2. Appliquer un sac à dos de la couleur souhaitée à proximité à la même hauteur - fonction script

**Paramètres et déroulement de l’exécution :**

- La recherche est limitée à deux cellules et au même Z. La couleur 0x0044 est donnée à titre d'exemple : remplacez-la par hue de votre article. Les paramètres sont restaurés même en cas d'erreur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var oldDistance = UO.FindDistance();
    var oldZ = UO.FindVertical();
    try
    {
        UO.FindDistance(2);
        UO.FindVertical(0);
        var bag = UO.UseFromGround(0x0E75, 0x0044);
        if (Truth(bag != 0))
        {
            UO.AddObject("colored_ground_bag", bag);
        }
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldZ);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-usefromground-3-fonction-complète-avec-rayon-de-recherche-explicite---classe-de-script"></a>
#### 3. Fonction complète avec rayon de recherche explicite - Classe de script

**Paramètres et déroulement de l’exécution :**

- radius spécifie FindDistance plutôt que le troisième argument UseFromGround. 3000 ms — temps de visualisation de l'exemple, pas de confirmation d'ouverture ; type de fenêtre 3 - conteneur. Les résultats de cette recherche restent dans Rechercher*.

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
        var selected = OpenGroundBagWithin(2);
        if (Truth(selected != 0))
        {
            await Delay(3000);
            UO.CloseClientUIWindow(3, selected);
        }

        return null;
    }

    dynamic OpenGroundBagWithin(dynamic radius)
    {
        var previous = UO.FindDistance();
        try
        {
            UO.FindDistance(radius);
            return UO.UseFromGround(0x0E75, -1);
        }
        finally
        {
            UO.FindDistance(previous);
        }
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
