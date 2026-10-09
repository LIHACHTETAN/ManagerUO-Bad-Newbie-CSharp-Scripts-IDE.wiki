# UO.UseType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Recherche un élément du graphic/type souhaité et l'applique. Par exemple, buvez une potion dans un sac à dos, ouvrez un sac à dos à proximité ou utilisez un objet d'un conteneur sélectionné. Cette commande ne recherche ni ne déplace le personnage. Si un élément nécessite une portée, la cible doit être préparée séparément.

## Syntaxe exacte

```text
UO.UseType(ObjType:Any, Color:Any) -> Any
UO.UseType(type:Any, color:Any, container:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any, nearest:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any, nearest:Any, maxZ:Any) -> Integer
UO.UseType(type:Integer) -> Integer
UO.UseType(type:Integer, color:Integer) -> Integer
UO.UseType(type:Integer, color:String) -> Integer
UO.UseType(type:String) -> Integer
UO.UseType(type:String, color:Integer) -> Integer
UO.UseType(type:String, color:String) -> Integer
```

## Paramètres

- `type` — Élément Graphic : numéro ou chaîne hex ; par exemple 0x0F0C est un type de potion de guérison, 0x0E75 est un sac à dos. Ce n'est pas un personnage serial ou body. Un nombre négatif ou 0xFFFF autorise n'importe quel type ; pour une action significative, le graphic précis est meilleur.
- `ObjType` — Élément Graphic : numéro ou chaîne hex ; par exemple 0x0F0C est un type de potion de guérison, 0x0E75 est un sac à dos. Ce n'est pas un personnage serial ou body. Un nombre négatif ou 0xFFFF autorise n'importe quel type ; pour une action significative, le graphic précis est meilleur.
- `color` — Élément Hue, -1 par défaut (n'importe lequel). Tout nombre négatif ou 0xFFFF supprime le filtre ; 0 choisit un élément non peint. Pas notoriety et pas la couleur du texte.
- `Color` — Élément Hue, -1 par défaut (n'importe lequel). Tout nombre négatif ou 0xFFFF supprime le filtre ; 0 choisit un élément non peint. Pas notoriety et pas la couleur du texte.
- `container` — -1 par défaut : votre sac à dos et les sous-conteneurs chargés. "my" signifie la même chose. "backpack" ou le serial explicite du conteneur définit la racine du parcours récursif. ground/"ground"/UO.Ground(), les valeurs numériques 0/1 désignent uniquement les objets du monde. Self n’est pas synonyme de backpack ; utilisez un sac à dos explicite. Un alias d'objet inconnu/null peut être résolu comme un sac à dos : vérifiez d'abord le conteneur transféré via Exists.
- `distance` — Plage géométrique maximale X/Y, pas la longueur du trajet. Par défaut ou avec un argument négatif - FindDistance. 0 signifie la même cellule. Pour les objets en conteneur, le client prend en compte la distance avec le propriétaire.
- `nearest` — TRUE par défaut : sélectionnez l'élément le plus proche, s'il est égal, le plus petit est serial. FALSE : le premier trouvé lors d'un parcours sans tri. Pas le nombre d'éléments ou le mode de fonctionnement.
- `maxZ` — La différence absolue maximale entre la hauteur du monde Z et le personnage. Par défaut ou avec un argument négatif - FindVertical. 0 nécessite le même Z. Pour l'article dans le sac, on utilise la hauteur du conteneur extérieur au sol ou le caractère du propriétaire ; les coordonnées internes du Gump ne sont pas considérées comme des coordonnées mondiales. Il s'agit d'un filtre de hauteur, et non d'une vérification de l'accessibilité piétonnière ou de la ligne de vue.

## Retour

Integer - serial de l'élément pour lequel UseObject est appelé ; 0 s’il n’y a aucune correspondance. Même l'inscription sur ReturnKind Any renvoie en fait un numéro. Il ne s'agit pas de TRUE/FALSE ou d'une confirmation d'utilisation du serveur : vérifiez used <> 0, et non used = TRUE. Une vérification distincte de l'état, du contenu ou du journal est requise pour que l'effet réussisse.

## Comportement

- Des arguments 1 aux arguments 6. Pour définir la plage, spécifiez également color et container. Pour spécifier maxZ, remplissez les six positions. Tableau type, masque via | et les objectifs supplémentaires ne sont pas acceptés par cette commande.
- Les formulaires réguliers avec Integer/String et les formulaires étendus utilisent CompactUseType : uniquement items, Ignore, distance et hauteur ; les conteneurs sont parcourus de manière récursive sur le contenu déjà chargé. Le conteneur de chargement ne s'ouvre pas automatiquement. FindItem/FindCount/GetFoundItems ne sont pas mis à jour par cette branche.
- La hauteur des propriétaires partagés et des conteneurs est calculée une fois par appel pour éviter de répéter le parcours pour chaque pile. Une chaîne de conteneurs circulaire ou trop profonde (maillons 128 sans racine trouvée) n'est pas utilisée comme correspondance de hauteur.
- L'enregistrement compatible partagé des deux Any est conservé : il achemine l'appel vers bridge.UseType en utilisant FindType via le sac à dos, en mettant à jour Find* et en sélectionnant le premier résultat. Pour une forme prévisible et compacte, utilisez Integer/String plutôt que des conversions implicites de types valeur inappropriés.
- UseObject envoie une action d'incantation, mais la commande n'attend pas target, la guérison, la boisson, l'ouverture de la fenêtre ou la panne du serveur. La plage de recherche n'étend pas la plage d'utilisation autorisée par le serveur.
- S'il n'y a aucune correspondance, le formulaire compact imprime un message et renvoie 0. S’il n’y a pas de caractère/de lien, le résultat ne doit pas être considéré comme une autorisation d’agir. Pour ID exact, utilisez [UO.UseObject](API-UO-UseObject-fr).

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. CompactUseType

Convertit les paramètres, obtient les éléments et applique les filtres type/hue/Ignore/distance/Z.

Sélectionne un serial, appelle UseObject ; Find* ne remplit pas.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactUseType`.

#### 2. EnumerateUseTypeItems

Prend GetWorldItems pour ground ou contourne GetContent de la racine et des éléments imbriqués avec protection contre la relecture.

Données client uniquement ; contents ne demande pas ceux qui manquent.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `EnumerateUseTypeItems`.

#### 3. ResolveUseTypeWorldHeight

Il grimpe ContainerOf jusqu'au conteneur extérieur ou mobile et lit son monde Z.

La racine commune est mise en cache par appel ; les boucles et les chaînes trop profondes ne sont pas autorisées.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ResolveUseTypeWorldHeight`.

#### 4. UseType

La forme générale compatible Any/Any applique le premier résultat de FindType de backpack.

Renvoie serial/0 et met à jour Find*.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseType`.

Les exemples utilisent des arguments numériques précis sous forme compacte. La sélection d'un élément et la confirmation de l'effet du jeu sont différentes étapes.


## Exemples

### Utilisez une potion de guérison du sac à dos

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN
    END IF
    # Le seul paramètre est type ; N'importe quelle couleur, la racine est un sac à dos.
    VAR used = UO.UseType(0x0F0C)
    IF used = 0 THEN
        UO.Print("No matching healing potion in the loaded backpack")
    ELSE
        # used — ID de l'objet utilisé, pas la quantité de santé restaurée.
        UO.Print("Potion use requested; check health and the game message")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x0F0C est un exemple de type standard de potion de guérison. Le serveur peut rejeter l'action en raison de l'état du personnage, de la latence ou de ses propres règles. La couleur et la gamme ne sont pas spécifiées séparément : defaults s'applique.

### Ouvrez le sac à dos le plus proche au sol dans deux cellules

```vb
SUB Main()
    # type, hue, ground, radius, nearest, maxZ.
    VAR bag = UO.UseType(0x0E75, -1, ground, 2, TRUE, 4)
    IF bag <> 0 THEN
        UO.AddObject("nearby_bag", bag)
    ELSE
        UO.Print("No suitable ground backpack within the selected bounds")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x0E75 - sac à dos type, -1 - n'importe quel hue, ground - objets du monde. 2 - cellules X/Y, TRUE - les plus proches, 4 - différence Z. Retour bag - ID. L'accès au contenu est déterminé par le serveur ; l'équipe ne récupère pas le sac à dos.

### Utiliser un élément d'un conteneur présélectionné

```vb
FUNCTION UseFromNamedSupply(itemType)
    VAR source = ASC(UO.GetSerial("supply"), 0)
    IF source = 0 OrElse NOT UO.Exists(source) THEN
        RETURN 0
    END IF
    # Le conteneur doit être ouvert au préalable pour que le contenu puisse être chargé.
    # 0 - hue exact, 2 - rayon, FALSE - sans tri, 16 - tolérance Z.
    RETURN UO.UseType(itemType, 0, source, 2, FALSE, 16)
END FUNCTION

SUB Main()
    # Avant de commencer, sélectionnez le conteneur souhaité et ouvrez-le dans le jeu.
    VAR source = ASC(UO.GetSerial("lasttarget"), 0)
    IF source = 0 OrElse NOT UO.Exists(source) THEN
        RETURN
    END IF
    UO.AddObject("supply", source)
    VAR used = UseFromNamedSupply(0x0F0C)
    IF used = 0 THEN
        UO.Print("Supply item was not found with these filters")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- itemType - objets graphic, source - conteneur serial séparé. L'assistant renvoie serial/0 de la même manière que UseType. Même un élément trouvé peut être interdit par le serveur d'être utilisé à partir de quelqu'un d'autre ou d'un conteneur distant.

---

[ru](API-UO-UseType) · [en](API-UO-UseType-en) · [uk](API-UO-UseType-uk) · [de](API-UO-UseType-de) · [fr](API-UO-UseType-fr) · [it](API-UO-UseType-it) · [es](API-UO-UseType-es) · [zh-tw](API-UO-UseType-zh-tw) · [ja](API-UO-UseType-ja) · [ko](API-UO-UseType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
