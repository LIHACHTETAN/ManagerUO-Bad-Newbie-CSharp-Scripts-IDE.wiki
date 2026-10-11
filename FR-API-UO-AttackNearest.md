[Українська](API-UO-AttackNearest) · [Русский](RU-API-UO-AttackNearest) · [English](EN-API-UO-AttackNearest) · [Deutsch](DE-API-UO-AttackNearest) · [Français](FR-API-UO-AttackNearest) · [Italiano](IT-API-UO-AttackNearest) · [Español](ES-API-UO-AttackNearest) · [繁體中文](ZH-TW-API-UO-AttackNearest) · [日本語](JA-API-UO-AttackNearest) · [한국어](KO-API-UO-AttackNearest)

# UO.AttackNearest

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.AttackNearest(object? arg0);
int UO.AttackNearest(object? arg0, object? arg1);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
```

Sélectionne une cible de combat appropriée et la transmet au gestionnaire d'attaque. Les filtres limitent les caractères acceptables ; personnalisé classMask définit la priorité de l'équipement et de la classe, le choix le plus proche au sein d'une classe.

## Paramètres

- `notoriety` — Statut de la relation avec le personnage reçu du serveur : 0 — inconnu, 1 — Innocent, 2 — Allié, 3 — Gris, 4 — Criminel, 5 — Ennemi, 6 — Meurtrier, 7 - Invulnérable. Le nombre signifie un statut ; "5|6" ou un tableau de nombres - l'un des éléments ci-dessus. Ce n'est pas la couleur des vêtements ou de la classe. Un nombre négatif (généralement -1), 0xFFFF, "any", une chaîne vide ou un tableau vide désactive séparément ce filtre. Une chaîne invalide sans nombres valides ne trouve personne. L'ordre des statuts ne définit pas la priorité. Le filtre 5 sélectionne l'ennemi plutôt que de sélectionner automatiquement n'importe quel NPC/monstre ; les valeurs réelles dépendent du serveur.
- `distance` — Rayon horizontal en cellules incluses : 5 permet la distance 0..5. La distance est max(abs(dx),abs(dy)), donc la diagonale adjacente est également 1. Par défaut ou si le nombre est négatif, c'est UO.FindDistance() qui est utilisé plutôt qu'une recherche illimitée. 0 laisse la même cellule X/Y. Pas la longueur du parcours ; les obstacles et les sols ne sont pas vérifiés par ce paramètre.
- `body` - Graphique du corps du personnage/NPC, pas ID d'un personnage spécifique et non type de l'armure portée. Un nombre, une chaîne hexadécimale, la chaîne "0x0190|0x0191" ou un tableau de nombres. 0x0190 (400) - mâle humain ; 0x0191 (401) - femme humaine. Le masque unit les deux corps. La liste n'inclut pas automatiquement d'autres races, fantômes ou transformations ; tableau des types de corps graphiques standard. Un nombre négatif (-1 par défaut), 0xFFFF, "any", une chaîne vide ou un tableau vide seul - n'importe quel corps. Un texte inconnu sans numéro valide produit un résultat vide.
- `maxZ` — Abs maximum (Z de la cible - Z du propre personnage), inclus, en unités Z du monde. Il ne s'agit pas du nombre d'étages ou de cellules X/Y. maxZ=4 avec le joueur Z 10 autorise la cible Z 6..14 ; 0 nécessite exactement la même hauteur. Par défaut/pour un nombre négatif, UO.FindVertical() est pris. Dans les escaliers, un Z égal peut éliminer la cible souhaitée. Même une petite différence de Z ne prouve pas l’accessibilité du sol.
- `nearest` - true/1 sélectionne par défaut le caractère correspondant le plus proche ; une distance égale est autorisée par un serial plus petit. false/0 conserve le premier objet correspondant dans l'ordre de la liste des clients, ne sélectionne pas le plus éloigné. Avec classMask, la priorité de classe s'applique en premier, puis la distance intra-classe.
- `color` — Teinte de mobile lui-même : int ou chaîne numérique/hexadécimale. Nombre négatif (-1 par défaut) et 0xFFFF - n'importe quel hue ; 0 est exactement hue 0, et non n'importe quelle valeur. Pas la couleur de la bande de notoriété ni la teinte des vêtements. Ce paramètre ne vérifie pas la couleur de l'article porté.
- `classMask` — Noms des règles prédéfinies par UO.SetClassMask dans le même runtime de script. Par exemple, "DTMH|hunter|spare" - priorité de gauche à droite ; un tableau de chaînes est également autorisé. Tous les noms, la casse n'est pas important. Séparateurs de lignes : |, virgule ou ;. Tout nom inconnu/élément vide à l'intérieur de la liste désélectionne toute la sélection : résultat 0, pas d'attaque. Ce n'est pas un masque de bits numérique : 7 ne signifie pas trois classes. Un argument manquant, -1, "-1", "any", "all" ou la chaîne vide désactive séparément le filtre de classe. Mage/Tank/Archer ne sont pas intégrés : sans enregistrer de telles règles, il n'y aura pas de matchs.
- `aliveOnly` - true/1 exclut les mobiles avec IsDead != 0 ; false/0 n'ajoute pas cette condition par défaut. Ne pas comparer HP à zéro, ne pas rechercher d'objets cadavres et ne pas garantir que la cible restera en vie après avoir été invoquée.
- `visibleOnly` - true/1 nécessite IsVisible=1 selon l'état actuel de ClassicUO ; false/0 n'ajoute pas de condition par défaut. Il s'agit de la visibilité de l'objet chargé pour le client, et non d'une vérification du mur/de la ligne de vue. Pour la vérification géométrique, il existe un UO.CheckLOS séparé avec des coordonnées ; le serveur peut toujours rejeter l'action.

## Valeur de retour

int - serial sélectionné mobile, ou 0 lorsqu'il n'y a pas de cible appropriée ou classMask n'est pas valide. Ce n'est pas un drapeau 1/0, ni un body/type, ni une distance ou une confirmation de frappe. Vérifiez l'ennemi != 0; ennemis == true n'est pas valide dans C# : int n'est pas comparable à bool. Si ID est différent de zéro, le gestionnaire ClassicUO peut toujours afficher la confirmation de l'attaque innocente ; le serveur peut rejeter l'action.

## Comportement

- Recherche locale : uniquement les mobiles déjà téléchargés. Ignore est pris en compte ; self est exclu, à l'exception du includeSelf=true explicite dans les commandes qui le prennent en charge. Les conteneurs et les objets ne sont pas mobiles.
- Les conditions s'appliquent ensemble (AND). Les alternatives valides au sein de body/notoriété sont combinées via OR. La recherche ne change pas FindItem, FindCount et GetFoundItems.
- Dans body/notoriété, le masque avec les numéros valides utilise ceux-ci : "any|5" le limite toujours à 5. Les éléments vides/invalides à côté des nombres valides sont ignorés. Sans restriction, passez -1 séparément. Ne portez pas cette règle à classMask : le nom de classe inconnu rejette la liste entière.
- Les équipes n'ouvrent pas de zone du monde, ne courent pas vers le but et ne vérifient pas la praticabilité du parcours. Entre la sélection et le traitement par le serveur, l'état du monde peut changer.
- La transmission de true et 1 est équivalente pour les drapeaux, false et 0 également. D'autres nombres non nuls sont également convertis en true, mais 8/9 ne sont pas des modes séparés ; utilisez clair true/false.
- Le nom est une étiquette personnalisée, pas un métier de serveur. Vous pouvez appeler la règle DTMH, my_group ou tout autre mot. Le moteur ne détermine pas les compétences/classes sur le serveur par nom de personnage.
- En cas d'obligation, un type ou un tableau plat signifie au moins un élément de la liste. Un tableau de groupes signifie : vous avez besoin d’au moins un élément de CHAQUE groupe. Par exemple, [cuir, douelles] nécessite du cuir ET un bâton. Il s’agit d’un ensemble d’alternatives et non d’une obligation de porter toute la garde-robe répertoriée.
- Tout objet porté depuis l'interdit exclut le personnage de cette règle, même si les conditions requises sont remplies. Le cuir et une chaîne interdite ne satisfont pas à la règle du cuir. D'autres règles continuent d'être testées.
- Seuls les articles chargés portés sur les couches 1..24 à l'exception du sac à dos 21 sont comptés. Le contenu du sac à dos/coffre, de la monture 25, du magazine 26..28 et de la banque 29 ne sont pas considérés comme des vêtements. Compare graphic/type ; Les éléments serial, nom et hue ne sont pas utilisés ici.
- La liste ne correspond pas sans l’équipement approprié chargé. L'absence d'un élément interdit dans les données locales ne prouve pas son absence sur le serveur si le serveur n'a pas encore envoyé le matériel. Le client ne devine pas les données cachées.
- Les règles appartiennent à un script d'exécution, y compris ses fonctions et Comprend ; ne sont pas transférés vers d'autres lancements indépendants et ne sont pas enregistrés dans le profil. Au redémarrage, définissez-les à nouveau, par exemple par la procédure générale de configuration. Un SetClassMask répété remplace la règle du même nom, seulement après que les nouvelles données ont été entièrement vérifiées.
- Les tableaux sont copiés lors de l'enregistrement. Changer le tableau d'origine ne change pas la règle : répétez SetClassMask. Plusieurs règles de correspondance sont résolues par l'ordre des noms dans classMask. Il n’existe pas de tables standard pour les vêtements des serveurs.
- Les arguments de position 1..9 sont pris en charge. Vous pouvez sauter la queue ; pour définir classMask, les six premiers arguments doivent être transmis. Utilisez nommé var pour voir la signification de chaque position.
- Une cible est sélectionnée et l'attaque est envoyée une fois. Il ne s’agit pas d’un cycle de combat automatique. Sans classMask le filtrage des équipements et la lecture des éléments ne sont pas effectués.
- D'abord les filtres généraux, puis la priorité de gauche à droite, puis la plus proche. close=false conserve toujours la priorité de classe, mais dans la première classe correspondante, il sélectionne le premier mobile de la liste des clients.
- L'ancienne tentative de recherche d'une sous-chaîne dans un nom/titre a été remplacée par des règles d'équipement. Déplacez ces scripts vers un SetClassMask explicite ; Le nom du personnage ne l'identifie plus comme une classe spécifique.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Ennemi le plus proche dans cinq cellules : forme courte - script direct

**Paramètres et déroulement de l’exécution :**

- body=-1, maxZ=FindVertical(), le plus proche=true, color=-1, classMask désactivé, aliveOnly=false, visibleOnly=false. Pour être sûr d’exclure les personnes décédées, utilisez le formulaire complet ci-dessous.

```csharp
var enemy = UO.AttackNearest(5, 5);
if (Truth(enemy == 0))
{
    return null;
}
UO.AddObject("combat_target", enemy);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Uniquement des corps donnés et même hauteur : tous les drapeaux sans classes - fonction script

**Paramètres et déroulement de l’exécution :**

- maxZ=0 est utile pour des comparaisons strictes de hauteur, mais peut couper la cible au niveau du pas. visibleOnly ne vérifie pas le mur. Les neuf arguments sont signés ; renvoie ID, pas true.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = "5|6";
    var radius = 8;
    var bodies = "0x0190|0x0191";
    var heightTolerance = 0;
    dynamic chooseNearest = true;
    var bodyHue = -1;
    var equipmentClasses = -1;
    dynamic requireAlive = true;
    dynamic requireVisible = true;
    var enemy = UO.AttackNearest(status, radius, bodies, heightTolerance, chooseNearest, bodyHue, equipmentClasses, requireAlive, requireVisible);
    if (Truth(enemy != 0))
    {
        UO.AddObject("enemy_same_height", enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vos propres noms, vos propres choses et ordre d'attaque - classe de scénario

**Paramètres et déroulement de l’exécution :**

- DTMH est sélectionné en premier ; seulement s'il n'y a pas de DTMH approprié - lourd, alors chasseur. DTMH sur les cellules 10 a la priorité sur lourd sur les cellules 2. Pour inverser l'ordre, modifiez la ligne classMask. Parmi les deux DTMH, le plus proche est sélectionné.
- Gear est une fonction utilisateur complètement réduite C#, pas une commande distincte UO. Les deux tableaux dans Gear (cuir, portées) forment deux groupes obligatoires. L'ajout d'un type au cuir élargit les alternatives ; ne nécessite pas le port de deux articles en cuir.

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
        var leather = Gear(0x13C4, 0x13C7);
        var staves = Gear(0x0DF0, 0x0E81);
        var chain = Gear(0x13BF, 0x13C0);
        var plate = Gear(0x1415, 0x1411);
        var bows = Gear(0x13B2, 0x0F50);
        UO.SetClassMask("DTMH", Gear(leather, staves), chain);
        UO.SetClassMask("охотник", bows);
        UO.SetClassMask("тяжёлый", plate);
        var notoriety = "5|6";
        var distance = 12;
        var body = -1;
        var maxZ = 8;
        dynamic nearest = true;
        var color = -1;
        var classMask = "DTMH|тяжёлый|охотник";
        dynamic aliveOnly = true;
        dynamic visibleOnly = true;
        var enemy = UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly);
        if (Truth(enemy == 0))
        {
            UO.Print("No matching enemy; no attack sent");
            return null;
        }

        UO.AddObject("selected_enemy", enemy);
        return null;
    }

    dynamic Gear(params dynamic[] values)
    {
        return values;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. le plus proche=false : premier dans la liste, pas le plus éloigné - script direct

**Paramètres et déroulement de l’exécution :**

- 10 est le rayon, 4 est la différence admissible Z, les deux -1 après la couleur de désactivation du drapeau et classMask. L'ordre de la liste des clients n'est pas garanti entre les mises à jour mondiales. Pour une proximité prévisible, utilisez true.

```csharp
dynamic sortByDistance = false;
var target = UO.AttackNearest(5, 10, -1, 4, sortByDistance, -1, -1, true, true);
if (Truth(target == 0))
{
    return null;
}
UO.AddObject("current_enemy", target);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 5. Réorganiser les groupes d'utilisateurs - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Seul l'ordre des étiquettes change : aucun nouveau tableau de vêtements ou nom ne doit être ajouté au client. Pour éviter de recourir à un système lourd, supprimez-le de la priorité.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var leather = Gear(0x13C4, 0x13C7);
    var staves = Gear(0x0DF0, 0x0E81);
    var chain = Gear(0x13BF, 0x13C0);
    var plate = Gear(0x1415, 0x1411);
    var bows = Gear(0x13B2, 0x0F50);
    UO.SetClassMask("DTMH", Gear(leather, staves), chain);
    UO.SetClassMask("охотник", bows);
    UO.SetClassMask("тяжёлый", plate);
    var priority = "охотник|DTMH|тяжёлый";
    var enemy = UO.AttackNearest(5, 12, -1, 8, true, -1, priority, true, true);
    if (Truth(enemy != 0))
    {
        UO.AddObject("priority_enemy", enemy);
    }

    return null;
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
