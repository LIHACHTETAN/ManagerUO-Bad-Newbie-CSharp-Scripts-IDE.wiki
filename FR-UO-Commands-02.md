# Commandes UO 2

<a name="entry-api-uo-attacknearest"></a>

[Українська](UO-Commands-02#entry-api-uo-attacknearest) · [Русский](RU-UO-Commands-02#entry-api-uo-attacknearest) · [English](EN-UO-Commands-01#entry-api-uo-attacknearest) · [Deutsch](DE-UO-Commands-02#entry-api-uo-attacknearest) · [Français](FR-UO-Commands-02#entry-api-uo-attacknearest) · [Italiano](IT-UO-Commands-02#entry-api-uo-attacknearest) · [Español](ES-UO-Commands-02#entry-api-uo-attacknearest) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-attacknearest) · [日本語](JA-UO-Commands-02#entry-api-uo-attacknearest) · [한국어](KO-UO-Commands-02#entry-api-uo-attacknearest)

<a name="entry-api-uo-attacknearest-uoattacknearest"></a>
## UO.AttackNearest

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-attacknearest-signatures-c"></a>
### Signatures C

```csharp
int UO.AttackNearest(object? notoriety);
int UO.AttackNearest(object? notoriety, object? distance);
int UO.AttackNearest(object? notoriety, object? distance, object? body);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest, object? color);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest, object? color, object? classMask);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest, object? color, object? classMask, object? aliveOnly);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest, object? color, object? classMask, object? aliveOnly, object? visibleOnly);
```

Sélectionne une cible de combat appropriée et la transmet au gestionnaire d'attaque. Les filtres limitent les caractères acceptables ; personnalisé classMask définit la priorité de l'équipement et de la classe, le choix le plus proche au sein d'une classe.

<a name="entry-api-uo-attacknearest-paramètres"></a>
### Paramètres

- `notoriety` — Statut de la relation avec le personnage reçu du serveur : 0 — inconnu, 1 — Innocent, 2 — Allié, 3 — Gris, 4 — Criminel, 5 — Ennemi, 6 — Meurtrier, 7 - Invulnérable. Le nombre signifie un statut ; "5|6" ou un tableau de nombres - l'un des éléments ci-dessus. Ce n'est pas la couleur des vêtements ou de la classe. Un nombre négatif (généralement -1), 0xFFFF, "any", une chaîne vide ou un tableau vide désactive séparément ce filtre. Une chaîne invalide sans nombres valides ne trouve personne. L'ordre des statuts ne définit pas la priorité. Le filtre 5 sélectionne l'ennemi plutôt que de sélectionner automatiquement n'importe quel NPC/monstre ; les valeurs réelles dépendent du serveur.
- `distance` — Rayon horizontal en cellules incluses : 5 permet la distance 0..5. La distance est max(abs(dx),abs(dy)), donc la diagonale adjacente est également 1. Par défaut ou si le nombre est négatif, c'est UO.FindDistance() qui est utilisé plutôt qu'une recherche illimitée. 0 laisse la même cellule X/Y. Pas la longueur du parcours ; les obstacles et les sols ne sont pas vérifiés par ce paramètre.
- `body` - Graphique du corps du personnage/NPC, pas ID d'un personnage spécifique et non type de l'armure portée. Un nombre, une chaîne hexadécimale, la chaîne "0x0190|0x0191" ou un tableau de nombres. 0x0190 (400) - mâle humain ; 0x0191 (401) - femme humaine. Le masque unit les deux corps. La liste n'inclut pas automatiquement d'autres races, fantômes ou transformations ; tableau des types de corps graphiques standard. Un nombre négatif (-1 par défaut), 0xFFFF, "any", une chaîne vide ou un tableau vide seul - n'importe quel corps. Un texte inconnu sans numéro valide produit un résultat vide.
- `maxZ` — Abs maximum (Z de la cible - Z du propre personnage), inclus, en unités Z du monde. Il ne s'agit pas du nombre d'étages ou de cellules X/Y. maxZ=4 avec le joueur Z 10 autorise la cible Z 6..14 ; 0 nécessite exactement la même hauteur. Par défaut/pour un nombre négatif, UO.FindVertical() est pris. Dans les escaliers, un Z égal peut éliminer la cible souhaitée. Même une petite différence de Z ne prouve pas l’accessibilité du sol.
- `nearest` - true/1 sélectionne par défaut le caractère correspondant le plus proche ; une distance égale est autorisée par un serial plus petit. false/0 conserve le premier objet correspondant dans l'ordre de la liste des clients, ne sélectionne pas le plus éloigné. Avec classMask, la priorité de classe s'applique en premier, puis la distance intra-classe.
- `color` — Teinte de mobile lui-même : int ou chaîne numérique/hexadécimale. Nombre négatif (-1 par défaut) et 0xFFFF - n'importe quel hue ; 0 est exactement hue 0, et non n'importe quelle valeur. Pas la couleur de la bande de notoriété ni la teinte des vêtements. Ce paramètre ne vérifie pas la couleur de l'article porté.
- `classMask` — Noms des règles prédéfinies par UO.SetClassMask dans le même runtime de script. Par exemple, "DTMH|hunter|spare" - priorité de gauche à droite ; un tableau de chaînes est également autorisé. Tous les noms, la casse n'est pas important. Séparateurs de lignes : |, virgule ou ;. Tout nom inconnu/élément vide à l'intérieur de la liste désélectionne toute la sélection : résultat 0, pas d'attaque. Ce n'est pas un masque de bits numérique : 7 ne signifie pas trois classes. Un argument manquant, -1, "-1", "any", "all" ou la chaîne vide désactive séparément le filtre de classe. Mage/Tank/Archer ne sont pas intégrés : sans enregistrer de telles règles, il n'y aura pas de matchs.
- `aliveOnly` - true/1 exclut les mobiles avec IsDead != 0 ; false/0 n'ajoute pas cette condition par défaut. Ne pas comparer HP à zéro, ne pas rechercher d'objets cadavres et ne pas garantir que la cible restera en vie après avoir été invoquée.
- `visibleOnly` - true/1 nécessite IsVisible=1 selon l'état actuel de ClassicUO ; false/0 n'ajoute pas de condition par défaut. Il s'agit de la visibilité de l'objet chargé pour le client, et non d'une vérification du mur/de la ligne de vue. Pour la vérification géométrique, il existe un UO.CheckLOS séparé avec des coordonnées ; le serveur peut toujours rejeter l'action.

<a name="entry-api-uo-attacknearest-valeur-de-retour"></a>
### Valeur de retour

int - serial sélectionné mobile, ou 0 lorsqu'il n'y a pas de cible appropriée ou classMask n'est pas valide. Ce n'est pas un drapeau 1/0, ni un body/type, ni une distance ou une confirmation de frappe. Vérifiez l'ennemi != 0; ennemis == true n'est pas valide dans C# : int n'est pas comparable à bool. Si ID est différent de zéro, le gestionnaire ClassicUO peut toujours afficher la confirmation de l'attaque innocente ; le serveur peut rejeter l'action.

<a name="entry-api-uo-attacknearest-comportement"></a>
### Comportement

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

<a name="entry-api-uo-attacknearest-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-attacknearest-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.AttackNearest(5, 5);
UO.Print("AttackNearest: " + Convert.ToString(result));
```

<a name="entry-api-uo-attacknearest-1-ennemi-le-plus-proche-dans-cinq-cellules-forme-courte---script-direct"></a>
#### 1. Ennemi le plus proche dans cinq cellules : forme courte - script direct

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

<a name="entry-api-uo-attacknearest-2-uniquement-des-corps-donnés-et-même-hauteur-tous-les-drapeaux-sans-classes---fonction-script"></a>
#### 2. Uniquement des corps donnés et même hauteur : tous les drapeaux sans classes - fonction script

**Paramètres et déroulement de l’exécution :**

- maxZ=0 est utile pour des comparaisons strictes de hauteur, mais peut couper la cible au niveau du pas. visibleOnly ne vérifie pas le mur. Les neuf arguments sont signés ; renvoie ID, pas true.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-attacknearest-3-vos-propres-noms-vos-propres-choses-et-ordre-dattaque---classe-de-scénario"></a>
#### 3. Vos propres noms, vos propres choses et ordre d'attaque - classe de scénario

**Paramètres et déroulement de l’exécution :**

- DTMH est sélectionné en premier ; seulement s'il n'y a pas de DTMH approprié - lourd, alors chasseur. DTMH sur les cellules 10 a la priorité sur lourd sur les cellules 2. Pour inverser l'ordre, modifiez la ligne classMask. Parmi les deux DTMH, le plus proche est sélectionné.
- Gear est une fonction utilisateur complètement réduite C#, pas une commande distincte UO. Les deux tableaux dans Gear (cuir, portées) forment deux groupes obligatoires. L'ajout d'un type au cuir élargit les alternatives ; ne nécessite pas le port de deux articles en cuir.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<a name="entry-api-uo-attacknearest-4-le-plus-prochefalse-premier-dans-la-liste-pas-le-plus-éloigné---script-direct"></a>
#### 4. le plus proche=false : premier dans la liste, pas le plus éloigné - script direct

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

<a name="entry-api-uo-attacknearest-5-réorganiser-les-groupes-dutilisateurs---fonction-de-script"></a>
#### 5. Réorganiser les groupes d'utilisateurs - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Seul l'ordre des étiquettes change : aucun nouveau tableau de vêtements ou nom ne doit être ajouté au client. Pour éviter de recourir à un système lourd, supprimez-le de la priorité.

```csharp
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-attacknearest-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety--uoattacknearestany"></a>
#### `UO.AttackNearest(notoriety)` — `UO.AttackNearest(Any)`

**Paramètres:** `notoriety` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](FR-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](FR-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance--uoattacknearestanyany"></a>
#### `UO.AttackNearest(notoriety, distance)` — `UO.AttackNearest(Any,Any)`

**Paramètres:** `notoriety` (Any), `distance` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](FR-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](FR-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body--uoattacknearestanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body)` — `UO.AttackNearest(Any,Any,Any)`

**Paramètres:** `notoriety` (Any), `distance` (Any), `body` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](FR-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](FR-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz--uoattacknearestanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ)` — `UO.AttackNearest(Any,Any,Any,Any)`

**Paramètres:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](FR-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](FR-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest--uoattacknearestanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest)` — `UO.AttackNearest(Any,Any,Any,Any,Any)`

**Paramètres:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](FR-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](FR-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest-color--uoattacknearestanyanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color)` — `UO.AttackNearest(Any,Any,Any,Any,Any,Any)`

**Paramètres:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `color` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](FR-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](FR-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest-color-classmask--uoattacknearestanyanyanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask)` — `UO.AttackNearest(Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `color` (Any), `classMask` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](FR-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](FR-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest-color-classmask-aliveonly--uoattacknearestanyanyanyanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly)` — `UO.AttackNearest(Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `color` (Any), `classMask` (Any), `aliveOnly` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](FR-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](FR-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest-color-classmask-aliveonly-visibleonly--uoattacknearestanyanyanyanyanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly)` — `UO.AttackNearest(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `color` (Any), `classMask` (Any), `aliveOnly` (Any), `visibleOnly` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](FR-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](FR-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-autobuy"></a>

<a name="entry-api-uo-autobuy-uo-autobuy"></a>
<a name="entry-api-uo-autobuy-uoautobuy"></a>
## UO.AutoBuy

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-autobuy)

[Українська](UO-Topic-shops-vendors#uo-autobuy) · [English](EN-UO-Topic-shops-vendors#uo-autobuy) · [Русский](RU-UO-Topic-shops-vendors#uo-autobuy) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autobuy) · [Français](FR-UO-Topic-shops-vendors#uo-autobuy) · [Italiano](IT-UO-Topic-shops-vendors#uo-autobuy) · [Español](ES-UO-Topic-shops-vendors#uo-autobuy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autobuy) · [日本語](JA-UO-Topic-shops-vendors#uo-autobuy) · [한국어](KO-UO-Topic-shops-vendors#uo-autobuy)

<a name="entry-api-uo-autobuy-signatures-c"></a>
### Signatures C

```csharp
void UO.AutoBuy(object? itemType, object? itemColor, object? quantity);
```

<a name="entry-api-uo-autobuy-rôle"></a>
### Rôle

Crée, remplace ou supprime une règle dans la liste default de cette exécution. Une nouvelle règle est activée, mais une liste désactivée ne l’est pas automatiquement. Le profil graphique ne change pas.

<a name="entry-api-uo-autobuy-paramètres"></a>
### Paramètres

- `type` / `itemType` — Graphique/type exact de l’objet, 0…65535, pas son serial.
- `color` / `itemColor` — -1 ou 65535 accepte toute couleur ;0 signifie sans teinte. Utilisez 0…65534 pour une couleur précise.
- `quantity` — Limite positive d’unités par offre, plafonnée à 65535. Zéro ou un nombre négatif supprime la règle, contrairement à Amount=0 du DTO typé. Ce n’est pas un stock cible du sac.

<a name="entry-api-uo-autobuy-valeur-renvoyée"></a>
### Valeur renvoyée

`void`. La lecture consulte seulement l’état. L’écriture règle les prochaines actions correspondantes et ne confirme aucun résultat du serveur.

<a name="entry-api-uo-autobuy-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

<a name="entry-api-uo-autobuy-comportement-réel"></a>
### Comportement réel

Le contrôleur traite une véritable offre du vendeur reçue du serveur, applique les limites de quantité/prix et envoie la demande d’achat/vente. La lecture n’ouvre aucun commerce. Le délai est planifié après la demande ; ce n’est pas Wait et une échéance existante ne change pas. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

L’automatisme du script fonctionne pendant son exécution ; la fin ou Stop retire son contrôleur. Dans cet exemple, 5000 est une attente en millisecondes pendant laquelle vous ouvrez manuellement l’offre du PNJ voulu. Configurer une règle n’ouvre pas le commerce et ne confirme aucune transaction.

Les règles de toutes les listes activées (`Enabled=true`) sont appliquées, quelle que soit la liste affichée par l’éditeur graphique. La liste `default` est conservée ; les références orphelines sont récupérées sous forme de listes désactivées.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-autobuy-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
UO.AutoBuy(0x0E21, -1, 10);
UO.Wait(5000);
```

```csharp
UO.AutoBuy(0x0E21, -1, 10);
UO.Wait(5000);
UO.AutoBuy(0x0E21, -1, 0);
```

<a name="entry-api-uo-autobuy-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoBuy 0x0E21 -1 10
```

[Achat et vente : propriétaires des règles et offres du marchand](FR-Shop-Lists)


<a name="entry-api-uo-autobuydelay"></a>

<a name="entry-api-uo-autobuydelay-uo-autobuydelay"></a>
<a name="entry-api-uo-autobuydelay-uoautobuydelay"></a>
## UO.AutoBuyDelay

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-autobuydelay)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay)

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-signatures"></a>
<a name="entry-api-uo-autobuydelay-signatures-c"></a>
### Signatures C

```csharp
int UO.AutoBuyDelay();
void UO.AutoBuyDelay(int value);
```

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-purpose"></a>
<a name="entry-api-uo-autobuydelay-rôle"></a>
### Rôle

Lire sans argument ; modifier avec un argument — délai des achats automatiques.

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-parameters"></a>
<a name="entry-api-uo-autobuydelay-paramètres"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `int` | délai des achats automatiques. millisecondes. La valeur est bornée à 0…65535. |

Aucun paramètre. → getter.

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-returns"></a>
<a name="entry-api-uo-autobuydelay-valeur-renvoyée"></a>
### Valeur renvoyée

`int` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `3`.

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-ownership"></a>
<a name="entry-api-uo-autobuydelay-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-behavior"></a>
<a name="entry-api-uo-autobuydelay-comportement-réel"></a>
### Comportement réel

Le contrôleur traite une véritable offre du vendeur reçue du serveur, applique les limites de quantité/prix et envoie la demande d’achat/vente. La lecture n’ouvre aucun commerce. Le délai est planifié après la demande ; ce n’est pas Wait et une échéance existante ne change pas. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-examples"></a>
<a name="entry-api-uo-autobuydelay-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
int current = UO.AutoBuyDelay();
UO.Print("AutoBuyDelay: " + current);
```

```csharp
UO.AutoBuyDelay(70000);
UO.Print("Effective buy delay: " + UO.GetAutoBuyDelay());
```

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-chat"></a>
<a name="entry-api-uo-autobuydelay-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoBuyDelay
,AutoBuyDelay 250
```

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-related"></a>
<a name="entry-api-uo-autobuydelay-commandes-associées"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyRules](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [UO.AutoBuyLists](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)


<a name="entry-api-uo-autobuyenabled"></a>

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled"></a>
<a name="entry-api-uo-autobuyenabled-uoautobuyenabled"></a>
## UO.AutoBuyEnabled

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-autobuyenabled)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled)

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-signatures"></a>
<a name="entry-api-uo-autobuyenabled-signatures-c"></a>
### Signatures C

```csharp
bool UO.AutoBuyEnabled();
void UO.AutoBuyEnabled(bool value);
```

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-purpose"></a>
<a name="entry-api-uo-autobuyenabled-rôle"></a>
### Rôle

Lire sans argument ; modifier avec un argument — achat automatique.

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-parameters"></a>
<a name="entry-api-uo-autobuyenabled-paramètres"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-returns"></a>
<a name="entry-api-uo-autobuyenabled-valeur-renvoyée"></a>
### Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `false`.

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-ownership"></a>
<a name="entry-api-uo-autobuyenabled-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-behavior"></a>
<a name="entry-api-uo-autobuyenabled-comportement-réel"></a>
### Comportement réel

Le contrôleur traite une véritable offre du vendeur reçue du serveur, applique les limites de quantité/prix et envoie la demande d’achat/vente. La lecture n’ouvre aucun commerce. Le délai est planifié après la demande ; ce n’est pas Wait et une échéance existante ne change pas. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`BadNewbieGameplayContexts → BackNewbieAutomationManager.TryAutoBuy`.

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-examples"></a>
<a name="entry-api-uo-autobuyenabled-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
bool current = UO.AutoBuyEnabled();
UO.Print("AutoBuyEnabled: " + current);
```

```csharp
UO.AutoBuyRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 } });
UO.AutoBuyEnabled(true);
UO.Print("Buy automation is active for this run.");
UO.Wait(5000);
```

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-chat"></a>
<a name="entry-api-uo-autobuyenabled-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoBuyEnabled
,AutoBuyEnabled true
```

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-related"></a>
<a name="entry-api-uo-autobuyenabled-commandes-associées"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoBuyDelay](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [UO.AutoBuyLists](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)


<a name="entry-api-uo-autobuyex"></a>

<a name="entry-api-uo-autobuyex-uo-autobuyex"></a>
<a name="entry-api-uo-autobuyex-uoautobuyex"></a>
## UO.AutoBuyEx

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-autobuyex)

[Українська](UO-Topic-shops-vendors#uo-autobuyex) · [English](EN-UO-Topic-shops-vendors#uo-autobuyex) · [Русский](RU-UO-Topic-shops-vendors#uo-autobuyex) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autobuyex) · [Français](FR-UO-Topic-shops-vendors#uo-autobuyex) · [Italiano](IT-UO-Topic-shops-vendors#uo-autobuyex) · [Español](ES-UO-Topic-shops-vendors#uo-autobuyex) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autobuyex) · [日本語](JA-UO-Topic-shops-vendors#uo-autobuyex) · [한국어](KO-UO-Topic-shops-vendors#uo-autobuyex)

<a name="entry-api-uo-autobuyex-signatures-c"></a>
### Signatures C

```csharp
void UO.AutoBuyEx(object? itemType, object? itemColor, object? quantity, object? price, object? name);
```

<a name="entry-api-uo-autobuyex-rôle"></a>
### Rôle

Crée, remplace ou supprime une règle dans la liste default de cette exécution. Une nouvelle règle est activée, mais une liste désactivée ne l’est pas automatiquement. Le profil graphique ne change pas.

<a name="entry-api-uo-autobuyex-paramètres"></a>
### Paramètres

- `type` / `itemType` — Graphique/type exact de l’objet, 0…65535, pas son serial.
- `color` / `itemColor` — -1 ou 65535 accepte toute couleur ;0 signifie sans teinte. Utilisez 0…65534 pour une couleur précise.
- `quantity` — Limite positive d’unités par offre, plafonnée à 65535. Zéro ou un nombre négatif supprime la règle, contrairement à Amount=0 du DTO typé. Ce n’est pas un stock cible du sac.
- `maxPrice` / `price` — Prix unitaire maximal d’une offre du vendeur ; 0 signifie illimité. Inutilisé pour le butin.
- `name` — Fragment facultatif du nom, insensible à la casse ; vide accepte tout nom.

<a name="entry-api-uo-autobuyex-valeur-renvoyée"></a>
### Valeur renvoyée

`void`. La lecture consulte seulement l’état. L’écriture règle les prochaines actions correspondantes et ne confirme aucun résultat du serveur.

<a name="entry-api-uo-autobuyex-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

<a name="entry-api-uo-autobuyex-comportement-réel"></a>
### Comportement réel

Le contrôleur traite une véritable offre du vendeur reçue du serveur, applique les limites de quantité/prix et envoie la demande d’achat/vente. La lecture n’ouvre aucun commerce. Le délai est planifié après la demande ; ce n’est pas Wait et une échéance existante ne change pas. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

L’automatisme du script fonctionne pendant son exécution ; la fin ou Stop retire son contrôleur. Dans cet exemple, 5000 est une attente en millisecondes pendant laquelle vous ouvrez manuellement l’offre du PNJ voulu. Configurer une règle n’ouvre pas le commerce et ne confirme aucune transaction.

Les règles de toutes les listes activées (`Enabled=true`) sont appliquées, quelle que soit la liste affichée par l’éditeur graphique. La liste `default` est conservée ; les références orphelines sont récupérées sous forme de listes désactivées.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-autobuyex-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
UO.AutoBuyEx(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
```

```csharp
UO.AutoBuyEx(0x0E21, 0, 5, 4, "bandage");
UO.Wait(5000);
UO.AutoBuyEx(0x0E21, 0, 0, 0, "");
```

<a name="entry-api-uo-autobuyex-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoBuyEx 0x0E21 -1 10 4 ""
```

[Achat et vente : propriétaires des règles et offres du marchand](FR-Shop-Lists)


<a name="entry-api-uo-autobuylists"></a>

<a name="entry-api-uo-autobuylists-uo-autobuylists"></a>
<a name="entry-api-uo-autobuylists-uoautobuylists"></a>
## UO.AutoBuyLists

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-autobuylists)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

<a name="entry-api-uo-autobuylists-uo-autobuylists-signatures"></a>
<a name="entry-api-uo-autobuylists-signatures-c"></a>
### Signatures C

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoBuyLists();
void UO.AutoBuyLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="entry-api-uo-autobuylists-uo-autobuylists-purpose"></a>
<a name="entry-api-uo-autobuylists-rôle"></a>
### Rôle

Lire sans argument ; modifier avec un argument — listes de règles d’achat.

<a name="entry-api-uo-autobuylists-uo-autobuylists-parameters"></a>
<a name="entry-api-uo-autobuylists-paramètres"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case. |

Aucun paramètre. → getter.

<a name="entry-api-uo-autobuylists-uo-autobuylists-returns"></a>
<a name="entry-api-uo-autobuylists-valeur-renvoyée"></a>
### Valeur renvoyée

`GameplayRuleList[]` — C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case.

Valeur initiale: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="entry-api-uo-autobuylists-uo-autobuylists-ownership"></a>
<a name="entry-api-uo-autobuylists-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-autobuylists-uo-autobuylists-behavior"></a>
<a name="entry-api-uo-autobuylists-comportement-réel"></a>
### Comportement réel

Le contrôleur traite une véritable offre du vendeur reçue du serveur, applique les limites de quantité/prix et envoie la demande d’achat/vente. La lecture n’ouvre aucun commerce. Le délai est planifié après la demande ; ce n’est pas Wait et une échéance existante ne change pas. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Les règles de toutes les listes activées (`Enabled=true`) sont appliquées, quelle que soit la liste affichée par l’éditeur graphique. La liste `default` est conservée ; les références orphelines sont récupérées sous forme de listes désactivées.

<a name="entry-api-uo-autobuylists-uo-autobuylists-fields"></a>
<a name="entry-api-uo-autobuylists-champs-dun-élément"></a>
### Champs d’un élément

| C# / JSON | Type | Signification |
| --- | --- | --- |
| `Id` / `id` | `string` | ID de liste ; initialement default. |
| `Name` / `name` | `string` | Libellé affiché, pas un filtre de nom. |
| `Enabled` / `enabled` | `bool` | `true` active la politique indiquée ; `false` la désactive. |


<a name="entry-api-uo-autobuylists-uo-autobuylists-examples"></a>
<a name="entry-api-uo-autobuylists-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
foreach (var list in UO.AutoBuyLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoBuyLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoBuyLists().Length);
```

<a name="entry-api-uo-autobuylists-uo-autobuylists-chat"></a>
<a name="entry-api-uo-autobuylists-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoBuyLists
,AutoBuyLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="entry-api-uo-autobuylists-uo-autobuylists-related"></a>
<a name="entry-api-uo-autobuylists-commandes-associées"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autobuyrules"></a>

<a name="entry-api-uo-autobuyrules-uo-autobuyrules"></a>
<a name="entry-api-uo-autobuyrules-uoautobuyrules"></a>
## UO.AutoBuyRules

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-autobuyrules)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-signatures"></a>
<a name="entry-api-uo-autobuyrules-signatures-c"></a>
### Signatures C

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoBuyRules();
void UO.AutoBuyRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-purpose"></a>
<a name="entry-api-uo-autobuyrules-rôle"></a>
### Rôle

Lire sans argument ; modifier avec un argument — règles d’achat.

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-parameters"></a>
<a name="entry-api-uo-autobuyrules-paramètres"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case. |

Aucun paramètre. → getter.

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-returns"></a>
<a name="entry-api-uo-autobuyrules-valeur-renvoyée"></a>
### Valeur renvoyée

`GameplayItemRule[]` — C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case.

Valeur initiale: `[]`.

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-ownership"></a>
<a name="entry-api-uo-autobuyrules-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-behavior"></a>
<a name="entry-api-uo-autobuyrules-comportement-réel"></a>
### Comportement réel

Le contrôleur traite une véritable offre du vendeur reçue du serveur, applique les limites de quantité/prix et envoie la demande d’achat/vente. La lecture n’ouvre aucun commerce. Le délai est planifié après la demande ; ce n’est pas Wait et une échéance existante ne change pas. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Les règles de toutes les listes activées (`Enabled=true`) sont appliquées, quelle que soit la liste affichée par l’éditeur graphique. La liste `default` est conservée ; les références orphelines sont récupérées sous forme de listes désactivées.

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-fields"></a>
<a name="entry-api-uo-autobuyrules-champs-dun-élément"></a>
### Champs d’un élément

| C# / JSON | Type | Signification |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | ID de liste ; initialement default. |
| `Name` / `name` | `string` | Libellé affiché, pas un filtre de nom. |
| `Graphic` / `graphic` | `ushort` | Graphique/type exact de l’objet, 0…65535, pas son serial. |
| `Hue` / `hue` | `ushort` | Couleur exacte 0…65535 si AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true accepte toutes les couleurs. |
| `Amount` / `amount` | `ushort` | 0 signifie toute la pile disponible ; sinon limite de quantité. Chez un vendeur, elle couvre les lignes correspondantes de cette règle dans une offre. |
| `MaxPrice` / `max_price` | `uint` | Prix unitaire maximal d’une offre du vendeur ; 0 signifie illimité. Inutilisé pour le butin. |
| `MatchName` / `match_name` | `string` | Fragment facultatif du nom, insensible à la casse ; vide accepte tout nom. |
| `Enabled` / `enabled` | `bool` | La règle agit seulement si true et si sa liste a aussi Enabled=true. |


<a name="entry-api-uo-autobuyrules-uo-autobuyrules-examples"></a>
<a name="entry-api-uo-autobuyrules-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoBuyRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoBuyRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 }
});
UO.Print("Rules: " + UO.AutoBuyRules().Length);
```

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-chat"></a>
<a name="entry-api-uo-autobuyrules-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoBuyRules
,AutoBuyRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":4,"match_name":"","enabled":true}]'
```

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-related"></a>
<a name="entry-api-uo-autobuyrules-commandes-associées"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyLists](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)


<a name="entry-api-uo-autoclosedoordelayms"></a>

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms"></a>
<a name="entry-api-uo-autoclosedoordelayms-uoautoclosedoordelayms"></a>
## UO.AutoCloseDoorDelayMs

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-autoclosedoordelayms)

[Українська](UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [English](EN-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Русский](RU-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Français](FR-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Italiano](IT-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Español](ES-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [日本語](JA-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [한국어](KO-UO-Topic-gameplay-settings#uo-autoclosedoordelayms)

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-signatures"></a>
<a name="entry-api-uo-autoclosedoordelayms-signatures-c"></a>
### Signatures C

```csharp
int UO.AutoCloseDoorDelayMs();
void UO.AutoCloseDoorDelayMs(int value);
```

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-purpose"></a>
<a name="entry-api-uo-autoclosedoordelayms-rôle"></a>
### Rôle

Lire sans argument ; modifier avec un argument — délai de fermeture des portes.

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-parameters"></a>
<a name="entry-api-uo-autoclosedoordelayms-paramètres"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `int` | délai de fermeture des portes. millisecondes. La valeur est bornée à 0…5000. |

Aucun paramètre. → getter.

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-returns"></a>
<a name="entry-api-uo-autoclosedoordelayms-valeur-renvoyée"></a>
### Valeur renvoyée

`int` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `0`.

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-ownership"></a>
<a name="entry-api-uo-autoclosedoordelayms-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-behavior"></a>
<a name="entry-api-uo-autoclosedoordelayms-comportement-réel"></a>
### Comportement réel

Le contrôleur mémorise une porte traversée et les réglages de son propriétaire. Il ferme seulement une porte observée ouverte depuis une position accessible. Stop annule les actions en attente ; le délai ne change aucune règle du serveur.

`InjectionRuntimeState.AutoCloseDoorDelayMs → PendingAutoCloseDoor owner → PlayerMobile.TryCloseTrackedDoor`.

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-examples"></a>
<a name="entry-api-uo-autoclosedoordelayms-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
int current = UO.AutoCloseDoorDelayMs();
UO.Print("AutoCloseDoorDelayMs: " + current);
```

```csharp
UO.AutoCloseDoorDelayMs(7000);
int applied = UO.AutoCloseDoorDelayMs();
UO.Print("Clamped delay: " + applied);
```

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-chat"></a>
<a name="entry-api-uo-autoclosedoordelayms-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoCloseDoorDelayMs
,AutoCloseDoorDelayMs 250
```

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-related"></a>
<a name="entry-api-uo-autoclosedoordelayms-commandes-associées"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoCloseDoors](FR-UO-Topic-gameplay-settings#uo-autoclosedoors)


<a name="entry-api-uo-autoclosedoors"></a>

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors"></a>
<a name="entry-api-uo-autoclosedoors-uoautoclosedoors"></a>
## UO.AutoCloseDoors

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-autoclosedoors)

[Українська](UO-Topic-gameplay-settings#uo-autoclosedoors) · [English](EN-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Русский](RU-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Français](FR-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Italiano](IT-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Español](ES-UO-Topic-gameplay-settings#uo-autoclosedoors) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-autoclosedoors) · [日本語](JA-UO-Topic-gameplay-settings#uo-autoclosedoors) · [한국어](KO-UO-Topic-gameplay-settings#uo-autoclosedoors)

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-signatures"></a>
<a name="entry-api-uo-autoclosedoors-signatures-c"></a>
### Signatures C

```csharp
bool UO.AutoCloseDoors();
void UO.AutoCloseDoors(bool value);
```

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-purpose"></a>
<a name="entry-api-uo-autoclosedoors-rôle"></a>
### Rôle

Lire sans argument ; modifier avec un argument — fermeture des portes derrière le joueur.

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-parameters"></a>
<a name="entry-api-uo-autoclosedoors-paramètres"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-returns"></a>
<a name="entry-api-uo-autoclosedoors-valeur-renvoyée"></a>
### Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `false`.

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-ownership"></a>
<a name="entry-api-uo-autoclosedoors-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-behavior"></a>
<a name="entry-api-uo-autoclosedoors-comportement-réel"></a>
### Comportement réel

Le contrôleur mémorise une porte traversée et les réglages de son propriétaire. Il ferme seulement une porte observée ouverte depuis une position accessible. Stop annule les actions en attente ; le délai ne change aucune règle du serveur.

`PlayerMobile.TrackDoorForAutoClose / UpdateTrackedDoorMovement / TryCloseTrackedDoor`.

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-examples"></a>
<a name="entry-api-uo-autoclosedoors-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
bool current = UO.AutoCloseDoors();
UO.Print("AutoCloseDoors: " + current);
```

```csharp
UO.AutoCloseDoors(true);
UO.AutoCloseDoorDelayMs(250);
UO.Print("Doors close behind this script after " + UO.AutoCloseDoorDelayMs() + " ms.");
```

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-chat"></a>
<a name="entry-api-uo-autoclosedoors-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoCloseDoors
,AutoCloseDoors true
```

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-related"></a>
<a name="entry-api-uo-autoclosedoors-commandes-associées"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoCloseDoorDelayMs](FR-UO-Topic-gameplay-settings#uo-autoclosedoordelayms)


<a name="entry-api-uo-autolootbagserial"></a>

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial"></a>
<a name="entry-api-uo-autolootbagserial-uoautolootbagserial"></a>
## UO.AutoLootBagSerial

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-autolootbagserial)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial)

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-signatures"></a>
<a name="entry-api-uo-autolootbagserial-signatures-c"></a>
### Signatures C

```csharp
uint UO.AutoLootBagSerial();
void UO.AutoLootBagSerial(uint value);
```

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-purpose"></a>
<a name="entry-api-uo-autolootbagserial-rôle"></a>
### Rôle

Lire sans argument ; modifier avec un argument — sac de destination du butin.

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-parameters"></a>
<a name="entry-api-uo-autolootbagserial-paramètres"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `uint` | Identifiant serial d’un conteneur chargé ; `0` désigne le sac à dos actuel. Choisir un sac inconnu ou inadapté ne le rend pas accessible. |

Aucun paramètre. → getter.

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-returns"></a>
<a name="entry-api-uo-autolootbagserial-valeur-renvoyée"></a>
### Valeur renvoyée

`uint` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `0`.

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-ownership"></a>
<a name="entry-api-uo-autolootbagserial-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-behavior"></a>
<a name="entry-api-uo-autolootbagserial-comportement-réel"></a>
### Comportement réel

Un contrôleur de session distinct examine les objets déjà chargés et les règles activées. Il lui faut un conteneur/cadavre accessible ou le ramassage au sol autorisé, et un sac adapté. La lecture ne charge aucun contenu caché ; le serveur confirme le déplacement. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`BackNewbieAutomationManager.ResolveLootBag → script pickup/drop request`.

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-examples"></a>
<a name="entry-api-uo-autolootbagserial-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
uint current = UO.AutoLootBagSerial();
UO.Print("AutoLootBagSerial: " + current);
```

```csharp
UO.AutoLootBagSerial(0u);
uint configuredBag = UO.AutoLootBagSerial();
UO.Print(configuredBag == 0 ? "Destination: current backpack" : "Bag: 0x" + configuredBag.ToString("X8"));
```

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-chat"></a>
<a name="entry-api-uo-autolootbagserial-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoLootBagSerial
,AutoLootBagSerial 0u
```

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-related"></a>
<a name="entry-api-uo-autolootbagserial-commandes-associées"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoLootEnabled](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)


<a name="entry-api-uo-autolootdelay"></a>

<a name="entry-api-uo-autolootdelay-uo-autolootdelay"></a>
<a name="entry-api-uo-autolootdelay-uoautolootdelay"></a>
## UO.AutoLootDelay

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-autolootdelay)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay)

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-signatures"></a>
<a name="entry-api-uo-autolootdelay-signatures-c"></a>
### Signatures C

```csharp
int UO.AutoLootDelay();
void UO.AutoLootDelay(int value);
```

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-purpose"></a>
<a name="entry-api-uo-autolootdelay-rôle"></a>
### Rôle

Lire sans argument ; modifier avec un argument — délai de ramassage du butin.

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-parameters"></a>
<a name="entry-api-uo-autolootdelay-paramètres"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `int` | délai de ramassage du butin. millisecondes. La valeur est bornée à 0…10000. |

Aucun paramètre. → getter.

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-returns"></a>
<a name="entry-api-uo-autolootdelay-valeur-renvoyée"></a>
### Valeur renvoyée

`int` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `600`.

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-ownership"></a>
<a name="entry-api-uo-autolootdelay-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-behavior"></a>
<a name="entry-api-uo-autolootdelay-comportement-réel"></a>
### Comportement réel

Un contrôleur de session distinct examine les objets déjà chargés et les règles activées. Il lui faut un conteneur/cadavre accessible ou le ramassage au sol autorisé, et un sac adapté. La lecture ne charge aucun contenu caché ; le serveur confirme le déplacement. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-examples"></a>
<a name="entry-api-uo-autolootdelay-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
int current = UO.AutoLootDelay();
UO.Print("AutoLootDelay: " + current);
```

```csharp
UO.AutoLootDelay(750);
UO.Print("Applied: " + UO.AutoLootDelay());
```

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-chat"></a>
<a name="entry-api-uo-autolootdelay-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoLootDelay
,AutoLootDelay 750
```

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-related"></a>
<a name="entry-api-uo-autolootdelay-commandes-associées"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoLootEnabled](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootRules](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [UO.AutoLootLists](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)


<a name="entry-api-uo-autolootenabled"></a>

<a name="entry-api-uo-autolootenabled-uo-autolootenabled"></a>
<a name="entry-api-uo-autolootenabled-uoautolootenabled"></a>
## UO.AutoLootEnabled

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-autolootenabled)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled)

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-signatures"></a>
<a name="entry-api-uo-autolootenabled-signatures-c"></a>
### Signatures C

```csharp
bool UO.AutoLootEnabled();
void UO.AutoLootEnabled(bool value);
```

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-purpose"></a>
<a name="entry-api-uo-autolootenabled-rôle"></a>
### Rôle

Lire sans argument ; modifier avec un argument — ramassage automatique du butin.

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-parameters"></a>
<a name="entry-api-uo-autolootenabled-paramètres"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-returns"></a>
<a name="entry-api-uo-autolootenabled-valeur-renvoyée"></a>
### Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `false`.

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-ownership"></a>
<a name="entry-api-uo-autolootenabled-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-behavior"></a>
<a name="entry-api-uo-autolootenabled-comportement-réel"></a>
### Comportement réel

Un contrôleur de session distinct examine les objets déjà chargés et les règles activées. Il lui faut un conteneur/cadavre accessible ou le ramassage au sol autorisé, et un sac adapté. La lecture ne charge aucun contenu caché ; le serveur confirme le déplacement. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`BadNewbieGameplayContexts → BackNewbieAutomationManager.Update`.

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-examples"></a>
<a name="entry-api-uo-autolootenabled-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
bool current = UO.AutoLootEnabled();
UO.Print("AutoLootEnabled: " + current);
```

```csharp
UO.AutoLootRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 } });
UO.AutoLootEnabled(true);
UO.Print("Loot automation is active for this run.");
UO.Wait(5000);
```

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-chat"></a>
<a name="entry-api-uo-autolootenabled-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoLootEnabled
,AutoLootEnabled true
```

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-related"></a>
<a name="entry-api-uo-autolootenabled-commandes-associées"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoLootDelay](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [UO.AutoLootLists](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)


<a name="entry-api-uo-autolootfromground"></a>

<a name="entry-api-uo-autolootfromground-uo-autolootfromground"></a>
<a name="entry-api-uo-autolootfromground-uoautolootfromground"></a>
## UO.AutoLootFromGround

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-autolootfromground)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground)

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-signatures"></a>
<a name="entry-api-uo-autolootfromground-signatures-c"></a>
### Signatures C

```csharp
bool UO.AutoLootFromGround();
void UO.AutoLootFromGround(bool value);
```

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-purpose"></a>
<a name="entry-api-uo-autolootfromground-rôle"></a>
### Rôle

Lire sans argument ; modifier avec un argument — ramassage au sol.

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-parameters"></a>
<a name="entry-api-uo-autolootfromground-paramètres"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-returns"></a>
<a name="entry-api-uo-autolootfromground-valeur-renvoyée"></a>
### Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `false`.

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-ownership"></a>
<a name="entry-api-uo-autolootfromground-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-behavior"></a>
<a name="entry-api-uo-autolootfromground-comportement-réel"></a>
### Comportement réel

Un contrôleur de session distinct examine les objets déjà chargés et les règles activées. Il lui faut un conteneur/cadavre accessible ou le ramassage au sol autorisé, et un sac adapté. La lecture ne charge aucun contenu caché ; le serveur confirme le déplacement. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-examples"></a>
<a name="entry-api-uo-autolootfromground-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
bool current = UO.AutoLootFromGround();
UO.Print("AutoLootFromGround: " + current);
```

```csharp
UO.AutoLootFromGround(true);
UO.AutoLootRange(2);
UO.Print("Ground sources: " + UO.AutoLootFromGround());
```

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-chat"></a>
<a name="entry-api-uo-autolootfromground-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoLootFromGround
,AutoLootFromGround true
```

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-related"></a>
<a name="entry-api-uo-autolootfromground-commandes-associées"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoLootEnabled](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)


<a name="entry-api-uo-autolootlists"></a>

<a name="entry-api-uo-autolootlists-uo-autolootlists"></a>
<a name="entry-api-uo-autolootlists-uoautolootlists"></a>
## UO.AutoLootLists

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-autolootlists)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

<a name="entry-api-uo-autolootlists-uo-autolootlists-signatures"></a>
<a name="entry-api-uo-autolootlists-signatures-c"></a>
### Signatures C

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoLootLists();
void UO.AutoLootLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="entry-api-uo-autolootlists-uo-autolootlists-purpose"></a>
<a name="entry-api-uo-autolootlists-rôle"></a>
### Rôle

Lire sans argument ; modifier avec un argument — listes de règles de butin.

<a name="entry-api-uo-autolootlists-uo-autolootlists-parameters"></a>
<a name="entry-api-uo-autolootlists-paramètres"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case. |

Aucun paramètre. → getter.

<a name="entry-api-uo-autolootlists-uo-autolootlists-returns"></a>
<a name="entry-api-uo-autolootlists-valeur-renvoyée"></a>
### Valeur renvoyée

`GameplayRuleList[]` — C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case.

Valeur initiale: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="entry-api-uo-autolootlists-uo-autolootlists-ownership"></a>
<a name="entry-api-uo-autolootlists-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootlists-uo-autolootlists-behavior"></a>
<a name="entry-api-uo-autolootlists-comportement-réel"></a>
### Comportement réel

Un contrôleur de session distinct examine les objets déjà chargés et les règles activées. Il lui faut un conteneur/cadavre accessible ou le ramassage au sol autorisé, et un sac adapté. La lecture ne charge aucun contenu caché ; le serveur confirme le déplacement. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Les règles de toutes les listes activées (`Enabled=true`) sont appliquées, quelle que soit la liste affichée par l’éditeur graphique. La liste `default` est conservée ; les références orphelines sont récupérées sous forme de listes désactivées.

<a name="entry-api-uo-autolootlists-uo-autolootlists-fields"></a>
<a name="entry-api-uo-autolootlists-champs-dun-élément"></a>
### Champs d’un élément

| C# / JSON | Type | Signification |
| --- | --- | --- |
| `Id` / `id` | `string` | ID de liste ; initialement default. |
| `Name` / `name` | `string` | Libellé affiché, pas un filtre de nom. |
| `Enabled` / `enabled` | `bool` | `true` active la politique indiquée ; `false` la désactive. |


<a name="entry-api-uo-autolootlists-uo-autolootlists-examples"></a>
<a name="entry-api-uo-autolootlists-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
foreach (var list in UO.AutoLootLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoLootLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoLootLists().Length);
```

<a name="entry-api-uo-autolootlists-uo-autolootlists-chat"></a>
<a name="entry-api-uo-autolootlists-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoLootLists
,AutoLootLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="entry-api-uo-autolootlists-uo-autolootlists-related"></a>
<a name="entry-api-uo-autolootlists-commandes-associées"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoLootEnabled](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)


<a name="entry-api-uo-autolootrange"></a>

<a name="entry-api-uo-autolootrange-uo-autolootrange"></a>
<a name="entry-api-uo-autolootrange-uoautolootrange"></a>
## UO.AutoLootRange

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-autolootrange)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrange)

<a name="entry-api-uo-autolootrange-uo-autolootrange-signatures"></a>
<a name="entry-api-uo-autolootrange-signatures-c"></a>
### Signatures C

```csharp
int UO.AutoLootRange();
void UO.AutoLootRange(int value);
```

<a name="entry-api-uo-autolootrange-uo-autolootrange-purpose"></a>
<a name="entry-api-uo-autolootrange-rôle"></a>
### Rôle

Lire sans argument ; modifier avec un argument — rayon de ramassage.

<a name="entry-api-uo-autolootrange-uo-autolootrange-parameters"></a>
<a name="entry-api-uo-autolootrange-paramètres"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `int` | rayon de ramassage. cases du monde. La valeur est bornée à 0…30. |

Aucun paramètre. → getter.

<a name="entry-api-uo-autolootrange-uo-autolootrange-returns"></a>
<a name="entry-api-uo-autolootrange-valeur-renvoyée"></a>
### Valeur renvoyée

`int` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `2`.

<a name="entry-api-uo-autolootrange-uo-autolootrange-ownership"></a>
<a name="entry-api-uo-autolootrange-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootrange-uo-autolootrange-behavior"></a>
<a name="entry-api-uo-autolootrange-comportement-réel"></a>
### Comportement réel

Un contrôleur de session distinct examine les objets déjà chargés et les règles activées. Il lui faut un conteneur/cadavre accessible ou le ramassage au sol autorisé, et un sac adapté. La lecture ne charge aucun contenu caché ; le serveur confirme le déplacement. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="entry-api-uo-autolootrange-uo-autolootrange-examples"></a>
<a name="entry-api-uo-autolootrange-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
int current = UO.AutoLootRange();
UO.Print("AutoLootRange: " + current);
```

```csharp
UO.AutoLootRange(3);
UO.Print("Applied: " + UO.AutoLootRange());
```

<a name="entry-api-uo-autolootrange-uo-autolootrange-chat"></a>
<a name="entry-api-uo-autolootrange-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoLootRange
,AutoLootRange 3
```

<a name="entry-api-uo-autolootrange-uo-autolootrange-related"></a>
<a name="entry-api-uo-autolootrange-commandes-associées"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoLootEnabled](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)


<a name="entry-api-uo-autolootrules"></a>

<a name="entry-api-uo-autolootrules-uo-autolootrules"></a>
<a name="entry-api-uo-autolootrules-uoautolootrules"></a>
## UO.AutoLootRules

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-autolootrules)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

<a name="entry-api-uo-autolootrules-uo-autolootrules-signatures"></a>
<a name="entry-api-uo-autolootrules-signatures-c"></a>
### Signatures C

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoLootRules();
void UO.AutoLootRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="entry-api-uo-autolootrules-uo-autolootrules-purpose"></a>
<a name="entry-api-uo-autolootrules-rôle"></a>
### Rôle

Lire sans argument ; modifier avec un argument — règles de butin.

<a name="entry-api-uo-autolootrules-uo-autolootrules-parameters"></a>
<a name="entry-api-uo-autolootrules-paramètres"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case. |

Aucun paramètre. → getter.

<a name="entry-api-uo-autolootrules-uo-autolootrules-returns"></a>
<a name="entry-api-uo-autolootrules-valeur-renvoyée"></a>
### Valeur renvoyée

`GameplayItemRule[]` — C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case.

Valeur initiale: `[]`.

<a name="entry-api-uo-autolootrules-uo-autolootrules-ownership"></a>
<a name="entry-api-uo-autolootrules-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootrules-uo-autolootrules-behavior"></a>
<a name="entry-api-uo-autolootrules-comportement-réel"></a>
### Comportement réel

Un contrôleur de session distinct examine les objets déjà chargés et les règles activées. Il lui faut un conteneur/cadavre accessible ou le ramassage au sol autorisé, et un sac adapté. La lecture ne charge aucun contenu caché ; le serveur confirme le déplacement. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Les règles de toutes les listes activées (`Enabled=true`) sont appliquées, quelle que soit la liste affichée par l’éditeur graphique. La liste `default` est conservée ; les références orphelines sont récupérées sous forme de listes désactivées.

<a name="entry-api-uo-autolootrules-uo-autolootrules-fields"></a>
<a name="entry-api-uo-autolootrules-champs-dun-élément"></a>
### Champs d’un élément

| C# / JSON | Type | Signification |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | ID de liste ; initialement default. |
| `Name` / `name` | `string` | Libellé affiché, pas un filtre de nom. |
| `Graphic` / `graphic` | `ushort` | Graphique/type exact de l’objet, 0…65535, pas son serial. |
| `Hue` / `hue` | `ushort` | Couleur exacte 0…65535 si AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true accepte toutes les couleurs. |
| `Amount` / `amount` | `ushort` | 0 signifie toute la pile disponible ; sinon limite de quantité. Chez un vendeur, elle couvre les lignes correspondantes de cette règle dans une offre. |
| `MaxPrice` / `max_price` | `uint` | Prix unitaire maximal d’une offre du vendeur ; 0 signifie illimité. Inutilisé pour le butin. |
| `MatchName` / `match_name` | `string` | Fragment facultatif du nom, insensible à la casse ; vide accepte tout nom. |
| `Enabled` / `enabled` | `bool` | La règle agit seulement si true et si sa liste a aussi Enabled=true. |


<a name="entry-api-uo-autolootrules-uo-autolootrules-examples"></a>
<a name="entry-api-uo-autolootrules-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoLootRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoLootRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 }
});
UO.Print("Rules: " + UO.AutoLootRules().Length);
```

<a name="entry-api-uo-autolootrules-uo-autolootrules-chat"></a>
<a name="entry-api-uo-autolootrules-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoLootRules
,AutoLootRules '[{"list_id":"default","name":"Gold","graphic":3821,"hue":0,"any_hue":true,"amount":0,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="entry-api-uo-autolootrules-uo-autolootrules-related"></a>
<a name="entry-api-uo-autolootrules-commandes-associées"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoLootEnabled](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootLists](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)


<a name="entry-api-uo-automenu"></a>

[Українська](UO-Commands-02#entry-api-uo-automenu) · [Русский](RU-UO-Commands-02#entry-api-uo-automenu) · [English](EN-UO-Commands-02#entry-api-uo-automenu) · [Deutsch](DE-UO-Commands-02#entry-api-uo-automenu) · [Français](FR-UO-Commands-02#entry-api-uo-automenu) · [Italiano](IT-UO-Commands-02#entry-api-uo-automenu) · [Español](ES-UO-Commands-02#entry-api-uo-automenu) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-automenu) · [日本語](JA-UO-Commands-02#entry-api-uo-automenu) · [한국어](KO-UO-Commands-02#entry-api-uo-automenu)

<a name="entry-api-uo-automenu-uoautomenu"></a>
## UO.AutoMenu

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-automenu-signatures-c"></a>
### Signatures C

```csharp
void UO.AutoMenu(object? prompt, object? choice);
```

À chaque mise à jour, le client recherche un menu ouvert contenant `prompt` dans son titre et un élément contenant `choice`, sans tenir compte de la casse. La règle peut répondre à nouveau tant que son propriétaire reste actif ou jusqu’à une annulation explicite.

<a name="entry-api-uo-automenu-paramètres"></a>
### Paramètres

- `prompt` — sous-chaîne du titre du menu du serveur.
- `choice` — sous-chaîne de la signature de l'élément de menu.

<a name="entry-api-uo-automenu-valeur-de-retour"></a>
### Valeur de retour

`void`. L'appel enregistre uniquement un hook et n'indique pas si le menu a été trouvé ou si l'élément a été sélectionné avec succès.

<a name="entry-api-uo-automenu-comportement"></a>
### Comportement

- À chaque mise à jour, le client recherche un menu ouvert contenant `prompt` dans son titre et un élément contenant `choice`, sans tenir compte de la casse. La règle peut répondre à nouveau tant que son propriétaire reste actif ou jusqu’à une annulation explicite.


<!-- MENU-HOOK-OWNER-LIFETIME -->
<a name="entry-api-uo-automenu-durée-de-vie-des-réponses-automatiques"></a>
### Durée de vie des réponses automatiques

Une règle créée par un script appartient à son exécution et à l’appel courant de la procédure nommée en arrière-plan. Stop, la fin normale ou une exception non gérée du propriétaire désactivent automatiquement ses règles.

`UO.WaitMenu` consomme chaque règle après une sélection réussie. `UO.AutoMenu` et `UO.VendorMenu` à deux arguments peuvent répondre plusieurs fois uniquement tant que leur propriétaire est actif. « Persistant » signifie répétable pendant cette durée de vie.

Arrêter une procédure en arrière-plan conserve les règles de la procédure principale, des autres scripts et les réglages manuels de la console. `UO.CancelMenu()` efface toujours explicitement toutes les réponses automatiques du client ; ne l’ajoutez pas dans `finally` pour nettoyer un propriétaire.

`UO.MenuHookPresent()` retire les inscriptions expirées et renvoie `1` si le client possède une règle active, quel que soit son propriétaire, sinon `0`.

Dans les exemples avec inscription, `UO.Wait(10000)` maintient le propriétaire actif pendant une attente de 10 secondes. Cela n’ouvre pas de menu : ouvrez l’objet de jeu approprié pendant ce délai. Une règle inutilisée expire à la fin de son propriétaire.

<!-- END-MENU-HOOK-OWNER-LIFETIME -->

<a name="entry-api-uo-automenu-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-automenu-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.AutoMenu");
UO.AutoMenu("Choose material", "Copper");
// Garder le propriétaire actif pendant l’attente du menu.
UO.Wait(10000);
```

<a name="entry-api-uo-automenu-1-attendez-un-menu-avec-le-titre-choisir-le-matériau-et-sélectionnez-lélément-avec-le-texte-cuivre---scénario-direct"></a>
#### 1. Attendez un menu avec le titre "Choisir le matériau" et sélectionnez l'élément avec le texte "Cuivre". - scénario direct

**Paramètres et déroulement de l’exécution :**

- Attendez un menu avec le titre "Choisir le matériau" et sélectionnez l'élément avec le texte "Cuivre".

```csharp
UO.AutoMenu("Choose material", "Copper");
// Garder le propriétaire actif pendant l’attente du menu.
UO.Wait(10000);
```

<a name="entry-api-uo-automenu-2-les-sous-chaînes-sont-comparées-sans-tenir-compte-de-la-casse-hook-affecte-également-les-menus-correspondants-suivants---fonction-de-script"></a>
#### 2. Les sous-chaînes sont comparées sans tenir compte de la casse ; hook affecte également les menus correspondants suivants. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Les sous-chaînes sont comparées sans tenir compte de la casse ; hook affecte également les menus correspondants suivants.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var menuCaption = "choose color";
    var itemCaption = "blue";
    UO.AutoMenu(menuCaption, itemCaption);
    // Garder le propriétaire actif pendant l’attente du menu.
    UO.Wait(10000);
    return null;
}
```

<a name="entry-api-uo-automenu-3-la-règle-appartient-à-cette-exécution--classe-du-scénario"></a>
#### 3. La règle appartient à cette exécution — classe du scénario

**Paramètres et déroulement de l’exécution :**

- Cette règle expire automatiquement à la fin de son propriétaire ; les règles des autres propriétaires restent actives.
- D'autres actions de script peuvent être effectuées avant que le menu n'apparaisse.


```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.AutoMenu("Choose material", "Iron");
        // Garder le propriétaire actif pendant l’attente du menu.
        UO.Wait(10000);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-automenu-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-automenu-uoautomenuprompt-choice--uoautomenuanyany"></a>
#### `UO.AutoMenu(prompt, choice)` — `UO.AutoMenu(Any,Any)`

**Paramètres:** `prompt` (Any), `choice` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-B#helper-b5a1aaeac4db1917).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](FR-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "automenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-autonavigatearoundobstacles"></a>

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-uoautonavigatearoundobstacles"></a>
## UO.AutoNavigateAroundObstacles

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-autonavigatearoundobstacles)

[Українська](UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [English](EN-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Русский](RU-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Français](FR-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Italiano](IT-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Español](ES-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [日本語](JA-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [한국어](KO-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles)

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-signatures"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-signatures-c"></a>
### Signatures C

```csharp
bool UO.AutoNavigateAroundObstacles();
void UO.AutoNavigateAroundObstacles(bool value);
```

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-purpose"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-rôle"></a>
### Rôle

Lire sans argument ; modifier avec un argument — évitement des obstacles pour Step.

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-parameters"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-paramètres"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-returns"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-valeur-renvoyée"></a>
### Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `false`.

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-ownership"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-behavior"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-comportement-réel"></a>
### Comportement réel

Les commandes Step utilisent le planificateur local de contournement borné. La recherche progresse par petites tranches ; un budget 0 désactive les détours. La prochaine case reste vérifiée même avec une anticipation 0. Les routes MoveTo ont leurs propres paramètres explicites.

`ClassicUOInjectionApiBridge.SelectScriptStep → BackNewbieObstaclePlanner.BeginAhead / Advance`.

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-examples"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
bool current = UO.AutoNavigateAroundObstacles();
UO.Print("AutoNavigateAroundObstacles: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleScanDistance(3);
UO.ObstacleLookAhead(4);
UO.Print("Step result: " + UO.Step(0, false));
```

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-chat"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoNavigateAroundObstacles
,AutoNavigateAroundObstacles true
```

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-related"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-commandes-associées"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.ObstacleScanDistance](FR-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [UO.ObstacleLookAhead](FR-UO-Topic-gameplay-settings#uo-obstaclelookahead)


<a name="entry-api-uo-autosell"></a>

<a name="entry-api-uo-autosell-uo-autosell"></a>
<a name="entry-api-uo-autosell-uoautosell"></a>
## UO.AutoSell

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-autosell)

[Українська](UO-Topic-shops-vendors#uo-autosell) · [English](EN-UO-Topic-shops-vendors#uo-autosell) · [Русский](RU-UO-Topic-shops-vendors#uo-autosell) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autosell) · [Français](FR-UO-Topic-shops-vendors#uo-autosell) · [Italiano](IT-UO-Topic-shops-vendors#uo-autosell) · [Español](ES-UO-Topic-shops-vendors#uo-autosell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autosell) · [日本語](JA-UO-Topic-shops-vendors#uo-autosell) · [한국어](KO-UO-Topic-shops-vendors#uo-autosell)

<a name="entry-api-uo-autosell-signatures-c"></a>
### Signatures C

```csharp
void UO.AutoSell(object? itemType, object? itemColor, object? quantity);
```

<a name="entry-api-uo-autosell-rôle"></a>
### Rôle

Crée, remplace ou supprime une règle dans la liste default de cette exécution. Une nouvelle règle est activée, mais une liste désactivée ne l’est pas automatiquement. Le profil graphique ne change pas.

<a name="entry-api-uo-autosell-paramètres"></a>
### Paramètres

- `type` / `itemType` — Graphique/type exact de l’objet, 0…65535, pas son serial.
- `color` / `itemColor` — -1 ou 65535 accepte toute couleur ;0 signifie sans teinte. Utilisez 0…65534 pour une couleur précise.
- `quantity` — Limite positive d’unités par offre, plafonnée à 65535. Zéro ou un nombre négatif supprime la règle, contrairement à Amount=0 du DTO typé. Ce n’est pas un stock cible du sac.

<a name="entry-api-uo-autosell-valeur-renvoyée"></a>
### Valeur renvoyée

`void`. La lecture consulte seulement l’état. L’écriture règle les prochaines actions correspondantes et ne confirme aucun résultat du serveur.

<a name="entry-api-uo-autosell-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

<a name="entry-api-uo-autosell-comportement-réel"></a>
### Comportement réel

Le contrôleur traite une véritable offre du vendeur reçue du serveur, applique les limites de quantité/prix et envoie la demande d’achat/vente. La lecture n’ouvre aucun commerce. Le délai est planifié après la demande ; ce n’est pas Wait et une échéance existante ne change pas. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

L’automatisme du script fonctionne pendant son exécution ; la fin ou Stop retire son contrôleur. Dans cet exemple, 5000 est une attente en millisecondes pendant laquelle vous ouvrez manuellement l’offre du PNJ voulu. Configurer une règle n’ouvre pas le commerce et ne confirme aucune transaction.

Les règles de toutes les listes activées (`Enabled=true`) sont appliquées, quelle que soit la liste affichée par l’éditeur graphique. La liste `default` est conservée ; les références orphelines sont récupérées sous forme de listes désactivées.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-autosell-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
UO.AutoSell(0x0F51, -1, 3);
UO.Wait(5000);
```

```csharp
UO.AutoSell(0x0F51, -1, 3);
UO.Wait(5000);
UO.AutoSell(0x0F51, -1, 0);
```

<a name="entry-api-uo-autosell-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoSell 0x0F51 -1 3
```

[Achat et vente : propriétaires des règles et offres du marchand](FR-Shop-Lists)


<a name="entry-api-uo-autoselldelay"></a>

<a name="entry-api-uo-autoselldelay-uo-autoselldelay"></a>
<a name="entry-api-uo-autoselldelay-uoautoselldelay"></a>
## UO.AutoSellDelay

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-autoselldelay)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay)

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-signatures"></a>
<a name="entry-api-uo-autoselldelay-signatures-c"></a>
### Signatures C

```csharp
int UO.AutoSellDelay();
void UO.AutoSellDelay(int value);
```

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-purpose"></a>
<a name="entry-api-uo-autoselldelay-rôle"></a>
### Rôle

Lire sans argument ; modifier avec un argument — délai des ventes automatiques.

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-parameters"></a>
<a name="entry-api-uo-autoselldelay-paramètres"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `int` | délai des ventes automatiques. millisecondes. La valeur est bornée à 0…65535. |

Aucun paramètre. → getter.

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-returns"></a>
<a name="entry-api-uo-autoselldelay-valeur-renvoyée"></a>
### Valeur renvoyée

`int` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `3`.

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-ownership"></a>
<a name="entry-api-uo-autoselldelay-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-behavior"></a>
<a name="entry-api-uo-autoselldelay-comportement-réel"></a>
### Comportement réel

Le contrôleur traite une véritable offre du vendeur reçue du serveur, applique les limites de quantité/prix et envoie la demande d’achat/vente. La lecture n’ouvre aucun commerce. Le délai est planifié après la demande ; ce n’est pas Wait et une échéance existante ne change pas. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-examples"></a>
<a name="entry-api-uo-autoselldelay-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
int current = UO.AutoSellDelay();
UO.Print("AutoSellDelay: " + current);
```

```csharp
UO.AutoSellDelay(0);
UO.Print("No additional sell delay: " + UO.GetAutoSellDelay());
```

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-chat"></a>
<a name="entry-api-uo-autoselldelay-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoSellDelay
,AutoSellDelay 250
```

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-related"></a>
<a name="entry-api-uo-autoselldelay-commandes-associées"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autosellenabled"></a>

<a name="entry-api-uo-autosellenabled-uo-autosellenabled"></a>
<a name="entry-api-uo-autosellenabled-uoautosellenabled"></a>
## UO.AutoSellEnabled

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-autosellenabled)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled)

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-signatures"></a>
<a name="entry-api-uo-autosellenabled-signatures-c"></a>
### Signatures C

```csharp
bool UO.AutoSellEnabled();
void UO.AutoSellEnabled(bool value);
```

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-purpose"></a>
<a name="entry-api-uo-autosellenabled-rôle"></a>
### Rôle

Lire sans argument ; modifier avec un argument — vente automatique.

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-parameters"></a>
<a name="entry-api-uo-autosellenabled-paramètres"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-returns"></a>
<a name="entry-api-uo-autosellenabled-valeur-renvoyée"></a>
### Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `false`.

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-ownership"></a>
<a name="entry-api-uo-autosellenabled-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-behavior"></a>
<a name="entry-api-uo-autosellenabled-comportement-réel"></a>
### Comportement réel

Le contrôleur traite une véritable offre du vendeur reçue du serveur, applique les limites de quantité/prix et envoie la demande d’achat/vente. La lecture n’ouvre aucun commerce. Le délai est planifié après la demande ; ce n’est pas Wait et une échéance existante ne change pas. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`BadNewbieGameplayContexts → BackNewbieAutomationManager.TryAutoSell`.

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-examples"></a>
<a name="entry-api-uo-autosellenabled-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
bool current = UO.AutoSellEnabled();
UO.Print("AutoSellEnabled: " + current);
```

```csharp
UO.AutoSellRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 } });
UO.AutoSellEnabled(true);
UO.Print("Sell automation is active for this run.");
UO.Wait(5000);
```

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-chat"></a>
<a name="entry-api-uo-autosellenabled-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoSellEnabled
,AutoSellEnabled true
```

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-related"></a>
<a name="entry-api-uo-autosellenabled-commandes-associées"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autoselllists"></a>

<a name="entry-api-uo-autoselllists-uo-autoselllists"></a>
<a name="entry-api-uo-autoselllists-uoautoselllists"></a>
## UO.AutoSellLists

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-autoselllists)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autoselllists)

<a name="entry-api-uo-autoselllists-uo-autoselllists-signatures"></a>
<a name="entry-api-uo-autoselllists-signatures-c"></a>
### Signatures C

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoSellLists();
void UO.AutoSellLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="entry-api-uo-autoselllists-uo-autoselllists-purpose"></a>
<a name="entry-api-uo-autoselllists-rôle"></a>
### Rôle

Lire sans argument ; modifier avec un argument — listes de règles de vente.

<a name="entry-api-uo-autoselllists-uo-autoselllists-parameters"></a>
<a name="entry-api-uo-autoselllists-paramètres"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case. |

Aucun paramètre. → getter.

<a name="entry-api-uo-autoselllists-uo-autoselllists-returns"></a>
<a name="entry-api-uo-autoselllists-valeur-renvoyée"></a>
### Valeur renvoyée

`GameplayRuleList[]` — C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case.

Valeur initiale: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="entry-api-uo-autoselllists-uo-autoselllists-ownership"></a>
<a name="entry-api-uo-autoselllists-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-autoselllists-uo-autoselllists-behavior"></a>
<a name="entry-api-uo-autoselllists-comportement-réel"></a>
### Comportement réel

Le contrôleur traite une véritable offre du vendeur reçue du serveur, applique les limites de quantité/prix et envoie la demande d’achat/vente. La lecture n’ouvre aucun commerce. Le délai est planifié après la demande ; ce n’est pas Wait et une échéance existante ne change pas. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Les règles de toutes les listes activées (`Enabled=true`) sont appliquées, quelle que soit la liste affichée par l’éditeur graphique. La liste `default` est conservée ; les références orphelines sont récupérées sous forme de listes désactivées.

<a name="entry-api-uo-autoselllists-uo-autoselllists-fields"></a>
<a name="entry-api-uo-autoselllists-champs-dun-élément"></a>
### Champs d’un élément

| C# / JSON | Type | Signification |
| --- | --- | --- |
| `Id` / `id` | `string` | ID de liste ; initialement default. |
| `Name` / `name` | `string` | Libellé affiché, pas un filtre de nom. |
| `Enabled` / `enabled` | `bool` | `true` active la politique indiquée ; `false` la désactive. |


<a name="entry-api-uo-autoselllists-uo-autoselllists-examples"></a>
<a name="entry-api-uo-autoselllists-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
foreach (var list in UO.AutoSellLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoSellLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoSellLists().Length);
```

<a name="entry-api-uo-autoselllists-uo-autoselllists-chat"></a>
<a name="entry-api-uo-autoselllists-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoSellLists
,AutoSellLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="entry-api-uo-autoselllists-uo-autoselllists-related"></a>
<a name="entry-api-uo-autoselllists-commandes-associées"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autosellrules"></a>

<a name="entry-api-uo-autosellrules-uo-autosellrules"></a>
<a name="entry-api-uo-autosellrules-uoautosellrules"></a>
## UO.AutoSellRules

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-autosellrules)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autosellrules)

<a name="entry-api-uo-autosellrules-uo-autosellrules-signatures"></a>
<a name="entry-api-uo-autosellrules-signatures-c"></a>
### Signatures C

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoSellRules();
void UO.AutoSellRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="entry-api-uo-autosellrules-uo-autosellrules-purpose"></a>
<a name="entry-api-uo-autosellrules-rôle"></a>
### Rôle

Lire sans argument ; modifier avec un argument — règles de vente.

<a name="entry-api-uo-autosellrules-uo-autosellrules-parameters"></a>
<a name="entry-api-uo-autosellrules-paramètres"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case. |

Aucun paramètre. → getter.

<a name="entry-api-uo-autosellrules-uo-autosellrules-returns"></a>
<a name="entry-api-uo-autosellrules-valeur-renvoyée"></a>
### Valeur renvoyée

`GameplayItemRule[]` — C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case.

Valeur initiale: `[]`.

<a name="entry-api-uo-autosellrules-uo-autosellrules-ownership"></a>
<a name="entry-api-uo-autosellrules-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-autosellrules-uo-autosellrules-behavior"></a>
<a name="entry-api-uo-autosellrules-comportement-réel"></a>
### Comportement réel

Le contrôleur traite une véritable offre du vendeur reçue du serveur, applique les limites de quantité/prix et envoie la demande d’achat/vente. La lecture n’ouvre aucun commerce. Le délai est planifié après la demande ; ce n’est pas Wait et une échéance existante ne change pas. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Les règles de toutes les listes activées (`Enabled=true`) sont appliquées, quelle que soit la liste affichée par l’éditeur graphique. La liste `default` est conservée ; les références orphelines sont récupérées sous forme de listes désactivées.

<a name="entry-api-uo-autosellrules-uo-autosellrules-fields"></a>
<a name="entry-api-uo-autosellrules-champs-dun-élément"></a>
### Champs d’un élément

| C# / JSON | Type | Signification |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | ID de liste ; initialement default. |
| `Name` / `name` | `string` | Libellé affiché, pas un filtre de nom. |
| `Graphic` / `graphic` | `ushort` | Graphique/type exact de l’objet, 0…65535, pas son serial. |
| `Hue` / `hue` | `ushort` | Couleur exacte 0…65535 si AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true accepte toutes les couleurs. |
| `Amount` / `amount` | `ushort` | 0 signifie toute la pile disponible ; sinon limite de quantité. Chez un vendeur, elle couvre les lignes correspondantes de cette règle dans une offre. |
| `MaxPrice` / `max_price` | `uint` | Prix unitaire maximal d’une offre du vendeur ; 0 signifie illimité. Inutilisé pour le butin. |
| `MatchName` / `match_name` | `string` | Fragment facultatif du nom, insensible à la casse ; vide accepte tout nom. |
| `Enabled` / `enabled` | `bool` | La règle agit seulement si true et si sa liste a aussi Enabled=true. |


<a name="entry-api-uo-autosellrules-uo-autosellrules-examples"></a>
<a name="entry-api-uo-autosellrules-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoSellRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoSellRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 }
});
UO.Print("Rules: " + UO.AutoSellRules().Length);
```

<a name="entry-api-uo-autosellrules-uo-autosellrules-chat"></a>
<a name="entry-api-uo-autosellrules-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoSellRules
,AutoSellRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="entry-api-uo-autosellrules-uo-autosellrules-related"></a>
<a name="entry-api-uo-autosellrules-commandes-associées"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autoloadfile"></a>

<a name="entry-api-uo-autoloadfile-uo-autoloadfile"></a>
<a name="entry-api-uo-autoloadfile-uoautoloadfile"></a>
## UO.AutoloadFile

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-autoloadfile)

[Українська](UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile)

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-signatures"></a>
<a name="entry-api-uo-autoloadfile-signatures-c"></a>
### Signatures C

```csharp
string UO.AutoloadFile();
void UO.AutoloadFile(string path);
```

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-purpose"></a>
<a name="entry-api-uo-autoloadfile-rôle"></a>
### Rôle

Lire sans argument ; modifier avec un argument — sélection du fichier de démarrage.

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-parameters"></a>
<a name="entry-api-uo-autoloadfile-paramètres"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `path` | `string` | Nom d’un fichier existant et pris en charge dans le dossier Autoload de cette session. Le sélecteur existant du gestionnaire valide et enregistre le choix, sans exécuter ni redémarrer le fichier. |

Aucun paramètre. → getter.

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-returns"></a>
<a name="entry-api-uo-autoloadfile-valeur-renvoyée"></a>
### Valeur renvoyée

`string` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `"autoload.csx"`.

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-ownership"></a>
<a name="entry-api-uo-autoloadfile-portée"></a>
### Portée

Ce paramètre de l’hôte est partagé pour le personnage ou la session actuelle. Il constitue une exception explicite aux paramètres locaux d’exécution ; le script et le chat modifient la même configuration validée.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-behavior"></a>
<a name="entry-api-uo-autoloadfile-comportement-réel"></a>
### Comportement réel

Les fichiers existants `.csx`, `.cs`, `.csproj`, `.cse`, `.dll`, `.exe` dans l’espace Autoload du gestionnaire sont acceptés. La sélection enregistre le choix de démarrage sans relancer les scripts actifs. Un fichier absent provoque une erreur.

`BadNewbieInjectionManager.SelectAutoloadFileName → SetSelectedAutoloadFile`.

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-examples"></a>
<a name="entry-api-uo-autoloadfile-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
string selected = UO.AutoloadFile();
UO.Print(string.IsNullOrEmpty(selected) ? "No available startup file is selected." : selected);
```

```csharp
string existing = UO.AutoloadFile();
if (!string.IsNullOrEmpty(existing))
{
    UO.AutoloadFile(existing);
    UO.Print("Selection saved without running: " + UO.AutoloadFile());
}
```

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-chat"></a>
<a name="entry-api-uo-autoloadfile-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoloadFile
,AutoloadFile "Autoload.csx"
```

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-related"></a>
<a name="entry-api-uo-autoloadfile-commandes-associées"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoloadFile](FR-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile)


<a name="entry-api-uo-backpack"></a>

[Українська](UO-Commands-03#entry-api-uo-backpack) · [Русский](RU-UO-Commands-03#entry-api-uo-backpack) · [English](EN-UO-Commands-02#entry-api-uo-backpack) · [Deutsch](DE-UO-Commands-02#entry-api-uo-backpack) · [Français](FR-UO-Commands-02#entry-api-uo-backpack) · [Italiano](IT-UO-Commands-02#entry-api-uo-backpack) · [Español](ES-UO-Commands-02#entry-api-uo-backpack) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-backpack) · [日本語](JA-UO-Commands-02#entry-api-uo-backpack) · [한국어](KO-UO-Commands-02#entry-api-uo-backpack)

<a name="entry-api-uo-backpack-uobackpack"></a>
## UO.Backpack

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-backpack-signatures-c"></a>
### Signatures C

```csharp
int UO.Backpack();
```

Renvoie le ID du sac à dos équipé du personnage actuel.

<a name="entry-api-uo-backpack-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-backpack-valeur-de-retour"></a>
### Valeur de retour

int - serial/ID, pas graphic/type, couche, nombre d'éléments ou bool. 0—il n'y a aucun objet actuel. Tous les bits 32 serial sont sauvegardés ; vérifiez != 0, pas == true ou > 0. Le résultat enregistré n'est pas lui-même mis à jour. Recherche un élément non supprimé sur le calque Backpack du lecteur actuel. Aucun joueur/détruit, aucun sac à dos ou sac retiré - 0. Renvoie le conteneur, pas le contenu ; ne crée pas de nouveau sac.

<a name="entry-api-uo-backpack-comportement"></a>
### Comportement

- Il n'y a pas de paramètres. Lit les données locales via Invoke sur le flux du jeu ; l'annulation du script interrompt l'attente de ce thread. N'envoie pas le colis, n'ouvre pas le conteneur/cible et ne transfère pas l'article.
- Le self/backpack intégré sans parenthèses est relu à moins qu'il ne soit remplacé par une variable de script. Les noms de chaînes sont traités par la commande de réception. Dans la destination de transport, "self" signifie le sac à dos et UO.Self() renvoie le serial du personnage. Pour le conteneur ID, utilisez explicitement UO.Backpack().
- World.Clear supprime le joueur ; les lectures ultérieures donnent 0. Entrer dans le monde ou changer de sac équipé peut changer ID. Les lectures individuelles ne sont pas atomiques. Un ID différent de zéro ne prouve pas la connexion, la résolution du serveur ou le chargement du contenu.

<a name="entry-api-uo-backpack-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-backpack-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Backpack();
UO.Print("Backpack: " + Convert.ToString(result));
```

<a name="entry-api-uo-backpack-1-lire-et-afficher-id---script-direct"></a>
#### 1. Lire et afficher ID - script direct

**Paramètres et déroulement de l’exécution :**

- id stocke le résultat d'un appel ; HEX formate serial pour le journal. L’exemple ne sélectionne ni n’utilise rien.

```csharp
var id = UO.Backpack();
UO.Print("ID: " + Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-backpack-2-détecter-le-changement-id---fonction-de-script"></a>
#### 2. Détecter le changement ID - Fonction de script

**Paramètres et déroulement de l’exécution :**

- avant/après sont lus à des intervalles de 250 ms. UO.Wait ajouté à titre d'exemple uniquement. L'égalité signifie un ID final identique ; des changements intermédiaires peuvent être manqués.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Backpack();
    await Delay(250);
    var after = UO.Backpack();
    if (Truth(before != after))
    {
        UO.Print("ID changed: " + Hex(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-backpack-3-fonction-complète-isownserial---classe-de-script"></a>
#### 3. Fonction complète IsOwnSerial - classe de script

**Paramètres et déroulement de l’exécution :**

- candidat - enregistré ID LastTarget. IsOwnSerial (candidat) prend un serial et renvoie bool : true pour le propre ID actuel non nul, sinon false. La définition de la fonction est donnée dans son intégralité ; la cible ne change pas.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var candidate = UO.LastTarget();
        if (Truth(Truth(IsOwnSerial(candidate)) == true))
        {
            UO.Print("Own object selected");
        }
        else
        {
            UO.Print("Different object or no own object");
        }

        return null;
    }

    dynamic IsOwnSerial(dynamic candidate)
    {
        var current = UO.Backpack();
        return Truth(current != 0) && Truth(current == candidate);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-backpack-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-backpack-uobackpack--uobackpack"></a>
#### `UO.Backpack()` — `UO.Backpack()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-A#helper-a66c65e9431dafe7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](FR-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "backpack": return new InjectionValue(bridge.Backpack);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-bandageself"></a>

[Українська](UO-Commands-03#entry-api-uo-bandageself) · [Русский](RU-UO-Commands-03#entry-api-uo-bandageself) · [English](EN-UO-Commands-02#entry-api-uo-bandageself) · [Deutsch](DE-UO-Commands-02#entry-api-uo-bandageself) · [Français](FR-UO-Commands-02#entry-api-uo-bandageself) · [Italiano](IT-UO-Commands-02#entry-api-uo-bandageself) · [Español](ES-UO-Commands-02#entry-api-uo-bandageself) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-bandageself) · [日本語](JA-UO-Commands-02#entry-api-uo-bandageself) · [한국어](KO-UO-Commands-02#entry-api-uo-bandageself)

<a name="entry-api-uo-bandageself-uobandageself"></a>
## UO.BandageSelf

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-bandageself-signatures-c"></a>
### Signatures C

```csharp
void UO.BandageSelf();
```

Place le personnage comme cible UO.Wait et utilise un bandage de type `0x0E21` sélectionné dans le sac à dos. L'opération est envoyée par le client et exécutée de manière asynchrone par le serveur.

<a name="entry-api-uo-bandageself-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-bandageself-valeur-de-retour"></a>
### Valeur de retour

`void`. La méthode ne renvoie pas l'état du traitement et n'attend pas la fin du bandage.

<a name="entry-api-uo-bandageself-comportement"></a>
### Comportement

- Le runtime définit la cible `Self`, puis recherche dans le sac à dos l'élément correspondant le plus proche de type `0x0E21` à n'importe quel hue et l'utilise. Si le pansement n'est pas trouvé, la recherche le signale dans le journal système ; le résultat de la recherche n'est pas renvoyé au script appelant. La possibilité et le résultat du traitement dépendent de l'état du serveur sur le personnage.

<a name="entry-api-uo-bandageself-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-bandageself-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.BandageSelf");
UO.BandageSelf();
```

<a name="entry-api-uo-bandageself-1-utilisez-le-bandage-trouvé-dans-le-sac-à-dos-sur-vous-même-une-fois---scénario-direct"></a>
#### 1. Utilisez le bandage trouvé dans le sac à dos sur vous-même une fois. - scénario direct

**Paramètres et déroulement de l’exécution :**

- Utilisez le bandage trouvé dans le sac à dos sur vous-même une fois.

```csharp
UO.BandageSelf();
```

<a name="entry-api-uo-bandageself-2-vérifiez-dabord-la-connexion-puis-envoyez-laction-lappel-nattend-pas-la-fin-du-traitement---fonction-de-script"></a>
#### 2. Vérifiez d’abord la connexion, puis envoyez l’action ; l'appel n'attend pas la fin du traitement. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Vérifiez d’abord la connexion, puis envoyez l’action ; l'appel n'attend pas la fin du traitement.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.BandageSelf();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-bandageself-3-la-procédure-rapporte-uniquement-lutilisation-du-bandage-et-ne-rend-pas-compte-du-succès-du-traitement---cours-de-script"></a>
#### 3. La procédure rapporte uniquement l’utilisation du bandage et ne rend pas compte du succès du traitement. - cours de script

**Paramètres et déroulement de l’exécution :**

- La procédure rapporte uniquement l’utilisation du bandage et ne rend pas compte du succès du traitement.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ApplyBandage();
        return null;
    }

    void ApplyBandage()
    {
        UO.BandageSelf();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-bandageself-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-bandageself-uobandageself--uobandageself"></a>
#### `UO.BandageSelf()` — `UO.BandageSelf()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.BandageSelf`](FR-Runtime-Helpers-2#helper-257a7a7130e3fa8e).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](FR-Runtime-Helpers-8#helper-8060738c230a8785): `FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"))`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetSelf`](FR-Runtime-Helpers-D#helper-d4c5fc651b84da08): `WaitTargetSelf()`.
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](FR-Runtime-Helpers-6#helper-61f77dc98822ac2d): `UseObject(foundBandages)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No bandages found.")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void BandageSelf()

        {

            var foundBandages = FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"));

            if (foundBandages != string.Empty)

            {

                WaitTargetSelf();

                UseObject(foundBandages);

            }

            else

                SystemMessage("No bandages found.");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-bookcleartext"></a>

[Українська](UO-Commands-03#entry-api-uo-bookcleartext) · [Русский](RU-UO-Commands-03#entry-api-uo-bookcleartext) · [English](EN-UO-Commands-02#entry-api-uo-bookcleartext) · [Deutsch](DE-UO-Commands-02#entry-api-uo-bookcleartext) · [Français](FR-UO-Commands-02#entry-api-uo-bookcleartext) · [Italiano](IT-UO-Commands-02#entry-api-uo-bookcleartext) · [Español](ES-UO-Commands-02#entry-api-uo-bookcleartext) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-bookcleartext) · [日本語](JA-UO-Commands-02#entry-api-uo-bookcleartext) · [한국어](KO-UO-Commands-02#entry-api-uo-bookcleartext)

<a name="entry-api-uo-bookcleartext-uobookcleartext"></a>
## UO.BookClearText

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-bookcleartext-signatures-c"></a>
### Signatures C

```csharp
void UO.BookClearText();
```

Supprime le texte de toutes les pages d'un livre modifiable ouvert, en préservant le titre et l'auteur.

<a name="entry-api-uo-bookcleartext-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-bookcleartext-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Il s'agit d'une demande d'écriture, pas de true/false ou d'une confirmation du serveur. Le serveur peut interdire l'édition.

<a name="entry-api-uo-bookcleartext-comportement"></a>
### Comportement

- Tout d’abord, ouvrez le livre souhaité à l’aide d’une action de jeu. Les commandes utilisent le dernier livre ouvert : le livre ID n'est pas accepté. Si vous possédez plusieurs livres, assurez-vous de sélectionner le bon. Get lit les pages déjà chargées et ne demande pas lui-même la page manquante.
- Dans le gestionnaire, le contenu du livre est stocké dans la session et est disponible sans graphique. La fermeture de la fenêtre de jeu enregistre le livre et le brouillon, la réouverture les restaure. La fermeture d'un classeur lui-même le supprime des classeurs ouverts ; la rupture de la connexion réinitialise les livres du serveur.
- Les modifications ne sont disponibles que pour le livre que vous modifiez. Une page invalide ou un texte trop long est rejeté. BookSetText vérifie toutes les pages avant la première soumission : une page tardive erronée ne provoque pas d'écriture partielle.
- BookClearText envoie du texte vide pour chaque page. Cela détruit le texte précédent du livre ; utiliser sur votre copie éditée. Le titre et l'auteur restent les mêmes.

<a name="entry-api-uo-bookcleartext-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-bookcleartext-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.BookClearText");
UO.BookClearText();
```

<a name="entry-api-uo-bookcleartext-1-application-directe---script-direct"></a>
#### 1. Application directe - script direct

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
UO.BookClearText();
```

<a name="entry-api-uo-bookcleartext-2-scénario-de-pratique---fonction-de-scénario"></a>
#### 2. Scénario de pratique - Fonction de scénario

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookClearText();
    UO.BookSetHeader("New expedition", "Alice");
    UO.BookSetPageText(1, "Bring bandages");
    return null;
}
```

<a name="entry-api-uo-bookcleartext-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ResetNotebook("Supply list", "Alice", "Bandages" + Chr(10) + "Food");
        return null;
    }

    void ResetNotebook(dynamic title, dynamic author, dynamic firstPage)
    {
        UO.BookClearText();
        UO.BookSetHeader(title, author);
        UO.BookSetPageText(1, firstPage);
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-bookcleartext-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-bookcleartext-uobookcleartext--uobookcleartext"></a>
#### `UO.BookClearText()` — `UO.BookClearText()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-E#helper-e3eab5e7c1bde597).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookClearText`](FR-Runtime-Helpers-4#helper-4db928076a593dac): `bridge.BookClearText()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "bookcleartext":

                    state.BookPages.Clear();

                    bridge.BookClearText();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-bookgetpagetext"></a>

[Українська](UO-Commands-03#entry-api-uo-bookgetpagetext) · [Русский](RU-UO-Commands-03#entry-api-uo-bookgetpagetext) · [English](EN-UO-Commands-02#entry-api-uo-bookgetpagetext) · [Deutsch](DE-UO-Commands-02#entry-api-uo-bookgetpagetext) · [Français](FR-UO-Commands-02#entry-api-uo-bookgetpagetext) · [Italiano](IT-UO-Commands-02#entry-api-uo-bookgetpagetext) · [Español](ES-UO-Commands-02#entry-api-uo-bookgetpagetext) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-bookgetpagetext) · [日本語](JA-UO-Commands-02#entry-api-uo-bookgetpagetext) · [한국어](KO-UO-Commands-02#entry-api-uo-bookgetpagetext)

<a name="entry-api-uo-bookgetpagetext-uobookgetpagetext"></a>
## UO.BookGetPageText

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-bookgetpagetext-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.BookGetPageText(object? page);
```

Lit le texte d'une page du dernier livre ouvert.

<a name="entry-api-uo-bookgetpagetext-paramètres"></a>
### Paramètres

- `page` — Numéro de page du livre 1, pas serial. La limite supérieure est le nombre de pages signalées par le serveur.

<a name="entry-api-uo-bookgetpagetext-valeur-de-retour"></a>
### Valeur de retour

string — lignes de page séparées par un caractère de nouvelle ligne, sans lignes vides à la fin. Une chaîne vide est également renvoyée si le classeur n'est pas ouvert, si la page n'a pas encore été reçue ou si le numéro est incorrect. Cela ne signifie pas que la page existe ou est accessible en écriture.

<a name="entry-api-uo-bookgetpagetext-comportement"></a>
### Comportement

- Tout d’abord, ouvrez le livre souhaité à l’aide d’une action de jeu. Les commandes utilisent le dernier livre ouvert : le livre ID n'est pas accepté. Si vous possédez plusieurs livres, assurez-vous de sélectionner le bon. Get lit les pages déjà chargées et ne demande pas lui-même la page manquante.
- Dans le gestionnaire, le contenu du livre est stocké dans la session et est disponible sans graphique. La fermeture de la fenêtre de jeu enregistre le livre et le brouillon, la réouverture les restaure. La fermeture d'un classeur lui-même le supprime des classeurs ouverts ; la rupture de la connexion réinitialise les livres du serveur.
- Les modifications ne sont disponibles que pour le livre que vous modifiez. Une page invalide ou un texte trop long est rejeté. BookSetText vérifie toutes les pages avant la première soumission : une page tardive erronée ne provoque pas d'écriture partielle.

<a name="entry-api-uo-bookgetpagetext-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-bookgetpagetext-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.BookGetPageText(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-bookgetpagetext-1-application-directe---script-direct"></a>
#### 1. Application directe - script direct

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-bookgetpagetext-2-scénario-de-pratique---fonction-de-scénario"></a>
#### 2. Scénario de pratique - Fonction de scénario

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var firstPage = UO.BookGetPageText(1);
    if (Truth(firstPage != ""))
    {
        UO.BookSetPageText(3, firstPage);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-bookgetpagetext-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ReplaceCampNote(2);
        return null;
    }

    void ReplaceCampNote(dynamic page)
    {
        var text = UO.BookGetPageText(page);
        if (Truth(text == "Camp A"))
        {
            UO.BookSetPageText(page, "Camp B");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-bookgetpagetext-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-bookgetpagetext-uobookgetpagetextpage--uobookgetpagetextany"></a>
#### `UO.BookGetPageText(page)` — `UO.BookGetPageText(Any)`

**Paramètres:** `page` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-4#helper-465000504b0a8abf).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookGetPageText`](FR-Runtime-Helpers-B#helper-b3e14f363e684ee9): `bridge.BookGetPageText(pageNumber)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "bookgetpagetext":

                {

                    int pageNumber = Math.Max(1, Arg(0));

                    string liveText = bridge.BookGetPageText(pageNumber);

                    if (!string.IsNullOrEmpty(liveText))

                        return new InjectionValue(liveText);

                    int page = pageNumber - 1;

                    return new InjectionValue(page < state.BookPages.Count ? state.BookPages[page] : string.Empty);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-booksetheader"></a>

[Українська](UO-Commands-03#entry-api-uo-booksetheader) · [Русский](RU-UO-Commands-03#entry-api-uo-booksetheader) · [English](EN-UO-Commands-02#entry-api-uo-booksetheader) · [Deutsch](DE-UO-Commands-02#entry-api-uo-booksetheader) · [Français](FR-UO-Commands-02#entry-api-uo-booksetheader) · [Italiano](IT-UO-Commands-02#entry-api-uo-booksetheader) · [Español](ES-UO-Commands-02#entry-api-uo-booksetheader) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-booksetheader) · [日本語](JA-UO-Commands-02#entry-api-uo-booksetheader) · [한국어](KO-UO-Commands-02#entry-api-uo-booksetheader)

<a name="entry-api-uo-booksetheader-uobooksetheader"></a>
## UO.BookSetHeader

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-booksetheader-signatures-c"></a>
### Signatures C

```csharp
void UO.BookSetHeader(object? title, object? author);
```

Spécifie le titre et l'auteur du livre modifiable ouvert.

<a name="entry-api-uo-booksetheader-paramètres"></a>
### Paramètres

- `title` — Titre ; L'éditeur graphique et la commande enregistrent les premiers caractères 47.
- `author` — Auteur ; Les premiers caractères 29 sont enregistrés.

<a name="entry-api-uo-booksetheader-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Il s'agit d'une demande d'écriture, pas de true/false ou d'une confirmation du serveur. Le serveur peut interdire l'édition.

<a name="entry-api-uo-booksetheader-comportement"></a>
### Comportement

- Tout d’abord, ouvrez le livre souhaité à l’aide d’une action de jeu. Les commandes utilisent le dernier livre ouvert : le livre ID n'est pas accepté. Si vous possédez plusieurs livres, assurez-vous de sélectionner le bon. Get lit les pages déjà chargées et ne demande pas lui-même la page manquante.
- Dans le gestionnaire, le contenu du livre est stocké dans la session et est disponible sans graphique. La fermeture de la fenêtre de jeu enregistre le livre et le brouillon, la réouverture les restaure. La fermeture d'un classeur lui-même le supprime des classeurs ouverts ; la rupture de la connexion réinitialise les livres du serveur.
- Les modifications ne sont disponibles que pour le livre que vous modifiez. Une page invalide ou un texte trop long est rejeté. BookSetText vérifie toutes les pages avant la première soumission : une page tardive erronée ne provoque pas d'écriture partielle.

<a name="entry-api-uo-booksetheader-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-booksetheader-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.BookSetHeader");
UO.BookSetHeader("Mining route", "Alice");
```

<a name="entry-api-uo-booksetheader-1-application-directe---script-direct"></a>
#### 1. Application directe - script direct

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
UO.BookSetHeader("Mining route", "Alice");
```

<a name="entry-api-uo-booksetheader-2-scénario-de-pratique---fonction-de-scénario"></a>
#### 2. Scénario de pratique - Fonction de scénario

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var route = "Northern mine";
    var author = "Alice";
    UO.BookSetHeader("Route: " + route, author);
    return null;
}
```

<a name="entry-api-uo-booksetheader-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.
- La fonction auxiliaire est donnée dans son intégralité. Son true signifie effectuer uniquement une vérification et un appel locaux ; il ne renvoie pas de confirmation de l'enregistrement par le serveur.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var requested = SetNotebookHeader("Supply list", "Alice");
        return null;
    }

    dynamic SetNotebookHeader(dynamic title, dynamic author)
    {
        if (Truth(Len(title) > 47) || Truth(Len(author) > 29))
        {
            return false;
        }

        UO.BookSetHeader(title, author);
        return true;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-booksetheader-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-booksetheader-uobooksetheadertitle-author--uobooksetheaderanyany"></a>
#### `UO.BookSetHeader(title, author)` — `UO.BookSetHeader(Any,Any)`

**Paramètres:** `title` (Any), `author` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-5#helper-579aec939d22a9b8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetHeader`](FR-Runtime-Helpers-4#helper-49eba810446d32e3): `bridge.BookSetHeader(state.BookTitle, state.BookAuthor)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "booksetheader":

                    state.BookTitle = Text(0);

                    state.BookAuthor = Text(1);

                    bridge.BookSetHeader(state.BookTitle, state.BookAuthor);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-booksetpagetext"></a>

[Українська](UO-Commands-03#entry-api-uo-booksetpagetext) · [Русский](RU-UO-Commands-03#entry-api-uo-booksetpagetext) · [English](EN-UO-Commands-02#entry-api-uo-booksetpagetext) · [Deutsch](DE-UO-Commands-02#entry-api-uo-booksetpagetext) · [Français](FR-UO-Commands-02#entry-api-uo-booksetpagetext) · [Italiano](IT-UO-Commands-02#entry-api-uo-booksetpagetext) · [Español](ES-UO-Commands-02#entry-api-uo-booksetpagetext) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-booksetpagetext) · [日本語](JA-UO-Commands-02#entry-api-uo-booksetpagetext) · [한국어](KO-UO-Commands-02#entry-api-uo-booksetpagetext)

<a name="entry-api-uo-booksetpagetext-uobooksetpagetext"></a>
## UO.BookSetPageText

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-booksetpagetext-signatures-c"></a>
### Signatures C

```csharp
void UO.BookSetPageText(object? page, object? text);
```

Remplace le texte d'une page d'un livre modifiable ouvert.

<a name="entry-api-uo-booksetpagetext-paramètres"></a>
### Paramètres

- `page` — Numéro de page du livre 1, pas serial. La limite supérieure est le nombre de pages signalées par le serveur.
- `text` — Texte. Les lignes sont séparées par Chr(10); Chr(13) est supprimé. Jusqu'à 10 lignes par page et 53 caractères par ligne. Le caractère nul est interdit.

<a name="entry-api-uo-booksetpagetext-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Il s'agit d'une demande d'écriture, pas de true/false ou d'une confirmation du serveur. Le serveur peut interdire l'édition.

<a name="entry-api-uo-booksetpagetext-comportement"></a>
### Comportement

- Tout d’abord, ouvrez le livre souhaité à l’aide d’une action de jeu. Les commandes utilisent le dernier livre ouvert : le livre ID n'est pas accepté. Si vous possédez plusieurs livres, assurez-vous de sélectionner le bon. Get lit les pages déjà chargées et ne demande pas lui-même la page manquante.
- Dans le gestionnaire, le contenu du livre est stocké dans la session et est disponible sans graphique. La fermeture de la fenêtre de jeu enregistre le livre et le brouillon, la réouverture les restaure. La fermeture d'un classeur lui-même le supprime des classeurs ouverts ; la rupture de la connexion réinitialise les livres du serveur.
- Les modifications ne sont disponibles que pour le livre que vous modifiez. Une page invalide ou un texte trop long est rejeté. BookSetText vérifie toutes les pages avant la première soumission : une page tardive erronée ne provoque pas d'écriture partielle.

<a name="entry-api-uo-booksetpagetext-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-booksetpagetext-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.BookSetPageText");
UO.BookSetPageText(2, "Camp A");
```

<a name="entry-api-uo-booksetpagetext-1-application-directe---script-direct"></a>
#### 1. Application directe - script direct

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
UO.BookSetPageText(2, "Camp A");
```

<a name="entry-api-uo-booksetpagetext-2-scénario-de-pratique---fonction-de-scénario"></a>
#### 2. Scénario de pratique - Fonction de scénario

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookSetPageText(1, "Supplies" + Chr(10) + "Bandages" + Chr(10) + "Food");
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="entry-api-uo-booksetpagetext-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.
- La fonction auxiliaire est donnée dans son intégralité. Son true signifie effectuer uniquement une vérification et un appel locaux ; il ne renvoie pas de confirmation de l'enregistrement par le serveur.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var requested = AppendNote(1, "Return before night");
        return null;
    }

    dynamic AppendNote(dynamic page, dynamic line)
    {
        if (Truth(Len(line) > 53))
        {
            return false;
        }

        var previous = UO.BookGetPageText(page);
        if (Truth(previous == ""))
        {
            UO.BookSetPageText(page, line);
            return true;
        }

        var lineCount = 1;
        for (int index = (int)(1); index <= Len(previous); index += (int)(1))
        {
            if (Truth(Mid(previous, index, 1) == Chr(10)))
            {
                lineCount = lineCount + 1;
            }
        }

        if (Truth(lineCount >= 10))
        {
            return false;
        }

        UO.BookSetPageText(page, previous + Chr(10) + line);
        return true;
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    string Mid(object? value, int start, int length = int.MaxValue)
    {
        string text = Convert.ToString(value) ?? "";
        int offset = Math.Clamp(start - 1, 0, text.Length);
        return text.Substring(offset, Math.Min(Math.Max(0, length), text.Length - offset));
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-booksetpagetext-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-booksetpagetext-uobooksetpagetextpage-text--uobooksetpagetextanyany"></a>
#### `UO.BookSetPageText(page, text)` — `UO.BookSetPageText(Any,Any)`

**Paramètres:** `page` (Any), `text` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-1#helper-1e19e43953f9ca87).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetPageText`](FR-Runtime-Helpers-7#helper-73460fb3f74c0e45): `bridge.BookSetPageText(page + 1, state.BookPages[page])`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "booksetpagetext":

                {

                    int page = Math.Max(0, Arg(0) - 1);

                    while (state.BookPages.Count <= page) state.BookPages.Add(string.Empty);

                    state.BookPages[page] = Text(1);

                    bridge.BookSetPageText(page + 1, state.BookPages[page]);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-booksettext"></a>

[Українська](UO-Commands-03#entry-api-uo-booksettext) · [Русский](RU-UO-Commands-03#entry-api-uo-booksettext) · [English](EN-UO-Commands-02#entry-api-uo-booksettext) · [Deutsch](DE-UO-Commands-02#entry-api-uo-booksettext) · [Français](FR-UO-Commands-02#entry-api-uo-booksettext) · [Italiano](IT-UO-Commands-02#entry-api-uo-booksettext) · [Español](ES-UO-Commands-02#entry-api-uo-booksettext) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-booksettext) · [日本語](JA-UO-Commands-03#entry-api-uo-booksettext) · [한국어](KO-UO-Commands-02#entry-api-uo-booksettext)

<a name="entry-api-uo-booksettext-uobooksettext"></a>
## UO.BookSetText

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-booksettext-signatures-c"></a>
### Signatures C

```csharp
void UO.BookSetText(object? text);
```

Écrit le texte de la première page d'un livre modifiable ouvert.

<a name="entry-api-uo-booksettext-paramètres"></a>
### Paramètres

- `text` — Texte. Les lignes sont séparées par Chr(10); Chr(13) est supprimé. Jusqu'à 10 lignes par page et 53 caractères par ligne. Le caractère nul est interdit.

<a name="entry-api-uo-booksettext-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Il s'agit d'une demande d'écriture, pas de true/false ou d'une confirmation du serveur. Le serveur peut interdire l'édition.

<a name="entry-api-uo-booksettext-comportement"></a>
### Comportement

- Tout d’abord, ouvrez le livre souhaité à l’aide d’une action de jeu. Les commandes utilisent le dernier livre ouvert : le livre ID n'est pas accepté. Si vous possédez plusieurs livres, assurez-vous de sélectionner le bon. Get lit les pages déjà chargées et ne demande pas lui-même la page manquante.
- Dans le gestionnaire, le contenu du livre est stocké dans la session et est disponible sans graphique. La fermeture de la fenêtre de jeu enregistre le livre et le brouillon, la réouverture les restaure. La fermeture d'un classeur lui-même le supprime des classeurs ouverts ; la rupture de la connexion réinitialise les livres du serveur.
- Les modifications ne sont disponibles que pour le livre que vous modifiez. Une page invalide ou un texte trop long est rejeté. BookSetText vérifie toutes les pages avant la première soumission : une page tardive erronée ne provoque pas d'écriture partielle.
- BookSetText : Chr(12) sépare explicitement les pages. Si Chr(12) n'est pas présent, toutes les lignes 10 forment une page. Les anciennes pages restantes ne sont pas effacées : pour les remplacer complètement, appelez d'abord BookClearText séparément. Le texte vide remplace uniquement la première page.

<a name="entry-api-uo-booksettext-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-booksettext-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.BookSetText");
UO.BookSetText("Camp A\nReturn home");
```

<a name="entry-api-uo-booksettext-1-application-directe---script-direct"></a>
#### 1. Application directe - script direct

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
UO.BookSetText("Mining route" + Chr(10) + "Start at camp");

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="entry-api-uo-booksettext-2-scénario-de-pratique---fonction-de-scénario"></a>
#### 2. Scénario de pratique - Fonction de scénario

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookSetText("Camp A" + Chr(12) + "Camp B" + Chr(12) + "Return home");
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="entry-api-uo-booksettext-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        WriteRoute("Northern mine", "Bring bandages");
        return null;
    }

    void WriteRoute(dynamic destination, dynamic supplies)
    {
        var firstPage = "Destination" + Chr(10) + destination;
        var secondPage = "Supplies" + Chr(10) + supplies;
        UO.BookSetText(firstPage + Chr(12) + secondPage);
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-booksettext-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-booksettext-uobooksettexttext--uobooksettextany"></a>
#### `UO.BookSetText(text)` — `UO.BookSetText(Any)`

**Paramètres:** `text` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-B#helper-b2e2c2aba8883238).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetText`](FR-Runtime-Helpers-0#helper-0c15188c1ae2b350): `bridge.BookSetText(bookText)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "booksettext":

                {

                    string bookText = Text(0) ?? string.Empty;

                    state.BookPages.Clear();

                    state.BookPages.AddRange(bookText.Split(new[] { '\f' }, StringSplitOptions.None));

                    bridge.BookSetText(bookText);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-bow"></a>

[Українська](UO-Commands-03#entry-api-uo-bow) · [Русский](RU-UO-Commands-03#entry-api-uo-bow) · [English](EN-UO-Commands-02#entry-api-uo-bow) · [Deutsch](DE-UO-Commands-02#entry-api-uo-bow) · [Français](FR-UO-Commands-02#entry-api-uo-bow) · [Italiano](IT-UO-Commands-02#entry-api-uo-bow) · [Español](ES-UO-Commands-02#entry-api-uo-bow) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-bow) · [日本語](JA-UO-Commands-03#entry-api-uo-bow) · [한국어](KO-UO-Commands-02#entry-api-uo-bow)

<a name="entry-api-uo-bow-uobow"></a>
## UO.Bow

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-bow-signatures-c"></a>
### Signatures C

```csharp
void UO.Bow();
```

Envoie l'action du personnage à l'arc via GameActions.EmoteAction.

<a name="entry-api-uo-bow-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-bow-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="entry-api-uo-bow-comportement"></a>
### Comportement

- C'est l'animation/action du personnage. La commande ne renvoie pas de confirmation du serveur et n'attend pas la fin de l'animation.

<a name="entry-api-uo-bow-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-bow-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Bow");
UO.Bow();
```

<a name="entry-api-uo-bow-1-arc---script-direct"></a>
#### 1. Arc - script direct

**Paramètres et déroulement de l’exécution :**

- Envoyez un arc.

```csharp
UO.Bow();
```

<a name="entry-api-uo-bow-2-inclinez-vous-lors-de-la-connexion---fonction-de-script"></a>
#### 2. Inclinez-vous lors de la connexion - fonction de script

**Paramètres et déroulement de l’exécution :**

- La vérification de la connexion précède l'envoi de l'action.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.Bow();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-bow-3-procédure-hello---classe-de-script"></a>
#### 3. Procédure Hello - Classe de script

**Paramètres et déroulement de l’exécution :**

- La procédure entièrement déclarée envoie la même action.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        Greet();
        return null;
    }

    void Greet()
    {
        UO.Bow();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-bow-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-bow-uobow--uobow"></a>
#### `UO.Bow()` — `UO.Bow()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-B#helper-b5c49ece93be294e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Bow`](FR-Runtime-Helpers-7#helper-7e1c42317e683b25): `bridge.Bow()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "bow": bridge.Bow(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-buy"></a>

<a name="entry-api-uo-buy-uo-buy"></a>
<a name="entry-api-uo-buy-uobuy"></a>
## UO.Buy

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-buy)

[Українська](UO-Topic-shops-vendors#uo-buy) · [English](EN-UO-Topic-shops-vendors#uo-buy) · [Русский](RU-UO-Topic-shops-vendors#uo-buy) · [Deutsch](DE-UO-Topic-shops-vendors#uo-buy) · [Français](FR-UO-Topic-shops-vendors#uo-buy) · [Italiano](IT-UO-Topic-shops-vendors#uo-buy) · [Español](ES-UO-Topic-shops-vendors#uo-buy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-buy) · [日本語](JA-UO-Topic-shops-vendors#uo-buy) · [한국어](KO-UO-Topic-shops-vendors#uo-buy)

<a name="entry-api-uo-buy-signatures-c"></a>
### Signatures C

```csharp
void UO.Buy(object? type);
void UO.Buy(object? type, object? color);
void UO.Buy(object? type, object? color, object? quantity);
void UO.Buy(object? type, object? color, object? quantity, object? maxPrice);
void UO.Buy(object? type, object? color, object? quantity, object? maxPrice, object? name);
```

<a name="entry-api-uo-buy-rôle"></a>
### Rôle

Crée, remplace ou supprime une règle dans la liste default de cette exécution. Une nouvelle règle est activée, mais une liste désactivée ne l’est pas automatiquement. Le profil graphique ne change pas.

<a name="entry-api-uo-buy-paramètres"></a>
### Paramètres

- `type` / `itemType` — Graphique/type exact de l’objet, 0…65535, pas son serial.
- `color` / `itemColor` — -1 ou 65535 accepte toute couleur ;0 signifie sans teinte. Utilisez 0…65534 pour une couleur précise.
- `quantity` — Limite positive d’unités par offre, plafonnée à 65535. Zéro ou un nombre négatif supprime la règle, contrairement à Amount=0 du DTO typé. Ce n’est pas un stock cible du sac.
- `maxPrice` / `price` — Prix unitaire maximal d’une offre du vendeur ; 0 signifie illimité. Inutilisé pour le butin.
- `name` — Fragment facultatif du nom, insensible à la casse ; vide accepte tout nom.

Valeur initiale: `color=-1`, `quantity=1`, `maxPrice=0`, `name=""`.

<a name="entry-api-uo-buy-valeur-renvoyée"></a>
### Valeur renvoyée

`void`. La lecture consulte seulement l’état. L’écriture règle les prochaines actions correspondantes et ne confirme aucun résultat du serveur.

<a name="entry-api-uo-buy-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

<a name="entry-api-uo-buy-comportement-réel"></a>
### Comportement réel

Le contrôleur traite une véritable offre du vendeur reçue du serveur, applique les limites de quantité/prix et envoie la demande d’achat/vente. La lecture n’ouvre aucun commerce. Le délai est planifié après la demande ; ce n’est pas Wait et une échéance existante ne change pas. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

L’automatisme du script fonctionne pendant son exécution ; la fin ou Stop retire son contrôleur. Dans cet exemple, 5000 est une attente en millisecondes pendant laquelle vous ouvrez manuellement l’offre du PNJ voulu. Configurer une règle n’ouvre pas le commerce et ne confirme aucune transaction.

Les règles de toutes les listes activées (`Enabled=true`) sont appliquées, quelle que soit la liste affichée par l’éditeur graphique. La liste `default` est conservée ; les références orphelines sont récupérées sous forme de listes désactivées.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-buy-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
UO.Buy(0x0E21);
UO.Wait(5000);
```

```csharp
UO.Buy(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
UO.Buy(0x0E21, -1, 0);
```

<a name="entry-api-uo-buy-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,Buy 0x0E21 -1 10 4 ""
```

[Achat et vente : propriétaires des règles et offres du marchand](FR-Shop-Lists)


