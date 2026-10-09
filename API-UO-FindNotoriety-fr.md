# UO.FindNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Recherche un autre mobile, un body/type et le notoriety autorisé. Convient lorsque vous avez besoin d’un certain type de personnage avec la bonne attitude ; les formes avancées vous permettent de limiter le rayon, la hauteur et le hue. Il ne s'agit que d'une sélection d'objet, pas d'une attaque.

## Syntaxe exacte

```text
UO.FindNotoriety(type:Any, notoriety:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any, color:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any, color:Any, container:Any) -> Any
```

## Paramètres

- `type` — Un corps numérique Chaîne graphic ou hex ; pas serial, pas type de l'article porté et pas un tableau. 0x0190 (400) - homme humain, 0x0191 (401) - femme humaine ; Ce sont différents filtres de précision. Deux body nécessitent des appels séparés ou des GetMobiles avec un masque. -1 ou 0xFFFF - n'importe quel corps.
- `notoriety` — État de la relation entre les personnages reçu du serveur : 0 - inconnu, 1 - Innocent, 2 - Ally, 3 - Gray, 4 - Criminal, 5 - Enemy, 6 - Murderer, 7 - Invulnerable. Le nombre signifie un statut ; "5|6" ou un tableau de nombres – l'un des éléments ci-dessus. Ce n'est pas la couleur des vêtements ou de la classe. Un nombre négatif (généralement -1), 0xFFFF, "any", une chaîne vide ou un tableau vide désactive séparément ce filtre. Une chaîne invalide sans nombres valides ne trouve personne. L'ordre des statuts ne définit pas la priorité. Le filtre 5 sélectionne Enemy et ne sélectionne automatiquement aucun NPC/monstre ; les valeurs réelles dépendent du serveur. Plusieurs valeurs sont combinées sous forme de OR : le nombre 5, la chaîne "5|6" ou un tableau plat de nombres/chaînes numériques. Vous pouvez mélanger des tableaux plats et des arguments individuels. L'ordre des valeurs ne donne pas de priorité. Les jetons non numériques sont exclus ; un masque complètement erroné ne trouve rien. Les tableaux imbriqués ne sont pas des nombres et sont ignorés en tant qu'éléments non valides ; les masques multidimensionnels ne sont pas pris en charge. Caractéristique de la forme numérique à deux arguments : seul un code négatif désactive le filtre, le numérique 0xFFFF est considéré comme un code littéral et ne trouve généralement personne.
- `distance` — Rayon horizontal en cellules incluses : 5 permet la distance 0..5. La distance est max(abs(dx),abs(dy)), donc la diagonale adjacente est également 1. Par défaut ou si le nombre est négatif, c'est UO.FindDistance() qui est utilisé plutôt qu'une recherche illimitée. 0 quitte la même cellule X/Y. Pas la longueur du parcours ; les obstacles et les sols ne sont pas vérifiés par ce paramètre.
- `nearest` — FALSE/0 par défaut : première correspondance dans l'ordre mondial, aucune garantie du ID le plus proche ou le plus petit. TRUE/1 : serial le plus proche, s'il est égal, plus petit.
- `maxZ` — Maximum abs (cible Z - Z de votre personnage) inclus, en unités du monde Z. Il ne s’agit pas du nombre d’étages ou de cellules X/Y. maxZ=4 avec le lecteur Z 10 permet aux cibles Z 6..14 ; Le 0 nécessite exactement la même hauteur. Par défaut/pour un nombre négatif, UO.FindVertical() est pris. Dans les escaliers, égal à Z, vous pouvez éliminer la cible souhaitée. Même une petite différence Z ne prouve pas l'accessibilité du sol.
- `color` — Hue de mobile lui-même : Integer ou chaîne numérique/hex. Nombre négatif (-1 par défaut) et 0xFFFF - n'importe quel hue ; 0 est précisément hue 0, et non n'importe quelle valeur. Pas la couleur de la bande notoriety ni la teinte du vêtement. Ce paramètre ne vérifie pas la couleur de l'article porté.
- `container` — Absent par défaut : monde. Lorsqu'ils sont spécifiés, ground/"ground"/UO.Ground(), les nombres 0/1, ainsi que -1/"my" sont acceptables comme désignations de monde compatibles dans cette commande particulière. Un conteneur serial explicite ou "backpack" renvoie 0 : il n'y a pas de mobiles à l'intérieur du conteneur. N'ajoute pas de recherche d'objets.

## Retour

Integer - serial du mobile ou 0 sélectionné, s'il n'y en a pas. Il s'agit de ID, et non de graphic/type, du nombre d'objets trouvés ou de TRUE/FALSE : utilisez IF found <> 0 THEN, et non found = TRUE. Une fois trouvé, ID peut être transmis à UO.AddObject, UO.Attack ou UO.Follow, mais chaque action de jeu est appelée séparément.

## Comportement

- La recherche lit uniquement mobiles déjà téléchargé par le client ; les enregistrements détruits et Ignore sont exclus. L'appel lui-même n'ouvre pas target, n'attaque pas, ne va pas vers la cible et ne demande pas d'objets distants au serveur.
- La distance est géométrique max(abs(dx),abs(dy)), et non la longueur de l'itinéraire. La proximité ne garantit pas l'absence de mur ni l'accessibilité d'un autre étage. La condition peut changer au retour.
- La vie, la furtivité et la ligne de vue ne sont pas automatiquement vérifiées. S'ils sont importants, utilisez GetMobiles avec aliveOnly/visibleOnly ou vos propres chèques. Le statut Enemy d'un serveur ne rend aucun NPC éligible.
- Des arguments 2 aux arguments 7. Pour transférer maxZ, vous devez spécifier les précédents distance et nearest. Pour plusieurs notoriety dans cette commande, utilisez un seul masque "5|6" ou un tableau plat dans le deuxième argument ; le troisième argument est distance, pas le deuxième statut.
- Une différence de forme importante : deux arguments NUMÉRIQUES notoriety appellent bridge.FindNotoriety, réinitialisent l'ancien FindItem/FindCount/GetFoundItems et enregistrent toutes les correspondances. Deux arguments STRING/ARAY, ainsi que tous les formulaires avec des arguments 3..7, renvoient uniquement ID, en conservant les champs Find* précédents. Ne lisez pas FindCount comme résultat d’une requête étendue.
- Tous les formulaires excluent self et Ignore, utilisez la limite Z ; filtres live/visibles et aucune ligne de vue. Aucune correspondance ne renvoie 0. type/distance/maxZ/color illisible provoque une erreur de conversion.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. RegisterCompactSearchApi

Enregistre le nombre exact d'arguments et de noms de paramètres.

Les options ne deviennent pas des options pour une autre commande portant un nom similaire.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. CompactFindNotoriety

Prépare le masque de requête et les contraintes.

Renvoie le premier serial ou Integer 0 correspondant.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindNotoriety`.

#### 3. ParseIntMask

Convertit les scalaires et les éléments de masque plat en un ensemble d'entiers.

Un masque complètement erroné reçoit un marqueur de non-correspondance ; le tableau imbriqué ne devient pas 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. FindNotoriety

Pour deux arguments numériques, notoriety réinitialise Find* et enregistre tous les mobiles correspondants.

Renvoie le premier ID trouvé ; prend en compte FindDistance et FindVertical.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindNotoriety`.

#### 5. FindFilteredMobileSerial

La chaîne/tableau notoriety ou la forme étendue utilise FilterMobiles et un classement facultatif.

Renvoie ID/0 sans modifier les résultats globaux Find*.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindFilteredMobileSerial`.

Les exemples montrent des procédures prêtes à l'emploi et des fonctions complètes définies par l'utilisateur ; Les méthodes internes C# ne sont pas appelées séparément de BASIC.


## Exemples

### Comptez les hommes et les femmes de réputation Enemy

```vb
SUB Main()
    # Numérique notoriety=5 : chaque appel recharge Find*.
    VAR man = UO.FindNotoriety(0x0190, 5)
    VAR menCount = UO.FindCount()
    # Nous sauvegardons la première quantité AVANT la deuxième recherche.
    VAR woman = UO.FindNotoriety(0x0191, 5)
    VAR womenCount = UO.FindCount()
    UO.Print("Male humans: " + CStr(menCount))
    UO.Print("Female humans: " + CStr(womenCount))
    UO.Print("Total humans: " + CStr(menCount + womenCount))
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x0190 (400) est un corps humain masculin, 0x0191 (401) est un corps humain féminin. 5 - Enemy. Chaque appel reçoit une réponse par UN body ; la chaîne 0x0190|0x0191 n'est pas prise en charge à cette position. Les FindDistance/FindVertical actuels sont utilisés.
- Après le deuxième appel, FindItem/FindCount/GetFoundItems font uniquement référence aux corps féminins ; la première quantité est stockée dans menCount. man/woman retournés - d'abord serial ou 0, pas la quantité. NPC avec de tels corps peut également être inclus dans le résultat ; les fantômes et autres races ne sont pas inclus dans ces deux body.

### Plus proche de deux statuts limités en hauteur

```vb
SUB Main()
    # Tout body ; Enemy/Murderer ; rayon 12 ; le plus proche; |dZ|<=4.
    VAR found = UO.FindNotoriety(-1, "5|6", 12, TRUE, 4, -1, ground)
    IF found <> 0 THEN
        UO.AddObject("near_enemy", found)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- -1 dans le premier paramètre est n'importe quel corps ; -1 dans le sixième - n'importe quel hue. ground - paix. FindCount n'a pas été mis à jour après ce formulaire ; utilisez found.

### Tableau d'états dans le deuxième paramètre

```vb
SUB Main()
    DIM allowed[1]
    allowed[0] = 5
    allowed[1] = 6
    VAR found = UO.FindNotoriety(0x0191, allowed)
    # Cette option renvoie ID, mais ne remplace pas l'ensemble générique Find*.
    IF found <> 0 THEN
        UO.AddObject("allowed_mobile", found)
        UO.Print("Selected ID: " + CStr(found))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Le tableau contient deux codes. Les arguments de queue manquants signifient le rayon actuel/Z, nearest=FALSE et tout hue. Ce n'est pas l'entrée UO.FindNotoriety(type,5,6) : là 6 serait le rayon.

---

[ru](API-UO-FindNotoriety) · [en](API-UO-FindNotoriety-en) · [uk](API-UO-FindNotoriety-uk) · [de](API-UO-FindNotoriety-de) · [fr](API-UO-FindNotoriety-fr) · [it](API-UO-FindNotoriety-it) · [es](API-UO-FindNotoriety-es) · [zh-tw](API-UO-FindNotoriety-zh-tw) · [ja](API-UO-FindNotoriety-ja) · [ko](API-UO-FindNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
