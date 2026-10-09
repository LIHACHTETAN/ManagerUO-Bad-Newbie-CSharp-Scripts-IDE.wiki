# UO.FindMan

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Trouve un serial par notoriety, distance, hauteur, corps et hue. Utilisé pour présélectionner une cible sans attaque automatique.

## Syntaxe exacte

```text
UO.FindMan() -> Unit
UO.FindMan(notoriety:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any, color:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any, color:Any, includeSelf:Any) -> Any
```

## Paramètres

- `notoriety` — État de la relation entre les personnages reçu du serveur : 0 - inconnu, 1 - Innocent, 2 - Ally, 3 - Gray, 4 - Criminal, 5 - Enemy, 6 - Murderer, 7 - Invulnerable. Le nombre signifie un statut ; "5|6" ou un tableau de nombres – l'un des éléments ci-dessus. Ce n'est pas la couleur des vêtements ou de la classe. Un nombre négatif (généralement -1), 0xFFFF, "any", une chaîne vide ou un tableau vide désactive séparément ce filtre. Une chaîne invalide sans nombres valides ne trouve personne. L'ordre des statuts ne définit pas la priorité. Le filtre 5 sélectionne Enemy et ne sélectionne automatiquement aucun NPC/monstre ; les valeurs réelles dépendent du serveur.
- `distance` — Rayon horizontal en cellules incluses : 5 permet la distance 0..5. La distance est max(abs(dx),abs(dy)), donc la diagonale adjacente est également 1. Par défaut ou si le nombre est négatif, c'est UO.FindDistance() qui est utilisé plutôt qu'une recherche illimitée. 0 quitte la même cellule X/Y. Pas la longueur du parcours ; les obstacles et les sols ne sont pas vérifiés par ce paramètre.
- `nearest` — true/1 par défaut - le plus proche, si la distance est égale, le plus petit serial ; false/0 est le premier sur la liste des clients, pas le plus éloigné.
- `maxZ` — Maximum abs (cible Z - Z de votre personnage) inclus, en unités du monde Z. Il ne s’agit pas du nombre d’étages ou de cellules X/Y. maxZ=4 avec le lecteur Z 10 permet aux cibles Z 6..14 ; Le 0 nécessite exactement la même hauteur. Par défaut/pour un nombre négatif, UO.FindVertical() est pris. Dans les escaliers, égal à Z, vous pouvez éliminer la cible souhaitée. Même une petite différence Z ne prouve pas l'accessibilité du sol.
- `body` — Corps du personnage Graphic/NPC, pas ID d'un personnage spécifique et non type d'armure portée. Un nombre, une chaîne hex, une chaîne "0x0190|0x0191" ou un tableau de nombres. 0x0190 (400) - homme humain ; 0x0191 (401) - femme humaine. Le masque unit les deux corps. La liste n'inclut pas automatiquement d'autres races, fantômes ou transformations ; [tableau des organismes standards](API-human). Un nombre négatif (-1 par défaut), 0xFFFF, "any", une chaîne vide ou un tableau vide séparément - n'importe quel corps. Un texte inconnu sans numéro valide produit un résultat vide.
- `color` — Hue de mobile lui-même : Integer ou chaîne numérique/hex. Nombre négatif (-1 par défaut) et 0xFFFF - n'importe quel hue ; 0 est précisément hue 0, et non n'importe quelle valeur. Pas la couleur de la bande notoriety ni la teinte du vêtement. Ce paramètre ne vérifie pas la couleur de l'article porté.
- `includeSelf` — true/1 autorise self si d'autres filtres sont satisfaits ; false/0 exclut par défaut. Ignore s'applique également à self.

## Retour

Integer serial, ou 0 sans résultat. Découvrez id <> 0 ; ce n'est pas Boolean ni une quantité. Ne modifie pas FindItem/FindCount/GetFoundItems et ne lance pas d'attaque.

## Comportement

- Recherche locale : uniquement les mobiles déjà téléchargés. Ignore est pris en compte ; self est exclu, à l'exception du includeSelf=true explicite dans les commandes qui le prennent en charge. Les conteneurs et les articles ne sont pas mobiles.
- Les conditions s'appliquent ensemble (AND). Les alternatives valides dans body/notoriety sont combinées via OR. La recherche ne modifie pas FindItem, FindCount et GetFoundItems.
- Dans body/notoriety, le masque avec les nombres valides utilise exactement ceux-ci : "any|5" le limite toujours à la valeur 5. Les éléments vides/invalides à côté des nombres valides sont ignorés. Sans limitation, transférez -1 séparément. Ne transférez pas cette règle à classMask : un nom de classe inconnu rejette la liste entière.
- Les équipes n'ouvrent pas de zone du monde, ne courent pas vers le but et ne vérifient pas la praticabilité du parcours. Entre la sélection et le traitement par le serveur, l'état du monde peut changer.
- La transmission des true et 1 est également équivalente pour les drapeaux, false et 0. D'autres nombres non nuls sont également convertis en true, mais 8/9 ne sont pas des modes distincts ; utilisez du true/false transparent.
- Commande exacte : notoriety, distance, nearest, maxZ, body, color, includeSelf. Différent des AttackNearest et GetMobiles.
- Il n'y a pas de paramètres classMask, aliveOnly ou visibleOnly. Si nécessaire, vérifiez séparément le ID trouvé ; pour sélectionner parmi tous les vivants/visibles, utilisez GetMobiles afin que le mort le plus proche n'obscurcisse pas le reste.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. CompactFindMan

Analyse les arguments 1..7.

Applique des filtres généraux via FilterMobiles.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindMan`.

#### 2. FilterMobiles

Renvoie le mobiles correspondant.

Lorsque nearest=true alors trier par distance et serial ; FirstOrDefault renvoie ID/0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

La perquisition n’a pas l’effet secondaire d’une attaque.


## Exemples

### Trouvez et sauvez l'allié le plus proche

```vb
SUB Main()
    # La recherche n'attaque rien : on sauvegarde le résultat pour la prochaine action.
    VAR ally = UO.FindMan(2, 12)
    IF ally = 0 THEN
        RETURN
    END IF
    UO.AddObject("ally_nearby", ally)
END SUB
```

**Explication des paramètres et du déroulement:**

- 2 - Ally, 12 - rayon. Le reste : nearest=true, maxZ=FindVertical(), tout body/hue, self exclus. L'équipe sauve seulement la cible, n'attaque pas.

### Précisez chaque condition avant de continuer

```vb
SUB Main()
    # Ici, nearest arrive en troisième position : l'ordre est différent de AttackNearest.
    VAR status = 5
    VAR radius = 8
    VAR nearest = true
    VAR height = 4
    VAR bodies = "0x0190|0x0191"
    VAR bodyHue = -1
    VAR includeMe = false
    VAR enemy = UO.FindMan(status, radius, nearest, height, bodies, bodyHue, includeMe)
    IF enemy <> 0 THEN
        IF UO.IsDead(enemy) = 0 THEN
            UO.Attack(enemy)
        END IF
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- IsDead a été vérifié séparément. body spécifie les corps ; bodyHue=-1 ne les limite pas à hue. Cette équipe ne classe pas par vêtements.

### Trouvez le premier mobile avec un hue spécifique

```vb
SUB Main()
    VAR chosenHue = 0x0455 # Exemple CORPS hue ; remplacer par la valeur souhaitée.
    VAR mobile = UO.FindMan(-1, 10, false, 8, -1, chosenHue, false)
    IF mobile = 0 THEN
        RETURN
    END IF
    # Nous le sauvegardons pour inspection/script supplémentaire, il n'y a pas d'attaque.
    UO.AddObject("body_hue_match", mobile)
END SUB
```

**Explication des paramètres et du déroulement:**

- Le premier -1 désactive notoriety, le second -1 désactive body. false en troisième position désactive le tri ; le dernier false exclut self. Les vêtements Hue ne sont pas contrôlés.

---

[ru](API-UO-FindMan) · [en](API-UO-FindMan-en) · [uk](API-UO-FindMan-uk) · [de](API-UO-FindMan-de) · [fr](API-UO-FindMan-fr) · [it](API-UO-FindMan-it) · [es](API-UO-FindMan-es) · [zh-tw](API-UO-FindMan-zh-tw) · [ja](API-UO-FindMan-ja) · [ko](API-UO-FindMan-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
