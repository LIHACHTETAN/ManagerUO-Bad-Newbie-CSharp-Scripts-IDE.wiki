# UO.FindMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Recherche le personnage/créature chargé le plus proche à l'aide de filtres de chaîne communs. Le joueur lui-même est exclu.

## Syntaxe exacte

```text
UO.FindMobile() -> Integer
UO.FindMobile(stateFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any, directionFilter:Any, kindFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any, directionOrKind:Any) -> Integer
```

## Paramètres

- `stateFilter` — Généralement all / alive / dead ; facultatif. Tous les arguments de l'implémentation sont des chaînes de filtre, il est donc acceptable de combiner plusieurs mots en un seul argument.
- `rangeFilter` — Généralement all / near (0..4) / medium (5..9) / far (de 10 au rayon total). Le rayon numérique n'est pas accepté à cette position ; la limite générale change via UO.FindDistance(value).
- `verticalFilter` — all / above / below. above : candidate.Z > self.Z, below : candidate.Z < self.Z. Il ne s'agit pas d'un plancher ni d'une tolérance numérique Z.
- `directionOrKind` — La quatrième position du formulaire avec quatre arguments : all, north/south/east/west ou human/npc/mob. Peut être une chaîne composée.
- `directionFilter` — La quatrième position du formulaire avec cinq arguments : all ou comparaison X/Y north/south/east/west. Il s'agit de l'emplacement par rapport à self, et non de la direction de vue.
- `kindFilter` — Cinquième position : all / human / npc / mob. human comprend les corps masculins ET féminins : 0x0190 - homme-humain, 0x0191 - femme-humaine, ainsi que les corps standard d'elfe/gargouille et de fantôme. Liste complète : [human](API-human). npc - IsNpc et human ; mob - IsNpc et NON human. Les mots monster et female ne sont pas acceptés.

## Retour

Integer : serial d'un mobile, ou 0 s'il n'y a aucune correspondance. Ce n'est pas une quantité, ni un tableau, ni type ni Boolean. La vérification de found <> 0 signifie la présence d'un résultat ; la comparaison found = TRUE comparerait ID avec 1 et est incorrecte ici.

## Comportement

- S'applique à UO.FindMobile : arguments de 0 à 5. Les arguments de queue manquants sont all. Chaque argument peut contenir un ou plusieurs mots séparés par un espace, une tabulation, une virgule, un point-virgule, | ou +. Toutes les conditions sont combinées via AND ; symbole | ici ne signifie pas OR.
- La recherche porte uniquement sur mobiles chargé, exclut self et limite la distance à max(1, UO.FindDistance()). La distance est mesurée selon la règle max(abs(dx), abs(dy)) ; un carré diagonal compte pour un. Pour les objets en mouvement, la distance peut prendre en compte la file d'attente des pas, et les comparaisons X/Y/Z lisent les coordonnées actuelles.
- Le plus proche est sélectionné parmi ceux qui conviennent ; à égale distance - plus petit serial. Renvoie Integer serial ou 0, et non true/false, nombre ou tableau.
- UO.FindMobile ne modifie pas FindItem/FindCount/GetFoundItems, n'applique pas Ignore et UO.FindVertical et ne vérifie pas la visibilité, la praticabilité ou la ligne de vue. Il ne bouge pas, ne sélectionne pas target et ne charge pas les objets distants.
- Les rayons numériques/Z/directions, les mots monster, northeast, northwest, southeast, southwest ne sont pas des filtres. Un mot inconnu provoque une erreur lors de la vérification d'un candidat ; s'il n'y a pas de candidats, cette section ne pourra pas être exécutée. Pour la zone diagonale, combinez north east, etc. ; pour une vérification numérique, utilisez les propriétés des objets trouvés ou UO.GetMobiles().

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. AddFilterValue

Registres lisant le nom bare sans parenthèses.

Renvoie String avec le nom écrit en minuscules. Il s'agit d'une chaîne de sélection, pas d'une procédure à exécuter.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `AddFilterValue`.

#### 2. FindMobile

Complète les arguments manquants avec la valeur all ; obtient la liste mobiles, les coordonnées self et FindDistance.

Élimine self et les candidats au-delà de la limite horizontale.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindMobile`.

#### 3. ExpandMobileFilters

Divise les chaînes à l'aide des délimiteurs pris en charge.

La chaîne vide est remplacée par all. Renvoie une séquence de mots pour tester un candidat.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExpandMobileFilters`.

#### 4. MatchesMobileFilters

Vérifie l'état, la distance, les Z, les X/Y et le type de carrosserie.

Chaque candidat doit satisfaire à tous les mots. above/below comparent strictement les hauteurs, near/medium/far ont des limites fixes.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `MatchesMobileFilters`.

#### 5. FindMobile

FindMobile utilise le tri standard LINQ par distance et ThenBy par serial.

FirstOrDefault prend le premier serial. L'échantillon vide donne Integer 0. Il s'agit d'opérations C# standard, et non de commandes BASIC.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindMobile`.

La séquence de recherche peut être vue dans l'assistant complet FindAndDescribe ci-dessous. Il s'agit d'un wrapper personnalisé autour de la commande réelle, et non d'une promesse d'accès à toutes les méthodes internes.


## Exemples

### Rechercher et vérifier le résultat

```vb
SUB Main()
    # La hauteur de l'objet est strictement supérieure au Z du personnage. Égal à Z ne convient pas.
    VAR found = UO.FindMobile(all, all, above)
    IF found = 0 THEN
        UO.Print("No matching mobile")
        RETURN
    END IF
    # found est ID, pas graphic/type et pas une valeur booléenne.
    UO.Print("ID: " + CStr(found) + " | Name: " + UO.GetName(found))
    UO.Print("Z: " + CStr(UO.GetZ(found)) + " | Self Z: " + CStr(UO.GetZ(self)))
END SUB
```

**Explication des paramètres et du déroulement:**

- Transmis par all, all, above : La hauteur de l'objet est strictement supérieure à la Z du personnage. Égal à Z ne convient pas.
- 0 est traité avant la lecture des propriétés. Print affiche ID, son nom et ses hauteurs ; aucune action de jeu n'est déclenchée.

### Combinaison de conditions avec un rayon de temps

```vb
SUB Main()
    # Rayon commun pour FindMobile ; enregistrez les paramètres du script.
    VAR previous = UO.FindDistance()
    TRY
        UO.FindDistance(18)
        VAR found = UO.FindMobile(alive, near, all, all, mob)
        IF found <> 0 THEN
            UO.Print("Match: " + CStr(found))
            UO.Print("Distance: " + CStr(UO.GetDistance(found)))
        ELSE
            UO.Print("No match in the loaded area")
        END IF
    FINALLY
        UO.FindDistance(previous)
    END TRY
END SUB
```

**Explication des paramètres et du déroulement:**

- 18 - limite externe ; alive, near, all, all, mob définit des conditions simultanées. near reste la gamme jusqu'à 4, medium - 5..9, far - à partir de 10.
- Finally renvoie le rayon précédent lors d'une achèvement normale ou d'une erreur gérée. Le script n'étend pas le chargement du monde.

### Fonction complète pour filtre composé

```vb
SUB Main()
    # Un espace rejoint les conditions via AND.
    VAR id = FindAndDescribe("north east")
    UO.Print("Returned ID: " + CStr(id))
END SUB

FUNCTION FindAndDescribe(filters)
    # filters est une chaîne, par exemple "north east".
    VAR id = UO.FindMobile(filters)
    IF id = 0 THEN
        UO.Print("Nothing matched: " + filters)
        RETURN 0
    END IF
    UO.Print(UO.GetName(id) + " | " + CStr(id))
    RETURN id
END FUNCTION
```

**Explication des paramètres et du déroulement:**

- La chaîne "north east" est transmise à helper. Il s'agit de plusieurs conditions d'une même demande, et non d'une recherche séquentielle d'objectifs différents.
- FindAndDescribe est déclaré dans son intégralité. Il renvoie ID/0 sans changer target ou le caractère.

### Trouvez la créature et vérifiez séparément la distance exacte

```vb
SUB Main()
    # Ce défi recherche le NPC non humain vivant le plus proche.
    VAR found = UO.FindMobile(alive, all, all, all, mob)
    IF found = 0 THEN
        UO.Print("No loaded creature")
        RETURN
    END IF
    # Le nombre 2 est la condition BASIC, et non le filtre de chaîne FindMobile.
    IF UO.GetDistance(found) <= 2 THEN
        UO.Print("Creature within two tiles: " + CStr(found))
    ELSE
        UO.Print("Nearest creature is farther away")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- alive/all/all/all/mob - cinq positions prises en charge. La distance 2 est vérifiée une fois le résultat le plus proche obtenu.
- Un tel script ne vérifie pas le chemin vers la créature et ne commence pas à bouger.

---

[ru](API-UO-FindMobile) · [en](API-UO-FindMobile-en) · [uk](API-UO-FindMobile-uk) · [de](API-UO-FindMobile-de) · [fr](API-UO-FindMobile-fr) · [it](API-UO-FindMobile-it) · [es](API-UO-FindMobile-es) · [zh-tw](API-UO-FindMobile-zh-tw) · [ja](API-UO-FindMobile-ja) · [ko](API-UO-FindMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
