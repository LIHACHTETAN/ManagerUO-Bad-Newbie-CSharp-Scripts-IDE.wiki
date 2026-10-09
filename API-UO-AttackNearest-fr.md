# UO.AttackNearest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Sélectionne une cible de combat appropriée et la transmet au gestionnaire d'attaque. Les filtres limitent les caractères acceptables ; Le classMask personnalisé définit la priorité de l'équipement et de la classe, nearest — le choix au sein d'une classe.

## Syntaxe exacte

```text
UO.AttackNearest(notoriety:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any, aliveOnly:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any, aliveOnly:Any, visibleOnly:Any) -> Integer
```

## Paramètres

- `notoriety` — État de la relation entre les personnages reçu du serveur : 0 - inconnu, 1 - Innocent, 2 - Ally, 3 - Gray, 4 - Criminal, 5 - Enemy, 6 - Murderer, 7 - Invulnerable. Le nombre signifie un statut ; "5|6" ou un tableau de nombres – l'un des éléments ci-dessus. Ce n'est pas la couleur des vêtements ou de la classe. Un nombre négatif (généralement -1), 0xFFFF, "any", une chaîne vide ou un tableau vide désactive séparément ce filtre. Une chaîne invalide sans nombres valides ne trouve personne. L'ordre des statuts ne définit pas la priorité. Le filtre 5 sélectionne Enemy et ne sélectionne automatiquement aucun NPC/monstre ; les valeurs réelles dépendent du serveur.
- `distance` — Rayon horizontal en cellules incluses : 5 permet la distance 0..5. La distance est max(abs(dx),abs(dy)), donc la diagonale adjacente est également 1. Par défaut ou si le nombre est négatif, c'est UO.FindDistance() qui est utilisé plutôt qu'une recherche illimitée. 0 quitte la même cellule X/Y. Pas la longueur du parcours ; les obstacles et les sols ne sont pas vérifiés par ce paramètre.
- `body` — Corps du personnage Graphic/NPC, pas ID d'un personnage spécifique et non type d'armure portée. Un nombre, une chaîne hex, une chaîne "0x0190|0x0191" ou un tableau de nombres. 0x0190 (400) - homme humain ; 0x0191 (401) - femme humaine. Le masque unit les deux corps. La liste n'inclut pas automatiquement d'autres races, fantômes ou transformations ; [tableau des organismes standards](API-human). Un nombre négatif (-1 par défaut), 0xFFFF, "any", une chaîne vide ou un tableau vide séparément - n'importe quel corps. Un texte inconnu sans numéro valide produit un résultat vide.
- `maxZ` — Maximum abs (cible Z - Z de votre personnage) inclus, en unités du monde Z. Il ne s’agit pas du nombre d’étages ou de cellules X/Y. maxZ=4 avec le lecteur Z 10 permet aux cibles Z 6..14 ; Le 0 nécessite exactement la même hauteur. Par défaut/pour un nombre négatif, UO.FindVertical() est pris. Dans les escaliers, égal à Z, vous pouvez éliminer la cible souhaitée. Même une petite différence Z ne prouve pas l'accessibilité du sol.
- `nearest` — true/1 utilise par défaut le caractère correspondant le plus proche ; une distance égale est autorisée par le plus petit serial. false/0 enregistre le premier objet approprié dans l'ordre de la liste des clients, ne sélectionne pas le plus éloigné. Avec classMask, la priorité de classe s'applique en premier, puis la distance au sein de la classe.
- `color` — Hue de mobile lui-même : Integer ou chaîne numérique/hex. Nombre négatif (-1 par défaut) et 0xFFFF - n'importe quel hue ; 0 est précisément hue 0, et non n'importe quelle valeur. Pas la couleur de la bande notoriety ni la teinte du vêtement. Ce paramètre ne vérifie pas la couleur de l'article porté.
- `classMask` — Noms des règles prédéfinies par UO.SetClassMask dans le même script runtime. Par exemple, "DTMH|hunter|spare" - priorité de gauche à droite ; un tableau de chaînes est également autorisé. Tous les noms, la casse n'est pas important. Séparateurs de lignes : |, virgule ou ;. Tout nom inconnu/élément vide dans la liste désélectionne toute la sélection : résultat 0, pas d'attaque. Il ne s'agit pas d'un masque de bits numérique : 7 ne signifie pas trois classes. Un argument manquant, -1, "-1", "any", "all", ou une chaîne vide désactive séparément le filtre de classe. Mage/Tank/Archer ne sont pas intégrés : sans enregistrer de telles règles, il n'y aura pas de correspondance.
- `aliveOnly` — true/1 exclut mobiles avec IsDead != 0 ; false/0 n'ajoute pas cette condition par défaut. Ne pas comparer HP à zéro, ne pas rechercher d'objets cadavres et ne pas garantir que la cible restera en vie après avoir été invoquée.
- `visibleOnly` — true/1 nécessite IsVisible=1 selon l'état actuel de ClassicUO ; false/0 n'ajoute pas de condition par défaut. Il s'agit de la visibilité de l'objet chargé pour le client, et non d'une vérification du mur/de la ligne de vue. Pour le contrôle géométrique, il existe un UO.CheckLOS séparé avec des coordonnées ; le serveur peut toujours rejeter l'action.

## Retour

Integer - serial du mobile sélectionné, ou 0 lorsqu'il n'y a pas de cible appropriée ou que classMask n'est pas valide. Ce n'est pas le drapeau 1/0, ni le body/type, ni la distance ou la confirmation de la frappe. Découvrez enemy <> 0 ; enemy = true compare ID avec 1 et est incorrect ici. Si ID est différent de zéro, le gestionnaire ClassicUO peut toujours afficher la confirmation de l'attaque Innocent ; le serveur peut rejeter l'action.

## Comportement

- Recherche locale : uniquement les mobiles déjà téléchargés. Ignore est pris en compte ; self est exclu, à l'exception du includeSelf=true explicite dans les commandes qui le prennent en charge. Les conteneurs et les articles ne sont pas mobiles.
- Les conditions s'appliquent ensemble (AND). Les alternatives valides dans body/notoriety sont combinées via OR. La recherche ne modifie pas FindItem, FindCount et GetFoundItems.
- Dans body/notoriety, le masque avec les nombres valides utilise exactement ceux-ci : "any|5" le limite toujours à la valeur 5. Les éléments vides/invalides à côté des nombres valides sont ignorés. Sans limitation, transférez -1 séparément. Ne transférez pas cette règle à classMask : un nom de classe inconnu rejette la liste entière.
- Les équipes n'ouvrent pas de zone du monde, ne courent pas vers le but et ne vérifient pas la praticabilité du parcours. Entre la sélection et le traitement par le serveur, l'état du monde peut changer.
- La transmission des true et 1 est également équivalente pour les drapeaux, false et 0. D'autres nombres non nuls sont également convertis en true, mais 8/9 ne sont pas des modes distincts ; utilisez du true/false transparent.
- Le nom est une étiquette personnalisée, pas un métier de serveur. Vous pouvez appeler la règle DTMH, my_group ou tout autre mot. Le moteur ne détermine pas les compétences/classes sur le serveur par nom de personnage.
- Dans required, un type ou un tableau plat signifie au moins un élément de la liste. Un tableau de groupes signifie : vous avez besoin d’au moins un élément de CHAQUE groupe. Par exemple, [cuir, douelles] nécessite du cuir ET un bâton. Il s’agit d’un ensemble d’alternatives et non d’une obligation de porter toute la garde-robe répertoriée.
- Tout objet équipé de forbidden exclut le personnage de cette règle, même avec required terminé. Le cuir et le chain interdit ne satisfont pas à la règle du cuir. D'autres règles continuent d'être testées.
- Seuls les articles chargés portés sur les couches 1..24 sont pris en compte à l'exception du sac à dos 21. Le contenu du sac à dos/coffre, de la monture 25, du magasin 26..28 et de la banque 29 ne sont pas considérés comme des vêtements. Compare graphic/type ; Les éléments serial, nom et hue ne sont pas utilisés ici.
- La liste ne correspond pas sans l’équipement approprié chargé. L'absence d'un élément interdit dans les données locales ne prouve pas son absence sur le serveur si le serveur n'a pas encore envoyé le matériel. Le client ne devine pas les données cachées.
- Les règles appartiennent à un script runtime, y compris ses fonctions et Include ; ne sont pas transférés vers d'autres lancements indépendants et ne sont pas enregistrés dans le profil. Au redémarrage, définissez-les à nouveau, par exemple par la procédure générale de configuration. Un SetClassMask répété remplace la règle par le même nom, seulement après que les nouvelles données ont été entièrement vérifiées.
- Les tableaux sont copiés lors de l'enregistrement. Changer le tableau d'origine ne change pas la règle : répétez SetClassMask. Plusieurs règles de correspondance sont résolues par l'ordre des noms dans classMask. Il n’existe pas de tables standard pour les vêtements des serveurs.
- Les arguments de position 1..9 sont pris en charge. Vous pouvez sauter la queue ; pour spécifier classMask, vous devez transmettre les six premiers arguments. Utilisez nommé VAR pour voir la signification de chaque position.
- Une cible est sélectionnée et l'attaque est envoyée une fois. Il ne s’agit pas d’un cycle de combat automatique. Sans classMask, le filtrage des équipements et la lecture des articles ne sont pas effectués.
- D'abord les filtres généraux, puis la priorité de gauche à droite, puis nearest. nearest=false conserve toujours la priorité de classe, mais dans la première classe correspondante, il sélectionne le premier mobile dans la liste du client.
- L'ancienne tentative de recherche d'une sous-chaîne dans un nom/titre a été remplacée par des règles d'équipement. Déplacez ces scripts vers SetClassMask explicite ; Le nom du personnage ne l'identifie plus comme une classe spécifique.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. CompactAttackNearest

Analyse neuf valeurs de position et leurs valeurs par défaut.

Ne crée pas son propre cycle de combat.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactAttackNearest`.

#### 2. TryResolveClassRules

Résout tous les noms dans l’instantané des règles une fois. Un nom inconnu rejette la liste entière.

Pas de remplacement par un filtre vide ou une recherche par nom mobile.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `TryResolveClassRules`.

#### 3. FilterMobiles

Exclut self/Ignore ; vérifie distance, notoriety, body, maxZ, color, aliveOnly, visibleOnly.

Les filtres sont appliqués selon la priorité de la classe.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

#### 4. GetWornTypes

Sur un flux de jeu, en un seul appel, supprime graphic des objets portés.

Passe en revue l'équipement d'un mobile, pas tous les articles du monde ; ne demande rien au serveur.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetWornTypes`.

#### 5. SelectClassCandidate

On passe par les candidats : le numéro de classe inférieur, puis la distance et serial.

Il n'est pas nécessaire de trier complètement la liste. Lorsque nearest=false, le premier de la classe est enregistré.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `SelectClassCandidate`.

#### 6. Attack

Appelle GameActions.Attack, y compris la confirmation de routine d'une attaque potentiellement criminelle.

Le ID renvoyé signifie une sélection de cible, pas une frappe réussie.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Attack`.

Le coût dépend du nombre de candidats chargés, de leurs biens et du règlement. Il n'y a pas de nouveaux threads, d'attente ou d'interrogation réseau pour l'équipement.


## Exemples

### Enemy le plus proche dans cinq cellules : forme courte

```vb
SUB Main()
    # 5 = Enemy par notoriety ; deuxième 5 = rayon, ce sont des paramètres différents.
    VAR enemy = UO.AttackNearest(5, 5)
    IF enemy = 0 THEN
        # Dans ce cas-ci, il n’y a pas eu d’attaque.
        RETURN
    END IF
    # On se souvient du ID de la cible déjà sélectionnée pour les prochaines actions du script.
    UO.AddObject("combat_target", enemy)
END SUB
```

**Explication des paramètres et du déroulement:**

- body=-1, maxZ=FindVertical(), nearest=true, color=-1, classMask désactivé, aliveOnly=false, visibleOnly=false. Pour être sûr d’exclure les personnes décédées, utilisez le formulaire complet ci-dessous.

### Corps donnés uniquement et même hauteur : tous les drapeaux sans classes

```vb
SUB Main()
    # Chaque variable correspond à une position d'appel ci-dessous.
    VAR status = "5|6"          # Enemy ou Murderer, pas l'article 5th/6th.
    VAR radius = 8              # Cellules Radius 8, pas de délai.
    VAR bodies = "0x0190|0x0191" # Seulement ces deux body ; pas un type d'armure.
    VAR heightTolerance = 0     # Le Z de la cible doit correspondre au Z du joueur.
    VAR chooseNearest = true    # Filtré le plus proche.
    VAR bodyHue = -1            # Les corps Hue ne sont pas limités ; 0 signifierait hue 0.
    VAR equipmentClasses = -1   # Pas de filtre de priorité vêtements/classe.
    VAR requireAlive = true
    VAR requireVisible = true
    VAR enemy = UO.AttackNearest(status, radius, bodies, heightTolerance, chooseNearest, bodyHue, equipmentClasses, requireAlive, requireVisible)
    IF enemy <> 0 THEN
        UO.AddObject("enemy_same_height", enemy)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- maxZ=0 est utile pour les comparaisons strictes de hauteur, mais peut couper la cible sur une marche. visibleOnly ne vérifie pas le mur. Les neuf arguments sont signés ; renvoie ID, pas true.

### Vos noms, vos affaires et ordre d'attaque

```vb
FUNCTION Gear(ParamArray values())
    # Renvoie un tableau de valeurs passées, sans recherche dans le jeu.
    RETURN values
END FUNCTION

SUB Main()
    # Environ graphic/type. Vérifiez vos articles en utilisant Info/GetType.
    # La liste contient uniquement les types que vous autorisez, ce ne sont pas des éléments serial.
    VAR leather = Gear(0x13C4, 0x13C7)
    VAR staves = Gear(0x0DF0, 0x0E81)
    VAR chain = Gear(0x13BF, 0x13C0)
    VAR plate = Gear(0x1415, 0x1411)
    VAR bows = Gear(0x13B2, 0x0F50)
    # DTMH : un article de leather ET un de staves ; chain est interdit.
    UO.SetClassMask("DTMH", Gear(leather, staves), chain)
    # chasseur : un article de bows ; Nous ne limitons pas d’autres choses.
    UO.SetClassMask("охотник", bows)
    # lourd : au moins une chose en plaque répertoriée.
    UO.SetClassMask("тяжёлый", plate)

    VAR notoriety = "5|6"     # Enemy OU Murderer.
    VAR distance = 12         # Jusqu'à cellules 12 X/Y incluses.
    VAR body = -1             # N’importe quel corps, pas seulement human.
    VAR maxZ = 8              # La différence de hauteur n'est pas supérieure à celle des unités 8 Z.
    VAR nearest = true        # Première classe disponible INSIDE la plus proche.
    VAR color = -1            # Les corps hue et les vêtements hue ne sont pas filtrés.
    VAR classMask = "DTMH|тяжёлый|охотник"
    VAR aliveOnly = true      # Nous avons éliminé les mobiles morts.
    VAR visibleOnly = true    # Visible pour le client ; ce n'est pas CheckLOS.
    VAR enemy = UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly)
    IF enemy = 0 THEN
        UO.Print("No matching enemy; no attack sent")
        RETURN
    END IF
    # AttackNearest a déjà envoyé la cible au gestionnaire d'attaque ; le deuxième Attack n’est pas nécessaire.
    UO.AddObject("selected_enemy", enemy)
END SUB
```

**Explication des paramètres et du déroulement:**

- DTMH est sélectionné en premier ; seulement s'il n'y a pas de DTMH approprié - lourd, alors chasseur. DTMH sur les cellules 10 a la priorité sur lourd sur les cellules 2. Pour inverser l'ordre, modifiez la ligne classMask. Parmi les deux DTMH, le plus proche est sélectionné.
- Gear est une fonction utilisateur complètement réduite BASIC, et non une commande distincte UO. Les deux tableaux de Gear (leather, staves) forment deux groupes obligatoires. L'ajout du type à leather élargit les alternatives ; ne nécessite pas le port de deux articles en cuir.

### nearest=false : premier dans la liste, pas le plus éloigné

```vb
SUB Main()
    # Il n'est pas nécessaire de commander à distance ; nous exigeons Enemy, vivant et visible.
    VAR sortByDistance = false
    VAR target = UO.AttackNearest(5, 10, -1, 4, sortByDistance, -1, -1, true, true)
    IF target = 0 THEN
        RETURN
    END IF
    UO.AddObject("current_enemy", target)
END SUB
```

**Explication des paramètres et du déroulement:**

- 10 - rayon, 4 - différence admissible Z, les deux -1 après le drapeau désactivent color et classMask. L'ordre de la liste des clients n'est pas garanti entre les mises à jour mondiales. Pour une proximité prévisible, utilisez true.

### Réorganiser les groupes personnalisés

```vb
FUNCTION Gear(ParamArray values())
    # Renvoie un tableau de valeurs passées, sans recherche dans le jeu.
    RETURN values
END FUNCTION

SUB Main()
    # Environ graphic/type. Vérifiez vos articles en utilisant Info/GetType.
    # La liste contient uniquement les types que vous autorisez, ce ne sont pas des éléments serial.
    VAR leather = Gear(0x13C4, 0x13C7)
    VAR staves = Gear(0x0DF0, 0x0E81)
    VAR chain = Gear(0x13BF, 0x13C0)
    VAR plate = Gear(0x1415, 0x1411)
    VAR bows = Gear(0x13B2, 0x0F50)
    # DTMH : un article de leather ET un de staves ; chain est interdit.
    UO.SetClassMask("DTMH", Gear(leather, staves), chain)
    # chasseur : un article de bows ; Nous ne limitons pas d’autres choses.
    UO.SetClassMask("охотник", bows)
    # lourd : au moins une chose en plaque répertoriée.
    UO.SetClassMask("тяжёлый", plate)

    # Mêmes vêtements, mais maintenant le chasseur est plus important que DTMH.
    VAR priority = "охотник|DTMH|тяжёлый"
    VAR enemy = UO.AttackNearest(5, 12, -1, 8, true, -1, priority, true, true)
    IF enemy <> 0 THEN
        UO.AddObject("priority_enemy", enemy)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Seul l'ordre des étiquettes change : aucun nouveau tableau de vêtements ou nom ne doit être ajouté au client. Pour interdire à fallback d'être lourd, supprimez-le de priority.

---

[ru](API-UO-AttackNearest) · [en](API-UO-AttackNearest-en) · [uk](API-UO-AttackNearest-uk) · [de](API-UO-AttackNearest-de) · [fr](API-UO-AttackNearest-fr) · [it](API-UO-AttackNearest-it) · [es](API-UO-AttackNearest-es) · [zh-tw](API-UO-AttackNearest-zh-tw) · [ja](API-UO-AttackNearest-ja) · [ko](API-UO-AttackNearest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
