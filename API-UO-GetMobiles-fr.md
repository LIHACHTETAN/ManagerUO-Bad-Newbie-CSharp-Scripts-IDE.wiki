# UO.GetMobiles

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Obtient le tableau ID des caractères chargés correspondants/NPC. Il est nécessaire lorsque le script doit vérifier plusieurs cibles, sélectionner la sienne, calculer l'environnement ou ajouter sa propre condition avant une action.

## Syntaxe exacte

```text
UO.GetMobiles() -> Any
UO.GetMobiles(distance:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any, aliveOnly:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any) -> Any
```

## Paramètres

- `distance` — Rayon horizontal en cellules incluses : 5 permet la distance 0..5. La distance est max(abs(dx),abs(dy)), donc la diagonale adjacente est également 1. Par défaut ou si le nombre est négatif, c'est UO.FindDistance() qui est utilisé plutôt qu'une recherche illimitée. 0 quitte la même cellule X/Y. Pas la longueur du parcours ; les obstacles et les sols ne sont pas vérifiés par ce paramètre.
- `notoriety` — État de la relation entre les personnages reçu du serveur : 0 - inconnu, 1 - Innocent, 2 - Ally, 3 - Gray, 4 - Criminal, 5 - Enemy, 6 - Murderer, 7 - Invulnerable. Le nombre signifie un statut ; "5|6" ou un tableau de nombres – l'un des éléments ci-dessus. Ce n'est pas la couleur des vêtements ou de la classe. Un nombre négatif (généralement -1), 0xFFFF, "any", une chaîne vide ou un tableau vide désactive séparément ce filtre. Une chaîne invalide sans nombres valides ne trouve personne. L'ordre des statuts ne définit pas la priorité. Le filtre 5 sélectionne Enemy et ne sélectionne automatiquement aucun NPC/monstre ; les valeurs réelles dépendent du serveur.
- `body` — Corps du personnage Graphic/NPC, pas ID d'un personnage spécifique et non type d'armure portée. Un nombre, une chaîne hex, une chaîne "0x0190|0x0191" ou un tableau de nombres. 0x0190 (400) - homme humain ; 0x0191 (401) - femme humaine. Le masque unit les deux corps. La liste n'inclut pas automatiquement d'autres races, fantômes ou transformations ; [tableau des organismes standards](API-human). Un nombre négatif (-1 par défaut), 0xFFFF, "any", une chaîne vide ou un tableau vide séparément - n'importe quel corps. Un texte inconnu sans numéro valide produit un résultat vide.
- `maxZ` — Maximum abs (cible Z - Z de votre personnage) inclus, en unités du monde Z. Il ne s’agit pas du nombre d’étages ou de cellules X/Y. maxZ=4 avec le lecteur Z 10 permet aux cibles Z 6..14 ; Le 0 nécessite exactement la même hauteur. Par défaut/pour un nombre négatif, UO.FindVertical() est pris. Dans les escaliers, égal à Z, vous pouvez éliminer la cible souhaitée. Même une petite différence Z ne prouve pas l'accessibilité du sol.
- `nearest` — true/1 trie le tableau du plus proche au plus éloigné, puis par serial s'il est égal. false/0 conserve l'ordre du client par défaut. Il ne s'agit pas d'un rayon supplémentaire ou d'une sélection d'un objet.
- `includeSelf` — true/1 vous permet d'activer self si tous les autres filtres et Ignore le permettent. false/0 exclut self par défaut. L'inclusion ne garantit pas la présence de self en conséquence.
- `aliveOnly` — true/1 exclut mobiles avec IsDead != 0 ; false/0 n'ajoute pas cette condition par défaut. Ne pas comparer HP à zéro, ne pas rechercher d'objets cadavres et ne pas garantir que la cible restera en vie après avoir été invoquée.
- `visibleOnly` — true/1 nécessite IsVisible=1 selon l'état actuel de ClassicUO ; false/0 n'ajoute pas de condition par défaut. Il s'agit de la visibilité de l'objet chargé pour le client, et non d'une vérification du mur/de la ligne de vue. Pour le contrôle géométrique, il existe un UO.CheckLOS séparé avec des coordonnées ; le serveur peut toujours rejeter l'action.

## Retour

Array<Integer> - serial mobiles. Un tableau vide signifie qu’il n’y a aucune correspondance ; vérifiez GetArrayLength avant targets[0]. Pas body/type, pas total HP, pas 1/0. Le formulaire sans arguments s'applique toujours à FindDistance/FindVertical/Ignore et exclut self.

## Comportement

- Recherche locale : uniquement les mobiles déjà téléchargés. Ignore est pris en compte ; self est exclu, à l'exception du includeSelf=true explicite dans les commandes qui le prennent en charge. Les conteneurs et les articles ne sont pas mobiles.
- Les conditions s'appliquent ensemble (AND). Les alternatives valides dans body/notoriety sont combinées via OR. La recherche ne modifie pas FindItem, FindCount et GetFoundItems.
- Dans body/notoriety, le masque avec les nombres valides utilise exactement ceux-ci : "any|5" le limite toujours à la valeur 5. Les éléments vides/invalides à côté des nombres valides sont ignorés. Sans limitation, transférez -1 séparément. Ne transférez pas cette règle à classMask : un nom de classe inconnu rejette la liste entière.
- Les équipes n'ouvrent pas de zone du monde, ne courent pas vers le but et ne vérifient pas la praticabilité du parcours. Entre la sélection et le traitement par le serveur, l'état du monde peut changer.
- La transmission des true et 1 est également équivalente pour les drapeaux, false et 0. D'autres nombres non nuls sont également convertis en true, mais 8/9 ne sont pas des modes distincts ; utilisez du true/false transparent.
- Les arguments de position 0..8 sont pris en charge. classMask et color ne sont pas dans cette commande ; ne reprenez pas ici l’ordre des arguments AttackNearest.
- Tableau - instantané ID. La cible peut disparaître plus tard ; revérifiez Exists s'il y a eu une attente entre la recherche et l'action. Rien n’attaque tout seul.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. CompactGetMobiles

Analyse les arguments 0..8 ; nearest est par défaut false.

Passe les filtres sans paramètres classMask et color.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactGetMobiles`.

#### 2. FilterMobiles

Parcourt le mobiles chargé et applique les conditions.

Ne construit pas d'itinéraire et n'envoie pas d'attaque.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

#### 3. CompactGetMobiles

Lorsque nearest=true trie par distance et serial, crée alors un tableau de valeurs Integer.

Une recherche vide renvoie un tableau de longueur 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactGetMobiles`.

Il s'agit d'une liste locale d'objets, et non d'une requête côté serveur pour l'ensemble de la population de la carte.


## Exemples

### Sélectionnez l'allié le plus proche et activez le suivi

```vb
SUB Main()
    VAR radius = 12
    VAR allyStatus = 2    # Ally; attribué par le serveur.
    VAR anyBody = -1
    VAR maxHeight = 8
    VAR nearestFirst = true
    VAR includeMe = false
    VAR livingOnly = true
    VAR visibleOnly = true
    VAR allies = UO.GetMobiles(radius, allyStatus, anyBody, maxHeight, nearestFirst, includeMe, livingOnly, visibleOnly)
    IF GetArrayLength(allies) = 0 THEN
        RETURN
    END IF
    UO.AddObject("leader", allies[0])
    # La distance Follow=2 est un paramètre distinct de la recherche radius=12.
    UO.Follow(allies[0], 2, false)
END SUB
```

**Explication des paramètres et du déroulement:**

- nearestFirst=true fait de allies[0] l'allié le plus proche. Follow inclut la marche en arrière-plan ; UO.Follow(0) s'arrête. Le nom/la classe de l'allié n'est pas déterminé par cette commande.

### Comptez les cibles dangereuses et choisissez une action en fonction de leur nombre

```vb
SUB Main()
    # Statuts 5/6, rayon 5, tout corps, différence de Z à 4, sans tri/self.
    VAR enemies = UO.GetMobiles(5, "5|6", -1, 4, false, false, true, true)
    VAR count = GetArrayLength(enemies)
    IF count = 1 THEN
        UO.Attack(enemies[0])
    ELSEIF count > 1 THEN
        # Avec plusieurs cibles, ce scénario ne déclenche pas d'attaque.
        UO.Alarm()
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Ici nearest=false convient : le compteur est important. GetArrayLength est le nombre de mobiles, pas le nombre d'éléments dans la pile. Alarm imprime une notification dans le journal.

### Liste sur la même cellule et hauteur, y compris elle-même

```vb
SUB Main()
    # Nous limitons à la fois X/Y et Z, après quoi nous comptons les caractères restants.
    VAR sameCell = UO.GetMobiles(0, -1, "0x0190|0x0191", 0, false, true, true, false)
    VAR i = 0
    VAR others = 0
    WHILE i < GetArrayLength(sameCell)
        IF sameCell[i] <> UO.GetSerial("self") THEN
            others += 1
        END IF
        i += 1
    WEND
    IF others > 0 THEN
        UO.Alarm()
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- distance=0 - identique X/Y, maxZ=0 - identique Z. body est limité à deux graphic. includeSelf=true autorise self, mais il doit toujours s'adapter aux body et aliveOnly. L'exemple rapporte d'autres caractères sur le même carré.

---

[ru](API-UO-GetMobiles) · [en](API-UO-GetMobiles-en) · [uk](API-UO-GetMobiles-uk) · [de](API-UO-GetMobiles-de) · [fr](API-UO-GetMobiles-fr) · [it](API-UO-GetMobiles-it) · [es](API-UO-GetMobiles-es) · [zh-tw](API-UO-GetMobiles-zh-tw) · [ja](API-UO-GetMobiles-ja) · [ko](API-UO-GetMobiles-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
