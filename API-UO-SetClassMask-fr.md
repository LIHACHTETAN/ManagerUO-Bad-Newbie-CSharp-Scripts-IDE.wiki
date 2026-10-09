# UO.SetClassMask

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Crée ou remplace une classe d'équipement personnalisée pour classMask dans UO.AttackNearest. Vous choisissez un nom et des éléments graphic/type ; les titres de poste intégrés ne sont pas requis.

## Syntaxe exacte

```text
UO.SetClassMask(name:Any, required:Any) -> Integer
UO.SetClassMask(name:Any, required:Any, forbidden:Any) -> Integer
```

## Paramètres

- `name` — Une chaîne non vide avec votre nom, par exemple "DTMH", "my_group", "archer_with_shield". La casse n'est pas importante, les espaces autour des bords sont supprimés. | , ; interdit : ce sont des séparateurs prioritaires. any/all/-1 sont réservés à la désactivation du filtre.
- `required` — Un type, une gamme plate d'alternatives ou une gamme de groupes obligatoires. Chaque groupe est type ou un tableau plat. Vous avez besoin d'au moins une chose de chaque groupe ; Les groupes obligatoires vides ne sont pas autorisés. Chaque type est une chaîne Integer/numérique/hex 1..65534. L'imbrication plus profonde qu'un ensemble de groupes n'est pas acceptée. Il s'agit de choses graphic, pas de personnages serial et non body.
- `forbidden` — type en option ou tableau plat de types illégaux. Par défaut, il n’y a aucun élément interdit ; un tableau vide est également autorisé. Si un tel article est porté, la règle ne correspond pas. Les mêmes limites 1..65534 ; Les -1/any ne sont pas acceptés ici. Il est impossible d’interdire complètement toutes les alternatives à un groupe obligatoire.

## Retour

Integer 1 - la règle a été vérifiée et enregistrée. Un type/nom non valide/un groupe requis vide/une incohérence provoque une erreur de script qui peut être détectée par TRY/CATCH ; la règle précédente demeure. Ne renvoie pas serial ou les caractères trouvés, ne lance pas d'attaque.

## Comportement

- Le nom est une étiquette personnalisée, pas un métier de serveur. Vous pouvez appeler la règle DTMH, my_group ou tout autre mot. Le moteur ne détermine pas les compétences/classes sur le serveur par nom de personnage.
- Dans required, un type ou un tableau plat signifie au moins un élément de la liste. Un tableau de groupes signifie : vous avez besoin d’au moins un élément de CHAQUE groupe. Par exemple, [cuir, douelles] nécessite du cuir ET un bâton. Il s’agit d’un ensemble d’alternatives et non d’une obligation de porter toute la garde-robe répertoriée.
- Tout objet équipé de forbidden exclut le personnage de cette règle, même avec required terminé. Le cuir et le chain interdit ne satisfont pas à la règle du cuir. D'autres règles continuent d'être testées.
- Seuls les articles chargés portés sur les couches 1..24 sont pris en compte à l'exception du sac à dos 21. Le contenu du sac à dos/coffre, de la monture 25, du magasin 26..28 et de la banque 29 ne sont pas considérés comme des vêtements. Compare graphic/type ; Les éléments serial, nom et hue ne sont pas utilisés ici.
- La liste ne correspond pas sans l’équipement approprié chargé. L'absence d'un élément interdit dans les données locales ne prouve pas son absence sur le serveur si le serveur n'a pas encore envoyé le matériel. Le client ne devine pas les données cachées.
- Les règles appartiennent à un script runtime, y compris ses fonctions et Include ; ne sont pas transférés vers d'autres lancements indépendants et ne sont pas enregistrés dans le profil. Au redémarrage, définissez-les à nouveau, par exemple par la procédure générale de configuration. Un SetClassMask répété remplace la règle par le même nom, seulement après que les nouvelles données ont été entièrement vérifiées.
- Les tableaux sont copiés lors de l'enregistrement. Changer le tableau d'origine ne change pas la règle : répétez SetClassMask. Plusieurs règles de correspondance sont résolues par l'ordre des noms dans classMask. Il n’existe pas de tables standard pour les vêtements des serveurs.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. ReadClassName

Vérifie le nom et les délimiteurs réservés.

Pas de dictionnaire des métiers fixes.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ReadClassName`.

#### 2. ReadEquipmentGroup

Vérifie les types et crée des ensembles distincts graphic.

Les tableaux de script ne modifient pas la règle après avoir été appelés.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ReadEquipmentGroup`.

#### 3. SetClassMask

Vérifie les incohérences et remplace atomiquement la règle sous le verrou du dictionnaire.

Renvoie 1 ; S'il y a une erreur, il n'y a pas de remplacement.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `SetClassMask`.

Les règles sont stockées dans l'instance InjectionApiUO, sans paquets réseau et sans paramètres de profil d'enregistrement.


## Exemples

### DTMH : votre propre peau sans chain

```vb
FUNCTION Gear(ParamArray values())
    # Renvoie un tableau de valeurs passées, sans recherche dans le jeu.
    RETURN values
END FUNCTION

SUB Main()
    VAR myLeather = Gear(0x13C4, 0x13C7)
    VAR forbiddenChain = Gear(0x13BF, 0x13C0)
    # Tout article en cuir répertorié ; pas un seul chain de l’interdiction.
    UO.SetClassMask("DTMH", myLeather, forbiddenChain)
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "DTMH", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("leather_enemy", enemy)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- DTMH - juste votre nom. Les valeurs dans myLeather/forbiddenChain sont des exemples : remplacez/complétez par le vrai graphic de votre serveur. Une liste plate signifie OR, pas un ensemble complet.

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

### Ensemble complet des types requis via DIM

```vb
SUB Main()
    # Deux groupes distincts : vous devez porter les DEUX types répertoriés.
    DIM required[1]
    DIM torso[0]
    DIM weapon[0]
    torso[0] = 0x13C4
    weapon[0] = 0x0DF0
    required[0] = torso
    required[1] = weapon
    UO.SetClassMask("мой_комплект", required)
    # Les choses dans le sac à dos ne conviennent pas. Les choses Hue ne sont pas prises en compte.
    VAR enemy = UO.AttackNearest(5, 6, -1, 4, true, -1, "мой_комплект", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("outfit_enemy", enemy)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- DIM required[1] crée deux éléments avec les index 0 et 1. Les deux groupes imbriqués nécessitent torso ET weapon ; plat [torsoType,weaponType] signifierait torso OU weapon.

### Changez de vêtements en règle avant la prochaine attaque

```vb
SUB Main()
    DIM allowed[0]
    allowed[0] = 0x13B2
    UO.SetClassMask("приоритетный", allowed)
    # Nous voulons maintenant chercher un autre graphic : il ne suffit pas de changer le tableau.
    allowed[0] = 0x0F50
    UO.SetClassMask("приоритетный", allowed)
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "приоритетный", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("updated_outfit", enemy)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La réinscription remplace une copie du règlement. L'ancien nom reste le même, il n'est donc pas nécessaire de réécrire la ligne de priorité.

---

[ru](API-UO-SetClassMask) · [en](API-UO-SetClassMask-en) · [uk](API-UO-SetClassMask-uk) · [de](API-UO-SetClassMask-de) · [fr](API-UO-SetClassMask-fr) · [it](API-UO-SetClassMask-it) · [es](API-UO-SetClassMask-es) · [zh-tw](API-UO-SetClassMask-zh-tw) · [ja](API-UO-SetClassMask-ja) · [ko](API-UO-SetClassMask-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
