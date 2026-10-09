# UO.MassMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Permet un transfert de masse unique d'éléments du type sélectionné. Après Activate MassMove, faites glisser un élément approprié avec la souris : le conteneur source est déterminé à partir de celui-ci. D'autres éléments de ce type provenant de la même source suivent automatiquement. Le troisième paramètre est TYPE/Graphic, et non ID de l'élément. Tous les formulaires incluent l'attente du premier transfert manuel ; la destination explicite précise où il ira.

## Syntaxe exacte

```text
UO.MassMove() -> Unit
UO.MassMove(delay:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

## Paramètres

- `delay` — Le premier paramètre est le délai entre les demandes de transfert en millisecondes, un nombre entier allant de 0 à 2147483647. 350 signifie 0, 35 secondes. Avec 0, pas plus d’un prochain transfert n’est envoyé par image de jeu. Aucun délai n'est ajouté à GrabDelay. Une valeur négative désactive le mode et efface la file d'attente ; pour l'arrêt, la notation claire UO.MassMove() est préférée.
- `quantity` — Le deuxième paramètre est la limite TOTALE des éléments d'objet individuels (items), y compris le premier transfert manuel. Une pile/pile compte pour un item, quelle que soit la quantité à l'intérieur. 50 signifie jusqu'à 50 des piles entières ou des éléments uniques 50. La pile n'est PAS divisée à cette limite. 0 ou aucun paramètre - tous conviennent à items. Les valeurs négatives ne sont pas autorisées.
- `type` — Le troisième paramètre est le code du type d'article (Graphic/Type), un entier 0..65535, par exemple 0x0EED ou la chaîne "0x0EED" pour l'or. Il ne s'agit PAS de serial/ID ni du nom AddObject. 0 ou absence détermine le type par le premier transfert manuel. Avec un type explicite, faire glisser un autre type n'active pas la file d'attente ; Le mode continue d'attendre un élément approprié.
- `destination` — Le quatrième paramètre est la destination. Le coffre Serial (numéro/chaîne hex) ou le nom enregistré AddObject sélectionne un conteneur ; X/Y - une place à l'intérieur de sa fenêtre. backpack, self et my sélectionnent le sac à dos du personnage actuel, ainsi que les coordonnées à l'intérieur du sac à dos. ground ou 0 sélectionne le terrain : X/Y/Z - position absolue sur la carte, les trois paramètres sont requis. lastcontainer - dernier conteneur ouvert ; lastobject, lasttarget, lastcorpse, finditem, laststatus sont valides s'ils pointent vers un conteneur disponible. receiving et catchbag sélectionnent le conteneur SetCatchBag installé, et s'il n'est pas installé, le sac à dos. self/my signifie ici exactement le sac à dos, bien que GetX(self) lit la position du personnage. Les noms sont comparés sans tenir compte de la casse ; un nom inconnu ou pas encore défini donne une erreur plutôt que de laisser tomber l'objet au sol. Sans destination, l'emplacement est mémorisé dès la première réinitialisation manuelle : vous pouvez déposer l'échantillon soit à l'intérieur du conteneur, soit au sol. Pour la terre, le monde X/Y/Z de la première réinitialisation est mémorisé.
- `x` — Cinquième paramètre. Pour un conteneur, les coordonnées à l'intérieur du conteneur ; -1 ou 65535 signifie placement automatique. Pour le sol - les coordonnées cartographiques absolues, de 0 à 65535. Pour un formulaire sans X/Y/Z, -1 est utilisé dans le conteneur explicite.
- `y` — Sixième paramètre. Pour un conteneur - les coordonnées à l'intérieur du conteneur, -1/65535 pour le placement automatique ; pour le sol - la coordonnée cartographique absolue 0..65535. Pour un formulaire sans coordonnées dans un conteneur explicite, -1 est utilisé.
- `z` — Le septième paramètre est la hauteur de destination, entier -128..127. Le conteneur contient généralement 0 ; au sol indiquent la hauteur réelle. Dans la forme abrégée, la hauteur et X/Y sont issus du transfert manuel.

## Retour

Unit : aucune valeur. Activate MassMove signifie activer l'attente de transfert manuel. La ligne totale indique le nombre de items individuels pour lesquels des demandes ont été envoyées, y compris la première. La pile est considérée comme un item ; le résultat ne confirme pas l'acceptation de chaque demande par le serveur.

## Comportement

- Formulaires enregistrés avec les arguments 0, 1, 2, 3, 4 et 7. X/Y/Z ne peuvent être spécifiés qu’ensemble. Les formulaires avec des arguments 5, 6 ou 8 ne sont pas pris en charge. Commande : delay, quantity, type, destination, x, y, z.
- UO.MassMove(350, 0) et la commande de console massmove 350 0 activent le mode. Avec le préfixe client standard dans le chat du jeu, entrez ,massmove 350 0. Une commande peut être affectée à une touche grâce à l'action de la macro Basic Command.
- Activez le mode de capture de la souris AVANT. Le premier transfert manuel compte pour un item : la totalité de la pile de 1000 est transférée et ne consomme qu'un seul espace de la limite 50. Le mode activé prend des piles complètes sans boîte de dialogue fractionnée. Si une partie de la pile a été prélevée avant inclusion, le transfert est refusé : remettez la partie et recommencez.
- Une activation fait référence à un transfert manuel. Après avoir sélectionné un échantillon, le mode de sélection s'éteint ; la file d'attente restante est traitée automatiquement. Le simple fait d’appeler MoveItem à partir d’un autre script ne compte pas comme une sélection manuelle d’échantillons.
- Le type Graphic est comparé. La couleur n'est pas filtrée dans cette commande. Seul le contenu direct du conteneur source est traité ; Les sacs fermés ne s'ouvrent pas. Les nouveaux éléments qui apparaissent après la création de la file d'attente n'y sont pas ajoutés. Si l'échantillon reposait au sol, les objets chargés du même type dans le rayon de capture sont pris en compte.
- La quantité est la limite supérieure des demandes. La commande ne réessaye pas automatiquement les transferts rejetés par le serveur. Si le serveur tombe en panne, la destination n'est pas disponible, le personnage meurt ou s'il est impossible de prendre l'élément suivant, l'opération est terminée. Lorsque le curseur est occupé, la file d'attente attend jusqu'à 5 secondes pour se libérer.
- UO.MassMove() désactive le mode et annule la file d'attente restante. UO.TerminateAll() et la sortie du personnage l'annulent également. Une demande déjà envoyée n'est pas annulée par annulation. La file d'attente est exécutée par le client après le retour de la commande ; la ligne suivante du script ne signifie pas que le serveur a déjà terminé le transfert.
- Pour migrer complètement différents types de contenu, utilisez EmptyContainer. Pour transférer un élément spécifique - MoveItem. Les huit arguments source, type, color, destination, x, y, z, delay font référence à MoveItems et non à MassMove.
- Appeler correctement et à plusieurs reprises la même commande, alors que le mode attend toujours le premier glissement de la souris, désactive l'attente : Deactivate MassMove/MassPriceMove apparaît directement dans la fenêtre de jeu. L'appel suivant réactive le mode. Après le premier transfert, utilisez le formulaire sans argument pour arrêter la file d'attente restante. Les demandes déjà envoyées ne sont pas annulées.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Permet un transfert de masse unique d'éléments du type sélectionné. Après Activate MassMove, faites glisser un élément approprié avec la souris : le conteneur source est déterminé à partir de celui-ci. D'autres éléments de ce type provenant de la même source suivent automatiquement. Le troisième paramètre est TYPE/Graphic, et non ID de l'élément. Tous les formulaires incluent l'attente du premier transfert manuel ; la destination explicite précise où il ira.

Formulaires enregistrés :
```text
UO.MassMove() -> Unit
UO.MassMove(delay:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

Formulaires enregistrés avec les arguments 0, 1, 2, 3, 4 et 7. X/Y/Z ne peuvent être spécifiés qu’ensemble. Les formulaires avec des arguments 5, 6 ou 8 ne sont pas pris en charge. Commande : delay, quantity, type, destination, x, y, z.

Fragment testé C# :
```csharp
case "massmove":
                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);
                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),
                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,
                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,
                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,
                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,
                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,
                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);
                    break;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. MassMove

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

UO.MassMove(350, 0) et la commande de console massmove 350 0 activent le mode. Avec le préfixe client standard dans le chat du jeu, entrez ,massmove 350 0. Une commande peut être affectée à une touche via la macro-action Basic Command.

Fragment testé C# :
```csharp
public void MassMove(int delayMs, int quantity, int type, int destination, int x, int y, int z)
            => Invoke(() => _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `MassMove`.

Unit : aucune valeur. Activate MassMove signifie activer l'attente de transfert manuel. La ligne totale indique le nombre de items individuels pour lesquels des demandes ont été envoyées, y compris la première. La pile est considérée comme un item ; le résultat ne confirme pas l'acceptation de chaque demande par le serveur.


## Exemples

### Activer le glisser de la souris sans limite

```vb
# Activer le glisser de la souris sans limite
#
# Permet un transfert de masse unique d'éléments du type sélectionné. Après Activate MassMove
# faites glisser un élément approprié avec la souris : le conteneur initial est déterminé à partir de celui-ci. Le reste
# les éléments de ce type provenant de la même source suivent automatiquement. Troisième paramètre -
# TYPE/Graphic, pas l'article ID. Tous les formulaires incluent l'attente du premier transfert manuel ; explicite
# la destination détermine où il ira.
#
# Unit : aucune valeur. Activate MassMove signifie activer l'attente de transfert manuel. Finale
# La ligne indique le nombre de items individuels pour lesquels des demandes ont été envoyées, y compris la première. Pile
# compte pour un item ; le résultat ne confirme pas l'acceptation de chaque demande par le serveur.

# delay=350 : les requêtes suivantes sont séparées par au moins 350 ms. quantity=0 : top personnalisé
# il n'y a pas de limite.
# type, destination et X/Y/Z ne sont pas transmis. Après Activate MassMove, faites glisser l'échantillon du sac vers
# coffre : le type et la source en sont tirés, la destination - de l'emplacement de déversement.
# Si l'échantillon est de l'or, les piles d'or chargées du même conteneur d'origine sont déplacées.
# Les objets d'autres types restent. Print explique uniquement l'action manuelle ultérieure.

SUB SortGold()
    UO.MassMove(350, 0)
    UO.Print('Drag one sample item to the destination container')
END SUB
```

**Explication des paramètres et du déroulement:**

- delay=350 : les requêtes suivantes sont séparées par au moins 350 ms. quantity=0 : il n'y a pas de limite supérieure d'utilisateurs.
- type, destination et X/Y/Z ne sont pas transmis. Après Activate MassMove, faites glisser l'échantillon du sac vers le coffre : le type et la source en sont extraits, la destination est celle du lieu de dépôt.
- Si l'échantillon est de l'or, les piles d'or chargées du même conteneur d'origine sont déplacées. Les objets d'autres types restent. Print explique uniquement l'action manuelle ultérieure.

### Déplacer des piles entières 50 de 100

```vb
# Déplacer des piles entières 50 de 100
#
# Permet un transfert de masse unique d'éléments du type sélectionné. Après Activate MassMove
# faites glisser un élément approprié avec la souris : le conteneur initial est déterminé à partir de celui-ci. Le reste
# les éléments de ce type provenant de la même source suivent automatiquement. Troisième paramètre -
# TYPE/Graphic, pas l'article ID. Tous les formulaires incluent l'attente du premier transfert manuel ; explicite
# la destination détermine où il ira.
#
# Unit : aucune valeur. Activate MassMove signifie activer l'attente de transfert manuel. Finale
# La ligne indique le nombre de items individuels pour lesquels des demandes ont été envoyées, y compris la première. Pile
# compte pour un item ; le résultat ne confirme pas l'acceptation de chaque demande par le serveur.

# delay définit 350 ms. total est passé au deuxième paramètre quantity et limite l'opération ENTIÈRE
# 50 distinct items.
# Si la source contient des stacks 100 du même type, l'intégralité des stacks 50 sera transférée : la première
# manuel et également 49. Chaque pile peut contenir un montant différent ; cela n'affecte pas le compteur. Si
# Ce sont des articles uniques, les articles uniques 50 sont transportés.
# Il n'y a pas d'autres options : la première capture et l'affectation sont sélectionnées par la souris après appel.

SUB MoveFifty()
    VAR delay = 350
    VAR total = 50
    UO.MassMove(delay, total)
END SUB
```

**Explication des paramètres et du déroulement:**

- delay définit 350 ms. total est transmis au deuxième paramètre quantity et limite le fonctionnement ENTIER de 50 à un items individuel.
- Si la source contient des stacks 100 du même type, toutes les stacks 50 seront transférées : la première manuelle et une autre 49. Chaque pile peut contenir un montant différent ; cela n'affecte pas le compteur. S'il s'agit d'articles uniques, les articles uniques 50 sont transférés.
- Il n'y a pas d'autres options : la première capture et l'affectation sont sélectionnées par la souris après appel.

### Sélectionnez le type d'or et réglez le coffre à l'avance

```vb
# Sélectionnez le type d'or et réglez le coffre à l'avance
#
# Permet un transfert de masse unique d'éléments du type sélectionné. Après Activate MassMove
# faites glisser un élément approprié avec la souris : le conteneur initial est déterminé à partir de celui-ci. Le reste
# les éléments de ce type provenant de la même source suivent automatiquement. Troisième paramètre -
# TYPE/Graphic, pas l'article ID. Tous les formulaires incluent l'attente du premier transfert manuel ; explicite
# la destination détermine où il ira.
#
# Unit : aucune valeur. Activate MassMove signifie activer l'attente de transfert manuel. Finale
# La ligne indique le nombre de items individuels pour lesquels des demandes ont été envoyées, y compris la première. Pile
# compte pour un item ; le résultat ne confirme pas l'acceptation de chaque demande par le serveur.

# goldType - TYPE or, pas ID une pile séparée. AddObject enregistre le coffre serial dans chest ;
# remplacez 0x40005678 par votre ID.
# delay=350 ms, quantity=50 individuel items, type=0x0EED, destination=chest. La limite comprend
# la première pile et plus de 49 ; le tout.
# x=-1 et y=-1 définissent le placement automatique dans la poitrine, z=0. Ce sont tous les sept paramètres.
# La file d'attente commencera après avoir fait glisser manuellement l'or. Son sac d'origine deviendra la source.
# Un chest explicite remplace l'emplacement de réinitialisation de la souris ; un élément d'un autre type ne démarre pas la file d'attente.

SUB MoveGoldToChest()
    VAR goldType = '0x0EED'
    UO.AddObject('chest', '0x40005678')
    UO.MassMove(350, 50, goldType, 'chest', -1, -1, 0)
    UO.Print('Now drag one gold stack from the source bag')
END SUB
```

**Explication des paramètres et du déroulement:**

- goldType - TYPE or, pas ID une pile séparée. AddObject enregistre le coffre serial dans chest ; remplacez 0x40005678 par votre ID.
- delay=350 ms, quantity=50 individuel items, type=0x0EED, destination=chest. La limite inclut la première pile et pas plus de 49 ; le tout.
- x=-1 et y=-1 définissent le placement automatique dans la poitrine, z=0. Ce sont tous les sept paramètres.
- La file d'attente commencera après avoir fait glisser manuellement l'or. Son sac d'origine deviendra la source. Un chest explicite remplace l'emplacement de réinitialisation de la souris ; un élément d'un autre type ne démarre pas la file d'attente.

### Sélectionnez un échantillon avec la souris, mais réglez le terrain à l'avance

```vb
# Sélectionnez un échantillon avec la souris, mais réglez le terrain à l'avance
#
# Permet un transfert de masse unique d'éléments du type sélectionné. Après Activate MassMove
# faites glisser un élément approprié avec la souris : le conteneur initial est déterminé à partir de celui-ci. Le reste
# les éléments de ce type provenant de la même source suivent automatiquement. Troisième paramètre -
# TYPE/Graphic, pas l'article ID. Tous les formulaires incluent l'attente du premier transfert manuel ; explicite
# la destination détermine où il ira.
#
# Unit : aucune valeur. Activate MassMove signifie activer l'attente de transfert manuel. Finale
# La ligne indique le nombre de items individuels pour lesquels des demandes ont été envoyées, y compris la première. Pile
# compte pour un item ; le résultat ne confirme pas l'acceptation de chaque demande par le serveur.

# delay=350 ms, quantity=0 - tous conviennent à items. type=0 reprend le type du futur manuel
# transfert.
# destination=0 signifie terre, donc le triple complet x,y,z est indiqué. GetX/GetY/GetZ ici
# renvoie la position actuelle du personnage.
# Après avoir appelé, récupérez et déposez l'échantillon avec la souris. L'équipe l'enverra et le reste conviendra
# items aux coordonnées spécifiées, même si la souris était sur le conteneur. Vérifications du serveur
# disponibilité des terres.

SUB MoveToGround()
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    UO.MassMove(350, 0, 0, 0, x, y, z)
END SUB
```

**Explication des paramètres et du déroulement:**

- delay=350 ms, quantity=0 - tous conviennent à items. type=0 reprend le type du futur transfert manuel.
- destination=0 signifie terre, donc le triple complet x,y,z est indiqué. GetX/GetY/GetZ renvoie ici la position actuelle du personnage.
- Après avoir appelé, récupérez et déposez l'échantillon avec la souris. La commande l'enverra ainsi que les autres items correspondants aux coordonnées spécifiées, même si la souris était sur le conteneur. Le serveur vérifie la disponibilité du terrain.

### Transportez jusqu'à dix objets d'un type connu dans un sac à dos

```vb
# Transportez jusqu'à dix objets d'un type connu dans un sac à dos
#
# Permet un transfert de masse unique d'éléments du type sélectionné. Après Activate MassMove
# faites glisser un élément approprié avec la souris : le conteneur initial est déterminé à partir de celui-ci. Le reste
# les éléments de ce type provenant de la même source suivent automatiquement. Troisième paramètre -
# TYPE/Graphic, pas l'article ID. Tous les formulaires incluent l'attente du premier transfert manuel ; explicite
# la destination détermine où il ira.
#
# Unit : aucune valeur. Activate MassMove signifie activer l'attente de transfert manuel. Finale
# La ligne indique le nombre de items individuels pour lesquels des demandes ont été envoyées, y compris la première. Pile
# compte pour un item ; le résultat ne confirme pas l'acceptation de chaque demande par le serveur.

# delay=500 - une demi-seconde ; quantity=10 - dix éléments/piles individuels pour l'ensemble de l'opération.
# type=0x0F7A - type graphique de l'élément. Veuillez indiquer votre type ; numéro de série de l'espèce 0x40001234 ici
# inacceptable.
# destination=backpack — sac à dos du personnage. Les coordonnées ne sont pas transmises, donc à l'intérieur
# x=-1, y=-1, z=0 sont utilisés.
# La source est sélectionnée en transférant d'abord manuellement un élément approprié. Si la source est déjà un sac à dos,
# choisissez un sac de source différente pour un transport utile.

SUB MoveTenToBackpack()
    UO.MassMove(500, 10, '0x0F7A', 'backpack')
    UO.Print('Drag one matching item from the source chest')
END SUB
```

**Explication des paramètres et du déroulement:**

- delay=500 - une demi-seconde ; quantity=10 - dix éléments/piles individuels pour l'ensemble de l'opération.
- type=0x0F7A - type graphique de l'élément. Veuillez indiquer votre type ; Le numéro de série du formulaire 0x40001234 n’est pas autorisé ici.
- destination=backpack — sac à dos du personnage. Les coordonnées ne sont pas transmises, donc x=-1, y=-1, z=0 sont utilisés à l'intérieur.
- La source est sélectionnée en transférant d'abord manuellement un élément approprié. Si la source est déjà un sac à dos, choisissez un autre sac source pour un transport utile.

### Arrêter le transfert restant

```text
UO.MassMove()
```

**Explication des paramètres et du déroulement:**

- Aucun argument : ce formulaire est spécifiquement conçu pour désactiver le mode et annuler la file d'attente.
- Attribuez une chaîne à une clé distincte via Basic Command. Pour arrêter d'autres procédures en même temps, utilisez UO.TerminateAll().
- Les requêtes déjà envoyées au serveur ne sont pas rappelées. Le mode arrêté ne redémarre pas automatiquement après le prochain glissement manuel.

### Sélectionnez un endroit à l'intérieur du coffre en fonction d'un objet qui s'y trouve déjà

```vb
# Sélectionnez un endroit à l'intérieur du coffre en fonction d'un objet qui s'y trouve déjà
#
# Permet un transfert de masse unique d'éléments du type sélectionné. Après Activate MassMove
# faites glisser un élément approprié avec la souris : le conteneur initial est déterminé à partir de celui-ci. Le reste
# les éléments de ce type provenant de la même source suivent automatiquement. Troisième paramètre -
# TYPE/Graphic, pas l'article ID. Tous les formulaires incluent l'attente du premier transfert manuel ; explicite
# la destination détermine où il ira.
#
# Unit : aucune valeur. Activate MassMove signifie activer l'attente de transfert manuel. Finale
# La ligne indique le nombre de items individuels pour lesquels des demandes ont été envoyées, y compris la première. Pile
# compte pour un item ; le résultat ne confirme pas l'acceptation de chaque demande par le serveur.

# Tout d’abord, placez manuellement l’objet à l’emplacement souhaité dans le coffre. Le premier AddObject choisit lui-même le coffre
# et l'enregistre ID dans chest. Le second sélectionne l'élément qu'il contient et stocke ID dans
# position_sample.
# GetX/GetY pour un élément à l'intérieur d'un conteneur renvoie ses coordonnées à l'intérieur de ce conteneur.
# Ils ne dépendent pas de l'endroit où se trouve la fenêtre du coffre sur l'écran.
# delay=350 ms, quantity=50 entier items, type=0 est déterminé par un futur transfert manuel depuis
# source, destination=chest.
# x et y définissent l'emplacement sélectionné à l'intérieur du coffre, ce dernier z=0. L'article position_sample sert
# coordonnées en lecture seule ; la source et le type transporté sont déterminés par un manuel ultérieur
# transfert.
# Pour un sac à dos, remplacez chest par backpack ou self. Pour utilisation au sol ground et coordonnées
# cartes, par exemple UO.GetX(), UO.GetY(), UO.GetZ() sans arguments pour la position actuelle du personnage.

SUB CopyContainerPosition()
    UO.Print('Select the destination chest')
    UO.AddObject('chest')
    UO.Print('Select an item already at the desired position inside that chest')
    UO.AddObject('position_sample')
    VAR x = UO.GetX('position_sample')
    VAR y = UO.GetY('position_sample')
    UO.MassMove(350, 50, 0, 'chest', x, y, 0)
    UO.Print('Drag one source item to start the transfer')
END SUB
```

**Explication des paramètres et du déroulement:**

- Tout d’abord, placez manuellement l’objet à l’emplacement souhaité dans le coffre. Le premier AddObject sélectionne lui-même le coffre et le stocke ID dans chest. Le second sélectionne l'élément qu'il contient et stocke ID dans position_sample.
- GetX/GetY pour un élément à l'intérieur d'un conteneur renvoie ses coordonnées à l'intérieur de ce conteneur. Ils ne dépendent pas de l'endroit où se trouve la fenêtre du coffre sur l'écran.
- delay=350 ms, quantity=50 entier items, type=0 est déterminé par un futur transfert manuel depuis la source, destination=chest.
- x et y définissent l'emplacement sélectionné à l'intérieur du coffre, ce dernier z=0. L'élément position_sample est utilisé uniquement pour la lecture des coordonnées ; la source et le type à migrer sont déterminés par une migration manuelle ultérieure.
- Pour un sac à dos, remplacez chest par backpack ou self. Pour le terrain, utilisez ground et les coordonnées cartographiques telles que UO.GetX(), UO.GetY(), UO.GetZ() sans arguments pour la position actuelle du personnage.

### De la poitrine au sol : sélectionnez l'emplacement avec la souris

```vb
# De la poitrine au sol : sélectionnez l'emplacement avec la souris
#
# Permet un transfert de masse unique d'éléments du type sélectionné. Après Activate MassMove
# faites glisser un élément approprié avec la souris : le conteneur initial est déterminé à partir de celui-ci. Le reste
# les éléments de ce type provenant de la même source suivent automatiquement. Troisième paramètre -
# TYPE/Graphic, pas l'article ID. Tous les formulaires incluent l'attente du premier transfert manuel ; explicite
# la destination détermine où il ira.
#
# Unit : aucune valeur. Activate MassMove signifie activer l'attente de transfert manuel. Finale
# La ligne indique le nombre de items individuels pour lesquels des demandes ont été envoyées, y compris la première. Pile
# compte pour un item ; le résultat ne confirme pas l'acceptation de chaque demande par le serveur.

# delay=350 - au moins 350 ms entre les requêtes suivantes. quantity=50 - jusqu'à 50 individuel
# items/piles entières, y compris l'échantillon ; ce ne sont pas des unités 50 provenant d'une seule pile.
# Après Activate MassMove, prenez l'objet dans le coffre ouvert et posez-le au sol avec la souris. Son type
# et le coffre d'origine sont déterminés par l'échantillon ; les destinations mondiales X/Y/Z sont mémorisées localement
# cette réinitialisation.
# Les objets chargés restants du même type dans ce coffre sont envoyés au même point
# terre. Le contenu des sacs emboîtés et autres types n'est pas affecté. Pour tous les items appropriés
# Au lieu de 50, saisissez 0.
# MassMove n’a pas de valeur de retour. La procédure se termine après avoir activé le mode, allumez
# continue de travailler chez le client. Le message final compte les requêtes envoyées, pas
# confirmation du serveur. Pour annuler la file d'attente restante, appelez UO.MassMove().

SUB ChestToGroundByMouse()
    ' Arm the mode before picking up the first item.
    UO.MassMove(350, 50)
    ' Drag one stack from the chest onto a nearby world tile.
    UO.Print('Drag one item from the chest onto the ground')
END SUB
```

**Explication des paramètres et du déroulement:**

- delay=350 - au moins 350 ms entre les requêtes suivantes. quantity=50 - jusqu'à 50 items individuelles/piles entières, y compris un échantillon ; ce ne sont pas des unités 50 provenant d'une seule pile.
- Après Activate MassMove, prenez l'objet dans le coffre ouvert et posez-le au sol avec la souris. Son type et sa poitrine originale sont déterminés par le motif ; Les destinations mondiales X/Y/Z sont mémorisées à l'emplacement de cette réinitialisation.
- Les objets chargés restants du même type dans ce coffre sont envoyés au même point au sol. Le contenu des sacs emboîtés et autres types n'est pas affecté. Pour tous les items applicables, remplacez 50 par 0.
- MassMove n’a pas de valeur de retour. La procédure se termine une fois le mode activé, la file d'attente continue de fonctionner dans le client. Le message final compte les demandes envoyées, pas les confirmations du serveur. Pour annuler la file d'attente restante, appelez UO.MassMove().

---

[ru](API-UO-MassMove) · [en](API-UO-MassMove-en) · [uk](API-UO-MassMove-uk) · [de](API-UO-MassMove-de) · [fr](API-UO-MassMove-fr) · [it](API-UO-MassMove-it) · [es](API-UO-MassMove-es) · [zh-tw](API-UO-MassMove-zh-tw) · [ja](API-UO-MassMove-ja) · [ko](API-UO-MassMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
