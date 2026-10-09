# UO.GetPathArray3D

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Calcule un tableau du chemin complet entre deux points dans le monde avec contrôle de la hauteur et filtres supplémentaires.

## Syntaxe exacte

```text
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any, allowDoors:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any, allowDoors:Any, allowDiagonal:Any) -> Array
```

## Paramètres

- `startX` — Monde initial X, 0..65535.
- `startY` — Monde initial Y, 0..65535.
- `startZ` — Hauteur initiale -128..127.
- `finishX` — Monde cible X, 0..65535.
- `finishY` — Monde cible Y, 0..65535.
- `finishZ` — Hauteur cible -128..127.
- `map` — Numéro de la carte actuellement chargée, par exemple UO.WorldNum(). L'autre carte donne un tableau vide comprenant le X/Y/Z correspondant.
- `accuracyXY` — Tolérance pour X et Y dans les cellules : les deux écarts doivent y correspondre. La valeur est limitée à la plage 0..20 ; 0 nécessite exactement X/Y.
- `accuracyZ` — Tolérance de hauteur : abs (Z réel - Z requis), limitée par 0..255. Zéro nécessite une altitude précise ; 255 désactive pratiquement la limitation de Z.
- `run` — Drapeau de course compatible obligatoire. La requête ne bouge rien ; sous cette forme, Optimized est toujours TRUE, donc run ne modifie pas la séquence de cellules ni le nombre d'étapes.
- `maxSteps` — Une limite facultative sur le nombre de bords de chemin, sans point de départ. 0/négatif/absent utilise la limite générale 4096. Les cellules sont comptées ici, contrairement aux changements observés dans NewMoveXY.
- `maxDistance` — Une limite facultative sur la distance initiale max(abs(dx),abs(dy)) jusqu'à la cible. 0/absence le désactive. Il ne s'agit pas de l'écart autorisé lors du parcours ni de la longueur du chemin trouvé.
- `avoidMobiles` — TRUE exclut les caractères chargés X/Y, à l'exception de self, par instantané au début de l'appel ; La hauteur de ce filtre n'est pas prise en compte. FALSE par défaut. Le contrôle normal de dédouanement du client s’applique toujours.
- `avoidStatics` — TRUE exclut une cellule avec une entrée static, même une cellule praticable ou à une altitude différente. FALSE par défaut. Il s’agit d’un filtre strict, et pas seulement d’une interdiction des murs infranchissables.
- `allowDoors` — TRUE permet un chemin provisoire à travers une tuile de porte trouvée, même si une porte fermée échoue à un contrôle normal. La valeur par défaut est FALSE. La porte ne s'ouvre pas ; l'accès, Z et la perméabilité lors de l'exécution doivent être à nouveau vérifiés.
- `allowDiagonal` — TRUE/absence permet huit directions avec vérification d'angle ; FALSE - seulement quatre directions vers l'avant.

## Retour

Array à partir des enregistrements `[x,y,z]`, chaque champ est Integer. `[0]` du tableau externe est le point de départ ; la dernière entrée se situe dans la tolérance cible spécifiée. Le nombre de pas est égal à GetArrayLength(path)-1 uniquement pour un tableau non vide. Un tableau `[]` vide signifie que le chemin valide complet n'a pas été obtenu (cible/carte inaccessible, restrictions ou limite de recherche). Si le point de départ convient déjà, un enregistrement est renvoyé et le nombre d'étapes est 0. Le chemin partiel n'est pas renvoyé.

## Comportement

- L'équipe calcule uniquement l'itinéraire ; il ne démarre pas le mouvement et n'ouvre pas les portes. Pour l'exécution, utilisez NewMoveXY/MoveXYZ et vérifiez leur propre résultat.
- La recherche évite les obstacles en considérant que les mouvements adjacents ont le même coût ; sur une carte constante, on recherche le chemin comportant le moins de pas. La perméabilité réelle de chaque côte est vérifiée, y compris la hauteur et les limites des diagonales du client.
- Pas plus de nœuds ouverts 4096 et pas plus d’étapes 4096. La limite de travail peut aboutir à un tableau vide même s'il existe un chemin long et complexe ; diviser les longs itinéraires en sections.
- Dans le client, le calcul est divisé en parties allant jusqu'à des nœuds 32 avec une vérification budgétaire d'environ 1 ms entre les nœuds. L'annulation est vérifiée entre les portions. La lecture de la carte reste sur le fil du jeu ; ce n'est pas une promesse d'un temps de lecture de disque individuel fixe.
- La carte peut changer après vérification : les personnages bougent, les portes se ferment, le serveur corrige la situation. Le tableau résultant est un plan pour les données locales disponibles, et non une confirmation du serveur.
- SetBadLocation exclut les cellules, SetBadObject exclut les zones autour des objets du monde chargés appropriés. Un instantané de vos listes runtime au moment de la demande est utilisé ; les interdictions d'un autre lancement ne sont pas héritées. La cellule de départ n'est pas vérifiée pour son statut : elle est précisée par le code appelant. Vous ne pouvez pas utiliser un Z arbitraire à l'intérieur d'un mur comme position de départ valide.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. Register

Calcule un tableau du chemin complet entre deux points dans le monde avec contrôle de la hauteur et filtres supplémentaires. L'équipe calcule uniquement l'itinéraire ; il ne démarre pas le mouvement et n'ouvre pas les portes. Pour l'exécution, utilisez NewMoveXY/MoveXYZ et vérifiez leur propre résultat. La recherche évite les obstacles en considérant que les mouvements adjacents ont le même coût ; sur une carte constante, on recherche le chemin comportant le moins de pas. La perméabilité réelle de chaque côte est vérifiée, y compris la hauteur et les limites des diagonales du client. Pas plus de nœuds ouverts 4096 et pas plus que d'étapes 4096. La limite de travail peut aboutir à un tableau vide même s'il existe un chemin long et complexe ; diviser les longs itinéraires en sections. Dans le client, le calcul est divisé en parties allant jusqu'à des nœuds 32 avec une vérification budgétaire d'environ 1 ms entre les nœuds. L'annulation est vérifiée entre les portions. La lecture de la carte reste sur le fil du jeu ; ce n'est pas une promesse d'un temps de lecture de disque individuel fixe. La carte peut changer après vérification : les personnages bougent, les portes se ferment, le serveur corrige la situation. Le tableau résultant est un plan pour les données locales disponibles, et non une confirmation du serveur. SetBadLocation exclut les cellules, SetBadObject exclut les zones autour des objets du monde chargés appropriés. Un instantané de vos listes runtime au moment de la demande est utilisé ; les interdictions d'un autre lancement ne sont pas héritées. La cellule de départ n'est pas vérifiée pour son statut : elle est précisée par le code appelant. Vous ne pouvez pas utiliser un Z arbitraire à l'intérieur d'un mur comme position de départ valide.

```csharp
                string[] names = { "startX", "startY", "startZ", "finishX", "finishY", "finishZ", "map", "accuracyXY", "accuracyZ", "run", "maxSteps", "maxDistance", "avoidMobiles", "avoidStatics", "allowDoors", "allowDiagonal" };
                metadata.Add(new NativeSubrutineDefinition("UO.GetPathArray3D", capturedArity,
                    values => CompactGetPathArray3D(values),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactGetPathArray3D", names, capturedArity,
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Register`.

Le résultat de la commande externe est Array à partir des enregistrements `[x,y,z]`, chaque champ est Integer. `[0]` du tableau externe est le point de départ ; la dernière entrée se situe dans la tolérance cible spécifiée. Le nombre de pas est égal à GetArrayLength(path)-1 uniquement pour un tableau non vide. Un tableau `[]` vide signifie que le chemin valide complet n'a pas été obtenu (cible/carte inaccessible, restrictions ou limite de recherche). Si le point de départ convient déjà, un enregistrement est renvoyé et le nombre d'étapes est 0. Le chemin partiel n'est pas renvoyé.


## Exemples

### Chemin à la même hauteur avec une tolérance précise

```vb
# Chemin à la même hauteur avec une tolérance précise
#
# Calcule un tableau du chemin complet entre deux points dans le monde avec contrôle de la
# hauteur et filtres supplémentaires.
#
# Array à partir des enregistrements `[x,y,z]`, chaque champ est Integer. `[0]` du tableau
# externe est le point de départ ; la dernière entrée se situe dans la tolérance cible
# spécifiée. Le nombre de pas est égal à GetArrayLength(path)-1 uniquement pour un tableau non
# vide. Un tableau `[]` vide signifie que le chemin valide complet n'a pas été obtenu
# (cible/carte inaccessible, restrictions ou limite de recherche). Si le point de départ
# convient déjà, un enregistrement est renvoyé et le nombre d'étapes est 0. Le chemin partiel
# n'est pas renvoyé.

SUB Main()
    # Les trois premières valeurs sont les X/Y/Z d'origine ; les trois suivants sont le but.
    # map=WorldNum(), accuracyXY=0, accuracyZ=0 nécessitent une position précise. run=FALSE ne
    # déclenche pas la marche.

    # Les trois premières valeurs sont les X/Y/Z d'origine ; les trois suivants sont le but.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, FALSE)
    IF GetArrayLength(path) > 0 THEN
        UO.Print('Steps: ' + STR(GetArrayLength(path) - 1))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Les trois premières valeurs sont les X/Y/Z d'origine ; les trois suivants sont le but.
- map=WorldNum(), accuracyXY=0, accuracyZ=0 nécessitent une position précise. run=FALSE ne déclenche pas la marche.

### Tous les paramètres avec filtres

```vb
# Tous les paramètres avec filtres
#
# Calcule un tableau du chemin complet entre deux points dans le monde avec contrôle de la
# hauteur et filtres supplémentaires.
#
# Array à partir des enregistrements `[x,y,z]`, chaque champ est Integer. `[0]` du tableau
# externe est le point de départ ; la dernière entrée se situe dans la tolérance cible
# spécifiée. Le nombre de pas est égal à GetArrayLength(path)-1 uniquement pour un tableau non
# vide. Un tableau `[]` vide signifie que le chemin valide complet n'a pas été obtenu
# (cible/carte inaccessible, restrictions ou limite de recherche). Si le point de départ
# convient déjà, un enregistrement est renvoyé et le nombre d'étapes est 0. Le chemin partiel
# n'est pas renvoyé.

SUB Main()
    # Cible 1445/1690/20 ; accuracyXY=1, accuracyZ=2 ; run=TRUE reste un indicateur de
    # compatibilité.
    # maxSteps=80, maxDistance=30 ; avoidMobiles=TRUE, avoidStatics=FALSE, allowDoors=TRUE,
    # allowDiagonal=FALSE. Le tableau est peut-être vide.
    # Le dégagement des portes est une hypothèse de planification ; il n'y a aucune garantie
    # d'ouverture et de passage.

    # Cible 1445/1690/20 ; accuracyXY=1, accuracyZ=2 ; run=TRUE reste un indicateur de compatibilité.
    VAR path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 20, UO.WorldNum(), 1, 2, TRUE, 80, 30, TRUE, FALSE, TRUE, FALSE)
    UO.Print('Points: ' + STR(GetArrayLength(path)))
END SUB
```

**Explication des paramètres et du déroulement:**

- Cible 1445/1690/20 ; accuracyXY=1, accuracyZ=2 ; run=TRUE reste un indicateur de compatibilité.
- maxSteps=80, maxDistance=30 ; avoidMobiles=TRUE, avoidStatics=FALSE, allowDoors=TRUE, allowDiagonal=FALSE. Le tableau est peut-être vide.
- Le dégagement des portes est une hypothèse de planification ; il n'y a aucune garantie d'ouverture et de passage.

### Lire le dernier point atteint

```vb
# Lire le dernier point atteint
#
# Calcule un tableau du chemin complet entre deux points dans le monde avec contrôle de la
# hauteur et filtres supplémentaires.
#
# Array à partir des enregistrements `[x,y,z]`, chaque champ est Integer. `[0]` du tableau
# externe est le point de départ ; la dernière entrée se situe dans la tolérance cible
# spécifiée. Le nombre de pas est égal à GetArrayLength(path)-1 uniquement pour un tableau non
# vide. Un tableau `[]` vide signifie que le chemin valide complet n'a pas été obtenu
# (cible/carte inaccessible, restrictions ou limite de recherche). Si le point de départ
# convient déjà, un enregistrement est renvoyé et le nombre d'étapes est 0. Le chemin partiel
# n'est pas renvoyé.

SUB Main()
    # accuracyXY=2/accuracyZ=5 résout le point approprié le plus proche ; maxSteps=100.
    # last est la dernière entrée du plan, pas la position actuelle du personnage. L'équipe ne le
    # bouge pas.

    # accuracyXY=2/accuracyZ=5 résout le point approprié le plus proche ; maxSteps=100.
    VAR path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 0, UO.WorldNum(), 2, 5, FALSE, 100)
    VAR count = GetArrayLength(path)
    IF count > 0 THEN
        VAR last = path[count - 1]
        UO.Print('X=' + STR(last[0]) + ' Y=' + STR(last[1]) + ' Z=' + STR(last[2]))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- accuracyXY=2/accuracyZ=5 résout le point approprié le plus proche ; maxSteps=100.
- last est la dernière entrée du plan, pas la position actuelle du personnage. L'équipe ne le bouge pas.

---

[ru](API-UO-GetPathArray3D) · [en](API-UO-GetPathArray3D-en) · [uk](API-UO-GetPathArray3D-uk) · [de](API-UO-GetPathArray3D-de) · [fr](API-UO-GetPathArray3D-fr) · [it](API-UO-GetPathArray3D-it) · [es](API-UO-GetPathArray3D-es) · [zh-tw](API-UO-GetPathArray3D-zh-tw) · [ja](API-UO-GetPathArray3D-ja) · [ko](API-UO-GetPathArray3D-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
