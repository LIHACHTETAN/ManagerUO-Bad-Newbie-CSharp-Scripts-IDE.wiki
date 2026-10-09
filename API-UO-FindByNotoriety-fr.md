# UO.FindByNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Recherche l'autre caractère/NPC le plus proche avec l'un des statuts spécifiés notoriety. Utile lorsque vous devez d'abord sélectionner un ennemi, un allié ou une cible observée, puis décider séparément si vous devez l'attaquer ou le suivre.

## Syntaxe exacte

```text
UO.FindByNotoriety(distance:Any, notoriety:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any, notoriety30:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any, notoriety30:Any, notoriety31:Any) -> Integer
```

## Paramètres

- `distance` — Rayon horizontal en cellules incluses : 5 permet la distance 0..5. La distance est max(abs(dx),abs(dy)), donc la diagonale adjacente est également 1. Par défaut ou si le nombre est négatif, c'est UO.FindDistance() qui est utilisé plutôt qu'une recherche illimitée. 0 quitte la même cellule X/Y. Pas la longueur du parcours ; les obstacles et les sols ne sont pas vérifiés par ce paramètre.
- `notoriety` — État de la relation entre les personnages reçu du serveur : 0 - inconnu, 1 - Innocent, 2 - Ally, 3 - Gray, 4 - Criminal, 5 - Enemy, 6 - Murderer, 7 - Invulnerable. Le nombre signifie un statut ; "5|6" ou un tableau de nombres – l'un des éléments ci-dessus. Ce n'est pas la couleur des vêtements ou de la classe. Un nombre négatif (généralement -1), 0xFFFF, "any", une chaîne vide ou un tableau vide désactive séparément ce filtre. Une chaîne invalide sans nombres valides ne trouve personne. L'ordre des statuts ne définit pas la priorité. Le filtre 5 sélectionne Enemy et ne sélectionne automatiquement aucun NPC/monstre ; les valeurs réelles dépendent du serveur. Plusieurs valeurs sont combinées sous forme de OR : le nombre 5, la chaîne "5|6" ou un tableau plat de nombres/chaînes numériques. Vous pouvez mélanger des tableaux plats et des arguments individuels. L'ordre des valeurs ne donne pas de priorité. Les jetons non numériques sont exclus ; un masque complètement erroné ne trouve rien. Les tableaux imbriqués ne sont pas des nombres et sont ignorés en tant qu'éléments non valides ; les masques multidimensionnels ne sont pas pris en charge.
- `notoriety2` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety3` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety4` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety5` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety6` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety7` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety8` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety9` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety10` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety11` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety12` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety13` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety14` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety15` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety16` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety17` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety18` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety19` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety20` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety21` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety22` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety23` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety24` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety25` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety26` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety27` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety28` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety29` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety30` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `notoriety31` — Masque supplémentaire en option notoriety ; mêmes formes que notoriety. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.

## Retour

Integer - serial du mobile ou 0 sélectionné, s'il n'y en a pas. Il s'agit de ID, et non de graphic/type, du nombre d'objets trouvés ou de TRUE/FALSE : utilisez IF found <> 0 THEN, et non found = TRUE. Une fois trouvé, ID peut être transmis à UO.AddObject, UO.Attack ou UO.Follow, mais chaque action de jeu est appelée séparément.

## Comportement

- La recherche lit uniquement mobiles déjà téléchargé par le client ; les enregistrements détruits et Ignore sont exclus. L'appel lui-même n'ouvre pas target, n'attaque pas, ne va pas vers la cible et ne demande pas d'objets distants au serveur.
- La distance est géométrique max(abs(dx),abs(dy)), et non la longueur de l'itinéraire. La proximité ne garantit pas l'absence de mur ni l'accessibilité d'un autre étage. La condition peut changer au retour.
- La vie, la furtivité et la ligne de vue ne sont pas automatiquement vérifiées. S'ils sont importants, utilisez GetMobiles avec aliveOnly/visibleOnly ou vos propres chèques. Le statut Enemy d'un serveur ne rend aucun NPC éligible.
- Ne modifie pas FindItem, FindCount ou GetFoundItems. Ces champs peuvent contenir les résultats d'une autre commande précédente : utilisez directement le ID renvoyé.
- Au moins deux arguments : distance, notoriety. 32 maximum : rayon et jusqu'à 31 du masque. Pour plus de valeurs, transmettez le tableau plat comme argument. Suppression du filtre : -1/any/0xFFFF/chaîne vide ou tableau vide séparément. Si des codes spécifiques sont répertoriés les uns à côté des autres, ils conservent la restriction.
- Exclut self. Conforme à UO.FindVertical() comme limite de différence Z ; il n'y a pas de paramètre maxZ dans cette commande. Choisit toujours le plus proche, en cas d'égalité - le plus petit serial. L'argument après notoriety est toujours notoriety, pas nearest ni body.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. RegisterCompactSearchApi

Enregistre le nombre exact d'arguments et de noms de paramètres.

Les options ne deviennent pas des options pour une autre commande portant un nom similaire.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. FindFilteredMobileSerial

Prépare le masque de requête et les contraintes.

Renvoie le premier serial ou Integer 0 correspondant.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindFilteredMobileSerial`.

#### 3. ParseIntMask

Convertit les scalaires et les éléments de masque plat en un ensemble d'entiers.

Un masque complètement erroné reçoit un marqueur de non-correspondance ; le tableau imbriqué ne devient pas 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. CombineMask

Concatène les arguments individuels et les éléments des tableaux plats transmis.

Le premier distance n'est pas inclus dans le masque.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CombineMask`.

#### 5. FilterMobiles

Élimine self/Ignore, vérifie la distance, Z et notoriety autorisé.

Le résultat est trié par distance, puis serial ; FindItem n'est pas mis à jour.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

Les exemples montrent des procédures prêtes à l'emploi et des fonctions complètes définies par l'utilisateur ; Les méthodes internes C# ne sont pas appelées séparément de BASIC.


## Exemples

### Sélectionnez la cible la plus proche et enregistrez son nom

```vb
SUB Main()
    # 12 est le rayon, 5|6 est Enemy ou Murderer, pas body.
    VAR found = UO.FindByNotoriety(12, "5|6")
    IF found <> 0 THEN
        UO.AddObject("opponent", found)
        UO.Print("Selected: " + UO.GetName(found))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Le opponent enregistré peut être utilisé ultérieurement ; cet exemple n'attaque pas. Le FindVertical actuel s'applique également, même si la cible est proche dans X/Y.

### Liste des statuts d'un tableau plus code séparé

```vb
SUB Main()
    DIM allowed[0]
    allowed[0] = 5
    VAR found = UO.FindByNotoriety(8, allowed, 6)
    # Il s’agit d’une action de jeu distincte et ne fait pas partie de la recherche.
    IF found <> 0 AndAlso NOT UO.IsDead(found) THEN
        UO.Attack(found)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- allowed contient Enemy, un 6 distinct ajoute Murderer. Les statuts sont combinés plutôt que triés par priorité. L'exemple demande une attaque sur un mobile trouvé vivant ; les règles du serveur déterminent ce qui est acceptable.

### Fonction de recherche complète à la même hauteur

```vb
SUB Main()
    VAR found = FindOpponentAtSameLevel(10)
    IF found <> 0 THEN
        UO.AddObject("same_level", found)
    END IF
END SUB

FUNCTION FindOpponentAtSameLevel(radius)
    # Nous sauvegardons le réglage de ce runtime et le restaurons après la recherche.
    VAR previous = UO.FindVertical()
    TRY
        UO.FindVertical(0)
        RETURN UO.FindByNotoriety(radius, "5|6")
    FINALLY
        UO.FindVertical(previous)
    END TRY
END FUNCTION
```

**Explication des paramètres et du déroulement:**

- radius — rayon de X/Y dans les cellules. FindVertical(0) nécessite le même Z ; Il ne s’agit pas d’une inspection du sol ou des murs. La fonction renvoie ID/0 et Finally enregistre les paramètres des autres parties du script.

---

[ru](API-UO-FindByNotoriety) · [en](API-UO-FindByNotoriety-en) · [uk](API-UO-FindByNotoriety-uk) · [de](API-UO-FindByNotoriety-de) · [fr](API-UO-FindByNotoriety-fr) · [it](API-UO-FindByNotoriety-it) · [es](API-UO-FindByNotoriety-es) · [zh-tw](API-UO-FindByNotoriety-zh-tw) · [ja](API-UO-FindByNotoriety-ja) · [ko](API-UO-FindByNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
