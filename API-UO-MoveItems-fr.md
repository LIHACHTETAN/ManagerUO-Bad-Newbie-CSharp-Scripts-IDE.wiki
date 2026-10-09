# UO.MoveItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Transfère tous les éléments appropriés directement d’un conteneur à un autre ou au sol. Les éléments sont sélectionnés par graphic et hue ; chaque pile est transférée entièrement. Il s'agit de transporter des choses, pas du personnage qui marche et non de l'inclusion interactive de MassMove.

## Syntaxe exacte

```text
UO.MoveItems(Container:Any, ItemsType:Any, ItemsColor:Any, MoveIntoID:Any, X:Any, Y:Any, Z:Any, DelayMS:Any) -> Any
```

## Paramètres

- `Container` — Serial du conteneur d'origine, tel que backpack, "backpack", nom AddObject ou hex-ID. Le contenu doit déjà être téléchargé. 0 n'est pas une source valide ; ground ne sélectionne pas les éléments autour du personnage. Pour un sac à dos, précisez backpack et non self.
- `ItemsType` — Graphic d'un article, par exemple 0x0EED - or. Pas les choses ID et pas le corps de mobile. Nombre négatif ou 0xFFFF - tous types. Le masque de tableau/type n’est pas accepté.
- `ItemsColor` — Des choses Hue. -1 (ou un autre nombre négatif) et 0xFFFF - n'importe lequel ; 0-uniquement hue 0. Ni serial ni notoriety.
- `MoveIntoID` — Serial du conteneur de destination ou de l'alias de l'objet. Pour votre sac à dos - backpack. Pour les terrains - le numéro 0 (également ground/"ground"/UO.Ground()). La source et la destination doivent être différentes. -1 n'est pas l'abréviation de backpack dans cette commande. Self - serial mobile, et ne remplace pas automatiquement son sac à dos.
- `X` — Si le conteneur est différent de zéro, la position est À L'INTÉRIEUR de sa gomme ; -1,-1 laissent le placement au serveur. Au sol, les coordonnées mondiales sont 0..65535, les deux sont obligatoires et non négatives. Pas les pixels de l'écran du monde du jeu ni le point final du parcours.
- `Y` — Si le conteneur est différent de zéro, la position est À L'INTÉRIEUR de sa gomme ; -1,-1 laissent le placement au serveur. Au sol, les coordonnées mondiales sont 0..65535, les deux sont obligatoires et non négatives. Pas les pixels de l'écran du monde du jeu ni le point final du parcours.
- `Z` — La hauteur du monde posé sur le sol ; utiliser l'altitude réelle du site (plage de protocole -128..127). Dans l'exemple de conteneur, 0 est indiqué. Il ne s’agit pas d’un index de couche d’équipement.
- `DelayMS` — Délai entre les requêtes acceptées en millisecondes. En réalité, max(GrabDelay, max(0, DelayMS)); il y a aussi une attente après le dernier transfert envoyé. 350 ne signifie pas les articles 350 et ne garantit pas la confirmation dans les ms 350.

## Retour

L'enregistrement Any renvoie en fait Integer 1/TRUE si au moins une demande de transfert est acceptée, sinon 0/FALSE. Il ne s’agit pas d’un nombre d’éléments ni d’une garantie que TOUS les matchs seront reportés. Vérifiez le contenu une fois que le serveur a répondu. Une annulation d'urgence interrompt la procédure et n'exige pas le retour du FALSE.

## Comportement

- Les huit arguments sont requis. Une liste des enfants directs du conteneur d'origine est créée une seule fois ; Il n’y a pas de parcours récursif. Une fois qu'un sac est inclus dans la liste, il est déplacé comme un seul article avec son contenu, plutôt que d'être déballé.
- Prend la totalité de la pile actuelle de chaque match. La limite du nombre d'éléments ou d'unités n'est pas définie par cette commande ; pour de tels scénarios, voir [UO.MassMove](API-UO-MassMove-fr). Ignore n’est pas utilisé comme filtre supplémentaire pour cet échantillon.
- Avant chaque action, il revérifie que l'élément est toujours dans son contenant d'origine. L'interdiction d'imbriquer un conteneur dans lui-même/descendant et l'indisponibilité de l'article peuvent entraîner un saut. Une file d'attente n'est pas une transaction : les actions déjà soumises ne sont pas annulées.
- Si source=0, un source/destination identique ou une masse avec X/Y négatif renvoie 0 et signale une erreur. Le serveur détermine la résolution, la portée, la capacité et le résultat final. N'effectuez pas d'autres opérations avec des objets soulevés en même temps.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. ExecuteClientApiCompatibility

Dans la branche, MoveItems convertit huit arguments et appelle bridge.MoveItems.

Le script lui-même ne construit pas d'itinéraire et ne marche pas.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. MoveContainerItems

Sélectionne le contenu direct par type/hue ; pour chaque article disponible, demande un transfert et tolère un retard.

Compte les éléments sélectionnés et envoyés ; vers l'extérieur, MoveItems renvoie uniquement Sent > 0 sous la forme 1/0.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MoveContainerItems`.

#### 3. TryMoveItemRequest

Vérifie l'élément/la mission, récupère la pile entière et envoie DropItem.

Les coordonnées dépendent si le conteneur est serial ou ground=0.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `TryMoveItemRequest`.

Les exemples spécifient les conteneurs existants et les coordonnées explicites ; le contenu final est confirmé par les mises à jour du serveur.


## Exemples

### Récupérez l'or du coffre sélectionné dans votre sac à dos

```vb
SUB Main()
    # Ouvrez le coffre d'origine à l'avance et sélectionnez-le target.
    VAR source = ASC(UO.GetSerial("lasttarget"), 0)
    IF source = 0 OrElse source = backpack OrElse NOT UO.Exists(source) THEN
        RETURN
    END IF
    # source, gold type, any hue, backpack, auto X/Y, Z, delay ms.
    VAR sent = UO.MoveItems(source, 0x0EED, -1, backpack, -1, -1, 0, 350)
    IF sent = FALSE THEN
        UO.Print("No gold transfer request was accepted")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x0EED - type or ; -1 à ItemsColor - n'importe quel hue. -1, -1 après backpack est une position automatique dans le gump, pas dans le sol. 350 ms - le délai minimum souhaité, en tenant compte de GrabDelay. Toutes les piles d'or droites sont prises entières.

### Placez les bandages à l'endroit spécifié de la gumpa thoracique

```vb
SUB Main()
    # Ouvrez le coffre de destination et sélectionnez-le target avant de commencer.
    VAR destination = ASC(UO.GetSerial("lasttarget"), 0)
    IF destination = 0 OrElse destination = backpack OrElse NOT UO.Exists(destination) THEN
        RETURN
    END IF
    # 30,40 - coordonnées À L'INTÉRIEUR de la fenêtre destination.
    VAR sent = UO.MoveItems(backpack, 0x0E21, -1, destination, 30, 40, 0, 350)
    IF sent <> 0 THEN
        UO.Print("Transfer requested; verify the destination contents")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x0E21 - des bandages, pas le corps humain. backpack - source, destination - coffre serial. Toutes les correspondances sont envoyées à un seul point 30,40 ; le serveur peut fusionner les piles ou ajuster la position.

### Placez toutes les piles droites du type sélectionné côte à côte sur le sol.

```vb
FUNCTION DropTypeBesideMe(itemType)
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN FALSE
    END IF
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    # 0 - terre. X/Y/Z sont les coordonnées du monde, pas le gump.
    RETURN UO.MoveItems(backpack, itemType, -1, 0, x, y, z, 350)
END FUNCTION

SUB Main()
    # L'exemple présente de l'or. Avant de commencer, vérifiez la cellule libre X+1/Y.
    IF NOT DropTypeBesideMe(0x0EED) THEN
        UO.Print("No ground drop request was accepted")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- itemType spécifie le type, pas la quantité ; toutes ses piles droites sont transportées dans un sac à dos. X+1/Y/Z est un exemple de point adjacent à la même hauteur : pour une pente/un mur, sélectionnez la bonne coordonnée. L'affectation 0 est requise pour le mode mondial. TRUE ne parle que de la demande acceptée, pas du sac à dos libéré.

---

[ru](API-UO-MoveItems) · [en](API-UO-MoveItems-en) · [uk](API-UO-MoveItems-uk) · [de](API-UO-MoveItems-de) · [fr](API-UO-MoveItems-fr) · [it](API-UO-MoveItems-it) · [es](API-UO-MoveItems-es) · [zh-tw](API-UO-MoveItems-zh-tw) · [ja](API-UO-MoveItems-ja) · [ko](API-UO-MoveItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
