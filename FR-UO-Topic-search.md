[Українська](UO-Topic-search) · [Русский](RU-UO-Topic-search) · [English](EN-UO-Topic-search) · [Deutsch](DE-UO-Topic-search) · [Français](FR-UO-Topic-search) · [Italiano](IT-UO-Topic-search) · [Español](ES-UO-Topic-search) · [繁體中文](ZH-TW-UO-Topic-search) · [日本語](JA-UO-Topic-search) · [한국어](KO-UO-Topic-search)

# Recherche

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Sélection d'une zone de recherche et de filtres, traitement du résultat, liste des éléments trouvés et exceptions. Vérifiez la valeur « non trouvé » sur la fiche de commande : serial, quantité et liste - résultats différents.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Rechercher des articles | [UO.FindType](FR-UO-Topic-search#uo-findtype) · [UO.FindTypeEx](FR-UO-Topic-search#uo-findtypeex) · [UO.FindTypesArrayEx](FR-UO-Topic-search#uo-findtypesarrayex) · [UO.FindAnyType](FR-UO-Topic-search#uo-findanytype) |
| Rechercher des mobiles | [UO.FindMobile](FR-UO-Topic-search#uo-findmobile) · [UO.FindType](FR-UO-Topic-search#uo-findtype) |
| Rechercher des joueurs | [UO.FindMobile](FR-UO-Topic-search#uo-findmobile) · [UO.FindType](FR-UO-Topic-search#uo-findtype) |
| Rechercher NPC | [UO.FindMobile](FR-UO-Topic-search#uo-findmobile) · [UO.FindType](FR-UO-Topic-search#uo-findtype) |
| Rechercher des monstres | [UO.FindMobile](FR-UO-Topic-search#uo-findmobile) · [UO.FindType](FR-UO-Topic-search#uo-findtype) |
| Recherche par série | [UO.Exists](FR-UO-Topic-items#uo-exists) · [UO.GetSerial](FR-UO-Topic-items#uo-getserial) |
| Recherche par type | [UO.FindType](FR-UO-Topic-search#uo-findtype) · [UO.FindTypeEx](FR-UO-Topic-search#uo-findtypeex) · [UO.FindTypesArrayEx](FR-UO-Topic-search#uo-findtypesarrayex) |
| Recherche par Notoriety | [UO.FindByNotoriety](FR-UO-Topic-search#uo-findbynotoriety) · [UO.FindNotoriety](FR-UO-Topic-search#uo-findnotoriety) |
| Recherche par distance | [UO.FindDistance](FR-UO-Topic-search#uo-finddistance) · [UO.FindType](FR-UO-Topic-search#uo-findtype) |
| Recherche par coordonnées | [UO.FindAtCoord](FR-UO-Topic-search#uo-findatcoord) |
| Recherche par Z | [UO.FindVertical](FR-UO-Topic-search#uo-findvertical) · [UO.FindType](FR-UO-Topic-search#uo-findtype) |
| Rechercher Ground | [UO.FindType](FR-UO-Topic-search#uo-findtype) · [UO.CountGround](FR-UO-Topic-search#uo-countground) |
| Rechercher des conteneurs | [UO.FindTypeEx](FR-UO-Topic-search#uo-findtypeex) · [UO.OpenContainer](FR-UO-Topic-containers#uo-opencontainer) |
| FindList | [UO.AddFindList](FR-UO-Topic-search#uo-addfindlist) · [UO.FindList](FR-UO-Topic-search#uo-findlist) · [UO.GetFindedList](FR-UO-Topic-search#uo-getfindedlist) · [UO.GetFoundItems](FR-UO-Topic-search#uo-getfounditems) · [UO.FindItem](FR-UO-Topic-search#uo-finditem) · [UO.FindCount](FR-UO-Topic-search#uo-findcount) · [UO.FindQuantity](FR-UO-Topic-search#uo-findquantity) · [UO.FindFullQuantity](FR-UO-Topic-search#uo-findfullquantity) |
| Ignore Lists | [UO.Ignore](FR-UO-Topic-search-Part-2#uo-ignore) · [UO.IgnoreOff](FR-UO-Topic-search-Part-2#uo-ignoreoff) · [UO.IgnoreReset](FR-UO-Topic-search-Part-2#uo-ignorereset) · [UO.AddIgnoreList](FR-UO-Topic-search#uo-addignorelist) · [UO.SelectIgnoreList](FR-UO-Topic-search-Part-2#uo-selectignorelist) |
| Bad Objects | [UO.SetBadObject](FR-UO-Topic-search-Part-2#uo-setbadobject) · [UO.ClearBadObjectList](FR-UO-Topic-search#uo-clearbadobjectlist) |
| Bad Locations | [UO.SetBadLocation](FR-UO-Topic-search-Part-2#uo-setbadlocation) · [UO.ClearBadLocationList](FR-UO-Topic-search#uo-clearbadlocationlist) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Rechercher des articles

[UO.FindType](FR-UO-Topic-search#uo-findtype) · [UO.FindTypeEx](FR-UO-Topic-search#uo-findtypeex) · [UO.FindTypesArrayEx](FR-UO-Topic-search#uo-findtypesarrayex) · [UO.FindAnyType](FR-UO-Topic-search#uo-findanytype) · [UO.FindAtCoord](FR-UO-Topic-search#uo-findatcoord) · [UO.FindItem](FR-UO-Topic-search#uo-finditem) · [UO.FindCount](FR-UO-Topic-search#uo-findcount) · [UO.FindQuantity](FR-UO-Topic-search#uo-findquantity) · [UO.FindFullQuantity](FR-UO-Topic-search#uo-findfullquantity) · [UO.Count](FR-UO-Topic-search#uo-count) · [UO.CountEx](FR-UO-Topic-search#uo-countex) · [UO.CountGround](FR-UO-Topic-search#uo-countground) · [UO.GetWorldItems](FR-UO-Topic-search#uo-getworlditems) · [UO.GetFoundItems](FR-UO-Topic-search#uo-getfounditems) · [UO.GetFindedList](FR-UO-Topic-search#uo-getfindedlist)

### Rechercher des mobiles

[UO.FindMobile](FR-UO-Topic-search#uo-findmobile) · [UO.FindMan](FR-UO-Topic-search#uo-findman) · [UO.FindByNotoriety](FR-UO-Topic-search#uo-findbynotoriety) · [UO.FindNotoriety](FR-UO-Topic-search#uo-findnotoriety)

### Recherche par Distance / Z

[UO.FindDistance](FR-UO-Topic-search#uo-finddistance) · [UO.FindVertical](FR-UO-Topic-search#uo-findvertical)

### FindList

[UO.AddFindList](FR-UO-Topic-search#uo-addfindlist) · [UO.ClearFindList](FR-UO-Topic-search#uo-clearfindlist) · [UO.DeleteFindList](FR-UO-Topic-search#uo-deletefindlist) · [UO.FindList](FR-UO-Topic-search#uo-findlist) · [UO.InfoFindList](FR-UO-Topic-search-Part-2#uo-infofindlist) · [UO.MFGI](FR-UO-Topic-search-Part-2#uo-mfgi)

### Ignore Listes

[UO.Ignore](FR-UO-Topic-search-Part-2#uo-ignore) · [UO.IgnoreOff](FR-UO-Topic-search-Part-2#uo-ignoreoff) · [UO.IgnoreReset](FR-UO-Topic-search-Part-2#uo-ignorereset) · [UO.AddIgnoreList](FR-UO-Topic-search#uo-addignorelist) · [UO.ClearIgnoreList](FR-UO-Topic-search#uo-clearignorelist) · [UO.DeleteIgnoreList](FR-UO-Topic-search#uo-deleteignorelist) · [UO.SelectIgnoreList](FR-UO-Topic-search-Part-2#uo-selectignorelist) · [UO.GetIgnoreList](FR-UO-Topic-search#uo-getignorelist)

### Mauvais objets

[UO.SetBadObject](FR-UO-Topic-search-Part-2#uo-setbadobject) · [UO.ClearBadObjectList](FR-UO-Topic-search#uo-clearbadobjectlist)

### Mauvais emplacements

[UO.SetBadLocation](FR-UO-Topic-search-Part-2#uo-setbadlocation) · [UO.ClearBadLocationList](FR-UO-Topic-search#uo-clearbadlocationlist)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.FindType

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-search#uo-findtype)

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold == ""))
{
    UO.Print("Gold was not found in the loaded backpack");
}
else
{
    UO.Print("Gold serial: " + gold);
    UO.Info(gold);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.FindFullQuantity

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-search#uo-findfullquantity)

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindFullQuantity();
UO.Print(Convert.ToString(value));
```

## Parties de la référence

[1](FR-UO-Topic-search) · [2](FR-UO-Topic-search-Part-2)

## Référence complète des commandes

---

<a name="uo-addfindlist"></a>
## UO.AddFindList

[Українська](UO-Topic-search#uo-addfindlist) · [Русский](RU-UO-Topic-search#uo-addfindlist) · [English](EN-UO-Topic-search#uo-addfindlist) · [Deutsch](DE-UO-Topic-search#uo-addfindlist) · [Français](FR-UO-Topic-search#uo-addfindlist) · [Italiano](IT-UO-Topic-search#uo-addfindlist) · [Español](ES-UO-Topic-search#uo-addfindlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-addfindlist) · [日本語](JA-UO-Topic-search#uo-addfindlist) · [한국어](KO-UO-Topic-search#uo-addfindlist)

<a name="uo-addfindlist-signatures-c"></a>
### Signatures C#

```csharp
void UO.AddFindList(object? arg0, object? arg1);
void UO.AddFindList(object? arg0, object? arg1, object? arg2);
```

Ajoute la règle type/hue à l'ensemble nommé pour UO.FindList. L'ensemble permet de rechercher à plusieurs reprises plusieurs types d'objets ou de mobiles et de définir la priorité des types par ordre d'addition.

<a name="uo-addfindlist-paramètres"></a>
### Paramètres

- `list` — Le nom de l'ensemble de règles, par exemple "butin". Passez la chaîne sans le | : ce caractère est utilisé comme séparateur au sein de l'enregistrement. Le nom n'est pas sensible à la casse. Il ne s'agit pas d'un conteneur serial ou d'un tableau d'éléments trouvés.
- `type` - Graphique/type d'un élément ou body mobile, pas son serial. Généralement int 0..65535, y compris 0x0EED ; -1 ou 0xFFFF signifie n'importe quel type lors de la recherche. Fournissez une valeur par entrée. Plusieurs types sont ajoutés par des appels séparés.
- `color` — Teinte d'un objet/corps, pas RGB. int 0..65535; 0 - régulier hue 0, -1 ou 0xFFFF - n'importe lequel. Dans AddFindList, sauter la couleur signifie n'importe quel hue lors de la recherche.

<a name="uo-addfindlist-valeur-de-retour"></a>
### Valeur de retour

void : Aucune valeur de retour. N'attribuez pas l'appel à une variable et ne le testez pas sur true/1. L'état des définitions peut être déduit UO.InfoFindList() ; la recherche elle-même est lancée séparément via UO.FindList().

<a name="uo-addfindlist-comportement"></a>
### Comportement

- Les définitions sont dans l'état d'exécution du script donné. Un autre environnement d'exécution indépendant possède son propre ensemble ; la fermeture de la fenêtre IDE n'efface pas ces règles. Il ne s'agit pas d'un fichier de paramètres ni d'une liste d'objets de jeu globaux.
- AddFindList ajoute l'entrée à la fin ; les répétitions ne sont pas supprimées. Pour réapprovisionner votre kit, appelez d'abord ClearFindList("name"). La modification des définitions n'efface pas les FindItem/FindCount/GetFoundItems qui ont déjà été reçus.
- L'enregistrement stocke les champs de texte. Le littéral numérique 0x0EED est stocké sous "3821", la chaîne "0x0EED" est stockée sous "0x0EED". La recherche convertit les deux options en nombre et DeleteFindList compare le texte stocké. Utilisez le même formulaire lors de l’ajout et de la suppression.
- Le nom inconnu dans FindList n'est pas un ensemble enregistré vide : le moteur tente de l'analyser comme une liste de types numériques. Un nom non numérique provoque une erreur de conversion. Après avoir supprimé la dernière entrée, créez un nouvel ensemble avant de rechercher ce nom.
- Les arguments sont stockés immédiatement ; la vérification numérique type/hue est effectuée à FindList. AddFindList ne recherche pas, ne transporte pas d'objets et n'ajoute pas serial à Ignore.

<a name="uo-addfindlist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-addfindlist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.AddFindList");
UO.AddFindList("simple_loot", 0x0EED);
```

<a name="uo-addfindlist-1-préparez-votre-propre-ensemble-de-butin-et-obtenez-des-résultats---script-direct"></a>
#### 1. Préparez votre propre ensemble de butin et obtenez des résultats - script direct

**Paramètres et déroulement de l’exécution :**

- 0x0EED est de l'or, 0x0F7A est le deuxième graphic de l'ensemble. Pour les autres données du serveur, remplacez les graphiques. La procédure complète BuildLoot est donnée ci-dessus.
- FindCount(item) lit le nombre d'unités d'une pile particulière ; GetFoundItems contient un serial distinct. Cet exemple n'effectue aucun transfert.

```csharp
BuildLoot();
var first = UO.FindList("loot", "ground", 2, -1, false, 5, false);
if (Truth(first == ""))
{
    UO.Print("No matching loot nearby");
    return null;
}
var items = UO.GetFoundItems();
foreach (var item in items)
{
    UO.Print(UO.GetName(item) + " | stack: " + Convert.ToString(UO.FindCount(item)));
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addfindlist-2-rechercher-uniquement-un-article-de-la-couleur-souhaitée-dans-le-sac-à-dos---fonction-script"></a>
#### 2. Rechercher uniquement un article de la couleur souhaitée dans le sac à dos - fonction script

**Paramètres et déroulement de l’exécution :**

- 0x0044 filtres hue ; ce n'est pas serial. backpack recherche le contenu direct du sac à dos. AddObject enregistre l'objet sélectionné sous un nom dans ce runtime.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("colored");
    UO.AddFindList("colored", 0x0EED, 0x0044);
    var first = UO.FindList("colored", "backpack");
    if (Truth(first != ""))
    {
        UO.AddObject("colored_item", first);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addfindlist-3-types-de-corps-et-valeurs-de-notoriété-multiples--classe-de-script"></a>
#### 3. Types de corps et valeurs de notoriété multiples – classe de script

**Paramètres et déroulement de l’exécution :**

- Dans chaque entrée, la couleur manquante signifie n'importe quel hue. La ligne « 5|6 » autorise deux codes de notoriété ; ce filtre exclut les éléments réguliers. La recherche n'attaque ni ne lance Follow.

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
        UO.ClearFindList("watch");
        UO.AddFindList("watch", 0x0190);
        UO.AddFindList("watch", 0x0191);
        var nearby = UO.FindList("watch", "ground", 12, "5|6", true, 10);
        if (Truth(nearby != ""))
        {
            UO.AddObject("watched_mobile", nearby);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-addignorelist"></a>
## UO.AddIgnoreList

[Українська](UO-Topic-search#uo-addignorelist) · [Русский](RU-UO-Topic-search#uo-addignorelist) · [English](EN-UO-Topic-search#uo-addignorelist) · [Deutsch](DE-UO-Topic-search#uo-addignorelist) · [Français](FR-UO-Topic-search#uo-addignorelist) · [Italiano](IT-UO-Topic-search#uo-addignorelist) · [Español](ES-UO-Topic-search#uo-addignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-addignorelist) · [日本語](JA-UO-Topic-search#uo-addignorelist) · [한국어](KO-UO-Topic-search#uo-addignorelist)

<a name="uo-addignorelist-signatures-c"></a>
### Signatures C#

```csharp
void UO.AddIgnoreList(object? arg0, object? arg1);
void UO.AddIgnoreList(object? arg0, object? arg1, object? arg2);
```

Prépare un ensemble nommé d'éléments qui doivent être ignorés lors de la recherche : par exemple, ne sélectionnez pas l'or ou ne sélectionnez pas les éléments d'une certaine couleur. La règle est spécifiée par type et hue, elle s'applique donc à tous les objets appropriés, y compris ceux qui sont apparus plus tard. Après le réglage, activez la numérotation via SelectIgnoreList.

<a name="uo-addignorelist-paramètres"></a>
### Paramètres

- `list` — Nom arbitraire non vide, par exemple "loot_skip". Le nom n'est pas sensible à la casse. Ce n'est pas le nom de l'élément, ni le conteneur serial, ni le nom de FindList.
- `type` - Graphique/type d'un article ou body mobile. Par exemple, 0x0EED est de l'or, 0x0191 est un corps humain féminin. Nombre ou chaîne numérique ("0x0EED", "3821"); -1/autre négatif/0xFFFF - tout type. Les valeurs supérieures à 65535 ne sont pas autorisées. Pour plusieurs type, ajoutez plusieurs règles.
- `color` - Teinte : 0 - non coloré uniquement, 0x0044 - exemple de couleur exacte ; négatif ou 0xFFFF - n'importe lequel. Les valeurs supérieures à 65535 ne sont pas autorisées. Dans Ajouter, la valeur par défaut est 1. Le type et hue au sein d'une même règle sont connectés par une condition AND ; règles différentes - OU.

<a name="uo-addignorelist-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Utiliser sur une ligne séparée sans var result = et sans vérifier =true. La commande modifie le filtre local ; ne renvoie pas le nombre d'éléments et n'envoie rien au serveur.

<a name="uo-addignorelist-comportement"></a>
### Comportement

- S'ajoute à la liste spécifiée par le PREMIER argument, quelle que soit la liste actuellement sélectionnée. Les paires répétées numériquement identiques ne sont pas dupliquées.
- La liste nommée contient les règles graphic/type + hue, et la liste régulière Ignore contient la serial spécifique. Ce sont des filtres différents : ils sont combinés lorsque la recherche les prend en charge. Les objets restent visibles et accessibles pour diriger UseObject/MoveItem ; ce n'est pas Hide ou interdiction d'actions.
- Le nom de la liste n'est pas sensible à la casse ; les espaces de bord sont supprimés. Une liste nommée est active, initialement par défaut. AddIgnoreList ne le sélectionne pas automatiquement. SelectIgnoreList("") désactive uniquement le filtre nommé.
- Les règles s'appliquent aux nouvelles recherches, y compris aux éléments téléchargés APRÈS leur ajout. Le tableau déjà reçu et le résultat précédent FindCount ne sont recalculés qu'après une nouvelle recherche. Ne sélectionnez pas une liste avec la règle -1,-1 sauf si vous souhaitez tout exclure.
- Le filtre prend en compte FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx et les sélections étendues GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, le cas échéant, contourne à la fois serial et type/hue. L'énumération complète GetContent/GetEquipment, GetWorldItems() sans arguments, et l'énumération verbale FindMobile(humain, proche,...) n'utilisent pas ces règles.
- GetIgnoreList renvoie uniquement serial explicitement ajouté ; les lignes de la liste nommée ne sont pas incluses dans ce tableau. IgnoreReset efface l'intégralité du filtre serial, IgnoreOff(serial) supprime une exception serial ; les règles nommées sont conservées. ClearIgnoreList() sans arguments efface les deux vues.
- L'état appartient à l'état général des scripts du profil client ; le changement affecte les autres scripts ayant cet état. Les paramètres sont inclus dans l'instantané enregistré. Après avoir modifié les règles, un autre script peut déjà effectuer une recherche avec l'instantané précédemment pris - la prochaine recherche verra la mise à jour.

<a name="uo-addignorelist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-addignorelist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.AddIgnoreList");
UO.AddIgnoreList("simple_skip", 0x0EED);
```

<a name="uo-addignorelist-1-évitez-toutes-les-piles-dor-lors-de-la-recherche-sur-le-terrain---script-direct"></a>
#### 1. Évitez toutes les piles d'or lors de la recherche sur le terrain - script direct

**Paramètres et déroulement de l’exécution :**

- loot_skip — définit le nom. La couleur manquante signifie n'importe quel hue. FindType renvoie la chaîne hexadécimale ID ou la chaîne vide ; ici, le résultat est stocké sous next_loot et l'élément n'est pas déplacé. La recherche d'un terrain peut également trouver mobile.

```csharp
UO.AddIgnoreList("loot_skip", 0x0EED);
UO.SelectIgnoreList("loot_skip");
var item = UO.FindType(-1, -1, "ground");
if (Truth(item == ""))
{
    UO.Print("No unignored ground object found");
    return null;
}
UO.AddObject("next_loot", item);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addignorelist-2-exclure-une-seule-couleur-de-la-robe---fonction-script"></a>
#### 2. Exclure une seule couleur de la robe - fonction script

**Paramètres et déroulement de l’exécution :**

- Robes 0x1F03 - graphic ; 0x0044 est un exemple de couleur protégée. Robu d'une autre recherche hue le permet. Il s'agit d'une protection contre la sélection par recherche filtrante, et non contre le MoveItem direct par le ID connu.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddIgnoreList("keep_colored", 0x1F03, 0x0044);
    UO.SelectIgnoreList("keep_colored");
    var robe = UO.FindType(0x1F03, -1, "backpack");
    if (Truth(robe != ""))
    {
        UO.AddObject("candidate_robe", robe);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addignorelist-3-créez-deux-ensembles-indépendants-et-incluez-en-un--la-classe-de-script"></a>
#### 3. Créez deux ensembles indépendants et incluez-en un : la classe de script

**Paramètres et déroulement de l’exécution :**

- Les règles sont stockées dans les deux listes. Pour exclure à la fois l'or et les robes, ajoutez les deux type à la même liste.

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
        UO.AddIgnoreList("skip_gold", 0x0EED);
        UO.AddIgnoreList("skip_robes", 0x1F03);
        UO.SelectIgnoreList("skip_gold");
        UO.SelectIgnoreList("skip_robes");
        return null;
    }
}
```

---

<a name="uo-clearbadlocationlist"></a>
## UO.ClearBadLocationList

[Українська](UO-Topic-search#uo-clearbadlocationlist) · [Русский](RU-UO-Topic-search#uo-clearbadlocationlist) · [English](EN-UO-Topic-search#uo-clearbadlocationlist) · [Deutsch](DE-UO-Topic-search#uo-clearbadlocationlist) · [Français](FR-UO-Topic-search#uo-clearbadlocationlist) · [Italiano](IT-UO-Topic-search#uo-clearbadlocationlist) · [Español](ES-UO-Topic-search#uo-clearbadlocationlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearbadlocationlist) · [日本語](JA-UO-Topic-search#uo-clearbadlocationlist) · [한국어](KO-UO-Topic-search#uo-clearbadlocationlist)

<a name="uo-clearbadlocationlist-signatures-c"></a>
### Signatures C#

```csharp
void UO.ClearBadLocationList();
```

Supprime toutes les paires enregistrées par SetBadLocation.

<a name="uo-clearbadlocationlist-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-clearbadlocationlist-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ou le nombre d'étapes.

<a name="uo-clearbadlocationlist-comportement"></a>
### Comportement

- Ne change pas la carte, les personnages ou les obstacles sur le serveur. Seule la liste d'exécution de l'application est effacée.
- Le tableau de chemins déjà reçu et l'instantané des interdictions de l'itinéraire en cours ne sont pas modifiés. Pour un nouveau résultat, répétez la demande de chemin ou recommencez le mouvement. La liste SetBadObject est effacée séparément.

<a name="uo-clearbadlocationlist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-clearbadlocationlist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClearBadLocationList");
UO.ClearBadLocationList();
```

<a name="uo-clearbadlocationlist-1-clear-list---direct-script"></a>
#### 1. Clear list - direct script

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas de paramètres.
- Il n'y a pas de valeur de retour.

```csharp
UO.ClearBadLocationList();
```

<a name="uo-clearbadlocationlist-2-démarrer-un-nouvel-ensemble-dinterdictions---fonction-de-script"></a>
#### 2. Démarrer un nouvel ensemble d'interdictions - fonction de script

**Paramètres et déroulement de l’exécution :**

- Tout d'abord, les paires précédentes sont supprimées, puis une nouvelle est ajoutée.
- Il ne s’agit pas d’un obstacle physique ni d’un changement de carte client.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadLocationList();
    UO.SetBadLocation(1445, 1690);
    return null;
}
```

<a name="uo-clearbadlocationlist-3-répéter-le-calcul-après-le-nettoyage---classe-de-scénario"></a>
#### 3. Répéter le calcul après le nettoyage - classe de scénario

**Paramètres et déroulement de l’exécution :**

- L'objectif est de quatre cellules à l'est, Optimized=true, Accuracy=0.
- Un tableau vide après l'effacement peut être dû à une obstruction courante ou à une limite de recherche.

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
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
        if (Truth(ArrayLength(path) == 0))
        {
            UO.Print("No complete path under current constraints");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-clearbadobjectlist"></a>
## UO.ClearBadObjectList

[Українська](UO-Topic-search#uo-clearbadobjectlist) · [Русский](RU-UO-Topic-search#uo-clearbadobjectlist) · [English](EN-UO-Topic-search#uo-clearbadobjectlist) · [Deutsch](DE-UO-Topic-search#uo-clearbadobjectlist) · [Français](FR-UO-Topic-search#uo-clearbadobjectlist) · [Italiano](IT-UO-Topic-search#uo-clearbadobjectlist) · [Español](ES-UO-Topic-search#uo-clearbadobjectlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearbadobjectlist) · [日本語](JA-UO-Topic-search#uo-clearbadobjectlist) · [한국어](KO-UO-Topic-search#uo-clearbadobjectlist)

<a name="uo-clearbadobjectlist-signatures-c"></a>
### Signatures C#

```csharp
void UO.ClearBadObjectList();
```

Supprime toutes les règles type/hue/radius ajoutées par SetBadObject dans le runtime actuel.

<a name="uo-clearbadobjectlist-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-clearbadobjectlist-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ou le nombre d'étapes.

<a name="uo-clearbadobjectlist-comportement"></a>
### Comportement

- Il n'y a pas de paramètres. Rappeler lorsque la liste est vide est sûr.
- Ne nettoie pas SetBadLocation et n’élimine pas les obstructions naturelles. Une nouvelle demande de mouvement ou de chemin utilise la liste effacée ; l'itinéraire précédemment démarré enregistre son propre instantané.

<a name="uo-clearbadobjectlist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-clearbadobjectlist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClearBadObjectList");
UO.ClearBadObjectList();
```

<a name="uo-clearbadobjectlist-1-réinitialiser-les-règles-darticle---script-direct"></a>
#### 1. Réinitialiser les règles d'article - Script direct

**Paramètres et déroulement de l’exécution :**

- Il n’y a pas d’arguments ; l'appel est enregistré sur une ligne distincte.
- Il n'y a aucun résultat true/false et il n'y a pas de nombre de règles supprimées.

```csharp
UO.ClearBadObjectList();
```

<a name="uo-clearbadobjectlist-2-remplacer-lensemble-de-règles---fonction-de-script"></a>
#### 2. Remplacer l'ensemble de règles - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Après l'effacement, seul type=0x398C de n'importe quelle couleur est ajouté.
- Radius=2 exclut un carré 5×5 autour des éléments appropriés dans l'itinéraire suivant.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, -1, 2);
    return null;
}
```

<a name="uo-clearbadobjectlist-3-recalculer-le-chemin-après-réinitialisation-complète-des-interdictions-dapplication---classe-de-script"></a>
#### 3. Recalculer le chemin après réinitialisation complète des interdictions d'application - classe de script

**Paramètres et déroulement de l’exécution :**

- Les deux listes sont indépendantes : les deux commandes sont appelées pour réinitialiser les deux.
- Les trois carrés à l’est sont un exemple de cible. La praticabilité de la carte, l'altitude et la limite de recherche sont préservées ; un tableau vide est toujours un résultat valide.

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
        UO.ClearBadObjectList();
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-clearfindlist"></a>
## UO.ClearFindList

[Українська](UO-Topic-search#uo-clearfindlist) · [Русский](RU-UO-Topic-search#uo-clearfindlist) · [English](EN-UO-Topic-search#uo-clearfindlist) · [Deutsch](DE-UO-Topic-search#uo-clearfindlist) · [Français](FR-UO-Topic-search#uo-clearfindlist) · [Italiano](IT-UO-Topic-search#uo-clearfindlist) · [Español](ES-UO-Topic-search#uo-clearfindlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearfindlist) · [日本語](JA-UO-Topic-search#uo-clearfindlist) · [한국어](KO-UO-Topic-search#uo-clearfindlist)

<a name="uo-clearfindlist-signatures-c"></a>
### Signatures C#

```csharp
void UO.ClearFindList();
void UO.ClearFindList(object? arg0);
```

Supprime les définitions d'un ensemble de recherche nommé ou de tous les ensembles AddFindList du runtime actuel. Utilisé avant de reconfigurer les filtres pour empêcher l’accumulation de règles.

<a name="uo-clearfindlist-paramètres"></a>
### Paramètres

- `list` — Le nom de l'ensemble de règles, par exemple "butin". Passez la chaîne sans le | : ce caractère est utilisé comme séparateur au sein de l'enregistrement. Le nom n'est pas sensible à la casse. Il ne s'agit pas d'un conteneur serial ou d'un tableau d'éléments trouvés. Si l'argument est manquant, TOUTES les définitions de AddFindList dans ce runtime sont supprimées.

<a name="uo-clearfindlist-valeur-de-retour"></a>
### Valeur de retour

void : Aucune valeur de retour. N'attribuez pas l'appel à une variable et ne le testez pas sur true/1. L'état des définitions peut être déduit UO.InfoFindList() ; la recherche elle-même est lancée séparément via UO.FindList().

<a name="uo-clearfindlist-comportement"></a>
### Comportement

- Les définitions sont dans l'état d'exécution du script donné. Un autre environnement d'exécution indépendant possède son propre ensemble ; la fermeture de la fenêtre IDE n'efface pas ces règles. Il ne s'agit pas d'un fichier de paramètres ni d'une liste d'objets de jeu globaux.
- AddFindList ajoute l'entrée à la fin ; les répétitions ne sont pas supprimées. Pour réapprovisionner votre kit, appelez d'abord ClearFindList("name"). La modification des définitions n'efface pas les FindItem/FindCount/GetFoundItems qui ont déjà été reçus.
- L'enregistrement stocke les champs de texte. Le littéral numérique 0x0EED est stocké sous "3821", la chaîne "0x0EED" est stockée sous "0x0EED". La recherche convertit les deux options en nombre et DeleteFindList compare le texte stocké. Utilisez le même formulaire lors de l’ajout et de la suppression.
- Le nom inconnu dans FindList n'est pas un ensemble enregistré vide : le moteur tente de l'analyser comme une liste de types numériques. Un nom non numérique provoque une erreur de conversion. Après avoir supprimé la dernière entrée, créez un nouvel ensemble avant de rechercher ce nom.
- Un nom inexistant est en sécurité : rien n'est supprimé. La commande ne supprime pas les éléments du jeu, n'efface pas Ignore et n'annule pas le mouvement.

<a name="uo-clearfindlist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-clearfindlist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClearFindList");
UO.ClearFindList();
```

<a name="uo-clearfindlist-1-reconfiguration-dun-ensemble---script-direct"></a>
#### 1. Reconfiguration d'un ensemble - script direct

**Paramètres et déroulement de l’exécution :**

- À l’intérieur de BuildLoot, seul le butin est effacé. Les autres ensembles nommés de ce script sont conservés.

```csharp
BuildLoot();
BuildLoot();
UO.InfoFindList();

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}
```

<a name="uo-clearfindlist-2-remplacer-lensemble-saisonnier-conserver-la-fonction-de-script-de-rechange"></a>
#### 2. Remplacer l'ensemble saisonnier, conserver la fonction de script de rechange

**Paramètres et déroulement de l’exécution :**

- Le registre SEASON n'est pas important. il reste des réserves ; en saison, il n'y a désormais que les nouveaux type/hue. Après le nettoyage, l'enregistrement est d'abord ajouté, puis la recherche par nom est autorisée.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddFindList("reserve", 0x0EED);
    UO.AddFindList("season", 0x0F7A);
    UO.ClearFindList("SEASON");
    UO.AddFindList("season", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

<a name="uo-clearfindlist-3-réinitialisation-complète-avant-le-nouveau-mode-script---classe-de-script"></a>
#### 3. Réinitialisation complète avant le nouveau mode script - classe de script

**Paramètres et déroulement de l’exécution :**

- ClearFindList() affecte toutes les définitions du runtime actuel, donc un formulaire auto-nommé est généralement préférable pour une procédure de bibliothèque.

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
        UO.AddFindList("old_loot", 0x0EED);
        UO.AddFindList("old_watch", 0x0190);
        UO.AddFindList("old_watch", 0x0191);
        UO.ClearFindList();
        UO.AddFindList("current", 0x0F7A, -1);
        var found = UO.FindList("current", "backpack");
        if (Truth(found != ""))
        {
            UO.AddObject("current_supply", found);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-clearignorelist"></a>
## UO.ClearIgnoreList

[Українська](UO-Topic-search#uo-clearignorelist) · [Русский](RU-UO-Topic-search#uo-clearignorelist) · [English](EN-UO-Topic-search#uo-clearignorelist) · [Deutsch](DE-UO-Topic-search#uo-clearignorelist) · [Français](FR-UO-Topic-search#uo-clearignorelist) · [Italiano](IT-UO-Topic-search#uo-clearignorelist) · [Español](ES-UO-Topic-search#uo-clearignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearignorelist) · [日本語](JA-UO-Topic-search#uo-clearignorelist) · [한국어](KO-UO-Topic-search#uo-clearignorelist)

<a name="uo-clearignorelist-signatures-c"></a>
### Signatures C#

```csharp
void UO.ClearIgnoreList();
void UO.ClearIgnoreList(object? arg0);
```

Réinitialise les exceptions de recherche. Avec un nom - un seul ensemble type/hue. Aucun argument - tous les ensembles nommés et tous les serial ajoutés via Ignore. Il est utile de démarrer un nouveau tri avec des règles claires.

<a name="uo-clearignorelist-paramètres"></a>
### Paramètres

- `list` — Nom arbitraire non vide, par exemple "loot_skip". Le nom n'est pas sensible à la casse. Ce n'est pas le nom de l'élément, ni le conteneur serial, ni le nom de FindList. Facultatif. Son absence signifie une réinitialisation générale, et pas seulement de la liste active.

<a name="uo-clearignorelist-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Utiliser sur une ligne séparée sans var result = et sans vérifier =true. La commande modifie le filtre local ; ne renvoie pas le nombre d'éléments et n'envoie rien au serveur.

<a name="uo-clearignorelist-comportement"></a>
### Comportement

- ClearIgnoreList("name") est équivalent en résultat à DeleteIgnoreList("name"). Une chaîne vide n'est pas autorisée ici ; pour désactiver sans supprimer, utilisez SelectIgnoreList("").
- La liste nommée contient les règles graphic/type + hue, et la liste régulière Ignore contient la serial spécifique. Ce sont des filtres différents : ils sont combinés lorsque la recherche les prend en charge. Les objets restent visibles et accessibles pour diriger UseObject/MoveItem ; ce n'est pas Hide ou interdiction d'actions.
- Le nom de la liste n'est pas sensible à la casse ; les espaces de bord sont supprimés. Une liste nommée est active, initialement par défaut. AddIgnoreList ne le sélectionne pas automatiquement. SelectIgnoreList("") désactive uniquement le filtre nommé.
- Les règles s'appliquent aux nouvelles recherches, y compris aux éléments téléchargés APRÈS leur ajout. Le tableau déjà reçu et le résultat précédent FindCount ne sont recalculés qu'après une nouvelle recherche. Ne sélectionnez pas une liste avec la règle -1,-1 sauf si vous souhaitez tout exclure.
- Le filtre prend en compte FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx et les sélections étendues GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, le cas échéant, contourne à la fois serial et type/hue. L'énumération complète GetContent/GetEquipment, GetWorldItems() sans arguments, et l'énumération verbale FindMobile(humain, proche,...) n'utilisent pas ces règles.
- GetIgnoreList renvoie uniquement serial explicitement ajouté ; les lignes de la liste nommée ne sont pas incluses dans ce tableau. IgnoreReset efface l'intégralité du filtre serial, IgnoreOff(serial) supprime une exception serial ; les règles nommées sont conservées. ClearIgnoreList() sans arguments efface les deux vues.
- L'état appartient à l'état général des scripts du profil client ; le changement affecte les autres scripts ayant cet état. Les paramètres sont inclus dans l'instantané enregistré. Après avoir modifié les règles, un autre script peut déjà effectuer une recherche avec l'instantané précédemment pris - la prochaine recherche verra la mise à jour.

<a name="uo-clearignorelist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-clearignorelist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClearIgnoreList");
UO.ClearIgnoreList();
```

<a name="uo-clearignorelist-1-effacer-lensemble-temporaire-conserver-le-reste---script-direct"></a>
#### 1. Effacer l'ensemble temporaire, conserver le reste - script direct

**Paramètres et déroulement de l’exécution :**

- Supprimé temporairement, Keep continue d'exclure les robes. La liste régulière serial n'est pas effacée.

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.AddIgnoreList("keep", 0x1F03);
UO.ClearIgnoreList("temporary");
UO.SelectIgnoreList("keep");
```

<a name="uo-clearignorelist-2-démarrer-la-recherche-sans-exceptions-précédentes---fonction-de-script"></a>
#### 2. Démarrer la recherche sans exceptions précédentes - fonction de script

**Paramètres et déroulement de l’exécution :**

- Sans arguments, les deux types d'exceptions sont levées. Les anciennes variables/tableaux ne sont pas effacés. Le nouveau FindType régénère le résultat.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearIgnoreList();
    var item = UO.FindType(0x0EED, -1, "ground");
    if (Truth(item != ""))
    {
        UO.AddObject("fresh_gold", item);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clearignorelist-3-remplacer-le-contenu-de-lensemble---classe-de-script"></a>
#### 3. Remplacer le contenu de l'ensemble - Classe de script

**Paramètres et déroulement de l’exécution :**

- Les anciennes règles de tri ont été supprimées avant que de nouvelles soient ajoutées : tout l'or et uniquement la coloration 0x0044 sur la robe. Entre des commandes distinctes, un autre script peut voir un état intermédiaire.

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
        UO.ClearIgnoreList("sorting");
        UO.AddIgnoreList("sorting", 0x0EED);
        UO.AddIgnoreList("sorting", 0x1F03, 0x0044);
        UO.SelectIgnoreList("sorting");
        return null;
    }
}
```

---

<a name="uo-count"></a>
## UO.Count

[Українська](UO-Topic-search#uo-count) · [Русский](RU-UO-Topic-search#uo-count) · [English](EN-UO-Topic-search#uo-count) · [Deutsch](DE-UO-Topic-search#uo-count) · [Français](FR-UO-Topic-search#uo-count) · [Italiano](IT-UO-Topic-search#uo-count) · [Español](ES-UO-Topic-search#uo-count) · [繁體中文](ZH-TW-UO-Topic-search#uo-count) · [日本語](JA-UO-Topic-search#uo-count) · [한국어](KO-UO-Topic-search#uo-count)

<a name="uo-count-signatures-c"></a>
### Signatures C#

```csharp
int UO.Count(object? arg0);
int UO.Count(object? arg0, object? arg1);
int UO.Count(object? arg0, object? arg1, object? arg2);
```

Effectue une recherche et résume les unités des éléments trouvés.

<a name="uo-count-paramètres"></a>
### Paramètres

- `type` - Graphique/type d'un élément (par exemple 0x0EED), pas serial. -1 ou 0xFFFF - n'importe quel type.
- `ObjType` - Graphique/type d'un élément (par exemple 0x0EED), pas serial. -1 ou 0xFFFF - n'importe quel type.
- `color` — Teinte de l'élément ; -1 ou 0xFFFF - n'importe quelle couleur. Dans Count(type) et CountGround(type), la valeur par défaut est 1.
- `Color` — Teinte de l'élément ; -1 ou 0xFFFF - n'importe quelle couleur. Dans Count(type) et CountGround(type), la valeur par défaut est 1.
- `container` - Dans Count(type,color,container) : my ou numérique -1 - tous les éléments dont le propriétaire racine est self (y compris l'équipement et les sacs imbriqués) ; backpack/serial — le contenu du conteneur spécifié est récursif ; UO.Ground(), explicite 0/"0", ground ou 1 - objets et Mobile au sol. Dans CountEx, les numériques -1 et 0xFFFFFFFF signifient également le sol, mais le concret serial ne signifie que le contenu direct. CountEx prend backpack et nomme AddObject ; un nom inconnu provoque une erreur de script. Vérifiez le serial résultant avant d'appeler : un null explicite sélectionne le sol plutôt que le conteneur manquant.
- `Container` - Dans Count(type,color,container) : my ou numérique -1 - tous les éléments dont le propriétaire racine est self (y compris l'équipement et les sacs imbriqués) ; backpack/serial — le contenu du conteneur spécifié est récursif ; UO.Ground(), explicite 0/"0", ground ou 1 - objets et Mobile au sol. Dans CountEx, les numériques -1 et 0xFFFFFFFF signifient également le sol, mais le concret serial ne signifie que le contenu direct. CountEx prend backpack et nomme AddObject ; un nom inconnu provoque une erreur de script. Vérifiez le serial résultant avant d'appeler : un null explicite sélectionne le sol plutôt que le conteneur manquant.

<a name="uo-count-valeur-de-retour"></a>
### Valeur de retour

int — somme max(1, Montant) des éléments trouvés ; Chaque mobile ajoute 1. 0 aucune correspondance. Il s'agit du nombre d'unités et non du nombre de piles. FindItem, FindCount, FindFullQuantity et GetFoundItems sont mis à jour en même temps.

<a name="uo-count-comportement"></a>
### Comportement

- Count, avec un ou deux arguments, recherche les éléments appartenant à self, y compris l'équipement et les sacs imbriqués. CountGround recherche toujours un terrain, y compris les mobiles correspondants, mais excluant self.
- Count(type,color,serial) contourne les sacs imbriqués, CountEx(type,color,serial) - uniquement le contenu direct. Les contraintes FindDistance/FindVertical s'appliquent au terrain ; Ignore s'applique aux objets trouvés.
- Le résultat dépend du contenu des conteneurs déjà reçus. Il n’y a pas d’ouverture automatique ni de demande de serveur pour un inventaire complet.

<a name="uo-count-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-count-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Count(0x0EED, -1, "backpack");
UO.Print("Count: " + Convert.ToString(result));
```

<a name="uo-count-1-calculer-les-unités-dor---script-direct"></a>
#### 1. Calculer les unités d'or - script direct

**Paramètres et déroulement de l’exécution :**

- type=0x0EED, couleur=-1. Zone - sac à dos ; considérons la différence de récursivité Count/CountEx.
- Un pied de 1000 dast unités = 1000, pas 1.

```csharp
var units = UO.Count(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

<a name="uo-count-2-afficher-les-unités-et-le-nombre-dobjets-séparément---fonction-de-script"></a>
#### 2. Afficher les unités et le nombre d'objets séparément - Fonction de script

**Paramètres et déroulement de l’exécution :**

- FindCount est lu immédiatement après Count, avant une autre recherche.
- Deux piles de 50 donnent des objets 2 et des unités 100.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.Count(0x0EED, -1, "backpack");
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="uo-count-3-continuer-seulement-sil-y-a-suffisamment-de-quantité---classe-de-scénario"></a>
#### 3. Continuer seulement s'il y a suffisamment de quantité - classe de scénario

**Paramètres et déroulement de l’exécution :**

- 100 est le seuil d'unités dans cet exemple.
- Il s'agit d'une vérification instantanée et non d'une réservation d'articles. Les quantités peuvent changer entre la révision et le transfert.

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
        var units = UO.Count(0x0EED, -1, "backpack");
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-countex"></a>
## UO.CountEx

[Українська](UO-Topic-search#uo-countex) · [Русский](RU-UO-Topic-search#uo-countex) · [English](EN-UO-Topic-search#uo-countex) · [Deutsch](DE-UO-Topic-search#uo-countex) · [Français](FR-UO-Topic-search#uo-countex) · [Italiano](IT-UO-Topic-search#uo-countex) · [Español](ES-UO-Topic-search#uo-countex) · [繁體中文](ZH-TW-UO-Topic-search#uo-countex) · [日本語](JA-UO-Topic-search#uo-countex) · [한국어](KO-UO-Topic-search#uo-countex)

<a name="uo-countex-signatures-c"></a>
### Signatures C#

```csharp
int UO.CountEx(object? arg0, object? arg1, object? arg2);
```

Effectue une recherche et résume les unités des éléments trouvés.

<a name="uo-countex-paramètres"></a>
### Paramètres

- `type` - Graphique/type d'un élément (par exemple 0x0EED), pas serial. -1 ou 0xFFFF - n'importe quel type.
- `ObjType` - Graphique/type d'un élément (par exemple 0x0EED), pas serial. -1 ou 0xFFFF - n'importe quel type.
- `color` — Teinte de l'élément ; -1 ou 0xFFFF - n'importe quelle couleur. Dans Count(type) et CountGround(type), la valeur par défaut est 1.
- `Color` — Teinte de l'élément ; -1 ou 0xFFFF - n'importe quelle couleur. Dans Count(type) et CountGround(type), la valeur par défaut est 1.
- `container` - Dans Count(type,color,container) : my ou numérique -1 - tous les éléments dont le propriétaire racine est self (y compris l'équipement et les sacs imbriqués) ; backpack/serial — le contenu du conteneur spécifié est récursif ; UO.Ground(), explicite 0/"0", ground ou 1 - objets et Mobile au sol. Dans CountEx, les numériques -1 et 0xFFFFFFFF signifient également le sol, mais le concret serial ne signifie que le contenu direct. CountEx prend backpack et nomme AddObject ; un nom inconnu provoque une erreur de script. Vérifiez le serial résultant avant d'appeler : un null explicite sélectionne le sol plutôt que le conteneur manquant.
- `Container` - Dans Count(type,color,container) : my ou numérique -1 - tous les éléments dont le propriétaire racine est self (y compris l'équipement et les sacs imbriqués) ; backpack/serial — le contenu du conteneur spécifié est récursif ; UO.Ground(), explicite 0/"0", ground ou 1 - objets et Mobile au sol. Dans CountEx, les numériques -1 et 0xFFFFFFFF signifient également le sol, mais le concret serial ne signifie que le contenu direct. CountEx prend backpack et nomme AddObject ; un nom inconnu provoque une erreur de script. Vérifiez le serial résultant avant d'appeler : un null explicite sélectionne le sol plutôt que le conteneur manquant.

<a name="uo-countex-valeur-de-retour"></a>
### Valeur de retour

int — somme max(1, Montant) des éléments trouvés ; Chaque mobile ajoute 1. 0 aucune correspondance. Il s'agit du nombre d'unités et non du nombre de piles. FindItem, FindCount, FindFullQuantity et GetFoundItems sont mis à jour en même temps.

<a name="uo-countex-comportement"></a>
### Comportement

- Count, avec un ou deux arguments, recherche les éléments appartenant à self, y compris l'équipement et les sacs imbriqués. CountGround recherche toujours un terrain, y compris les mobiles correspondants, mais excluant self.
- Count(type,color,serial) contourne les sacs imbriqués, CountEx(type,color,serial) - uniquement le contenu direct. Les contraintes FindDistance/FindVertical s'appliquent au terrain ; Ignore s'applique aux objets trouvés.
- Le résultat dépend du contenu des conteneurs déjà reçus. Il n’y a pas d’ouverture automatique ni de demande de serveur pour un inventaire complet.

<a name="uo-countex-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-countex-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.CountEx(0x0EED, -1, "backpack");
UO.Print("CountEx: " + Convert.ToString(result));
```

<a name="uo-countex-1-calculer-les-unités-dor---script-direct"></a>
#### 1. Calculer les unités d'or - script direct

**Paramètres et déroulement de l’exécution :**

- type=0x0EED, couleur=-1. Zone - sac à dos ; considérons la différence de récursivité Count/CountEx.
- Un pied de 1000 dast unités = 1000, pas 1.

```csharp
var units = UO.CountEx(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

<a name="uo-countex-2-afficher-les-unités-et-le-nombre-dobjets-séparément---fonction-de-script"></a>
#### 2. Afficher les unités et le nombre d'objets séparément - Fonction de script

**Paramètres et déroulement de l’exécution :**

- FindCount est lu immédiatement après Count, avant une autre recherche.
- Deux piles de 50 donnent des objets 2 et des unités 100.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.CountEx(0x0EED, -1, "backpack");
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="uo-countex-3-continuer-seulement-sil-y-a-suffisamment-de-quantité---classe-de-scénario"></a>
#### 3. Continuer seulement s'il y a suffisamment de quantité - classe de scénario

**Paramètres et déroulement de l’exécution :**

- 100 est le seuil d'unités dans cet exemple.
- Il s'agit d'une vérification instantanée et non d'une réservation d'articles. Les quantités peuvent changer entre la révision et le transfert.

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
        var units = UO.CountEx(0x0EED, -1, "backpack");
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-countground"></a>
## UO.CountGround

[Українська](UO-Topic-search#uo-countground) · [Русский](RU-UO-Topic-search#uo-countground) · [English](EN-UO-Topic-search#uo-countground) · [Deutsch](DE-UO-Topic-search#uo-countground) · [Français](FR-UO-Topic-search#uo-countground) · [Italiano](IT-UO-Topic-search#uo-countground) · [Español](ES-UO-Topic-search#uo-countground) · [繁體中文](ZH-TW-UO-Topic-search#uo-countground) · [日本語](JA-UO-Topic-search#uo-countground) · [한국어](KO-UO-Topic-search#uo-countground)

<a name="uo-countground-signatures-c"></a>
### Signatures C#

```csharp
int UO.CountGround(object? arg0);
int UO.CountGround(object? arg0, object? arg1);
```

Effectue une recherche et résume les unités des éléments trouvés.

<a name="uo-countground-paramètres"></a>
### Paramètres

- `type` - Graphique/type d'un élément (par exemple 0x0EED), pas serial. -1 ou 0xFFFF - n'importe quel type.
- `ObjType` - Graphique/type d'un élément (par exemple 0x0EED), pas serial. -1 ou 0xFFFF - n'importe quel type.
- `color` — Teinte de l'élément ; -1 ou 0xFFFF - n'importe quelle couleur. Dans Count(type) et CountGround(type), la valeur par défaut est 1.
- `Color` — Teinte de l'élément ; -1 ou 0xFFFF - n'importe quelle couleur. Dans Count(type) et CountGround(type), la valeur par défaut est 1.

<a name="uo-countground-valeur-de-retour"></a>
### Valeur de retour

int — somme max(1, Montant) des éléments trouvés ; Chaque mobile ajoute 1. 0 aucune correspondance. Il s'agit du nombre d'unités et non du nombre de piles. FindItem, FindCount, FindFullQuantity et GetFoundItems sont mis à jour en même temps.

<a name="uo-countground-comportement"></a>
### Comportement

- Count, avec un ou deux arguments, recherche les éléments appartenant à self, y compris l'équipement et les sacs imbriqués. CountGround recherche toujours un terrain, y compris les mobiles correspondants, mais excluant self.
- Count(type,color,serial) contourne les sacs imbriqués, CountEx(type,color,serial) - uniquement le contenu direct. Les contraintes FindDistance/FindVertical s'appliquent au terrain ; Ignore s'applique aux objets trouvés.
- Le résultat dépend du contenu des conteneurs déjà reçus. Il n’y a pas d’ouverture automatique ni de demande de serveur pour un inventaire complet.

<a name="uo-countground-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-countground-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.CountGround(0x0EED, -1);
UO.Print("CountGround: " + Convert.ToString(result));
```

<a name="uo-countground-1-calculer-les-unités-dor---script-direct"></a>
#### 1. Calculer les unités d'or - script direct

**Paramètres et déroulement de l’exécution :**

- type=0x0EED, couleur=-1. La zone est le terrain à côté du personnage.
- Un pied de 1000 dast unités = 1000, pas 1.

```csharp
var units = UO.CountGround(0x0EED, -1);
UO.Print("Units: " + Convert.ToString(units));
```

<a name="uo-countground-2-afficher-les-unités-et-le-nombre-dobjets-séparément---fonction-de-script"></a>
#### 2. Afficher les unités et le nombre d'objets séparément - Fonction de script

**Paramètres et déroulement de l’exécution :**

- FindCount est lu immédiatement après Count, avant une autre recherche.
- Deux piles de 50 donnent des objets 2 et des unités 100.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.CountGround(0x0EED, -1);
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="uo-countground-3-continuer-seulement-sil-y-a-suffisamment-de-quantité---classe-de-scénario"></a>
#### 3. Continuer seulement s'il y a suffisamment de quantité - classe de scénario

**Paramètres et déroulement de l’exécution :**

- 100 est le seuil d'unités dans cet exemple.
- Il s'agit d'une vérification instantanée et non d'une réservation d'articles. Les quantités peuvent changer entre la révision et le transfert.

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
        var units = UO.CountGround(0x0EED, -1);
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-deletefindlist"></a>
## UO.DeleteFindList

[Українська](UO-Topic-search#uo-deletefindlist) · [Русский](RU-UO-Topic-search#uo-deletefindlist) · [English](EN-UO-Topic-search#uo-deletefindlist) · [Deutsch](DE-UO-Topic-search#uo-deletefindlist) · [Français](FR-UO-Topic-search#uo-deletefindlist) · [Italiano](IT-UO-Topic-search#uo-deletefindlist) · [Español](ES-UO-Topic-search#uo-deletefindlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-deletefindlist) · [日本語](JA-UO-Topic-search#uo-deletefindlist) · [한국어](KO-UO-Topic-search#uo-deletefindlist)

<a name="uo-deletefindlist-signatures-c"></a>
### Signatures C#

```csharp
void UO.DeleteFindList(object? arg0);
void UO.DeleteFindList(object? arg0, object? arg1);
void UO.DeleteFindList(object? arg0, object? arg1, object? arg2);
```

Supprime toutes les définitions qui correspondent au préfixe list, list/type ou list/type/color spécifié. Vous permet de supprimer un type d'élément ou un hue spécifique, tout en conservant le reste des règles définies.

<a name="uo-deletefindlist-paramètres"></a>
### Paramètres

- `list` — Le nom de l'ensemble de règles, par exemple "butin". Passez la chaîne sans le | : ce caractère est utilisé comme séparateur au sein de l'enregistrement. Le nom n'est pas sensible à la casse. Il ne s'agit pas d'un conteneur serial ou d'un tableau d'éléments trouvés.
- `type` - Graphique/type d'un élément ou body mobile, pas son serial. Généralement int 0..65535, y compris 0x0EED ; -1 ou 0xFFFF signifie n'importe quel type lors de la recherche. Fournissez une valeur par entrée. Plusieurs types sont ajoutés par des appels séparés. Pour supprimer, le texte du champ est comparé ; sauter supprime toutes les entrées de nom.
- `color` — Teinte d'un objet/corps, pas RGB. int 0..65535; 0 - régulier hue 0, -1 ou 0xFFFF - n'importe lequel. Dans AddFindList, sauter la couleur signifie n'importe quel hue lors de la recherche. Pour la suppression, il s'agit d'un champ littéral, pas d'un caractère générique : -1 supprime uniquement les entrées avec -1 explicitement stockées. L'omission de la couleur supprime toutes les entrées de liste/type indépendamment de hue.

<a name="uo-deletefindlist-valeur-de-retour"></a>
### Valeur de retour

void : Aucune valeur de retour. N'attribuez pas l'appel à une variable et ne le testez pas sur true/1. L'état des définitions peut être déduit UO.InfoFindList() ; la recherche elle-même est lancée séparément via UO.FindList().

<a name="uo-deletefindlist-comportement"></a>
### Comportement

- Les définitions sont dans l'état d'exécution du script donné. Un autre environnement d'exécution indépendant possède son propre ensemble ; la fermeture de la fenêtre IDE n'efface pas ces règles. Il ne s'agit pas d'un fichier de paramètres ni d'une liste d'objets de jeu globaux.
- AddFindList ajoute l'entrée à la fin ; les répétitions ne sont pas supprimées. Pour réapprovisionner votre kit, appelez d'abord ClearFindList("name"). La modification des définitions n'efface pas les FindItem/FindCount/GetFoundItems qui ont déjà été reçus.
- L'enregistrement stocke les champs de texte. Le littéral numérique 0x0EED est stocké sous "3821", la chaîne "0x0EED" est stockée sous "0x0EED". La recherche convertit les deux options en nombre et DeleteFindList compare le texte stocké. Utilisez le même formulaire lors de l’ajout et de la suppression.
- Le nom inconnu dans FindList n'est pas un ensemble enregistré vide : le moteur tente de l'analyser comme une liste de types numériques. Un nom non numérique provoque une erreur de conversion. Après avoir supprimé la dernière entrée, créez un nouvel ensemble avant de rechercher ce nom.
- DeleteFindList(list,type,-1) ne supprime pas l'enregistrement à deux paramètres AddFindList(list,type) : il ne possède pas de troisième champ. Les doublons correspondants sont tous supprimés ; une correspondance inexistante ne change rien.

<a name="uo-deletefindlist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-deletefindlist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.AddFindList("simple_loot", 0x0EED);
UO.Print("Calling UO.DeleteFindList");
UO.DeleteFindList("simple_loot");
```

<a name="uo-deletefindlist-1-exclure-toutes-les-couleurs-du-même-type---script-direct"></a>
#### 1. Exclure toutes les couleurs du même type - script direct

**Paramètres et déroulement de l’exécution :**

- Deux arguments suppriment les deux entrées dorées : à la fois hue et hue 0x0044.

```csharp
UO.ClearFindList("loot");
UO.AddFindList("loot", 0x0EED, -1);
UO.AddFindList("loot", 0x0EED, 0x0044);
UO.AddFindList("loot", 0x0F7A);
UO.DeleteFindList("loot", 0x0EED);
var found = UO.FindList("loot", "backpack");
if (Truth(found != ""))
{
    UO.AddObject("remaining_supply", found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-deletefindlist-2-supprimez-un-seul-hue---fonction-de-script"></a>
#### 2. Supprimez un seul hue - fonction de script

**Paramètres et déroulement de l’exécution :**

- Trois arguments : couleurs, graphic or, spécifique hue. Il ne reste plus que hue 0. Dans d'autres ensembles, ce graphic n'est pas supprimé.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("colors");
    UO.AddFindList("colors", 0x0EED, 0);
    UO.AddFindList("colors", 0x0EED, 0x0044);
    UO.DeleteFindList("colors", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

<a name="uo-deletefindlist-3-supprimer-lensemble-entier-et-créer-un-remplacement---classe-de-script"></a>
#### 3. Supprimer l'ensemble entier et créer un remplacement - Classe de script

**Paramètres et déroulement de l’exécution :**

- Un argument supprime toutes les anciennes entrées. Si les règles ont été spécifiées par la ligne "0x0190", supprimez-les avec la même ligne ou supprimez l'ensemble par son nom.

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
        UO.AddFindList("old", 0x0190);
        UO.AddFindList("old", 0x0191);
        UO.DeleteFindList("OLD");
        UO.AddFindList("new_watch", 0x0190, -1);
        UO.AddFindList("new_watch", 0x0191, -1);
        UO.InfoFindList();
        return null;
    }
}
```

---

<a name="uo-deleteignorelist"></a>
## UO.DeleteIgnoreList

[Українська](UO-Topic-search#uo-deleteignorelist) · [Русский](RU-UO-Topic-search#uo-deleteignorelist) · [English](EN-UO-Topic-search#uo-deleteignorelist) · [Deutsch](DE-UO-Topic-search#uo-deleteignorelist) · [Français](FR-UO-Topic-search#uo-deleteignorelist) · [Italiano](IT-UO-Topic-search#uo-deleteignorelist) · [Español](ES-UO-Topic-search#uo-deleteignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-deleteignorelist) · [日本語](JA-UO-Topic-search#uo-deleteignorelist) · [한국어](KO-UO-Topic-search#uo-deleteignorelist)

<a name="uo-deleteignorelist-signatures-c"></a>
### Signatures C#

```csharp
void UO.DeleteIgnoreList(object? arg0);
void UO.DeleteIgnoreList(object? arg0, object? arg1);
void UO.DeleteIgnoreList(object? arg0, object? arg1, object? arg2);
```

Supprime l'intégralité du filtre nommé ou les règles sélectionnées qu'il contient. À utiliser lorsqu'un type ou un hue particulier doit être autorisé à nouveau dans la recherche, en conservant les autres exceptions.

<a name="uo-deleteignorelist-paramètres"></a>
### Paramètres

- `list` — Nom arbitraire non vide, par exemple "loot_skip". Le nom n'est pas sensible à la casse. Ce n'est pas le nom de l'élément, ni le conteneur serial, ni le nom de FindList.
- `type` - Graphique/type d'un article ou body mobile. Par exemple, 0x0EED est de l'or, 0x0191 est un corps humain féminin. Nombre ou chaîne numérique ("0x0EED", "3821"); -1/autre négatif/0xFFFF - tout type. Les valeurs supérieures à 65535 ne sont pas autorisées. Pour plusieurs type, ajoutez plusieurs règles. S'il n'est pas transféré, supprimez toute la liste ; si elles sont adoptées sans couleur, toutes les règles sont exactement celles-ci type.
- `color` - Teinte : 0 - non coloré uniquement, 0x0044 - exemple de couleur exacte ; négatif ou 0xFFFF - n'importe lequel. Les valeurs supérieures à 65535 ne sont pas autorisées. Dans Ajouter, la valeur par défaut est 1. Le type et hue au sein d'une même règle sont connectés par une condition AND ; règles différentes - OU. Lors de la suppression, définit le masque de règle exact ; -1 supprime la règle "n'importe quelle couleur" plutôt que toutes les couleurs individuelles.

<a name="uo-deleteignorelist-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Utiliser sur une ligne séparée sans var result = et sans vérifier =true. La commande modifie le filtre local ; ne renvoie pas le nombre d'éléments et n'envoie rien au serveur.

<a name="uo-deleteignorelist-comportement"></a>
### Comportement

- Le nombre 3821 et la chaîne "0x0EED" indiquent un type. Supprimer une règle inexistante ne change rien. Le nom de la liste sélectionnée est conservé même si la liste elle-même est supprimée ; il devient vide.
- La liste nommée contient les règles graphic/type + hue, et la liste régulière Ignore contient la serial spécifique. Ce sont des filtres différents : ils sont combinés lorsque la recherche les prend en charge. Les objets restent visibles et accessibles pour diriger UseObject/MoveItem ; ce n'est pas Hide ou interdiction d'actions.
- Le nom de la liste n'est pas sensible à la casse ; les espaces de bord sont supprimés. Une liste nommée est active, initialement par défaut. AddIgnoreList ne le sélectionne pas automatiquement. SelectIgnoreList("") désactive uniquement le filtre nommé.
- Les règles s'appliquent aux nouvelles recherches, y compris aux éléments téléchargés APRÈS leur ajout. Le tableau déjà reçu et le résultat précédent FindCount ne sont recalculés qu'après une nouvelle recherche. Ne sélectionnez pas une liste avec la règle -1,-1 sauf si vous souhaitez tout exclure.
- Le filtre prend en compte FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx et les sélections étendues GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, le cas échéant, contourne à la fois serial et type/hue. L'énumération complète GetContent/GetEquipment, GetWorldItems() sans arguments, et l'énumération verbale FindMobile(humain, proche,...) n'utilisent pas ces règles.
- GetIgnoreList renvoie uniquement serial explicitement ajouté ; les lignes de la liste nommée ne sont pas incluses dans ce tableau. IgnoreReset efface l'intégralité du filtre serial, IgnoreOff(serial) supprime une exception serial ; les règles nommées sont conservées. ClearIgnoreList() sans arguments efface les deux vues.
- L'état appartient à l'état général des scripts du profil client ; le changement affecte les autres scripts ayant cet état. Les paramètres sont inclus dans l'instantané enregistré. Après avoir modifié les règles, un autre script peut déjà effectuer une recherche avec l'instantané précédemment pris - la prochaine recherche verra la mise à jour.

<a name="uo-deleteignorelist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-deleteignorelist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.AddIgnoreList("simple_skip", 0x0EED);
UO.Print("Calling UO.DeleteIgnoreList");
UO.DeleteIgnoreList("simple_skip");
```

<a name="uo-deleteignorelist-1-supprimer-lensemble-entier---script-direct"></a>
#### 1. Supprimer l'ensemble entier - script direct

**Paramètres et déroulement de l’exécution :**

- Seul le temporaire est supprimé. Les autres listes et Ignore(serial) sont conservées.

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.SelectIgnoreList("temporary");
UO.DeleteIgnoreList("temporary");
var gold = UO.FindType(0x0EED, -1, "ground");
```

<a name="uo-deleteignorelist-2-autoriser-toutes-les-colorations-du-même-type---fonction-script"></a>
#### 2. Autoriser toutes les colorations du même type - fonction script

**Paramètres et déroulement de l’exécution :**

- Les deux règles vestimentaires ont été supprimées, mais la règle d’or demeure. La règle générale -1,type-any d'un autre type, si elle est ajoutée, n'est pas elle-même supprimée.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddIgnoreList("sort", 0x1F03, 0);
    UO.AddIgnoreList("sort", 0x1F03, 0x0044);
    UO.AddIgnoreList("sort", 0x0EED);
    UO.DeleteIgnoreList("sort", 0x1F03);
    UO.SelectIgnoreList("sort");
    return null;
}
```

<a name="uo-deleteignorelist-3-supprimer-la-règle-de-couleur-exacte-uniquement---classe-de-script"></a>
#### 3. Supprimer la règle de couleur exacte uniquement - Classe de script

**Paramètres et déroulement de l’exécution :**

- 68 = 0x0044 : les formes numériques sont les mêmes. Les robes non teintes restent exclues. S'il existe également une règle de ce type avec hue=-1, elle continuera à exclure la couleur 68.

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
        UO.AddIgnoreList("robes", 0x1F03, 0);
        UO.AddIgnoreList("robes", 0x1F03, 0x0044);
        UO.DeleteIgnoreList("robes", "0x1F03", 68);
        UO.SelectIgnoreList("robes");
        var robe = UO.FindType(0x1F03, 0x0044, "backpack");
        return null;
    }
}
```

---

<a name="uo-findanytype"></a>
## UO.FindAnyType

[Українська](UO-Topic-search#uo-findanytype) · [Русский](RU-UO-Topic-search#uo-findanytype) · [English](EN-UO-Topic-search#uo-findanytype) · [Deutsch](DE-UO-Topic-search#uo-findanytype) · [Français](FR-UO-Topic-search#uo-findanytype) · [Italiano](IT-UO-Topic-search#uo-findanytype) · [Español](ES-UO-Topic-search#uo-findanytype) · [繁體中文](ZH-TW-UO-Topic-search#uo-findanytype) · [日本語](JA-UO-Topic-search#uo-findanytype) · [한국어](KO-UO-Topic-search#uo-findanytype)

<a name="uo-findanytype-signatures-c"></a>
### Signatures C#

```csharp
int UO.FindAnyType(object? arg0, object? arg1);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30, object? arg31);
```

Trouve le mobile chargé le plus proche avec l'un des corps graphic donnés. Utilisé pour rechercher un type spécifique de créature. Cette équipe ne recherche pas d'objets dans le coffre ou au sol : elle nécessite FindType/FindList.

<a name="uo-findanytype-paramètres"></a>
### Paramètres

- `distance` — Rayon horizontal en cellules incluses : 5 permet la distance 0..5. La distance est max(abs(dx),abs(dy)), donc la diagonale adjacente est également 1. Par défaut ou si le nombre est négatif, c'est UO.FindDistance() qui est utilisé plutôt qu'une recherche illimitée. 0 laisse la même cellule X/Y. Pas la longueur du parcours ; les obstacles et les sols ne sont pas vérifiés par ce paramètre.
- `type` — Graphique du corps mobile, pas du serial et non de l'objet graphic. Numéro 0..65534 ou chaîne hexadécimale, par exemple 0x003B. Plusieurs valeurs sont combinées sous forme de OR : le nombre 5, la chaîne "5|6" ou un tableau plat de nombres/chaînes numériques. Vous pouvez mélanger des tableaux plats et des arguments individuels. L'ordre des valeurs ne fixe pas de priorité. Les jetons non numériques sont exclus ; un masque complètement erroné ne trouve rien. Les tableaux imbriqués ne sont pas des nombres et sont ignorés en tant qu'éléments non valides ; les masques multidimensionnels ne sont pas pris en charge.
- `type2` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type3` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type4` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type5` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type6` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type7` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type8` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type9` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type10` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type11` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type12` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type13` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type14` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type15` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type16` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type17` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type18` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type19` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type20` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type21` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type22` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type23` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type24` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type25` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type26` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type27` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type28` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type29` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type30` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type31` — Masque supplémentaire facultatif type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.

<a name="uo-findanytype-valeur-de-retour"></a>
### Valeur de retour

int - serial du mobile sélectionné ou 0 s'il n'y en a pas. Il s'agit de ID, et non de graphic/type, le nombre d'objets trouvés ou true/false : utilisez if (found != 0) { ... }, not found == true. Un ID trouvé peut être transmis à UO.AddObject, UO.Attack ou UO.Follow, mais chaque action de jeu est appelée séparément.

<a name="uo-findanytype-comportement"></a>
### Comportement

- La recherche ne lit que les mobiles déjà téléchargés par le client ; les enregistrements détruits et Ignore sont exclus. L'appel lui-même n'ouvre pas la cible, n'attaque pas, ne va pas vers la cible et ne demande pas d'objets distants au serveur.
- La distance est géométrique max(abs(dx),abs(dy)), et non la longueur de l'itinéraire. La proximité ne garantit pas l'absence de mur ni l'accessibilité d'un autre étage. La condition peut changer au retour.
- La vie, la furtivité et la ligne de vue ne sont pas automatiquement vérifiées. S'ils sont importants, utilisez GetMobiles avec aliveOnly/visibleOnly ou vos propres chèques. Avoir un serveur avec le statut Ennemi ne rend aucun NPC éligible.
- Ne change pas FindItem, FindCount ou GetFoundItems. Ces champs peuvent contenir les résultats d'une autre commande précédente : utilisez directement le ID renvoyé.
- Des arguments 2 à 32 : distance et au masque 31 type. Un tableau plat vous permet de transmettre plus de valeurs. Chaque valeur suivante après type est toujours body/type, pas hue ou notoriété.
- Il n'y a pas de filtre Z, de notoriété, de race de joueur ou de classe vestimentaire pour cette commande. Self n'est PAS exclu : si votre propre graphic est inclus dans le masque et que self n'est pas dans Ignore, vous pouvez obtenir votre serial à une distance de 0.
- Sélectionne le plus proche ; une distance égale est autorisée par un serial plus petit. -1/any/0xFFFF/empty masque sans types concrets donne 0 : La commande nécessite au moins un type explicite. Les caractères génériques type presque spécifiques sont ignorés.

<a name="uo-findanytype-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-findanytype-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.FindAnyType(10, 0x003B);
UO.Print("FindAnyType: " + Convert.ToString(result));
```

<a name="uo-findanytype-1-enregistrez-la-créature-la-plus-proche-du-type-souhaité---script-direct"></a>
#### 1. Enregistrez la créature la plus proche du type souhaité - script direct

**Paramètres et déroulement de l’exécution :**

- 0x003B - body, pas ID. Créature de retour - ID du mobile spécifique trouvé. L'équipe ne vérifie pas Z, la santé ou l'agressivité.

```csharp
var creature = UO.FindAnyType(10, 0x003B);
if (Truth(creature != 0))
{
    UO.AddObject("creature", creature);
    UO.Print("Distance: " + Convert.ToString(UO.GetDistance(creature)));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findanytype-2-tableau-de-vues-et-vue-supplémentaire---fonction-de-script"></a>
#### 2. Tableau de vues et vue supplémentaire - Fonction de script

**Paramètres et déroulement de l’exécution :**

- les corps et les 0x000C séparés sont combinés. Si self est trouvé, cet exemple ignorera simplement l'action ; il ne cherche pas le prochain candidat. Pour exclure self dans la requête elle-même, utilisez le filtre correspondant GetMobiles.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] bodies = new dynamic[checked((int)(0) + 1)];
    bodies[0] = 0x003B;
    var creature = UO.FindAnyType(18, bodies, 0x000C);
    if (Truth(creature != 0) && Truth(creature != Asc(UO.GetSerial("self"), 0)))
    {
        UO.AddObject("observed_creature", creature);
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

<a name="uo-findanytype-3-distance-de-retour-jusquà-la-vue-souhaitée-la-plus-proche---classe-de-script"></a>
#### 3. Distance de retour jusqu'à la vue souhaitée la plus proche - classe de script

**Paramètres et déroulement de l’exécution :**

- body - graphic, rayon - limite de recherche X/Y. L'assistant renvoie la distance ou son propre code -1 ; UO.FindAnyType renvoie lui-même serial ou 0.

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
        var distance = DistanceToBody(0x003B, 8);
        if (Truth(distance >= 0) && Truth(distance <= 3))
        {
            UO.Print("Creature is within three cells");
        }

        return null;
    }

    dynamic DistanceToBody(dynamic body, dynamic radius)
    {
        var found = UO.FindAnyType(radius, body);
        if (Truth(found == 0))
        {
            return -1;
        }

        return UO.GetDistance(found);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findatcoord"></a>
## UO.FindAtCoord

[Українська](UO-Topic-search#uo-findatcoord) · [Русский](RU-UO-Topic-search#uo-findatcoord) · [English](EN-UO-Topic-search#uo-findatcoord) · [Deutsch](DE-UO-Topic-search#uo-findatcoord) · [Français](FR-UO-Topic-search#uo-findatcoord) · [Italiano](IT-UO-Topic-search#uo-findatcoord) · [Español](ES-UO-Topic-search#uo-findatcoord) · [繁體中文](ZH-TW-UO-Topic-search#uo-findatcoord) · [日本語](JA-UO-Topic-search#uo-findatcoord) · [한국어](KO-UO-Topic-search#uo-findatcoord)

<a name="uo-findatcoord-signatures-c"></a>
### Signatures C#

```csharp
int UO.FindAtCoord(object? arg0, object? arg1);
```

Recherche les objets du monde chargés sur une tuile X/Y exacte de la carte actuelle.

<a name="uo-findatcoord-paramètres"></a>
### Paramètres

- `X` — coordonnée mondiale horizontale, int 0..65535. Obligatoire; ce ne sont pas des pixels de fenêtre de conteneur.
- `Y` — coordonnée mondiale verticale, int 0..65535. Requis. Il n'y a pas de paramètres Z, map, type ou rayon supplémentaires.

<a name="uo-findatcoord-valeur-de-retour"></a>
### Valeur de retour

int - serial le premier élément correspondant dans la liste de résultats de ce client. 0 : aucune correspondance, caractère manquant/supprimé ou coordonnées en dehors de 0..65535. Il s'agit du ID de l'objet, pas du type, de la quantité ou du bool. Tous les bits 32 sont sauvegardés ; vérifiez != 0, pas == true et pas > 0. Le même ID est écrit dans FindItem().

<a name="uo-findatcoord-comportement"></a>
### Comportement

- Vérifie les objets non supprimés au sol et sur mobile, y compris le personnage lui-même sur cette cellule. Le contenu des conteneurs et des objets portés est exclu : leurs X/Y ne peuvent pas être considérés comme des coordonnées mondiales. Les séries sont exclues de la liste Ignore.
- Toutes les hauteurs Z à X/Y donnés conviennent. FindDistance et FindVertical ne limitent pas cette recherche à la cellule exacte. Seuls les objets chargés du monde actuel sont visibles ; Les cartes paysagères, statiques et autres ne se chargent pas. Les paquets ne sont pas envoyés, la cible n'est pas ouverte, les éléments ne sont pas déplacés.
- Chaque appel efface d'abord la recherche précédente. FindCount() compte les objets, FindFullQuantity() additionne les unités dans les piles (Mobile en ajoute une), GetFoundItems() renvoie celles trouvées serial. L'élément est recherché en premier, puis Mobile ; au sein des collections, l’ordre d’énumération actuel s’applique. Enregistrez la liste pour la prochaine recherche qui remplacera les résultats.
- L'ordre de sélection et les filtres ci-dessus décrivent l'implémentation de ce client.

<a name="uo-findatcoord-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-findatcoord-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.FindAtCoord(1445, 1690);
UO.Print("FindAtCoord: " + Convert.ToString(result));
```

<a name="uo-findatcoord-1-obtenez-un-id---script-direct"></a>
#### 1. Obtenez un ID - script direct

**Paramètres et déroulement de l’exécution :**

- 1445 et 1690 sont des exemples de X/Y du monde : remplacez-les par votre cellule. id enregistre un serial ; HEX le produit en hexadécimal. != 0 vérifie la présence du résultat, pas la quantité.

```csharp
var id = UO.FindAtCoord(1445, 1690);
if (Truth(id != 0))
{
    UO.Print(Hex(id));
}
else
{
    UO.Print("No loaded object");
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findatcoord-2-afficher-tous-les-objets-sur-un-carré-de-caractère---fonction-de-script"></a>
#### 2. Afficher tous les objets sur un carré de caractère - fonction de script

**Paramètres et déroulement de l’exécution :**

- x/y sont lus à partir du caractère ; ids enregistre la liste des recherches en cours. Chaque identifiant représente un objet, y compris la pile entière. GetType(id) lit graphic/body. Les éléments ne sont ni sélectionnés ni utilisés.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX("self");
    var y = UO.GetY("self");
    UO.FindAtCoord(x, y);
    var ids = UO.GetFoundItems();
    foreach (var id in ids)
    {
        UO.Print(Hex(id) + " type=" + Hex(UO.GetType(id)));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findatcoord-3-fonction-complète-countgraphicat---classe-de-script"></a>
#### 3. Fonction complète CountGraphicAt - classe de script

**Paramètres et déroulement de l’exécution :**

- CountGraphicAt(x, y, graphic) recherche une cellule une fois, parcourt le ID enregistré et compte les objets avec les graphiques souhaités. graphic=0x0EED – or. Le nombre d'objets/piles est renvoyé, pas la somme des uns et non true/false ; une pile en fait une. La fonction est complètement définie après Main.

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
        var count = CountGraphicAt(1445, 1690, 0x0EED);
        UO.Print("Objects/stacks: " + Convert.ToString(count));
        return null;
    }

    dynamic CountGraphicAt(dynamic x, dynamic y, dynamic graphic)
    {
        UO.FindAtCoord(x, y);
        var ids = UO.GetFoundItems();
        var count = 0;
        foreach (var id in ids)
        {
            if (Truth(UO.GetType(id) == graphic))
            {
                count += 1;
            }
        }

        return count;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findbynotoriety"></a>
## UO.FindByNotoriety

[Українська](UO-Topic-search#uo-findbynotoriety) · [Русский](RU-UO-Topic-search#uo-findbynotoriety) · [English](EN-UO-Topic-search#uo-findbynotoriety) · [Deutsch](DE-UO-Topic-search#uo-findbynotoriety) · [Français](FR-UO-Topic-search#uo-findbynotoriety) · [Italiano](IT-UO-Topic-search#uo-findbynotoriety) · [Español](ES-UO-Topic-search#uo-findbynotoriety) · [繁體中文](ZH-TW-UO-Topic-search#uo-findbynotoriety) · [日本語](JA-UO-Topic-search#uo-findbynotoriety) · [한국어](KO-UO-Topic-search#uo-findbynotoriety)

<a name="uo-findbynotoriety-signatures-c"></a>
### Signatures C#

```csharp
int UO.FindByNotoriety(object? arg0, object? arg1);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30, object? arg31);
```

Trouve l'autre personnage/NPC le plus proche avec l'un des statuts de notoriété spécifiés. Utile lorsque vous devez d'abord sélectionner un ennemi, un allié ou une cible observée, puis décider séparément si vous devez l'attaquer ou le suivre.

<a name="uo-findbynotoriety-paramètres"></a>
### Paramètres

- `distance` — Rayon horizontal en cellules incluses : 5 permet la distance 0..5. La distance est max(abs(dx),abs(dy)), donc la diagonale adjacente est également 1. Par défaut ou si le nombre est négatif, c'est UO.FindDistance() qui est utilisé plutôt qu'une recherche illimitée. 0 laisse la même cellule X/Y. Pas la longueur du parcours ; les obstacles et les sols ne sont pas vérifiés par ce paramètre.
- `notoriety` — Statut de la relation avec le personnage reçu du serveur : 0 — inconnu, 1 — Innocent, 2 — Allié, 3 — Gris, 4 — Criminel, 5 — Ennemi, 6 — Meurtrier, 7 - Invulnérable. Le nombre signifie un statut ; "5|6" ou un tableau de nombres - l'un des éléments ci-dessus. Ce n'est pas la couleur des vêtements ou de la classe. Un nombre négatif (généralement -1), 0xFFFF, "any", une chaîne vide ou un tableau vide désactive séparément ce filtre. Une chaîne invalide sans nombres valides ne trouve personne. L'ordre des statuts ne définit pas la priorité. Le filtre 5 sélectionne l'ennemi plutôt que de sélectionner automatiquement n'importe quel NPC/monstre ; les valeurs réelles dépendent du serveur. Plusieurs valeurs sont combinées sous forme de OR : le nombre 5, la chaîne "5|6" ou un tableau plat de nombres/chaînes numériques. Vous pouvez mélanger des tableaux plats et des arguments individuels. L'ordre des valeurs ne fixe pas de priorité. Les jetons non numériques sont exclus ; un masque complètement erroné ne trouve rien. Les tableaux imbriqués ne sont pas des nombres et sont ignorés en tant qu'éléments non valides ; les masques multidimensionnels ne sont pas pris en charge.
- `notoriety2` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety3` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety4` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety5` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety6` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety7` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety8` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety9` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety10` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety11` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety12` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety13` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety14` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety15` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety16` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety17` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety18` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety19` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety20` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety21` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety22` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety23` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety24` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety25` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety26` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety27` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety28` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety29` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety30` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety31` - Masque de notoriété supplémentaire optionnel ; les mêmes formes que la notoriété. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.

<a name="uo-findbynotoriety-valeur-de-retour"></a>
### Valeur de retour

int - serial du mobile sélectionné ou 0 s'il n'y en a pas. Il s'agit de ID, et non de graphic/type, le nombre d'objets trouvés ou true/false : utilisez if (found != 0) { ... }, not found == true. Un ID trouvé peut être transmis à UO.AddObject, UO.Attack ou UO.Follow, mais chaque action de jeu est appelée séparément.

<a name="uo-findbynotoriety-comportement"></a>
### Comportement

- La recherche ne lit que les mobiles déjà téléchargés par le client ; les enregistrements détruits et Ignore sont exclus. L'appel lui-même n'ouvre pas la cible, n'attaque pas, ne va pas vers la cible et ne demande pas d'objets distants au serveur.
- La distance est géométrique max(abs(dx),abs(dy)), et non la longueur de l'itinéraire. La proximité ne garantit pas l'absence de mur ni l'accessibilité d'un autre étage. La condition peut changer au retour.
- La vie, la furtivité et la ligne de vue ne sont pas automatiquement vérifiées. S'ils sont importants, utilisez GetMobiles avec aliveOnly/visibleOnly ou vos propres chèques. Avoir un serveur avec le statut Ennemi ne rend aucun NPC éligible.
- Ne change pas FindItem, FindCount ou GetFoundItems. Ces champs peuvent contenir les résultats d'une autre commande précédente : utilisez directement le ID renvoyé.
- Au moins deux arguments : la distance, la notoriété. Maximum 32 : rayon et jusqu'à 31 masque. Pour plus de valeurs, transmettez le tableau plat comme argument. Suppression du filtre : -1/any/0xFFFF/empty string ou tableau vide séparément. Si des codes spécifiques sont répertoriés les uns à côté des autres, ils conservent la restriction.
- Exclut self. Conforme à UO.FindVertical() comme limite de la différence Z ; il n'y a pas de paramètre maxZ dans cette commande. Choisit toujours le plus proche, en cas d'égalité - le plus petit serial. L'argument après la notoriété est toujours la notoriété, ni le plus proche ni body.

<a name="uo-findbynotoriety-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-findbynotoriety-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.FindByNotoriety(12, "5|6");
UO.Print("FindByNotoriety: " + Convert.ToString(result));
```

<a name="uo-findbynotoriety-1-sélectionnez-la-cible-la-plus-proche-et-enregistrez-son-nom---script-direct"></a>
#### 1. Sélectionnez la cible la plus proche et enregistrez son nom - script direct

**Paramètres et déroulement de l’exécution :**

- L'adversaire sauvé peut être utilisé plus tard ; cet exemple n'attaque pas. Le FindVertical actuel s'applique également même si la cible est proche en X/Y.

```csharp
var found = UO.FindByNotoriety(12, "5|6");
if (Truth(found != 0))
{
    UO.AddObject("opponent", found);
    UO.Print("Selected: " + UO.GetName(found));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findbynotoriety-2-liste-des-statuts-dun-tableau-plus-code-séparé---fonction-de-script"></a>
#### 2. Liste des statuts d'un tableau plus code séparé - fonction de script

**Paramètres et déroulement de l’exécution :**

- autorisé contient Enemy, un 6 distinct ajoute Murderer. Les statuts sont combinés plutôt que triés par priorité. L'exemple demande une attaque sur un mobile en direct trouvé ; les règles du serveur déterminent ce qui est acceptable.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] allowed = new dynamic[checked((int)(0) + 1)];
    allowed[0] = 5;
    var found = UO.FindByNotoriety(8, allowed, 6);
    if (Truth(found != 0) && !(Truth(UO.IsDead(found))))
    {
        UO.Attack(found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findbynotoriety-3-fonction-de-recherche-complète-à-hauteur-égale---classe-de-script"></a>
#### 3. Fonction de recherche complète à hauteur égale - Classe de script

**Paramètres et déroulement de l’exécution :**

- radius — Rayon X/Y dans les cellules. FindVertical(0) nécessite le même Z ; Il ne s’agit pas d’une inspection du sol ou des murs. La fonction renvoie ID/0 et enregistre enfin les paramètres des autres parties du script.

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
        var found = FindOpponentAtSameLevel(10);
        if (Truth(found != 0))
        {
            UO.AddObject("same_level", found);
        }

        return null;
    }

    dynamic FindOpponentAtSameLevel(dynamic radius)
    {
        var previous = UO.FindVertical();
        try
        {
            UO.FindVertical(0);
            return UO.FindByNotoriety(radius, "5|6");
        }
        finally
        {
            UO.FindVertical(previous);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findcount"></a>
## UO.FindCount

[Українська](UO-Topic-search#uo-findcount) · [Русский](RU-UO-Topic-search#uo-findcount) · [English](EN-UO-Topic-search#uo-findcount) · [Deutsch](DE-UO-Topic-search#uo-findcount) · [Français](FR-UO-Topic-search#uo-findcount) · [Italiano](IT-UO-Topic-search#uo-findcount) · [Español](ES-UO-Topic-search#uo-findcount) · [繁體中文](ZH-TW-UO-Topic-search#uo-findcount) · [日本語](JA-UO-Topic-search#uo-findcount) · [한국어](KO-UO-Topic-search#uo-findcount)

<a name="uo-findcount-signatures-c"></a>
### Signatures C#

```csharp
int UO.FindCount();
int UO.FindCount(object? arg0);
```

Lit le nombre de un dans la pile spécifiée si ID est passé. La forme sans arguments conserve une signification particulière : le nombre d'objets de la dernière recherche.

<a name="uo-findcount-paramètres"></a>
### Paramètres

- `id` — Série/ID d'un objet spécifique : int, chaîne décimale/hexadécimale ou alias défini self, backpack, lasttarget, lastobject ou nom AddObject. Ce n'est pas graphic/type. Argument facultatif. Lorsque ID est passé, le montant actuel de cet élément particulier est lu. L'alias finditem sélectionne explicitement le premier résultat de la recherche. Sans argument, le nombre d'objets trouvés est renvoyé.

<a name="uo-findcount-valeur-de-retour"></a>
### Valeur de retour

int : FindCount(id) — nombre d'unités dans la pile spécifiée (Montant) ; un seul élément normal donne 1, un élément inconnu/supprimé, un alias erroné ou un mobile donne 0. FindCount() sans ID est le nombre d'objets dans la dernière recherche : une pile est considérée comme un objet quel que soit le montant. Par exemple, trois piles de 20, 50 et 100 : FindCount()=3, FindCount(ID de la deuxième pile)=50, FindFullQuantity()=170.

<a name="uo-findcount-comportement"></a>
### Comportement

- FindCount(id) équivaut à lire GetQuantity(id), ne déclenche pas de recherche et ne modifie pas FindItem/FindCount()/FindFullQuantity/GetFoundItems.
- ID signifie serial d'un élément particulier, pas type. Le changement de quantité est reflété la prochaine fois que FindCount(id) est appelé. La quantité dans l'article supprimé est 0 ; il ne recherche pas automatiquement une autre pile.
- La compatibilité d'origine sans arguments est conservée : FindCount() compte les objets. FindQuantity() lit une pile trouvée, FindFullQuantity() additionne les unités de la dernière recherche.
- Les données appartiennent à la dernière recherche normale de ce script. FindType avec les arguments 1–5, FindTypeEx, Count/CountEx/CountGround remplacent les résultats. Les commandes avancées de caractères filtrés ne sont pas nécessaires pour modifier cet instantané.
- Une nouvelle recherche sans correspondance efface FindItem, FindCount et FindFullQuantity et efface GetFoundItems. La lecture d’un résultat ne déclenche pas à elle seule une nouvelle recherche.

<a name="uo-findcount-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-findcount-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
UO.FindType(0x0EED, -1, "backpack");
var result = UO.FindCount();
UO.Print("FindCount: " + Convert.ToString(result));
```

<a name="uo-findcount-1-quantité-dans-une-pile-spécifique-par-id---script-direct"></a>
#### 1. Quantité dans une pile spécifique par ID - script direct

**Paramètres et déroulement de l’exécution :**

- id=0x40001234 est un exemple de pile serial. Remplacez le ID de l'élément par le vôtre.
- Une pile d'unités 50 renverra 50 ; élément unique - 1 ; inconnu ID - 0.

```csharp
var amount = UO.FindCount("0x40001234");
UO.Print("Units: " + Convert.ToString(amount));
```

<a name="uo-findcount-2-rechercher-un-article-et-lire-sa-quantité---fonction-script"></a>
#### 2. Rechercher un article et lire sa quantité - fonction script

**Paramètres et déroulement de l’exécution :**

- FindType reçoit type or 0x0EED, n'importe quel hue=-1, zone backpack et renvoie serial.
- L'élément serial renvoyé est transmis à FindCount. type 0x0EED lui-même ne peut pas être transféré ici.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var units = UO.FindCount(item);
        UO.Print(Convert.ToString(units));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findcount-3-la-quantité-dans-la-dernière-cible-et-dans-le-nom-enregistré-est-la-classe-du-scénario"></a>
#### 3. La quantité dans la dernière cible et dans le nom enregistré est la classe du scénario

**Paramètres et déroulement de l’exécution :**

- lasttarget doit indiquer un objet. AddObject stocke ce serial sous le nom selected_stack.
- FindCount résout le nom en ID et lit le montant. Si une cible de caractère est sélectionnée, 0 est renvoyé.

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
        var item = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(item)))
        {
            UO.AddObject("selected_stack", item);
            UO.Print(Convert.ToString(UO.FindCount("selected_stack")));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-findcount-4-mesurer-les-résultats-de-recherche-dor---script-direct"></a>
#### 4. Mesurer les résultats de recherche d'or - script direct

**Paramètres et déroulement de l’exécution :**

- type=0x0EED – or ; color=-1 — n'importe quel hue ; backpack - uniquement le contenu direct du sac à dos sous cette forme FindType.
- int — nombre d'éléments/caractères trouvés, 0 sans correspondances. Une pile d'unités 1000 compte comme un objet. Il ne s'agit pas d'une somme d'unités ; cela nécessite FindFullQuantity.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindCount();
UO.Print(Convert.ToString(value));
```

<a name="uo-findcount-5-comparer-les-éléments-et-les-unités---fonction-de-script"></a>
#### 5. Comparer les éléments et les unités - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Les quatre lectures appartiennent à une recherche jusqu'à ce qu'une autre recherche soit appelée entre les deux.
- Par exemple, deux piles de 50 : Items=2, First stack=50, All units=100 ; Le premier ID contient l'unique ID d'une pile.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findcount-6-enregistrer-le-résultat-jusquà-la-prochaine-recherche---classe-de-script"></a>
#### 6. Enregistrer le résultat jusqu'à la prochaine recherche - classe de script

**Paramètres et déroulement de l’exécution :**

- Le premier type est de l'or, le second 0x0F7A est un type distinct de réactif. La nouvelle équipe change le plan global.
- enregistré reste le numéro de la première recherche. La deuxième lecture s'applique au réactif même s'il n'y a pas de correspondance.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindCount();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindCount()));
        return null;
    }
}
```

---

<a name="uo-finddistance"></a>
## UO.FindDistance

[Українська](UO-Topic-search#uo-finddistance) · [Русский](RU-UO-Topic-search#uo-finddistance) · [English](EN-UO-Topic-search#uo-finddistance) · [Deutsch](DE-UO-Topic-search#uo-finddistance) · [Français](FR-UO-Topic-search#uo-finddistance) · [Italiano](IT-UO-Topic-search#uo-finddistance) · [Español](ES-UO-Topic-search#uo-finddistance) · [繁體中文](ZH-TW-UO-Topic-search#uo-finddistance) · [日本語](JA-UO-Topic-search#uo-finddistance) · [한국어](KO-UO-Topic-search#uo-finddistance)

<a name="uo-finddistance-signatures-c"></a>
### Signatures C#

```csharp
int UO.FindDistance();
void UO.FindDistance(object? arg0);
```

Lit ou modifie le rayon de recherche horizontal par défaut.

<a name="uo-finddistance-paramètres"></a>
### Paramètres

- `value` - Facultatif int. Sans argument - lecture ; valeur — réglage. La valeur est limitée à la plage 0..255 ; le négatif devient 0 plutôt que no-limit. Dans le nouveau runtime : 18 ; l'état restauré peut contenir une valeur différente. Le nombre fractionnaire est tronqué à zéro ; les chaînes numériques double/0x sont également acceptables. Utilisez int pour éviter la conversion implicite.

<a name="uo-finddistance-valeur-de-retour"></a>
### Valeur de retour

Sans arguments : int est la limite actuelle (distance en cellules), introuvable ID, le nombre d'objets ou bool. 0 signifie limite zéro, pas échec. Avec valeur : void - aucune valeur ; ce n'est pas true/false ou l'ancien paramètre. Une fois installé, lisez FindDistance() pour connaître la valeur stockée.

<a name="uo-finddistance-comportement"></a>
### Comportement

- Distance : max(abs(dx), abs(dy)) du point de référence actuel de la plage client ; un carré diagonal compte pour un. La frontière est activée. Pour 0, seuls les objets sur le même X/Y conviennent. Pour le déplacement Mobile, la distance prend en compte la position finale de la file d'étapes.
- Le paramètre est stocké dans le runtime du script actuel ; ses procédures utilisent une valeur unique. Les environnements d'exécution indépendants ont des paramètres distincts. La lecture et l'écriture ne déclenchent pas de recherche, n'effacent pas FindItem/FindCount/GetFoundItems, n'envoient pas de paquet, ne déplacent pas de caractère ou ne chargent pas d'objets distants.
- FindTypeEx et FindTypesArrayEx utilisent ces limites lors de recherches au sol, mais pas à l'intérieur du conteneur. Les filtres restants sont type, hue, Ignore et la présence d'un objet chargé. FindAtCoord ignore les deux limites. Dans les commandes étendues, la distance explicite/maxZ peut remplacer les paramètres ; -1 dans de tels paramètres signifie prendre le réglage, par opposition à définir le réglage lui-même sur -1. FindList filtre également Z lors de la recherche de conteneurs ; l'exception de conteneur spécifiée ne s'applique pas à celui-ci.
- Avant de rechercher temporairement, enregistrez la valeur et restaurez-la dans Enfin. L'installation n'est pas automatiquement annulée. Fonctionne enfin avec une achèvement normale et une erreur de script détectée ; L'arrêt d'urgence ne peut pas être utilisé comme mécanisme de nettoyage.

<a name="uo-finddistance-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-finddistance-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.FindDistance();
UO.Print("FindDistance: " + Convert.ToString(result));
```

<a name="uo-finddistance-1-lecture-définition-et-limite-de-plage---script-direct"></a>
#### 1. Lecture, définition et limite de plage - Script direct

**Paramètres et déroulement de l’exécution :**

- précédent enregistre le réglage actuel. value:=5 définit la limite normale ; 1000 montre la limite à 255. Print lit le résultat comme un appel séparé sans argument. Restaure enfin le précédent.

```csharp
var previous = UO.FindDistance();
try
{
    UO.FindDistance(5);
    UO.Print(Convert.ToString(UO.FindDistance()));
    UO.FindDistance(1000);
    UO.Print(Convert.ToString(UO.FindDistance()));
}
finally
{
    UO.FindDistance(previous);
}
```

<a name="uo-finddistance-2-recherche-au-sol-temporaire---fonction-de-script"></a>
#### 2. Recherche au sol temporaire - Fonction de script

**Paramètres et déroulement de l’exécution :**

- précédent enregistre le paramètre du code d'appel. 5 modifie uniquement FindDistance ; la deuxième limite reste la même. 0x0EED - graphiques dorés, -1 - n'importe quel hue, Container=-1 - monde, false - sans récursion de conteneur. identifiant - un serial ; != 0 vérifie la disponibilité. FindCount compte les objets/piles entiers. Restaure enfin le paramètre, pas la liste des résultats.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(5);
        var id = UO.FindTypeEx(0x0EED, -1, -1, false);
        if (Truth(id != 0))
        {
            UO.Print(Hex(id) + ":" + Convert.ToString(UO.FindCount()));
        }
        else
        {
            UO.Print("0");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-finddistance-3-fonction-complète-countgroundinrange---classe-de-script"></a>
#### 3. Fonction complète CountGroundInRange - classe de script

**Paramètres et déroulement de l’exécution :**

- CountGroundInRange(graphic, radius, height) stocke les deux limites, définit radius=5 et height=10, recherche graphic=0x0EED et renvoie FindCount(). Une pile est considérée comme un objet. La fonction complète est donnée après Main. Restaure enfin les deux limites même en sortant via return ; le résultat de la recherche reste disponible.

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
        var count = CountGroundInRange(0x0EED, 5, 10);
        UO.Print(Convert.ToString(count));
        return null;
    }

    dynamic CountGroundInRange(dynamic graphic, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypeEx(graphic, -1, -1, false);
            return UO.FindCount();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }
}
```

---

<a name="uo-findfullquantity"></a>
## UO.FindFullQuantity

[Українська](UO-Topic-search#uo-findfullquantity) · [Русский](RU-UO-Topic-search#uo-findfullquantity) · [English](EN-UO-Topic-search#uo-findfullquantity) · [Deutsch](DE-UO-Topic-search#uo-findfullquantity) · [Français](FR-UO-Topic-search#uo-findfullquantity) · [Italiano](IT-UO-Topic-search#uo-findfullquantity) · [Español](ES-UO-Topic-search#uo-findfullquantity) · [繁體中文](ZH-TW-UO-Topic-search#uo-findfullquantity) · [日本語](JA-UO-Topic-search#uo-findfullquantity) · [한국어](KO-UO-Topic-search#uo-findfullquantity)

<a name="uo-findfullquantity-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.FindFullQuantity();
```

Lit le nombre total d'unités dans le dernier instantané de recherche.

<a name="uo-findfullquantity-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-findfullquantity-valeur-de-retour"></a>
### Valeur de retour

int — somme max(1, Montant) des éléments trouvés ; Chaque caractère trouvé ajoute 1. 0 aucune correspondance. Deux piles de 50 donnent 100 et FindCount donnent 2. Il s’agit d’un instantané au moment de la recherche et non d’un montant constamment mis à jour.

<a name="uo-findfullquantity-comportement"></a>
### Comportement

- Les données appartiennent à la dernière recherche normale de ce script. FindType avec les arguments 1–5, FindTypeEx, Count/CountEx/CountGround remplacent les résultats. Les commandes avancées de caractères filtrés ne sont pas nécessaires pour modifier cet instantané.
- Une nouvelle recherche sans correspondance efface FindItem, FindCount et FindFullQuantity et efface GetFoundItems. La lecture d’un résultat ne déclenche pas à elle seule une nouvelle recherche.

<a name="uo-findfullquantity-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-findfullquantity-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindFullQuantity();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findfullquantity-1-mesurer-les-résultats-de-recherche-dor---script-direct"></a>
#### 1. Mesurer les résultats de recherche d'or - script direct

**Paramètres et déroulement de l’exécution :**

- type=0x0EED – or ; color=-1 — n'importe quel hue ; backpack - uniquement le contenu direct du sac à dos sous cette forme FindType.
- int — somme max(1, Montant) des éléments trouvés ; Chaque caractère trouvé ajoute 1. 0 aucune correspondance. Deux piles de 50 donnent 100 et FindCount donnent 2. Il s’agit d’un instantané au moment de la recherche et non d’un montant constamment mis à jour.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindFullQuantity();
UO.Print(Convert.ToString(value));
```

<a name="uo-findfullquantity-2-comparer-les-éléments-et-les-unités---fonction-de-script"></a>
#### 2. Comparer les éléments et les unités - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Les quatre lectures appartiennent à une recherche jusqu'à ce qu'une autre recherche soit appelée entre les deux.
- Par exemple, deux piles de 50 : Items=2, First stack=50, All units=100 ; Le premier ID contient l'unique ID d'une pile.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findfullquantity-3-enregistrer-le-résultat-jusquà-la-prochaine-recherche---classe-de-script"></a>
#### 3. Enregistrer le résultat jusqu'à la prochaine recherche - classe de script

**Paramètres et déroulement de l’exécution :**

- Le premier type est de l'or, le second 0x0F7A est un type distinct de réactif. La nouvelle équipe change le plan global.
- enregistré reste le numéro de la première recherche. La deuxième lecture s'applique au réactif même s'il n'y a pas de correspondance.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindFullQuantity();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindFullQuantity()));
        return null;
    }
}
```

---

<a name="uo-finditem"></a>
## UO.FindItem

[Українська](UO-Topic-search#uo-finditem) · [Русский](RU-UO-Topic-search#uo-finditem) · [English](EN-UO-Topic-search#uo-finditem) · [Deutsch](DE-UO-Topic-search#uo-finditem) · [Français](FR-UO-Topic-search#uo-finditem) · [Italiano](IT-UO-Topic-search#uo-finditem) · [Español](ES-UO-Topic-search#uo-finditem) · [繁體中文](ZH-TW-UO-Topic-search#uo-finditem) · [日本語](JA-UO-Topic-search#uo-finditem) · [한국어](KO-UO-Topic-search#uo-finditem)

<a name="uo-finditem-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.FindItem();
```

Lit serial du premier résultat de la dernière recherche régulière.

<a name="uo-finditem-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-finditem-valeur-de-retour"></a>
### Valeur de retour

int - serial/ID du premier objet trouvé, 0 s'il n'y a pas de résultat. Il s'agit d'un serial numérique, alors que FindType renvoie une chaîne hexadécimale ou la chaîne vide. Ne renvoie pas type.

<a name="uo-finditem-comportement"></a>
### Comportement

- Les données appartiennent à la dernière recherche normale de ce script. FindType avec les arguments 1–5, FindTypeEx, Count/CountEx/CountGround remplacent les résultats. Les commandes avancées de caractères filtrés ne sont pas nécessaires pour modifier cet instantané.
- Une nouvelle recherche sans correspondance efface FindItem, FindCount et FindFullQuantity et efface GetFoundItems. La lecture d’un résultat ne déclenche pas à elle seule une nouvelle recherche.

<a name="uo-finditem-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-finditem-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindItem();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-finditem-1-mesurer-les-résultats-de-recherche-dor---script-direct"></a>
#### 1. Mesurer les résultats de recherche d'or - script direct

**Paramètres et déroulement de l’exécution :**

- type=0x0EED – or ; color=-1 — n'importe quel hue ; backpack - uniquement le contenu direct du sac à dos sous cette forme FindType.
- int - serial/ID du premier objet trouvé, 0 s'il n'y a pas de résultat. Il s'agit d'un serial numérique, alors que FindType renvoie une chaîne hexadécimale ou la chaîne vide. Ne renvoie pas type.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindItem();
UO.Print(Convert.ToString(value));
```

<a name="uo-finditem-2-comparer-les-éléments-et-les-unités---fonction-de-script"></a>
#### 2. Comparer les éléments et les unités - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Les quatre lectures appartiennent à une recherche jusqu'à ce qu'une autre recherche soit appelée entre les deux.
- Par exemple, deux piles de 50 : Items=2, First stack=50, All units=100 ; Le premier ID contient l'unique ID d'une pile.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-finditem-3-enregistrer-le-résultat-jusquà-la-prochaine-recherche---classe-de-script"></a>
#### 3. Enregistrer le résultat jusqu'à la prochaine recherche - classe de script

**Paramètres et déroulement de l’exécution :**

- Le premier type est de l'or, le second 0x0F7A est un type distinct de réactif. La nouvelle équipe change le plan global.
- enregistré reste le numéro de la première recherche. La deuxième lecture s'applique au réactif même s'il n'y a pas de correspondance.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindItem();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindItem()));
        return null;
    }
}
```

---

<a name="uo-findlist"></a>
## UO.FindList

[Українська](UO-Topic-search#uo-findlist) · [Русский](RU-UO-Topic-search#uo-findlist) · [English](EN-UO-Topic-search#uo-findlist) · [Deutsch](DE-UO-Topic-search#uo-findlist) · [Français](FR-UO-Topic-search#uo-findlist) · [Italiano](IT-UO-Topic-search#uo-findlist) · [Español](ES-UO-Topic-search#uo-findlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-findlist) · [日本語](JA-UO-Topic-search#uo-findlist) · [한국어](KO-UO-Topic-search#uo-findlist)

<a name="uo-findlist-signatures-c"></a>
### Signatures C#

```csharp
string UO.FindList(object? arg0);
string UO.FindList(object? arg0, object? arg1);
string UO.FindList(object? arg0, object? arg1, object? arg2);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Recherche des éléments téléchargés ou des mobiles sur plusieurs type/hue. Renvoie le premier serial sous forme de chaîne et stocke l'intégralité du résultat ordonné pour FindItem, FindCount et GetFoundItems.

<a name="uo-findlist-paramètres"></a>
### Paramètres

- `list` — Nom de l'ensemble non vide AddFindList ; ou un tableau plat de chiffres type ; ou une chaîne de types délimités par |, virgule, point-virgule ou espace, comme "0x0EED|0x0F7A". Les types tableau/chaîne utilisent n’importe quel hue. Les paires [type,hue] au sein d'un tableau ne sont pas prises en charge ; pour hue, créez un ensemble nommé. L'ordre des entrées détermine la priorité. Graphique/type de l'article soit body mobile plutôt que son serial. Généralement int 0..65535, y compris 0x0EED ; -1 ou 0xFFFF signifie n'importe quel type lors de la recherche. Fournissez une valeur par entrée. Plusieurs types sont ajoutés par des appels séparés.
- `container` — Par défaut -1 : éléments dont le conteneur racine est un personnage (y compris les sacs et équipements imbriqués). "my" = -1. ground, "ground", UO.Ground(), numérique 0 ou 1 sélectionnent le monde : éléments au sol et mobiles, sauf self. "backpack" ou serial du conteneur >1 recherche uniquement le contenu direct, sans récursion. L'alias de l'objet se résout en serial ; un alias incorrect peut donner 0, alors vérifiez-le avec GetSerial à l'avance.
- `distance` — Rayon non négatif des cellules par max(abs(dx),abs(dy)); diagonale - une cellule. Valable pour la recherche ground ; le contenu direct du conteneur n'est pas limité par la distance. Par défaut et avec un argument négatif, UO.FindDistance() est pris. 0 - le même X/Y.
- `notoriety` — Par défaut - 1, n'importe quel code. Un seul numéro, la chaîne "5|6" ou un tableau plat de chiffres précise les codes mobiles autorisés ; Avec ce filtre, les éléments sont exclus. Codes : 0 inconnu, 1 innocent, 2 allié, 3 gris, 4 criminel, 5 ennemi, 6 meurtrier, 7 invulnérable ; le sens de la relation est déterminé par le serveur. Un masque vide /any/-1 sans codes spécifiques n'est pas limitatif. Lors du mélange de caractères génériques et de codes, les codes spécifiques restent une limitation. Les jetons non numériques sont ignorés à côté des jetons valides ; un masque composé uniquement de jetons erronés ne trouve rien.
- `nearest` — Par défaut false. false/0 : liste la priorité d'entrée en premier, puis la priorité inférieure serial. true/1 : Distance d'abord, puis priorité à l'enregistrement, puis serial. Il s'agit d'une commande, pas d'un filtre supplémentaire.
- `maxZ` — Différence absolue acceptable entre Z et le caractère inclus. L'argument par défaut ou négatif est UO.FindVertical() ; 0 n'autorise que le même Z. Pour un conteneur serial explicite >1, prenez Z du conteneur chargé (s'il n'y en a pas, Z choses) ; pour les autres modes - candidat Z. Les coordonnées d'un objet dans Gump ne correspondent pas à la hauteur du monde.
- `includeIgnored` — Par défaut false : serial de Ignore de ce runtime sont exclus. true/1 les inclut uniquement dans cette recherche et n'efface pas Ignore.

<a name="uo-findlist-valeur-de-retour"></a>
### Valeur de retour

string : hex-serial du premier résultat (par exemple "0x40000011") ou la chaîne vide "" s'il n'y a pas de correspondance. Il s'agit de ID, pas de type, de quantité et non de bool : vérifiez le résultat != "", pas le résultat == true. Avec une requête normale non vide, FindItem stocke le même numéro ID, FindCount() - le nombre d'objets distincts, GetFoundItems() - un tableau de leurs serial numériques.

<a name="uo-findlist-comportement"></a>
### Comportement

- arguments de position 1 à 7 ; Vous ne pouvez sauter que la queue. Pour spécifier maxZ, transmettez explicitement les arguments précédents. La recherche est synchrone en fonction de l'état chargé localement : n'ouvre pas le conteneur, ne charge pas le contenu, ne vérifie pas la ligne de vue/disponibilité et n'attaque pas.
- Chaque objet est inclus une fois, même s'il répond à plusieurs règles. Sa priorité est la première entrée correspondante. Le nom inconnu tente d'être analysé comme une chaîne de type ; illisible type/hue provoque une erreur de conversion.
- Une requête non vide efface les FindItem/FindCount/GetFoundItems précédents avant la sélection ; aucune correspondance ne laisse des résultats vides. Exception : un tableau vide ou une liste de chaînes vide renvoie "" AVANT la recherche et conserve les résultats précédents. Ne comptez pas FindCount comme un nouveau résultat après un tel appel.
- Changer les définitions de AddFindList/ClearFindList/DeleteFindList ne change pas l'ensemble déjà trouvé. L'autre recherche dans ce runtime remplace FindItem et le tableau global, alors enregistrez GetFoundItems avant la recherche imbriquée.
- Les définitions sont dans l'état d'exécution du script donné. Un autre environnement d'exécution indépendant possède son propre ensemble ; la fermeture de la fenêtre IDE n'efface pas ces règles. Il ne s'agit pas d'un fichier de paramètres ni d'une liste d'objets de jeu globaux.
- AddFindList ajoute l'entrée à la fin ; les répétitions ne sont pas supprimées. Pour réapprovisionner votre kit, appelez d'abord ClearFindList("name"). La modification des définitions n'efface pas les FindItem/FindCount/GetFoundItems qui ont déjà été reçus.
- L'enregistrement stocke les champs de texte. Le littéral numérique 0x0EED est stocké sous "3821", la chaîne "0x0EED" est stockée sous "0x0EED". La recherche convertit les deux options en nombre et DeleteFindList compare le texte stocké. Utilisez le même formulaire lors de l’ajout et de la suppression.
- Le nom inconnu dans FindList n'est pas un ensemble enregistré vide : le moteur tente de l'analyser comme une liste de types numériques. Un nom non numérique provoque une erreur de conversion. Après avoir supprimé la dernière entrée, créez un nouvel ensemble avant de rechercher ce nom.

<a name="uo-findlist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-findlist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.FindList(new[] { 0x0EED }, "backpack");
UO.Print("FindList: " + Convert.ToString(result));
```

<a name="uo-findlist-1-sélectionnez-une-ressource-par-priorité-et-transférez-une-pile---script-direct"></a>
#### 1. Sélectionnez une ressource par priorité et transférez une pile - script direct

**Paramètres et déroulement de l’exécution :**

- À false, l'or a la priorité sur le deuxième type, même à de plus grandes distances. Les rayons 2 et maxZ=5 limitent les candidats ; ils ne garantissent pas le droit de récupérer la chose.
- Il s'agit d'une véritable action de jeu : seul le premier objet trouvé est transféré. Le résultat MoveItem ne signifie pas que le serveur a confirmé l'intégralité du déplacement.

```csharp
BuildLoot();
var item = UO.FindList("loot", "ground", 2, -1, false, 5);
if (Truth(item == ""))
{
    return null;
}
var accepted = UO.MoveItem(item, 0, "backpack");
if (Truth(accepted == 0))
{
    UO.Print("Move was not accepted");
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findlist-2-enregistrez-le-mobile-le-plus-proche-de-deux-notoriétés---fonction-script"></a>
#### 2. Enregistrez le mobile le plus proche de deux notoriétés - fonction script

**Paramètres et déroulement de l’exécution :**

- Sept paramètres : deux body, monde, rayon 12, codes 5 ou 6, le plus proche en premier, différence Z pas supérieure à 10, ignoré exclu. Il n’y a que sélection et sauvegarde ; le script attaquant doit vérifier séparément les conditions appropriées.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.FindList("0x0190|0x0191", "ground", 12, "5|6", true, 10, false);
    if (Truth(target != ""))
    {
        UO.AddObject("candidate", target);
        UO.Print("Candidate: " + UO.GetName(target));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findlist-3-compter-les-stocks-de-plusieurs-types-à-partir-dun-tableau---classe-de-script"></a>
#### 3. Compter les stocks de plusieurs types à partir d'un tableau - classe de script

**Paramètres et déroulement de l’exécution :**

- déclarer les types de variables[1] crée les indices 0 et 1 dans ce moteur. Les unités des deux types sont additionnées, pas le nombre de piles. backpack limité au contenu direct ; Les sacs insérés ne sont pas inclus ici.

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
        types[0] = 0x0EED;
        types[1] = 0x0F7A;
        var first = UO.FindList(types, "backpack");
        var total = 0;
        if (Truth(first != ""))
        {
            var items = UO.GetFoundItems();
            foreach (var item in items)
            {
                total += UO.FindCount(item);
            }
        }

        if (Truth(total < 100))
        {
            UO.Print("Stock below limit: " + Convert.ToString(total));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findman"></a>
## UO.FindMan

[Українська](UO-Topic-search#uo-findman) · [Русский](RU-UO-Topic-search#uo-findman) · [English](EN-UO-Topic-search#uo-findman) · [Deutsch](DE-UO-Topic-search#uo-findman) · [Français](FR-UO-Topic-search#uo-findman) · [Italiano](IT-UO-Topic-search#uo-findman) · [Español](ES-UO-Topic-search#uo-findman) · [繁體中文](ZH-TW-UO-Topic-search#uo-findman) · [日本語](JA-UO-Topic-search#uo-findman) · [한국어](KO-UO-Topic-search#uo-findman)

<a name="uo-findman-signatures-c"></a>
### Signatures C#

```csharp
void UO.FindMan();
dynamic UO.FindMan(object? arg0);
dynamic UO.FindMan(object? arg0, object? arg1);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Trouve un serial par notoriété, distance, hauteur, corps et hue. Utilisé pour présélectionner une cible sans attaque automatique.

<a name="uo-findman-paramètres"></a>
### Paramètres

- `notoriety` — Statut de la relation avec le personnage reçu du serveur : 0 — inconnu, 1 — Innocent, 2 — Allié, 3 — Gris, 4 — Criminel, 5 — Ennemi, 6 — Meurtrier, 7 - Invulnérable. Le nombre signifie un statut ; "5|6" ou un tableau de nombres - l'un des éléments ci-dessus. Ce n'est pas la couleur des vêtements ou de la classe. Un nombre négatif (généralement -1), 0xFFFF, "any", une chaîne vide ou un tableau vide désactive séparément ce filtre. Une chaîne invalide sans nombres valides ne trouve personne. L'ordre des statuts ne définit pas la priorité. Le filtre 5 sélectionne l'ennemi plutôt que de sélectionner automatiquement n'importe quel NPC/monstre ; les valeurs réelles dépendent du serveur.
- `distance` — Rayon horizontal en cellules incluses : 5 permet la distance 0..5. La distance est max(abs(dx),abs(dy)), donc la diagonale adjacente est également 1. Par défaut ou si le nombre est négatif, c'est UO.FindDistance() qui est utilisé plutôt qu'une recherche illimitée. 0 laisse la même cellule X/Y. Pas la longueur du parcours ; les obstacles et les sols ne sont pas vérifiés par ce paramètre.
- `nearest` - true/1 par défaut - le plus proche, à égale distance le plus petit serial ; false/0 - le premier sur la liste du client, pas le plus éloigné.
- `maxZ` — Abs maximum (Z de la cible - Z du propre personnage), inclus, en unités Z du monde. Il ne s'agit pas du nombre d'étages ou de cellules X/Y. maxZ=4 avec le joueur Z 10 autorise la cible Z 6..14 ; 0 nécessite exactement la même hauteur. Par défaut/pour un nombre négatif, UO.FindVertical() est pris. Dans les escaliers, un Z égal peut éliminer la cible souhaitée. Même une petite différence de Z ne prouve pas l’accessibilité du sol.
- `body` - Graphique du corps du personnage/NPC, pas ID d'un personnage spécifique et non type de l'armure portée. Un nombre, une chaîne hexadécimale, la chaîne "0x0190|0x0191" ou un tableau de nombres. 0x0190 (400) - mâle humain ; 0x0191 (401) - femme humaine. Le masque unit les deux corps. La liste n'inclut pas automatiquement d'autres races, fantômes ou transformations ; tableau des types de corps graphiques standard. Un nombre négatif (-1 par défaut), 0xFFFF, "any", une chaîne vide ou un tableau vide seul - n'importe quel corps. Un texte inconnu sans numéro valide produit un résultat vide.
- `color` — Teinte de mobile lui-même : int ou chaîne numérique/hexadécimale. Nombre négatif (-1 par défaut) et 0xFFFF - n'importe quel hue ; 0 est exactement hue 0, et non n'importe quelle valeur. Pas la couleur de la bande de notoriété ni la teinte des vêtements. Ce paramètre ne vérifie pas la couleur de l'article porté.
- `includeSelf` - true/1 autorise self sous réserve d'autres filtres ; false/0 exclut par défaut. Ignore s'applique également à self.

<a name="uo-findman-valeur-de-retour"></a>
### Valeur de retour

int serial, ou 0 sans résultat. Vérifiez l'identifiant != 0; ce n'est pas bool ni une quantité. Ne change pas FindItem/FindCount/GetFoundItems et ne lance pas d'attaque.

<a name="uo-findman-comportement"></a>
### Comportement

- Recherche locale : uniquement les mobiles déjà téléchargés. Ignore est pris en compte ; self est exclu, à l'exception du includeSelf=true explicite dans les commandes qui le prennent en charge. Les conteneurs et les objets ne sont pas mobiles.
- Les conditions s'appliquent ensemble (AND). Les alternatives valides au sein de body/notoriété sont combinées via OR. La recherche ne change pas FindItem, FindCount et GetFoundItems.
- Dans body/notoriété, le masque avec les numéros valides utilise ceux-ci : "any|5" le limite toujours à 5. Les éléments vides/invalides à côté des nombres valides sont ignorés. Sans restriction, passez -1 séparément. Ne portez pas cette règle à classMask : le nom de classe inconnu rejette la liste entière.
- Les équipes n'ouvrent pas de zone du monde, ne courent pas vers le but et ne vérifient pas la praticabilité du parcours. Entre la sélection et le traitement par le serveur, l'état du monde peut changer.
- La transmission de true et 1 est équivalente pour les drapeaux, false et 0 également. D'autres nombres non nuls sont également convertis en true, mais 8/9 ne sont pas des modes séparés ; utilisez clair true/false.
- Ordre exact : notoriété, distance, plus proche, maxZ, body, couleur, includeSelf. Différent de AttackNearest et GetMobiles.
- Il n'y a pas de paramètres classMask, aliveOnly ou visibleOnly. Si nécessaire, vérifiez séparément le ID trouvé ; pour sélectionner parmi tous les vivants/visibles, utilisez GetMobiles afin que le mort le plus proche n'obscurcisse pas les autres.

<a name="uo-findman-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-findman-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.FindMan(2, 12);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findman-1-trouvez-et-enregistrez-lallié-le-plus-proche---script-direct"></a>
#### 1. Trouvez et enregistrez l'allié le plus proche - script direct

**Paramètres et déroulement de l’exécution :**

- 2 - Allié, 12 - rayon. Le reste : le plus proche=true, maxZ=FindVertical(), tout body/hue, self exclu. L'équipe sauve seulement la cible, n'attaque pas.

```csharp
var ally = UO.FindMan(2, 12);
if (Truth(ally == 0))
{
    return null;
}
UO.AddObject("ally_nearby", ally);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findman-2-spécifiez-chaque-condition-avant-toute-autre-action---fonction-de-script"></a>
#### 2. Spécifiez chaque condition avant toute autre action - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le contrôle IsDead a été effectué séparément. body précise les organismes ; bodyHue=-1 ne les limite pas à hue. Cette équipe ne classe pas par vêtements.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = 5;
    var radius = 8;
    dynamic nearest = true;
    var height = 4;
    var bodies = "0x0190|0x0191";
    var bodyHue = -1;
    dynamic includeMe = false;
    var enemy = UO.FindMan(status, radius, nearest, height, bodies, bodyHue, includeMe);
    if (Truth(enemy != 0))
    {
        if (Truth(UO.IsDead(enemy) == 0))
        {
            UO.Attack(enemy);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findman-3-trouvez-dabord-mobile-avec-hue-spécifique---classe-de-script"></a>
#### 3. Trouvez d'abord mobile avec hue spécifique - classe de script

**Paramètres et déroulement de l’exécution :**

- Le premier -1 désactive la notoriété, le second -1 désactive body. false en troisième position désactive le tri ; le dernier false exclut self. La teinte des vêtements n'est pas vérifiée.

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
        var chosenHue = 0x0455;
        var mobile = UO.FindMan(-1, 10, false, 8, -1, chosenHue, false);
        if (Truth(mobile == 0))
        {
            return null;
        }

        UO.AddObject("body_hue_match", mobile);
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findmobile"></a>
## UO.FindMobile

[Українська](UO-Topic-search#uo-findmobile) · [Русский](RU-UO-Topic-search#uo-findmobile) · [English](EN-UO-Topic-search#uo-findmobile) · [Deutsch](DE-UO-Topic-search#uo-findmobile) · [Français](FR-UO-Topic-search#uo-findmobile) · [Italiano](IT-UO-Topic-search#uo-findmobile) · [Español](ES-UO-Topic-search#uo-findmobile) · [繁體中文](ZH-TW-UO-Topic-search#uo-findmobile) · [日本語](JA-UO-Topic-search#uo-findmobile) · [한국어](KO-UO-Topic-search#uo-findmobile)

<a name="uo-findmobile-signatures-c"></a>
### Signatures C#

```csharp
int UO.FindMobile();
int UO.FindMobile(object? arg0);
int UO.FindMobile(object? arg0, object? arg1);
int UO.FindMobile(object? arg0, object? arg1, object? arg2);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Recherche le personnage/créature chargé le plus proche à l'aide de filtres de chaîne communs. Le joueur lui-même est exclu.

<a name="uo-findmobile-paramètres"></a>
### Paramètres

- `stateFilter` - Généralement tous / vivants / morts ; facultatif. Tous les arguments de l'implémentation sont des chaînes de filtre, il est donc acceptable de combiner plusieurs mots en un seul argument.
- `rangeFilter` - Généralement tout / proche (0..4) / moyen (5..9) / loin (de 10 au rayon total). Le rayon numérique n'est pas accepté à cette position ; la limite globale change via UO.FindDistance(value).
- `verticalFilter` - tout / dessus / dessous. ci-dessus : candidat.Z > self.Z, ci-dessous : candidat.Z < self.Z. Il ne s’agit pas d’un plancher ou d’une tolérance numérique Z.
- `directionOrKind` — La quatrième position du formulaire avec quatre arguments : tous, nord/sud/est/ouest ou humain/npc/mob. Peut être une chaîne composée.
- `directionFilter` — La quatrième position du formulaire avec cinq arguments : tout ou la comparaison X/Y nord/sud/est/ouest. Il s'agit de l'emplacement par rapport à self, pas de la direction de vue.
- `kindFilter` - Cinquième position : tous/humains/npc/mob. L'humain comprend les corps masculins et féminins : 0x0190 - humain masculin, 0x0191 - humaine féminine, ainsi que les corps standard d'elfe/gargouille et de fantôme. Liste complète : humain. npc - IsNpc et humain ; mob - IsNpc et PAS humain. Les mots monstre et femelle ne sont pas acceptés.

<a name="uo-findmobile-valeur-de-retour"></a>
### Valeur de retour

int : serial d'un mobile, ou 0 s'il n'y a pas de correspondances. Ce n'est pas une quantité, ni un tableau, ni type ni bool. Check found != 0 signifie la présence du résultat ; comparaison trouvée == true n'est pas valide dans C# : int n'est pas comparable à bool.

<a name="uo-findmobile-comportement"></a>
### Comportement

- S'applique aux arguments UO.FindMobile : 0 à 5. Les arguments de queue manquants sont tous. Chaque argument peut contenir un ou plusieurs mots séparés par un espace, une tabulation, une virgule, un point-virgule, | ou +. Toutes les conditions sont combinées via AND ; symbole | ne signifie pas ici OR.
- La recherche porte uniquement sur les mobiles téléchargés, exclut self et limite la distance au maximum (1, UO.FindDistance()). La distance est mesurée selon la règle max(abs(dx), abs(dy)); un carré diagonal compte pour un. Pour les objets en mouvement, la distance peut prendre en compte la file d'attente des pas, et les comparaisons X/Y/Z lisent les coordonnées actuelles.
- Le plus proche est sélectionné parmi ceux qui conviennent ; à égale distance - plus petit serial. Renvoie int serial ou 0 plutôt que true/false, nombre ou tableau.
- UO.FindMobile ne modifie pas FindItem/FindCount/GetFoundItems, ne s'applique pas Ignore et UO.FindVertical et ne vérifie pas la visibilité, la praticabilité ou la ligne de vue. Il ne déplace pas, ne cible pas et ne charge pas les objets distants.
- Les rayons numériques/Z/directions, les mots monstre, nord-est, nord-ouest, sud-est, sud-ouest ne sont pas des filtres. Un mot inconnu provoque une erreur lors de la vérification d'un candidat ; s'il n'y a pas de candidats, cette section ne pourra pas être exécutée. Pour une zone diagonale, combinez nord-est, etc. ; pour la vérification numérique, utilisez les propriétés des objets trouvés ou UO.GetMobiles().

<a name="uo-findmobile-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-findmobile-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.FindMobile("all", "all", "above");
UO.Print("FindMobile: " + Convert.ToString(result));
```

<a name="uo-findmobile-1-rechercher-et-vérifier-le-résultat---script-direct"></a>
#### 1. Rechercher et vérifier le résultat - script direct

**Paramètres et déroulement de l’exécution :**

- Passé tout, tout, ci-dessus : La hauteur de l'objet est strictement supérieure au Z du personnage. Z égal ne convient pas.
- 0 est traité avant la lecture des propriétés. Print affiche ID, le nom et les hauteurs ; aucune action de jeu n'est déclenchée.

```csharp
var found = UO.FindMobile("all", "all", "above");
if (Truth(found == 0))
{
    UO.Print("No matching mobile");
    return null;
}
UO.Print("ID: " + Convert.ToString(found) + " | Name: " + UO.GetName(found));
UO.Print("Z: " + Convert.ToString(UO.GetZ(found)) + " | Self Z: " + Convert.ToString(UO.GetZ("self")));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findmobile-2-combinaison-de-conditions-avec-rayon-temporel---fonction-script"></a>
#### 2. Combinaison de conditions avec rayon temporel - fonction script

**Paramètres et déroulement de l’exécution :**

- 18 - limite externe ; vivants, proches, tous, tous, la foule fixe des conditions de coopération. près reste la plage jusqu'à 4, moyenne - 5..9, loin - de 10.
- Renvoie enfin le rayon précédent lors d'une achèvement normale ou d'une erreur gérée. Le script n'étend pas le chargement du monde.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(18);
        var found = UO.FindMobile("alive", "near", "all", "all", "mob");
        if (Truth(found != 0))
        {
            UO.Print("Match: " + Convert.ToString(found));
            UO.Print("Distance: " + Convert.ToString(UO.GetDistance(found)));
        }
        else
        {
            UO.Print("No match in the loaded area");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findmobile-3-fonction-complète-pour-le-filtre-composite---classe-de-script"></a>
#### 3. Fonction complète pour le filtre composite - Classe de script

**Paramètres et déroulement de l’exécution :**

- La chaîne « nord-est » est transmise à l'assistant. Il s'agit de plusieurs conditions d'une même demande, et non d'une recherche séquentielle d'objectifs différents.
- FindAndDescribe est déclaré dans son intégralité. Il renvoie ID/0 sans changer la cible ou le personnage.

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
        var id = FindAndDescribe("north east");
        UO.Print("Returned ID: " + Convert.ToString(id));
        return null;
    }

    dynamic FindAndDescribe(dynamic filters)
    {
        var id = UO.FindMobile(filters);
        if (Truth(id == 0))
        {
            UO.Print("Nothing matched: " + filters);
            return 0;
        }

        UO.Print(UO.GetName(id) + " | " + Convert.ToString(id));
        return id;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-findmobile-4-trouvez-la-créature-et-vérifiez-séparément-la-distance-exacte---script-direct"></a>
#### 4. Trouvez la créature et vérifiez séparément la distance exacte - script direct

**Paramètres et déroulement de l’exécution :**

- Alive/all/all/all/mob - cinq positions prises en charge. La distance 2 est vérifiée une fois le résultat le plus proche obtenu.
- Un tel script ne vérifie pas le chemin vers la créature et ne commence pas à bouger.

```csharp
var found = UO.FindMobile("alive", "all", "all", "all", "mob");
if (Truth(found == 0))
{
    UO.Print("No loaded creature");
    return null;
}
if (Truth(UO.GetDistance(found) <= 2))
{
    UO.Print("Creature within two tiles: " + Convert.ToString(found));
}
else
{
    UO.Print("Nearest creature is farther away");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-findnotoriety"></a>
## UO.FindNotoriety

[Українська](UO-Topic-search#uo-findnotoriety) · [Русский](RU-UO-Topic-search#uo-findnotoriety) · [English](EN-UO-Topic-search#uo-findnotoriety) · [Deutsch](DE-UO-Topic-search#uo-findnotoriety) · [Français](FR-UO-Topic-search#uo-findnotoriety) · [Italiano](IT-UO-Topic-search#uo-findnotoriety) · [Español](ES-UO-Topic-search#uo-findnotoriety) · [繁體中文](ZH-TW-UO-Topic-search#uo-findnotoriety) · [日本語](JA-UO-Topic-search#uo-findnotoriety) · [한국어](KO-UO-Topic-search#uo-findnotoriety)

<a name="uo-findnotoriety-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.FindNotoriety(object? arg0, object? arg1);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Recherche un autre mobile un par un body/type et une notoriété autorisée. Convient lorsque vous avez besoin d’un certain type de personnage avec la bonne attitude ; les formes avancées vous permettent de contraindre le rayon, la hauteur et hue. Il ne s'agit que d'une sélection d'objet, pas d'une attaque.

<a name="uo-findnotoriety-paramètres"></a>
### Paramètres

- `type` — Un corps numérique graphic ou une chaîne hexadécimale ; pas serial, pas type de l'article porté et non du tableau. 0x0190 (400) - humain de sexe masculin, 0x0191 (401) - humaine de sexe féminin ; Ce sont différents filtres de précision. Les deux body nécessitent des appels séparés ou GetMobiles avec masque. -1 ou 0xFFFF - n'importe quel corps.
- `notoriety` — Statut de la relation avec le personnage reçu du serveur : 0 — inconnu, 1 — Innocent, 2 — Allié, 3 — Gris, 4 — Criminel, 5 — Ennemi, 6 — Meurtrier, 7 - Invulnérable. Le nombre signifie un statut ; "5|6" ou un tableau de nombres - l'un des éléments ci-dessus. Ce n'est pas la couleur des vêtements ou de la classe. Un nombre négatif (généralement -1), 0xFFFF, "any", une chaîne vide ou un tableau vide désactive séparément ce filtre. Une chaîne invalide sans nombres valides ne trouve personne. L'ordre des statuts ne définit pas la priorité. Le filtre 5 sélectionne l'ennemi plutôt que de sélectionner automatiquement n'importe quel NPC/monstre ; les valeurs réelles dépendent du serveur. Plusieurs valeurs sont combinées sous forme de OR : le nombre 5, la chaîne "5|6", ou un tableau plat de nombres/chaînes numériques. Vous pouvez mélanger des tableaux plats et des arguments individuels. L'ordre des valeurs ne fixe pas de priorité. Les jetons non numériques sont exclus ; un masque complètement erroné ne trouve rien. Les tableaux imbriqués ne sont pas des nombres et sont ignorés en tant qu'éléments non valides ; les masques multidimensionnels ne sont pas pris en charge. Caractéristique de la forme numérique à deux arguments : seul un code négatif désactive le filtre, le numérique 0xFFFF est considéré comme un code littéral et ne trouve généralement personne.
- `distance` — Rayon horizontal en cellules incluses : 5 permet la distance 0..5. La distance est max(abs(dx),abs(dy)), donc la diagonale adjacente est également 1. Par défaut ou si le nombre est négatif, c'est UO.FindDistance() qui est utilisé plutôt qu'une recherche illimitée. 0 laisse la même cellule X/Y. Pas la longueur du parcours ; les obstacles et les sols ne sont pas vérifiés par ce paramètre.
- `nearest` - false/0 par défaut : première correspondance dans l'ordre d'énumération mondiale, aucune garantie de ID le plus proche ou le plus petit. true/1 : le plus proche, s'il est égal, plus petit serial.
- `maxZ` — Abs maximum (Z de la cible - Z du propre personnage), inclus, en unités Z du monde. Il ne s'agit pas du nombre d'étages ou de cellules X/Y. maxZ=4 avec le joueur Z 10 autorise la cible Z 6..14 ; 0 nécessite exactement la même hauteur. Par défaut/pour un nombre négatif, UO.FindVertical() est pris. Dans les escaliers, un Z égal peut éliminer la cible souhaitée. Même une petite différence de Z ne prouve pas l’accessibilité du sol.
- `color` — Teinte de mobile lui-même : int ou chaîne numérique/hexadécimale. Nombre négatif (-1 par défaut) et 0xFFFF - n'importe quel hue ; 0 est exactement hue 0, et non n'importe quelle valeur. Pas la couleur de la bande de notoriété ni la teinte des vêtements. Ce paramètre ne vérifie pas la couleur de l'article porté.
- `container` - Absent par défaut : monde. Lorsqu'ils sont spécifiés, ground/"ground"/UO.Ground(), les nombres 0/1 et -1/"my" sont acceptables comme désignations de monde compatibles dans cette commande particulière. Un conteneur serial explicite ou "backpack" renvoie 0 : il n'y a aucun mobile à l'intérieur du conteneur. N'ajoute pas de recherche d'objets.

<a name="uo-findnotoriety-valeur-de-retour"></a>
### Valeur de retour

int - serial du mobile sélectionné ou 0 s'il n'y en a pas. Il s'agit de ID, et non de graphic/type, le nombre d'objets trouvés ou true/false : utilisez if (found != 0) { ... }, not found == true. Un ID trouvé peut être transmis à UO.AddObject, UO.Attack ou UO.Follow, mais chaque action de jeu est appelée séparément.

<a name="uo-findnotoriety-comportement"></a>
### Comportement

- La recherche ne lit que les mobiles déjà téléchargés par le client ; les enregistrements détruits et Ignore sont exclus. L'appel lui-même n'ouvre pas la cible, n'attaque pas, ne va pas vers la cible et ne demande pas d'objets distants au serveur.
- La distance est géométrique max(abs(dx),abs(dy)), et non la longueur de l'itinéraire. La proximité ne garantit pas l'absence de mur ni l'accessibilité d'un autre étage. La condition peut changer au retour.
- La vie, la furtivité et la ligne de vue ne sont pas automatiquement vérifiées. S'ils sont importants, utilisez GetMobiles avec aliveOnly/visibleOnly ou vos propres chèques. Avoir un serveur avec le statut Ennemi ne rend aucun NPC éligible.
- Des arguments 2 à 7. Pour transmettre maxZ, vous devez spécifier la distance précédente et la plus proche. Pour une notoriété multiple dans cette commande, utilisez un seul masque "5|6" ou un tableau plat dans le deuxième argument ; le troisième argument est la distance, pas le deuxième statut.
- Une différence de forme importante : deux arguments de notoriété NUMÉRIQUE appellent bridge.FindNotoriety, rejetant les anciens FindItem/FindCount/GetFoundItems et enregistrant toutes les correspondances. Deux arguments STRING/ARARY, ainsi que tous les formulaires avec des arguments 3..7, renvoient uniquement ID, en conservant les mêmes champs Find*. Ne lisez pas FindCount comme le résultat d'une requête étendue.
- Toutes les formes excluent self et Ignore, utilisez la limite Z ; filtres live/visibles et aucune ligne de vue. Aucune correspondance ne renvoie 0. L'illisible type/distance/maxZ/color provoque une erreur de conversion.

<a name="uo-findnotoriety-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-findnotoriety-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.FindNotoriety(0x0190, 5);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findnotoriety-1-comptez-les-hommes-et-les-femmes-ayant-une-réputation-dennemi---script-direct"></a>
#### 1. Comptez les hommes et les femmes ayant une réputation d'ennemi - script direct

**Paramètres et déroulement de l’exécution :**

- 0x0190 (400) est un corps humain masculin, 0x0191 (401) est un corps humain féminin. 5 - Ennemi. Chaque appel reçoit UN body ; la chaîne 0x0190|0x0191 n'est pas prise en charge à cette position. Les FindDistance/FindVertical actuels sont utilisés.
- Après le deuxième appel, FindItem/FindCount/GetFoundItems font référence aux corps féminins uniquement ; la première quantité est stockée dans menCount. L'homme/la femme renvoyé est le premier serial ou 0, pas le numéro. NPC avec de tels organismes peuvent également être inclus dans le résultat ; les fantômes et autres races ne sont pas inclus dans ces deux body.

```csharp
var man = UO.FindNotoriety(0x0190, 5);
var menCount = UO.FindCount();
var woman = UO.FindNotoriety(0x0191, 5);
var womenCount = UO.FindCount();
UO.Print("Male humans: " + Convert.ToString(menCount));
UO.Print("Female humans: " + Convert.ToString(womenCount));
UO.Print("Total humans: " + Convert.ToString(menCount + womenCount));
```

<a name="uo-findnotoriety-2-le-plus-proche-des-deux-statuts-limités-en-hauteur---fonction-de-script"></a>
#### 2. Le plus proche des deux statuts limités en hauteur - fonction de script

**Paramètres et déroulement de l’exécution :**

- -1 dans le premier paramètre — n'importe quel corps ; -1 dans le sixième - n'importe quel hue. ground - paix. FindCount n'a pas été mis à jour depuis ce formulaire ; utilisation trouvée.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindNotoriety(-1, "5|6", 12, true, 4, -1, "ground");
    if (Truth(found != 0))
    {
        UO.AddObject("near_enemy", found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findnotoriety-3-tableau-détats-dans-le-deuxième-paramètre---classe-de-scénario"></a>
#### 3. Tableau d'états dans le deuxième paramètre - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Le tableau contient deux codes. Les arguments de queue manquants signifient le rayon actuel/Z, le plus proche=false et tout hue. Ce n'est pas l'entrée UO.FindNotoriety(type,5,6) : là 6 serait le rayon.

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
        dynamic[] allowed = new dynamic[checked((int)(1) + 1)];
        allowed[0] = 5;
        allowed[1] = 6;
        var found = UO.FindNotoriety(0x0191, allowed);
        if (Truth(found != 0))
        {
            UO.AddObject("allowed_mobile", found);
            UO.Print("Selected ID: " + Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findquantity"></a>
## UO.FindQuantity

[Українська](UO-Topic-search#uo-findquantity) · [Русский](RU-UO-Topic-search#uo-findquantity) · [English](EN-UO-Topic-search#uo-findquantity) · [Deutsch](DE-UO-Topic-search#uo-findquantity) · [Français](FR-UO-Topic-search#uo-findquantity) · [Italiano](IT-UO-Topic-search#uo-findquantity) · [Español](ES-UO-Topic-search#uo-findquantity) · [繁體中文](ZH-TW-UO-Topic-search#uo-findquantity) · [日本語](JA-UO-Topic-search#uo-findquantity) · [한국어](KO-UO-Topic-search#uo-findquantity)

<a name="uo-findquantity-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.FindQuantity();
```

Lit la quantité actuelle dans le premier résultat de recherche.

<a name="uo-findquantity-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-findquantity-valeur-de-retour"></a>
### Valeur de retour

int - Montant actuel de l'élément avec serial FindItem, 1 pour un personnage existant, 0 pour un objet manquant/supprimé. Les autres piles trouvées ne sont pas cumulables. Contrairement à FindFullQuantity, la quantité est lue à partir de l'objet actuel lorsqu'il est appelé.

<a name="uo-findquantity-comportement"></a>
### Comportement

- Les données appartiennent à la dernière recherche normale de ce script. FindType avec les arguments 1–5, FindTypeEx, Count/CountEx/CountGround remplacent les résultats. Les commandes avancées de caractères filtrés ne sont pas nécessaires pour modifier cet instantané.
- Une nouvelle recherche sans correspondance efface FindItem, FindCount et FindFullQuantity et efface GetFoundItems. La lecture d’un résultat ne déclenche pas à elle seule une nouvelle recherche.

<a name="uo-findquantity-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-findquantity-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindQuantity();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findquantity-1-mesurer-les-résultats-de-recherche-dor---script-direct"></a>
#### 1. Mesurer les résultats de recherche d'or - script direct

**Paramètres et déroulement de l’exécution :**

- type=0x0EED – or ; color=-1 — n'importe quel hue ; backpack - uniquement le contenu direct du sac à dos sous cette forme FindType.
- int - Montant actuel de l'élément avec serial FindItem, 1 pour un personnage existant, 0 pour un objet manquant/supprimé. Les autres piles trouvées ne sont pas cumulables. Contrairement à FindFullQuantity, la quantité est lue à partir de l'objet actuel lorsqu'il est appelé.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindQuantity();
UO.Print(Convert.ToString(value));
```

<a name="uo-findquantity-2-comparer-les-éléments-et-les-unités---fonction-de-script"></a>
#### 2. Comparer les éléments et les unités - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Les quatre lectures appartiennent à une recherche jusqu'à ce qu'une autre recherche soit appelée entre les deux.
- Par exemple, deux piles de 50 : Items=2, First stack=50, All units=100 ; Le premier ID contient l'unique ID d'une pile.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findquantity-3-enregistrer-le-résultat-jusquà-la-prochaine-recherche---classe-de-script"></a>
#### 3. Enregistrer le résultat jusqu'à la prochaine recherche - classe de script

**Paramètres et déroulement de l’exécution :**

- Le premier type est de l'or, le second 0x0F7A est un type distinct de réactif. La nouvelle équipe change le plan global.
- enregistré reste le numéro de la première recherche. La deuxième lecture s'applique au réactif même s'il n'y a pas de correspondance.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindQuantity();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindQuantity()));
        return null;
    }
}
```

---

<a name="uo-findtype"></a>
## UO.FindType

[Українська](UO-Topic-search#uo-findtype) · [Русский](RU-UO-Topic-search#uo-findtype) · [English](EN-UO-Topic-search#uo-findtype) · [Deutsch](DE-UO-Topic-search#uo-findtype) · [Français](FR-UO-Topic-search#uo-findtype) · [Italiano](IT-UO-Topic-search#uo-findtype) · [Español](ES-UO-Topic-search#uo-findtype) · [繁體中文](ZH-TW-UO-Topic-search#uo-findtype) · [日本語](JA-UO-Topic-search#uo-findtype) · [한국어](KO-UO-Topic-search#uo-findtype)

<a name="uo-findtype-signatures-c"></a>
### Signatures C#

```csharp
string UO.FindType(object? arg0);
string UO.FindType(object? arg0, object? arg1);
string UO.FindType(object? arg0, object? arg1, object? arg2);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
```

Recherche parmi les éléments et personnages déjà téléchargés par le client. Vous pouvez effectuer une recherche par type, couleur, conteneur, distance et filtres supplémentaires. Le résultat est la chaîne hexadécimale serial de l'objet sélectionné ; une chaîne vide signifie aucune correspondance. La commande elle-même n'ouvre pas les conteneurs, ne ramasse pas d'objet et n'attaque pas la cible trouvée.

<a name="uo-findtype-paramètres"></a>
### Paramètres

- `type` - Un élément graphic ou un caractère body : entier ou chaîne numérique. 0x0EED - or ; 0x0190 (400) - mâle humain ; 0x0191 (401) - femme humaine. Un type 0x0190 n'inclut pas 0x0191. Pour répertorier les caractères des deux sexes, utilisez GetMobiles avec body="0x0190|0x0191" ; le masque n'est pas passé à cet unique argument FindType. Une valeur négative ou 0xFFFF efface le filtre de type.
- `color` - Teinte/couleur : entier ou chaîne numérique. -1 ou 0xFFFF signifie n'importe quelle couleur ; 0 - spécifiquement hue 0. Caractéristique de la forme à deux arguments : les lignes "ground", "backpack", "my" en deuxième position sélectionnent la zone de recherche au lieu de la couleur. "my" permet de contourner les sous-conteneurs chargés.
- `container` - Zone de recherche : "ground" - le monde, "backpack" - le niveau supérieur de votre sac à dos, "my" - un sac à dos avec des sous-conteneurs chargés sous une forme courte ; Vous pouvez également transmettre serial du conteneur ou le nom enregistré de l'objet. Les conteneurs ne s'ouvrent pas automatiquement. Les formes étendues 7–14 des arguments parcourent le contenu direct du conteneur donné et n'ont pas d'indicateur récursif.
- `range` — Le quatrième argument de la forme à quatre arguments : distance en cellules. Une valeur négative utilise le paramètre général FindDistance ; 0 ne laisse que les correspondances sur la même cellule. Pour un article dans un conteneur, la position du conteneur dans le monde est prise en compte.
- `distance` — Distance dans les cellules à la position 4 sous la forme de cinq arguments. -1 utilise FindDistance ; le nombre 0 et supérieur fixe une limite explicite. Il s'agit du rayon de recherche et non de la longueur de l'itinéraire.
- `recursive` - UNIQUEMENT le cinquième argument sous la forme de cinq arguments : 1/true - recherche également dans les sous-conteneurs chargés, 0/false - uniquement le niveau supérieur. Ce n'est pas de la notoriété. Le passage à la forme à six arguments change la signification de la position 5.
- `notoriety` — Position de 5 dans les formes d'argument 6–14. Réputation du personnage : 0 inconnu, 1 innocent, 2 allié, 3 attaquable, 4 criminel, 5 ennemi, 6 meurtrier, 7 invulnérable. Vous pouvez passer un nombre, la chaîne "3|6" ou un tableau de valeurs. -1, 0xFFFF ou "any" désactive le filtre. Lorsque le filtre est actif, les éléments sont exclus : ils n'ont pas de notoriété.
- `nearest` - Position 6 : 1/true - sélectionnez le caractère approprié le plus proche, et sous la forme étendue 7–14 - le candidat le plus proche de tout type autorisé ; si la distance est égale, serial est utilisé. 0/false préserve l'ordre de recherche. Dans la forme à six arguments, l'ordre normal de recherche d'éléments est utilisé lors de la recherche d'éléments.
- `maxZ` - Position 7 : différence de hauteur Z absolue maximale avec son propre caractère. 0 - même hauteur ; -1 prend FindVertical. Pour les articles à l’intérieur d’un conteneur, la hauteur du conteneur est vérifiée. Ce n'est pas un numéro d'étage.
- `mobileOnly` — Position 8 : 1/true — ne laisse que les personnages et les monstres ; 0/false - autorise également les éléments. S'il n'y a pas d'argument, false.
- `itemOnly` — Position 9 : 1/true — ne laisser que les objets ; 0/false - autorise également les caractères. S'il manque, false. Les mobileOnly=true et itemOnly=true simultanés donnent un résultat vide.
- `includeIgnored` — Position 10 : 1/true — autoriser les objets de IgnoreList ; 0/false - excluez-les. La valeur par défaut est false. La commande IgnoreList elle-même ne change pas.
- `includeSelf` — Position 11 : 1/true — autorisez votre propre personnage parmi les candidats mobile ; 0/false - exclure. La valeur par défaut est false. N'affecte pas les articles.
- `aliveOnly` - Position 12 : 1/true - exclure les caractères morts ; 0/false - autorise les deux états. La valeur par défaut est false. Ce filtre ne vérifie pas la santé des éléments.
- `visibleOnly` - Position 13 : 1/true - nécessite un contrôle positif IsVisible ; 0/false - ne l'utilisez pas. La valeur par défaut est false. La commande ne fonctionne toujours qu'avec les objets connus du client.
- `nameMask` — Position 14 : partie texte du nom, insensible à la casse. La chaîne "orc|troll" autorise l'une ou l'autre des deux correspondances ; les délimiteurs peuvent également être des virgules et des points-virgules. Une chaîne vide, "any" ou "-1" supprime le filtre. Il s'agit d'une recherche de sous-chaîne, pas d'une expression régulière ou d'un masque avec *. Si l'argument est manquant, le filtre est désactivé.

<a name="uo-findtype-valeur-de-retour"></a>
### Valeur de retour

string : Par exemple, "0x40001234". Si rien n'est trouvé - "". Vérifiez le résultat en le comparant avec une chaîne vide. Ne le confondez pas avec le nombre d'objets trouvés ou le nombre d'étapes pour y accéder.

<a name="uo-findtype-comportement"></a>
### Comportement

- Il existe des formulaires avec des arguments 1–14, mais il ne s'agit pas d'une longue signature avec des paramètres arbitrairement omis. Sélectionnez la ligne de syntaxe exacte ; les arguments sont transmis de manière positionnelle.
- Les formulaires 1–5 utilisent la recherche normale et mettent à jour la liste FindItem/FindCount/ des résultats. Pour les formulaires 6–14, utilisez directement la chaîne renvoyée : le filtrage des caractères se fait de manière distincte et ne promet pas de mettre à jour ces valeurs partagées.
- Pour les formes courtes, par défaut la recherche se fait dans le monde, n'importe quelle couleur, distance FindDistance, sans récursion. La chaîne « my » est un raccourci spécial pour un sac à dos avec des sous-conteneurs.
- La forme à six arguments recherche d’abord un caractère correspondant ; En l’absence de filtre de notoriété et de personnage adapté, la recherche d’objets est possible. Les formulaires 7–14 combinent les candidats résolus et appliquent des filtres supplémentaires.
- Le changement du nombre d'arguments de cinq à six est particulièrement important : le récursif est remplacé par la notoriété, et le plus proche devient le sixième argument. La valeur 1 à la position 5 signifie alors un parcours innocent et non récursif.

<a name="uo-findtype-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-findtype-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.FindType(0x0EED, -1, "backpack");
UO.Print("FindType: " + Convert.ToString(result));
```

<a name="uo-findtype-1-trouvez-de-lor-au-niveau-supérieur-du-sac-à-dos-et-traitez-le-manque-de-résultat---script-direct"></a>
#### 1. Trouvez de l'or au niveau supérieur du sac à dos et traitez le manque de résultat - script direct

**Paramètres et déroulement de l’exécution :**

- 1 : type=0x0EED - à la recherche d'or.
- 2 : color=-1 — n'importe quel hue.
- 3 : containers="backpack" - uniquement le contenu direct de votre sac à dos.
- gold reçoit la chaîne serial. La vérification gold="" sépare l'élément manquant de l'élément trouvé. Info(or) affiche des informations ; l'or ne bouge pas.

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold == ""))
{
    UO.Print("Gold was not found in the loaded backpack");
}
else
{
    UO.Print("Gold serial: " + gold);
    UO.Info(gold);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtype-2-rechercher-récursivement-un-article-dans-des-sacs-à-dos-chargés---fonction-de-script"></a>
#### 2. Rechercher récursivement un article dans des sacs à dos chargés - fonction de script

**Paramètres et déroulement de l’exécution :**

- 1 : wantedType contient graphic 0x0EED.
- 2 : -1 supprime le filtre de couleur.
- 3 : "backpack" sélectionne le conteneur racine.
- 4 : -1 utilise le FindDistance actuel.
- 5 : recursive=1 permet la traversée des sous-conteneurs ; il s'agit d'une forme à cinq arguments. Le contenu d'un sac fermé que le serveur n'a pas encore envoyé n'est pas chargé de cette façon.
- AddObject enregistre le serial trouvé sous le nom found_gold uniquement après avoir vérifié le résultat.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var wantedType = 0x0EED;
    var recursive = 1;
    var found = UO.FindType(wantedType, -1, "backpack", -1, recursive);
    if (Truth(found != ""))
    {
        UO.AddObject("found_gold", found);
        UO.Print("Saved object: " + found);
    }
    else
    {
        UO.Print("No matching item in loaded containers");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtype-3-trouvez-le-personnage-le-plus-proche-avec-lune-des-deux-réputations---classe-de-scénario"></a>
#### 3. Trouvez le personnage le plus proche avec l'une des deux réputations - classe de scénario

**Paramètres et déroulement de l’exécution :**

- 1 : body=-1 autorise n'importe quel body.
- 2 : color=-1 autorise n'importe quelle couleur.
- 3 : "ground" signifie les objets du monde chargés.
- 4 : radius=10 limite la distance à dix cellules.
- 5 : réputation="3|6" - attaquable ou meurtrier. C'est de la notoriété, pas récursif.
- 6 : le plus proche=1 vous demande de choisir le plus proche. Le filtre de réputation exclut les éléments. L'exemple affiche uniquement des informations et n'attaque pas la cible.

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
        var body = -1;
        var radius = 10;
        var reputation = "3|6";
        var nearest = 1;
        var found = UO.FindType(body, -1, "ground", radius, reputation, nearest);
        if (Truth(found != ""))
        {
            UO.Print("Matching mobile: " + found);
            UO.Info(found);
        }
        else
        {
            UO.Print("No matching mobile within the radius");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-findtype-4-les-quatorze-paramètres--un-mob-visible-en-direct-avec-un-nom-approprié---script-direct"></a>
#### 4. Les quatorze paramètres : un mob visible en direct avec un nom approprié - script direct

**Paramètres et déroulement de l’exécution :**

- 1 body=-1 et 2 hue=-1 ne limitent pas le type et la couleur.
- 3 scope="ground" - recherche dans le monde ; 4 radius=5 - pas plus de cinq cellules.
- 5 réputation=-1 autorise toute notoriété ; 6 le plus proche=1 sélectionne le plus proche.
- 7 maxZ=16 permet des différences de hauteur absolues jusqu'à 16 unités.
- 8 mobileOnly=1 exclut les éléments ; 9 itemOnly=0 n'interdit pas les mobs.
- 10 includeIgnored=0 conserve l'effet de IgnoreList.
- 11 includeSelf=0 exclut votre personnage.
- 12 aliveOnly=1 et 13 visibleOnly=1 laissent les candidats visibles en vie.
- 14 names="orc|troll" nécessite la sous-chaîne orc ou troll dans un nom déjà connu du client. Tous les filtres doivent être exécutés simultanément.

```csharp
var body = -1;
var hue = -1;
var scope = "ground";
var radius = 5;
var reputation = -1;
var nearest = 1;
var maxZ = 16;
var mobileOnly = 1;
var itemOnly = 0;
var includeIgnored = 0;
var includeSelf = 0;
var aliveOnly = 1;
var visibleOnly = 1;
var names = "orc|troll";
var found = UO.FindType(body, hue, scope, radius, reputation, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, names);
if (Truth(found == ""))
{
    UO.Print("No loaded mobile satisfies every filter");
}
else
{
    UO.Print("Selected serial: " + found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtype-5-forme-abrégée-de-recherche-de-sac-à-dos---fonction-de-script"></a>
#### 5. Forme abrégée de recherche de sac à dos - fonction de script

**Paramètres et déroulement de l’exécution :**

- 1 wantedType=0x0EED est de l'or.
- 2 "my" est une chaîne spéciale de forme à deux arguments : sélectionne un sac à dos, inclut la récursivité et n'importe quelle couleur. Ici, le deuxième argument n'est pas hue.
- Pour le niveau supérieur, au lieu de "my", passez "backpack" ; pour le monde - "ground". Le numéro en deuxième position, au contraire, sera un filtre de couleur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var wantedType = 0x0EED;
    var found = UO.FindType(wantedType, "my");
    if (Truth(found != ""))
    {
        UO.Print("Found in backpack or a loaded subcontainer: " + found);
    }
    else
    {
        UO.Print("Nothing found");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-findtypeex"></a>
## UO.FindTypeEx

[Українська](UO-Topic-search#uo-findtypeex) · [Русский](RU-UO-Topic-search#uo-findtypeex) · [English](EN-UO-Topic-search#uo-findtypeex) · [Deutsch](DE-UO-Topic-search#uo-findtypeex) · [Français](FR-UO-Topic-search#uo-findtypeex) · [Italiano](IT-UO-Topic-search#uo-findtypeex) · [Español](ES-UO-Topic-search#uo-findtypeex) · [繁體中文](ZH-TW-UO-Topic-search#uo-findtypeex) · [日本語](JA-UO-Topic-search#uo-findtypeex) · [한국어](KO-UO-Topic-search#uo-findtypeex)

<a name="uo-findtypeex-signatures-c"></a>
### Signatures C#

```csharp
int UO.FindTypeEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

Recherche un graphique et une couleur dans un conteneur ou au sol et renvoie celui trouvé ID.

<a name="uo-findtypeex-paramètres"></a>
### Paramètres

- `ObjType` - Élément graphique/body, pas serial. 0..65534 - graphiques spécifiques ; -1 ou 0xFFFF - n'importe lequel. Les autres int négatifs dans ce client suppriment également le filtre.
- `Color` — La teinte, pas le nombre d'éléments. 0 - objet non peint ; -1 ou 0xFFFF - n'importe quel hue. Les autres négatifs int suppriment également le filtre de couleur.
- `Container` - Masse : UO.Ground(), 0, -1, 0xFFFFFFFF ou chaîne ground. Sac à dos : ficelle backpack ou son serial. Le nombre décimal/hexadécimal serial et le nom AddObject sont acceptés. my sélectionne l'intégralité de l'inventaire de son personnage, y compris l'équipement et les sacs attachés. Un nom inconnu provoque une erreur de script. Vérifiez le serial résultant : le 0 explicite sélectionne le sol. Les noms ground/backpack sont plus clairs que les désignations numériques, qui diffèrent selon les familles de commandes.
- `InSub` - Obligatoire true/false (1/0). false - contenu direct d'un conteneur spécifique ; true – sacs imbriqués également chargés. Pour la terre, la récursivité ne change rien. my sélectionne déjà tout l'inventaire du personnage.

<a name="uo-findtypeex-valeur-de-retour"></a>
### Valeur de retour

int : serial première correspondance dans l'ordre de parcours local ; 0 s'il n'y a pas de correspondance. Pas graphic, count, array ou bool. Vérifiez le résultat != 0, pas le résultat == true ou le résultat == 1. Une pile est considérée comme un objet ; Mobile - un objet et une unité. L'ordre n'implique pas la proximité et n'est pas garanti entre les recherches.

<a name="uo-findtypeex-comportement"></a>
### Comportement

- Les quatre arguments positionnels sont nécessaires. Il n'y a pas d'arguments facultatifs.
- Earth utilise les FindDistance et FindVertical de ce script, exclut self et inclut l'élément et le mobile appropriés. La recherche dans un conteneur spécifique n’applique pas ces limites de distance/hauteur. Dans les deux cas, les Ignore et les objets détruits sont exclus.
- Avant le contournement, FindItem, FindCount, FindFullQuantity et GetFoundItems sont effacés. Ils se rapportent alors à cette recherche ; une recherche vide laisse des zéros et un tableau vide. FindFullQuantity résume le maximum (1, Montant) des éléments et par 1 pour Mobile. FindQuantity lit la quantité actuelle FindItem. Enregistrez GetFoundItems si, après une autre recherche, la liste précédente est toujours nécessaire.
- Le pont traverse les éléments chargés une fois, puis le mobile si le terrain est sélectionné. Le type, la couleur et au moins un conteneur doivent correspondre. Un objet est compté une fois, même s'il remplit plusieurs conditions. Il n’y a pas de traversée complète et répétée du monde pour chaque combinaison.
- Seules les données reçues par le client sont lues. Les conteneurs ne s'ouvrent pas, les cellules de la carte ne se chargent pas, il n'y a pas de transfert. Un résultat vide ne prouve pas que le coffre sur le serveur est vide. Si un lien actif est nécessaire, cochez Connected : la recherche elle-même lit l'état local.
- La première correspondance locale est stockée ici ; un nom inconnu ne fait pas basculer la recherche vers le sac à dos. Ground accepte également 0 ; votre FindDistance par défaut 18, maximum 255. Ce sont les caractéristiques de ce client.

<a name="uo-findtypeex-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-findtypeex-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print("FindTypeEx: " + Convert.ToString(result));
```

<a name="uo-findtypeex-1-contenu-direct-du-sac-à-dos---script-direct"></a>
#### 1. Contenu direct du sac à dos - script direct

**Paramètres et déroulement de l’exécution :**

- 0x0EED - or, -1 - n'importe quel hue ; backpack/false exclut les sacs imbriqués. Les trois lignes génèrent le premier ID en hexadécimal sans 0x, le nombre d'objets et la somme des uns. Deux piles de 20 et 50 : objets 2, unités 70.

```csharp
var item = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print(Hex(item));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findtypeex-2-fonction-de-recherche-au-sol-à-temps-plein---fonction-de-script"></a>
#### 2. Fonction de recherche au sol à temps plein - Fonction de script

**Paramètres et déroulement de l’exécution :**

- radius=5 et height=10 fonctionnent à l'intérieur de FindGoldNearSelf. Restaure enfin les deux limites même en cas de retour ou d'erreur. La fonction renvoie serial or ou 0 ; Vérifications principales != 0 avant la sortie.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = FindGoldNearSelf(5, 10);
    if (Truth(item != 0))
    {
        UO.Print(Hex(item));
    }
    else
    {
        UO.Print("Empty");
    }

    return null;
}

dynamic FindGoldNearSelf(dynamic radius, dynamic height)
{
    var oldDistance = UO.FindDistance();
    var oldVertical = UO.FindVertical();
    try
    {
        UO.FindDistance(radius);
        UO.FindVertical(height);
        return UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldVertical);
    }
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtypeex-3-nom-du-conteneur-et-sacs-imbriqués---classe-de-script"></a>
#### 3. Nom du conteneur et sacs imbriqués - classe de script

**Paramètres et déroulement de l’exécution :**

- GetSerial autorise backpack ; la vérification de zéro empêche la sélection aléatoire du sol. AddObject enregistre ID sous search_bag. true comprend des sacs imbriqués. GetFoundItems stocke un tableau séparé ; IsObjectExists revérifie tous les ID.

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
        var bag = UO.GetSerial("backpack");
        if (Truth(bag != "0x00000000"))
        {
            UO.AddObject("search_bag", bag);
            UO.FindTypeEx(0x0EED, -1, "search_bag", true);
            var items = UO.GetFoundItems();
            foreach (var item in items)
            {
                if (Truth(UO.IsObjectExists(item)))
                {
                    UO.Print(Hex(item));
                }
            }
        }

        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findtypesarrayex"></a>
## UO.FindTypesArrayEx

[Українська](UO-Topic-search#uo-findtypesarrayex) · [Русский](RU-UO-Topic-search#uo-findtypesarrayex) · [English](EN-UO-Topic-search#uo-findtypesarrayex) · [Deutsch](DE-UO-Topic-search#uo-findtypesarrayex) · [Français](FR-UO-Topic-search#uo-findtypesarrayex) · [Italiano](IT-UO-Topic-search#uo-findtypesarrayex) · [Español](ES-UO-Topic-search#uo-findtypesarrayex) · [繁體中文](ZH-TW-UO-Topic-search#uo-findtypesarrayex) · [日本語](JA-UO-Topic-search#uo-findtypesarrayex) · [한국어](KO-UO-Topic-search#uo-findtypesarrayex)

<a name="uo-findtypesarrayex-signatures-c"></a>
### Signatures C#

```csharp
int UO.FindTypesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

En un seul parcours, il recherche différents graphiques, couleurs et conteneurs et renvoie celui trouvé ID. La liste complète est lue via GetFoundItems.

<a name="uo-findtypesarrayex-paramètres"></a>
### Paramètres

- `ObjTypes` - Élément graphique/body, pas serial. 0..65534 - graphiques spécifiques ; -1 ou 0xFFFF - n'importe lequel. Les autres int négatifs dans ce client suppriment également le filtre.
- `Colors` — La teinte, pas le nombre d'éléments. 0 - objet non peint ; -1 ou 0xFFFF - n'importe quel hue. Les autres négatifs int suppriment également le filtre de couleur.
- `Containers` - Masse : UO.Ground(), 0, -1, 0xFFFFFFFF ou chaîne ground. Sac à dos : ficelle backpack ou son serial. Le nombre décimal/hexadécimal serial et le nom AddObject sont acceptés. my sélectionne l'intégralité de l'inventaire de son personnage, y compris l'équipement et les sacs attachés. Un nom inconnu provoque une erreur de script. Vérifiez le serial résultant : le 0 explicite sélectionne le sol. Les noms ground/backpack sont plus clairs que les désignations numériques, qui diffèrent selon les familles de commandes.
- `InSub` - Obligatoire true/false (1/0). false - contenu direct d'un conteneur spécifique ; true – sacs imbriqués également chargés. Pour la terre, la récursivité ne change rien. my sélectionne déjà tout l'inventaire du personnage.

<a name="uo-findtypesarrayex-valeur-de-retour"></a>
### Valeur de retour

int : serial première correspondance dans l'ordre de parcours local ; 0 s'il n'y a pas de correspondance. Pas graphic, count, array ou bool. Vérifiez le résultat != 0, pas le résultat == true ou le résultat == 1. Une pile est considérée comme un objet ; Mobile - un objet et une unité. L'ordre n'implique pas la proximité et n'est pas garanti entre les recherches.

<a name="uo-findtypesarrayex-comportement"></a>
### Comportement

- Le tableau est transmis ; une seule valeur est également traitée comme un tableau d'un élément. déclarer les valeurs des variables[1] crée les indices 0 et 1 : remplissez chacun. Les types et les couleurs sont des options indépendantes et non des paires par index. Un masque « n’importe » dans n’importe quelle position ou un tableau vide de types/couleurs supprime ce filtre. Un tableau vide de conteneurs sélectionne l'inventaire du personnage. Les répétitions et les intersections de conteneurs ne dupliquent pas ID.
- Les quatre arguments positionnels sont nécessaires. Il n'y a pas d'arguments facultatifs.
- Earth utilise les FindDistance et FindVertical de ce script, exclut self et inclut l'élément et le mobile appropriés. La recherche dans un conteneur spécifique n’applique pas ces limites de distance/hauteur. Dans les deux cas, les Ignore et les objets détruits sont exclus.
- Avant le contournement, FindItem, FindCount, FindFullQuantity et GetFoundItems sont effacés. Ils se rapportent alors à cette recherche ; une recherche vide laisse des zéros et un tableau vide. FindFullQuantity résume le maximum (1, Montant) des éléments et par 1 pour Mobile. FindQuantity lit la quantité actuelle FindItem. Enregistrez GetFoundItems si, après une autre recherche, la liste précédente est toujours nécessaire.
- Le pont traverse les éléments chargés une fois, puis le mobile si le terrain est sélectionné. Le type, la couleur et au moins un conteneur doivent correspondre. Un objet est compté une fois, même s'il remplit plusieurs conditions. Il n’y a pas de traversée complète et répétée du monde pour chaque combinaison.
- Seules les données reçues par le client sont lues. Les conteneurs ne s'ouvrent pas, les cellules de la carte ne se chargent pas, il n'y a pas de transfert. Un résultat vide ne prouve pas que le coffre sur le serveur est vide. Si un lien actif est nécessaire, cochez Connected : la recherche elle-même lit l'état local.
- La première correspondance locale est stockée ici ; un nom inconnu ne fait pas basculer la recherche vers le sac à dos. Ground accepte également 0 ; votre FindDistance par défaut 18, maximum 255. Ce sont les caractéristiques de ce client.

<a name="uo-findtypesarrayex-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-findtypesarrayex-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.FindTypesArrayEx(new[] { 0x0EED }, new[] { -1 }, new[] { "backpack" }, false);
UO.Print("FindTypesArrayEx: " + Convert.ToString(result));
```

<a name="uo-findtypesarrayex-1-deux-graphiques-au-sol---script-direct"></a>
#### 1. Deux graphiques au sol - script direct

**Paramètres et déroulement de l’exécution :**

- les types contiennent de l'or 0x0EED et de la perle noire 0x0F7A ; une couleur = -1 - n'importe quel hue, un Ground - terre. false ne change rien sur terre. Les limites de recherche actuelles s'appliquent. ID, le nombre d'objets et la somme des unités sont affichés.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0EED;
types[1] = 0x0F7A;
dynamic[] colors = new dynamic[checked((int)(0) + 1)];
colors[0] = -1;
dynamic[] containers = new dynamic[checked((int)(0) + 1)];
containers[0] = UO.Ground();
var first = UO.FindTypesArrayEx(types, colors, containers, false);
UO.Print(Hex(first));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findtypesarrayex-2-de-lor-dans-le-sac-à-dos-et-au-sol---fonction-script"></a>
#### 2. De l'or dans le sac à dos et au sol - fonction script

**Paramètres et déroulement de l’exécution :**

- types - uniquement de l'or; couleurs - n'importe quel hue. Conteneurs - backpack et terrains ; true comprend des sacs imbriqués. Les objets/piles et les unités des deux zones sont sortis, chaque objet étant compté une fois.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] types = new dynamic[checked((int)(0) + 1)];
    types[0] = 0x0EED;
    dynamic[] colors = new dynamic[checked((int)(0) + 1)];
    colors[0] = -1;
    dynamic[] containers = new dynamic[checked((int)(1) + 1)];
    containers[0] = "backpack";
    containers[1] = UO.Ground();
    UO.FindTypesArrayEx(types, colors, containers, true);
    UO.Print(Convert.ToString(UO.FindCount()));
    UO.Print(Convert.ToString(UO.FindFullQuantity()));
    return null;
}
```

<a name="uo-findtypesarrayex-3-fonction-complète-avec-liste-de-résultats---classe-de-script"></a>
#### 3. Fonction complète avec liste de résultats - Classe de script

**Paramètres et déroulement de l’exécution :**

- SearchTypesIn(container,firstType,secondType) renvoie un Array<int>, alors que la commande intégrée renvoie un seul int ID. La fonction complète ci-dessus remplit les tableaux, recherche de manière récursive et copie immédiatement GetFoundItems. Main vérifie chaque ID stocké et le sort.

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
        var items = SearchTypesIn("backpack", 0x0EED, 0x0F7A);
        foreach (var item in items)
        {
            if (Truth(UO.IsObjectExists(item)))
            {
                UO.Print(Hex(item));
            }
        }

        return null;
    }

    dynamic SearchTypesIn(dynamic container, dynamic firstType, dynamic secondType)
    {
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = container;
        UO.FindTypesArrayEx(types, colors, containers, true);
        return UO.GetFoundItems();
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findvertical"></a>
## UO.FindVertical

[Українська](UO-Topic-search#uo-findvertical) · [Русский](RU-UO-Topic-search#uo-findvertical) · [English](EN-UO-Topic-search#uo-findvertical) · [Deutsch](DE-UO-Topic-search#uo-findvertical) · [Français](FR-UO-Topic-search#uo-findvertical) · [Italiano](IT-UO-Topic-search#uo-findvertical) · [Español](ES-UO-Topic-search#uo-findvertical) · [繁體中文](ZH-TW-UO-Topic-search#uo-findvertical) · [日本語](JA-UO-Topic-search#uo-findvertical) · [한국어](KO-UO-Topic-search#uo-findvertical)

<a name="uo-findvertical-signatures-c"></a>
### Signatures C#

```csharp
int UO.FindVertical();
void UO.FindVertical(object? arg0);
```

Lit ou modifie la différence de hauteur autorisée dans la recherche par défaut.

<a name="uo-findvertical-paramètres"></a>
### Paramètres

- `value` - Facultatif int. Sans argument - lecture ; valeur — réglage. La valeur est limitée à la plage 0..120 ; le négatif devient 0 plutôt que no-limit. Dans le nouveau runtime : 2 ; l'état restauré peut contenir une valeur différente. Le nombre fractionnaire est tronqué à zéro ; les chaînes numériques double/0x sont également acceptables. Utilisez int pour éviter la conversion implicite.

<a name="uo-findvertical-valeur-de-retour"></a>
### Valeur de retour

Sans arguments : int - limite actuelle (différence en unités mondiales Z), introuvable ID, nombre d'objets ou bool. 0 signifie limite zéro, pas échec. Avec valeur : void - aucune valeur ; ce n'est pas true/false ou l'ancien paramètre. Une fois installé, lisez FindVertical() pour connaître la valeur stockée.

<a name="uo-findvertical-comportement"></a>
### Comportement

- Hauteur : abs(object.Z - player.Z), dans les deux sens, y compris la bordure. Pour 0 seul le même Z convient. Il ne s'agit pas du numéro d'étage ni du nombre de cellules horizontales.
- Le paramètre est stocké dans le runtime du script actuel ; ses procédures utilisent une valeur unique. Les environnements d'exécution indépendants ont des paramètres distincts. La lecture et l'écriture ne déclenchent pas de recherche, n'effacent pas FindItem/FindCount/GetFoundItems, n'envoient pas de paquet, ne déplacent pas de caractère ou ne chargent pas d'objets distants.
- FindTypeEx et FindTypesArrayEx utilisent ces limites lors de recherches au sol, mais pas à l'intérieur du conteneur. Les filtres restants sont type, hue, Ignore et la présence d'un objet chargé. FindAtCoord ignore les deux limites. Dans les commandes étendues, la distance explicite/maxZ peut remplacer les paramètres ; -1 dans de tels paramètres signifie prendre le réglage, par opposition à définir le réglage lui-même sur -1. FindList filtre également Z lors de la recherche de conteneurs ; l'exception de conteneur spécifiée ne s'applique pas à celui-ci.
- Avant de rechercher temporairement, enregistrez la valeur et restaurez-la dans Enfin. L'installation n'est pas automatiquement annulée. Fonctionne enfin avec une achèvement normale et une erreur de script détectée ; L'arrêt d'urgence ne peut pas être utilisé comme mécanisme de nettoyage.

<a name="uo-findvertical-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-findvertical-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.FindVertical();
UO.Print("FindVertical: " + Convert.ToString(result));
```

<a name="uo-findvertical-1-lecture-définition-et-limite-de-plage---script-direct"></a>
#### 1. Lecture, définition et limite de plage - Script direct

**Paramètres et déroulement de l’exécution :**

- précédent enregistre le réglage actuel. value:=10 définit la limite normale ; 1000 montre la limite à 120. Print lit le résultat comme un appel séparé sans argument. Restaure enfin le précédent.

```csharp
var previous = UO.FindVertical();
try
{
    UO.FindVertical(10);
    UO.Print(Convert.ToString(UO.FindVertical()));
    UO.FindVertical(1000);
    UO.Print(Convert.ToString(UO.FindVertical()));
}
finally
{
    UO.FindVertical(previous);
}
```

<a name="uo-findvertical-2-recherche-au-sol-temporaire---fonction-de-script"></a>
#### 2. Recherche au sol temporaire - Fonction de script

**Paramètres et déroulement de l’exécution :**

- précédent enregistre le paramètre du code d'appel. 10 modifie uniquement FindVertical ; la deuxième limite reste la même. 0x0EED - graphiques dorés, -1 - n'importe quel hue, Container=-1 - monde, false - sans récursion de conteneur. identifiant - un serial ; != 0 vérifie la disponibilité. FindCount compte les objets/piles entiers. Restaure enfin le paramètre, pas la liste des résultats.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindVertical();
    try
    {
        UO.FindVertical(10);
        var id = UO.FindTypeEx(0x0EED, -1, -1, false);
        if (Truth(id != 0))
        {
            UO.Print(Hex(id) + ":" + Convert.ToString(UO.FindCount()));
        }
        else
        {
            UO.Print("0");
        }
    }
    finally
    {
        UO.FindVertical(previous);
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findvertical-3-fonction-complète-countgroundinrange---classe-de-script"></a>
#### 3. Fonction complète CountGroundInRange - classe de script

**Paramètres et déroulement de l’exécution :**

- CountGroundInRange(graphic, radius, height) stocke les deux limites, définit radius=5 et height=10, recherche graphic=0x0EED et renvoie FindCount(). Une pile est considérée comme un objet. La fonction complète est donnée après Main. Restaure enfin les deux limites même en sortant via return ; le résultat de la recherche reste disponible.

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
        var count = CountGroundInRange(0x0EED, 5, 10);
        UO.Print(Convert.ToString(count));
        return null;
    }

    dynamic CountGroundInRange(dynamic graphic, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypeEx(graphic, -1, -1, false);
            return UO.FindCount();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }
}
```

---

<a name="uo-getfindedlist"></a>
## UO.GetFindedList

[Українська](UO-Topic-search#uo-getfindedlist) · [Русский](RU-UO-Topic-search#uo-getfindedlist) · [English](EN-UO-Topic-search#uo-getfindedlist) · [Deutsch](DE-UO-Topic-search#uo-getfindedlist) · [Français](FR-UO-Topic-search#uo-getfindedlist) · [Italiano](IT-UO-Topic-search#uo-getfindedlist) · [Español](ES-UO-Topic-search#uo-getfindedlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-getfindedlist) · [日本語](JA-UO-Topic-search#uo-getfindedlist) · [한국어](KO-UO-Topic-search#uo-getfindedlist)

<a name="uo-getfindedlist-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetFindedList(object? arg0);
```

Crée une copie de la liste ID de la dernière recherche normale.

<a name="uo-getfindedlist-paramètres"></a>
### Paramètres

- `UserList` — Argument de compatibilité requis. Dans l'implémentation actuelle, elle n'est ni renseignée ni modifiée : la liste est renvoyée comme résultat de la commande. Vous pouvez réussir 0. Pour un formulaire sans arguments, utilisez GetFoundItems.

<a name="uo-getfindedlist-valeur-de-retour"></a>
### Valeur de retour

Array<int> est un tableau distinct serial/ID dans le dernier ordre de recherche. Un tableau vide s'il n'y avait aucune correspondance. Ne contient pas graphic, hue ou Montant. La modification du tableau renvoyé ne modifie pas la liste de recherche enregistrée.

<a name="uo-getfindedlist-comportement"></a>
### Comportement

- Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur.
- Array - tableau avec des indices commençant à 0. Enregistrez-le dans var, vérifiez ArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir.
- Les données appartiennent à la dernière recherche normale de ce script. FindType avec les arguments 1–5, FindTypeEx, Count/CountEx/CountGround remplacent les résultats. Les commandes avancées de caractères filtrés ne sont pas nécessaires pour modifier cet instantané.
- Une nouvelle recherche sans correspondance efface FindItem, FindCount et FindFullQuantity et efface GetFoundItems. La lecture d’un résultat ne déclenche pas à elle seule une nouvelle recherche.

<a name="uo-getfindedlist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getfindedlist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.GetFindedList(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getfindedlist-1-obtenir-la-taille-de-la-liste---script-direct"></a>
#### 1. Obtenir la taille de la liste - script direct

**Paramètres et déroulement de l’exécution :**

- Le FindType habituel pour l'or dans le sac à dos est préfabriqué. UserList=0 n'est pas un paramètre de sortie.
- Longueur - nombre d'enregistrements/ID. Ce n'est pas le montant du montant en piles. La liste vide donne 0.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var items = UO.GetFindedList(0);
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getfindedlist-2-parcourez-tous-les-éléments-trouvés-id---fonction-de-script"></a>
#### 2. Parcourez tous les éléments trouvés ID - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le FindType habituel pour l'or dans le sac à dos est préfabriqué. UserList=0 n'est pas un paramètre de sortie.
- items[i] — numérique serial. Hex est utilisé uniquement pour la sortie. La boucle n'accède pas au dernier index.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    var items = UO.GetFindedList(0);
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfindedlist-3-vérifier-le-premier-enregistrement-avant-de-lire---classe-de-script"></a>
#### 3. Vérifier le premier enregistrement avant de lire - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le FindType habituel pour l'or dans le sac à dos est préfabriqué. UserList=0 n'est pas un paramètre de sortie.
- Deux choses différentes sont vérifiées : l'enregistrement dans l'instantané et l'existence actuelle de l'objet. Ordre sans tri explicite ne signifie pas proximité.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var items = UO.GetFindedList(0);
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getfounditems"></a>
## UO.GetFoundItems

[Українська](UO-Topic-search#uo-getfounditems) · [Русский](RU-UO-Topic-search#uo-getfounditems) · [English](EN-UO-Topic-search#uo-getfounditems) · [Deutsch](DE-UO-Topic-search#uo-getfounditems) · [Français](FR-UO-Topic-search#uo-getfounditems) · [Italiano](IT-UO-Topic-search#uo-getfounditems) · [Español](ES-UO-Topic-search#uo-getfounditems) · [繁體中文](ZH-TW-UO-Topic-search#uo-getfounditems) · [日本語](JA-UO-Topic-search#uo-getfounditems) · [한국어](KO-UO-Topic-search#uo-getfounditems)

<a name="uo-getfounditems-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetFoundItems();
```

Crée une copie de la liste ID de la dernière recherche normale.

<a name="uo-getfounditems-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getfounditems-valeur-de-retour"></a>
### Valeur de retour

Array<int> est un tableau distinct serial/ID dans le dernier ordre de recherche. Un tableau vide s'il n'y avait aucune correspondance. Ne contient pas graphic, hue ou Montant. La modification du tableau renvoyé ne modifie pas la liste de recherche enregistrée.

<a name="uo-getfounditems-comportement"></a>
### Comportement

- Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur.
- Array - tableau avec des indices commençant à 0. Enregistrez-le dans var, vérifiez ArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir.
- Les données appartiennent à la dernière recherche normale de ce script. FindType avec les arguments 1–5, FindTypeEx, Count/CountEx/CountGround remplacent les résultats. Les commandes avancées de caractères filtrés ne sont pas nécessaires pour modifier cet instantané.
- Une nouvelle recherche sans correspondance efface FindItem, FindCount et FindFullQuantity et efface GetFoundItems. La lecture d’un résultat ne déclenche pas à elle seule une nouvelle recherche.

<a name="uo-getfounditems-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getfounditems-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.GetFoundItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getfounditems-1-obtenir-la-taille-de-la-liste---script-direct"></a>
#### 1. Obtenir la taille de la liste - script direct

**Paramètres et déroulement de l’exécution :**

- Le FindType habituel pour l'or dans le sac à dos est préfabriqué. Il n'y a pas de paramètres.
- Longueur - nombre d'enregistrements/ID. Ce n'est pas le montant du montant en piles. La liste vide donne 0.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var items = UO.GetFoundItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getfounditems-2-parcourez-tous-les-éléments-trouvés-id---fonction-de-script"></a>
#### 2. Parcourez tous les éléments trouvés ID - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le FindType habituel pour l'or dans le sac à dos est préfabriqué. Il n'y a pas de paramètres.
- items[i] — numérique serial. Hex est utilisé uniquement pour la sortie. La boucle n'accède pas au dernier index.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    var items = UO.GetFoundItems();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfounditems-3-vérifier-le-premier-enregistrement-avant-de-lire---classe-de-script"></a>
#### 3. Vérifier le premier enregistrement avant de lire - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le FindType habituel pour l'or dans le sac à dos est préfabriqué. Il n'y a pas de paramètres.
- Deux choses différentes sont vérifiées : l'enregistrement dans l'instantané et l'existence actuelle de l'objet. Ordre sans tri explicite ne signifie pas proximité.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var items = UO.GetFoundItems();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getignorelist"></a>
## UO.GetIgnoreList

[Українська](UO-Topic-search#uo-getignorelist) · [Русский](RU-UO-Topic-search#uo-getignorelist) · [English](EN-UO-Topic-search#uo-getignorelist) · [Deutsch](DE-UO-Topic-search#uo-getignorelist) · [Français](FR-UO-Topic-search#uo-getignorelist) · [Italiano](IT-UO-Topic-search#uo-getignorelist) · [Español](ES-UO-Topic-search#uo-getignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-getignorelist) · [日本語](JA-UO-Topic-search#uo-getignorelist) · [한국어](KO-UO-Topic-search#uo-getignorelist)

<a name="uo-getignorelist-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetIgnoreList();
```

Affiche le ID spécifique ajouté au filtre serial via Ignore. Aide à vérifier quels éléments ont déjà été traités et sont exclus de la recherche. Les règles nommées type/hue de AddIgnoreList ne sont pas incluses dans ce tableau.

<a name="uo-getignorelist-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getignorelist-valeur-de-retour"></a>
### Valeur de retour

Tableau<int> - serial de la liste Ignore par ordre croissant de numérique ID. Tableau vide lorsque la liste est vide. ID n'existe peut-être plus dans le monde ; Il s'agit de règles de recherche et non d'une liste d'éléments visibles.

<a name="uo-getignorelist-comportement"></a>
### Comportement

- Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur.
- Array - tableau avec des indices commençant à 0. Enregistrez-le dans var, vérifiez ArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir.
- Dans le client, l'ensemble appartient à l'état général des scripts de profil. Le tableau est une copie : IgnoreOff(serial) efface une exception, IgnoreReset efface tous les serial. Ils ne désactivent pas les règles sélectionnées type/hue ; ils nécessitent SelectIgnoreList, DeleteIgnoreList ou ClearIgnoreList. GetContent/GetEquipment et GetWorldItems sans arguments n'appliquent pas eux-mêmes ce filtre.

<a name="uo-getignorelist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getignorelist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetIgnoreList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getignorelist-1-obtenir-la-taille-de-la-liste---script-direct"></a>
#### 1. Obtenir la taille de la liste - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a aucun paramètre ; un instantané des exceptions serial évidentes est lu. Un tableau vide ne signifie pas que les règles nommées type/hue sont manquantes.
- Longueur - nombre d'enregistrements/ID. Ce n'est pas le montant du montant en piles. La liste vide donne 0.

```csharp
var items = UO.GetIgnoreList();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getignorelist-2-parcourez-tous-les-éléments-trouvés-id---fonction-de-script"></a>
#### 2. Parcourez tous les éléments trouvés ID - fonction de script

**Paramètres et déroulement de l’exécution :**

- Il n'y a aucun paramètre ; un instantané des exceptions serial évidentes est lu. Un tableau vide ne signifie pas que les règles nommées type/hue sont manquantes.
- items[i] — numérique serial. Hex est utilisé uniquement pour la sortie. La boucle n'accède pas au dernier index.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetIgnoreList();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getignorelist-3-vérifier-le-premier-enregistrement-avant-de-lire---classe-de-script"></a>
#### 3. Vérifier le premier enregistrement avant de lire - Classe de script

**Paramètres et déroulement de l’exécution :**

- Il n'y a aucun paramètre ; un instantané des exceptions serial évidentes est lu. Un tableau vide ne signifie pas que les règles nommées type/hue sont manquantes.
- Deux choses différentes sont vérifiées : l'enregistrement dans l'instantané et l'existence actuelle de l'objet. Ordre sans tri explicite ne signifie pas proximité.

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
        var items = UO.GetIgnoreList();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getworlditems"></a>
## UO.GetWorldItems

[Українська](UO-Topic-search#uo-getworlditems) · [Русский](RU-UO-Topic-search#uo-getworlditems) · [English](EN-UO-Topic-search#uo-getworlditems) · [Deutsch](DE-UO-Topic-search#uo-getworlditems) · [Français](FR-UO-Topic-search#uo-getworlditems) · [Italiano](IT-UO-Topic-search#uo-getworlditems) · [Español](ES-UO-Topic-search#uo-getworlditems) · [繁體中文](ZH-TW-UO-Topic-search#uo-getworlditems) · [日本語](JA-UO-Topic-search#uo-getworlditems) · [한국어](KO-UO-Topic-search#uo-getworlditems)

<a name="uo-getworlditems-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetWorldItems();
dynamic UO.GetWorldItems(object? arg0);
dynamic UO.GetWorldItems(object? arg0, object? arg1);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Renvoie un tableau ID d'éléments du monde ou du conteneur sélectionné.

<a name="uo-getworlditems-paramètres"></a>
### Paramètres

- `type` - Premier argument de la forme filtrée : graphic/type, -1 ou 0xFFFF - any. Ce n'est pas serial. Sans tous les arguments, un formulaire distinct sans filtrage est utilisé.
- `color` - Teinte ; par défaut - 1, n'importe quelle couleur. 0xFFFF accepte également n'importe quel hue.
- `distance` — Rayon dans les cellules le long de X/Y. Valeur négative ou absence utiliser FindDistance ; 0 signifie la même cellule. Pour un conteneur, c'est la distance jusqu'au conteneur qui est vérifiée, et non son X/Y interne.
- `container` - Par défaut à la terre. ground, numérique 0/1 et leurs chaînes sont rectifiées. backpack, my et numérique -1 sont le contenu direct du sac à dos. Série/chaîne hexadécimale/alias du conteneur - son contenu direct ; self sélectionne les éléments dont le parent est un personnage. Un nom inconnu et un sac à dos manquant donnent un tableau vide, pas un terrain.
- `nearest` — Par défaut false. true trie par distance, puis par numérique serial. Pour un conteneur, la distance pour tous les résultats est la même.
- `maxZ` — Différence de hauteur admissible par rapport à self. Valeur négative ou absence utiliser FindVertical ; 0 nécessite la même hauteur. Dans un conteneur, la hauteur du conteneur lui-même est prise en compte.

<a name="uo-getworlditems-valeur-de-retour"></a>
### Valeur de retour

Tableau<int> - Éléments serial/ID, pas type, coordonnées ou montant. Un tableau vide sans correspondance. GetWorldItems() renvoie tous les éléments chargés en dehors des conteneurs sans Ignore/range/height ; GetWorldItems(type,...) utilise les filtres répertoriés et Ignore. NPC/joueurs ne sont inclus sous aucune forme.

<a name="uo-getworlditems-comportement"></a>
### Comportement

- Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur.
- Array - tableau avec des indices commençant à 0. Enregistrez-le dans var, vérifiez ArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir.
- La photo FindItem/FindCount/GetFoundItems ne change pas. L'équipe n'ouvre pas le conteneur et ne fouille pas les sacs fermés.
- Pour désactiver les restrictions, -1 ne suffit pas : il s'agit de la sélection du paramètre actuel, pas du rayon infini. Spécifiez la distance non négative/maxZ souhaitée ou utilisez le formulaire sans arguments pour tous les éléments de terrain chargés.

<a name="uo-getworlditems-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getworlditems-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetWorldItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getworlditems-1-compter-tous-les-éléments-de-terrain-chargés---script-direct"></a>
#### 1. Compter tous les éléments de terrain chargés - script direct

**Paramètres et déroulement de l’exécution :**

- Aucun paramètre : formulaire spécial sans filtres.
- Le résultat ne concerne pas tous les éléments de la carte ou du serveur. Ignore ne s'applique pas ici.

```csharp
var items = UO.GetWorldItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getworlditems-2-trouvez-la-pile-la-plus-proche-du-type-et-de-la-couleur-souhaités---fonction-de-script"></a>
#### 2. Trouvez la pile la plus proche du type et de la couleur souhaités - fonction de script

**Paramètres et déroulement de l’exécution :**

- type=0x0EED — or, couleur=-1 — n'importe lequel ; distance=5, conteneur=ground, le plus proche=true, maxZ=3.
- La première entrée est l'élément non ignorable correspondant le plus proche ; la distance ne vérifie pas les murs et n’assure pas l’accessibilité.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetWorldItems(0x0EED, -1, 5, "ground", true, 3);
    if (Truth(ArrayLength(items) > 0))
    {
        var item = items[0];
        if (Truth(UO.Exists(item)))
        {
            UO.Print("Nearest ID: 0x" + Hex(item));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getworlditems-3-compter-le-contenu-direct-du-sac-à-dos---classe-de-script"></a>
#### 3. Compter le contenu direct du sac à dos - classe de script

**Paramètres et déroulement de l’exécution :**

- N'importe quel type/couleur ; my sélectionne un sac à dos. La distance 20 et la différence Z 255 se réfèrent au conteneur. false préserve l'ordre d'origine.
- Les articles simples sont comptés, pas les unités empilées ni le contenu des sacs imbriqués. Sans sac à dos, un tableau vide est renvoyé.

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
        var items = UO.GetWorldItems(-1, -1, 20, "my", false, 255);
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
