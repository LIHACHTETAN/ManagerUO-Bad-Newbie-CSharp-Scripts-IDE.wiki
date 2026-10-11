[Українська](API-UO-FindType) · [Русский](RU-API-UO-FindType) · [English](EN-API-UO-FindType) · [Deutsch](DE-API-UO-FindType) · [Français](FR-API-UO-FindType) · [Italiano](IT-API-UO-FindType) · [Español](ES-API-UO-FindType) · [繁體中文](ZH-TW-API-UO-FindType) · [日本語](JA-API-UO-FindType) · [한국어](KO-API-UO-FindType)

# UO.FindType

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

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

## Paramètres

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

## Valeur de retour

string : Par exemple, "0x40001234". Si rien n'est trouvé - "". Vérifiez le résultat en le comparant avec une chaîne vide. Ne le confondez pas avec le nombre d'objets trouvés ou le nombre d'étapes pour y accéder.

## Comportement

- Il existe des formulaires avec des arguments 1–14, mais il ne s'agit pas d'une longue signature avec des paramètres arbitrairement omis. Sélectionnez la ligne de syntaxe exacte ; les arguments sont transmis de manière positionnelle.
- Les formulaires 1–5 utilisent la recherche normale et mettent à jour la liste FindItem/FindCount/ des résultats. Pour les formulaires 6–14, utilisez directement la chaîne renvoyée : le filtrage des caractères se fait de manière distincte et ne promet pas de mettre à jour ces valeurs partagées.
- Pour les formes courtes, par défaut la recherche se fait dans le monde, n'importe quelle couleur, distance FindDistance, sans récursion. La chaîne « my » est un raccourci spécial pour un sac à dos avec des sous-conteneurs.
- La forme à six arguments recherche d’abord un caractère correspondant ; En l’absence de filtre de notoriété et de personnage adapté, la recherche d’objets est possible. Les formulaires 7–14 combinent les candidats résolus et appliquent des filtres supplémentaires.
- Le changement du nombre d'arguments de cinq à six est particulièrement important : le récursif est remplacé par la notoriété, et le plus proche devient le sixième argument. La valeur 1 à la position 5 signifie alors un parcours innocent et non récursif.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Trouvez de l'or au niveau supérieur du sac à dos et traitez le manque de résultat - script direct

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

### 2. Rechercher récursivement un article dans des sacs à dos chargés - fonction de script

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

### 3. Trouvez le personnage le plus proche avec l'une des deux réputations - classe de scénario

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

### 4. Les quatorze paramètres : un mob visible en direct avec un nom approprié - script direct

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

### 5. Forme abrégée de recherche de sac à dos - fonction de script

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
