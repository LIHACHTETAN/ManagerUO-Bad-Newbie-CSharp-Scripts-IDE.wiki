# UO.AddType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Stocke un nom convivial pour le type graphique d'un objet ou d'un corps mobile. Par exemple, après UO.AddType("bandage", 0x0E21), vous pouvez rechercher ou utiliser des bandages via le nom "bandage" sans répéter le chiffre type sur chaque ligne. Il s'agit d'un paramètre de mappage nom → Graphic, qui ne crée pas d'élément ni ne mémorise un ID spécifique.

## Syntaxe exacte

```text
UO.AddType(name:Any) -> Unit
UO.AddType(name:Any, type:Any) -> Unit
```

## Paramètres

- `name` — La chaîne requise entre guillemets est le nom de votre type. Les espaces de bord sont supprimés, la casse n'est pas importante : "Bandage" et "bandage" forment une seule entrée. Chaîne vide, nom numérique, mot any, caractère | et les caractères de contrôle sont interdits. Il s'agit d'une valeur de paramètre, pas d'une nouvelle variable ou d'une commande UO : les appels ultérieurs nécessitent également des guillemets.
- `type` — Integer 0..65535 en option : Graphic/type, par exemple 0x0E21 ou 3617. Une chaîne avec un nombre décimal/hexadécimal ou le nom d'un type déjà enregistré est acceptable ; ce dernier copie son numéro actuel, ne crée pas de lien entre les noms. Les ID de la forme 0x40001001, les nombres négatifs, les fractions et les noms inconnus ne sont pas acceptés. S'il n'y a pas d'argument, un curseur de sélection apparaît : cliquez sur l'élément chargé, y compris à l'intérieur du conteneur, ou mobile. Le Graphic de l'objet sélectionné est enregistré ; la surface au sol et les carreaux statiques ne conviennent pas.

## Retour

Unit - Il n'y a pas de valeur de retour. Écrivez sur une ligne séparée, sans VAR result = et sans comparaison avec True/1. La commande ne renvoie pas le type, le serial sélectionné ni un indicateur de réussite. Lors de l'annulation avec la souris, l'ancienne entrée est conservée ; s'il n'y avait pas de nom auparavant, il reste indéfini. La ligne suivante du script s'exécute après une annulation normale, donc ne déclenchez pas automatiquement l'action en supposant que l'utilisateur a définitivement sélectionné un nouvel élément.

## Comportement

- La forme AddType(name, type) stocke le numéro immédiatement, sans curseur et sans action réseau. Une répétition du même nom remplace son type. Une valeur erronée ne détruit pas l'entrée précédente. Le formulaire AddType(name) est en attente de sélection ; Esc, le remplacement du curseur par une autre action ou une cible inappropriée laisse l'entrée inchangée. L'arrêt forcé du script interrompt l'attente et libère uniquement le curseur qui lui appartient.
- Les noms de types sont séparés de AddObject : le même mot peut représenter type dans FindType et serial dans UseObject. AddType("supply", 0x0E21) ne rend pas UseObject("supply") valide à lui seul. Pour un article spécifique, utilisez AddObject/GetSerial ; pour une famille d'articles - AddType et paramètre type.
- Les noms sont résolus dans les paramètres type pour FindType (toutes les formes), FindTypeEx, FindTypesArrayEx, FindList, FindNotoriety, GetWorldItems, UseType, UseFromGround, Count, CountGround, CountEx, EquipT, WaitTargetType, WaitTargetGround et WaitTargetObjectType. Dans les masques de types GetMobiles/FindAnyType/WaitTarget, vous pouvez combiner les noms via | ou tableau ; les règles notoriety restent distinctes. Les mots human/near et autres filtres FindMobile ne sont pas remplacés.
- Les options graphiques MassMove, MassPriceMove, AllPrice, MoveItems, AddIgnoreList/DeleteIgnoreList, SetBadObject, WaitTargetTile, Target complet, GetStaticArt et Morph sont également prises en charge. Ceci ne remplace aucun argument numérique : quantité, prix, couleur, couche, coordonnées, distance, serial et Basic GetType ne lisent pas ce tableau. Wildcard -1 et 0xFFFF dans les commandes de recherche conservent leur propre signification ; AddType ne modifie pas les conditions de recherche.
- Seul Graphic est enregistré, sans couleur, quantité, conteneur, nom d'élément, calque ou propriétés. Deux éléments du même type et de couleurs différentes nécessitent un color distinct dans la recherche. L'entrée ne confirme pas que l'élément existe actuellement, qu'il est disponible ou que le serveur autorisera l'action.
- Dans le client, le tableau fait référence à l'état actuel Basic de ce profil et est inclus dans la sauvegarde normale du profil. Un nouveau profil propre ne reçoit pas les noms des autres personnes. Les noms sont disponibles pour les scripts qui utilisent cet état ; Le dictionnaire est protégé lors de la lecture et de l'écriture simultanées. Les anciennes entrées correctes AddType avec un numéro sont transférées automatiquement ; l'ancienne entrée de nom uniquement ne contenait pas le type sélectionné et ne peut pas être restaurée.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. ExecuteLegacyManualAlias

Traite exactement une ou deux positions de AddType et les transfère vers AddType.

La commande renvoie Unit ; n'ajoute plus les lignes inutilisées à une liste commune.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. AddType

Vérifie la chaîne name. Dans la deuxième forme, il permet un numéro/nom prêt ; le premier demande IApiTypeSelectionBridge.SelectType.

Enregistre l'entrée uniquement après une valeur ou une sélection correcte. L'annulation n'efface pas le Graphic précédent.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `AddType`.

#### 3. SelectType

Utilise SelectObject avec le curseur appartenant à la requête. Lit Graphic de l'objet vivant sélectionné Entity sur le flux de jeu.

Renvoie nullable Integer : Graphic ou pas de choix. Il s'agit d'un résultat interne et non d'un résultat UO.AddType.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SelectType`.

#### 4. ResolveType

Dans des paramètres spécifiques, type recherche d'abord le nom de chaîne dans state.Types, sinon utilise une conversion numérique.

Renvoie Graphic. Ne modifie pas la conversion générale des nombres, les fonctions serial et Basic.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ResolveType`.

#### 5. ParseTypeMask

Autorise les noms à l'intérieur des chaînes avec | et les tableaux, puis applique l'analyse du masque existant.

Ne mélange pas la table de types avec notoriety ; le masque inconnu ne se transforme pas en une recherche de tous les objets.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseTypeMask`.

Les noms sont résolus dans les options graphiques, puis les règles normales de la commande correspondante s'appliquent. Créer un nom n'effectue pas d'action de jeu.


## Exemples

### Ramassez une pile d'or trouvée

```vb
SUB Main()
    # Le nom fait référence au type de toutes ces piles, pas à un seul ID.
    UO.AddType("gold_stack", 0x0EED)
    VAR item = UO.FindType("gold_stack", -1, "ground", 2)
    IF item = "" THEN
        UO.Print("No loaded gold stack within 2 tiles")
        RETURN
    END IF
    # 0 signifie la pile entière ; le résultat de la recherche est un serial spécifique.
    VAR moved = UO.MoveItem(item, 0, "backpack")
    IF moved = 0 THEN
        UO.Print("Move request failed")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- gold_stack - nom ; 0x0EED - Graphic or. FindType : -1 - n'importe quelle couleur, ground - terre, 2 - rayon de recherche. La chaîne serial ou une chaîne vide est renvoyée.
- MoveItem reçoit les serial, 0 trouvés pour la pile entière et backpack comme destination. Il s'agit d'une pile, pas de toutes les piles du rayon. La disponibilité du transfert et le résultat réel dépendent du serveur ; la définition de type elle-même ne contient rien.

### Utilisez le pansement uniquement si votre santé est mauvaise

```vb
SUB Main()
    UO.AddType("bandage", "0x0E21")
    IF UO.Life() >= UO.MaxHP() THEN
        RETURN
    END IF
    VAR bandage = UO.FindType("bandage", -1, "backpack", -1, TRUE)
    IF bandage = "" THEN
        UO.Print("No loaded bandages in backpack")
        RETURN
    END IF
    # C'est d'abord au tour de self, puis d'utiliser l'objet trouvé.
    UO.WaitTargetObject("self")
    UO.UseObject(bandage)
END SUB
```

**Explication des paramètres et du déroulement:**

- Le numéro de chaîne 0x0E21 est stocké sous la forme Integer Graphic. Life/MaxHP compare le caractère HP. FindType recherche récursivement n'importe quelle couleur dans le sac à dos ; -1 à distance utilise un comportement de recherche standard.
- self est le but de l'application, bandage après FindType est une variable avec serial. La file d'attente de la cible est préparée avant d'utiliser l'élément. Le script envoie l'utilisation et n'affirme pas que le traitement est déjà terminé ; Les règles de minuterie/traitement dépendent du serveur.

### Attribuez votre outil à la souris, appliquez-le comme une procédure distincte

```vb
SUB Main()
    # Le seul paramètre ici est de cliquer sur l'outil dans le conteneur.
    # Esc conserve la même affectation ; il n'y a pas d'action automatique.
    UO.AddType("my_tool")
END SUB

SUB UseSavedTool()
    # Exécutez séparément après avoir configuré avec succès my_tool.
    VAR used = UO.UseType("my_tool", -1, "backpack")
    IF used = 0 THEN
        UO.Print("No matching loaded tool in backpack")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Main répertorie uniquement name, le curseur s'ouvre donc. Le type d'outil est enregistré, pas son ID ni sa couleur. UseSavedTool est une procédure autonome normale BASIC, pas une commande intégrée.
- UseType recherche une instance d'un type enregistré de n'importe quelle couleur dans le sac à dos et l'utilise ; renvoie Integer serial ou 0 s'il est manquant. Si le nom n'a jamais été défini, il s'agit d'une erreur d'argument et non du résultat de 0. Après la désaffectation, Main n'appelle pas UseSavedTool.

---

[ru](API-UO-AddType) · [en](API-UO-AddType-en) · [uk](API-UO-AddType-uk) · [de](API-UO-AddType-de) · [fr](API-UO-AddType-fr) · [it](API-UO-AddType-it) · [es](API-UO-AddType-es) · [zh-tw](API-UO-AddType-zh-tw) · [ja](API-UO-AddType-ja) · [ko](API-UO-AddType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
