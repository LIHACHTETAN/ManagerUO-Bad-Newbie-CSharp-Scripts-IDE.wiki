# UO.MoveXYZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Déplace le personnage vers un point du monde avec des tolérances horizontales et verticales distinctes.

## Syntaxe exacte

```text
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any, maxSteps:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any, maxSteps:Any, avoidMobiles:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any, maxSteps:Any, avoidMobiles:Any, openDoors:Any) -> Integer
```

## Paramètres

- `x` — Obligatoire Integer : Les coordonnées du monde de destination X, 0..65535, sur la carte actuelle. Pas les coordonnées de Gump.
- `y` — Obligatoire Integer : Les coordonnées du monde de destination Y, 0..65535, sur la carte actuelle.
- `z` — Obligatoire Integer : hauteur mondiale cible -128..127. Il s'agit de la hauteur de la surface et non du numéro de l'étage.
- `accuracyXY` — Obligatoire Integer. Tolérance pour X et Y dans les cellules : les deux écarts doivent y correspondre. La valeur est limitée à la plage 0..20 ; 0 nécessite exactement X/Y.
- `accuracyZ` — Obligatoire Integer. Tolérance de hauteur : abs (Z réel - Z requis), limitée par 0..255. Zéro nécessite une altitude précise ; 255 désactive pratiquement la limitation de Z.
- `running` — Drapeau booléen obligatoire. TRUE/1 - demande d'exécution, FALSE/0 - étape. Les retards de mouvement du serveur persistent ; Ce n'est pas un multiplicateur de vitesse.
- `timeout` — Délai d'expiration facultatif en millisecondes ; un argument manquant, 0, et une valeur négative indiquent l'absence de cette limite supplémentaire. Le compte à rebours commence une fois que l'itinéraire est accepté pour exécution ; il ne s'agit pas d'une limite stricte sur la durée de l'appel complet ainsi que sur la préparation de l'itinéraire.
- `maxSteps` — Une limite facultative sur les changements de position observés, et non sur les paquets réseau. 0/négatif/absent - sans cette limite. Il peut y avoir plusieurs étapes entre les sondages, ce n'est donc pas un compteur de cellules précis.
- `avoidMobiles` — Indicateur facultatif : TRUE interdit le passage des caractères comptés ; FALSE autorise la tentative. Sans argument, moveThroughNPC est utilisé. Le serveur peut toujours refuser l'accès.
- `openDoors` — Drapeau optionnel pour ouvrir les portes en cours de route. Sans argument, moveOpenDoor est utilisé ; Le TRUE ne donne pas accès aux portes verrouillées.

## Retour

Integer 1 - à la fin du contrôle, le personnage est dans la tolérance donnée X/Y/Z, y compris lorsqu'il y était déjà avant le défi. Integer 0 - coordonnées invalides, échec de lancement, point non atteint ou condition d'arrêt déclenchée. Ce n'est pas le nombre d'étapes ou serial ; En cas d'annulation d'urgence, la procédure est interrompue au lieu de renvoyer normalement 0.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Comment ça marche, étape 1 : vérifie les coordonnées, la connexion configurée et les conditions d'endurance. Si le personnage se trouve déjà dans accuracyXY et accuracyZ, renvoie immédiatement 1 sans nouvel itinéraire.
- Étape 2 : construit un itinéraire sur la carte actuelle, en tenant compte de la hauteur de la surface, des obstacles et des conditions de passage sélectionnées. Le mode Optimized est activé dans la commande ici ; Il n'est pas nécessaire de transmettre un tel paramètre à MoveXYZ.
- Étape 3 : commence à marcher ou à courir le long d'un itinéraire et attend le résultat de la procédure en cours. La ligne après l'appel est exécutée une fois celui-ci terminé ; l'interface client continue de fonctionner.
- Étape 4 : si une étape échoue ou qu'un nouvel obstacle apparaît, le client peut recalculer l'itinéraire à partir de la position actuelle. Les tentatives sont limitées. Lorsqu'un timeout survient ou que la limite des mouvements observés en dehors de la cible est atteinte, le mouvement s'arrête avec 0.
- Étape 5 : après la fin du mouvement, compare le X/Y/Z réel du client avec la cible. abs(X-x)<=accuracyXY, abs(Y-y)<=accuracyXY et abs(Z-z)<=accuracyZ. Par exemple, pour le but 1279/540/20 avec les tolérances 1 et 2 X=1278..1280, Y=539..541 conviennent, Z=18..22.
- La forme minimale contient six arguments : UO.MoveXYZ(1279,540,20,1,2,TRUE). Des arguments supplémentaires sont ajoutés à droite dans l’ordre timeout, maxSteps, avoidMobiles, openDoors. Pour spécifier openDoors, vous devez également transférer les positions précédentes ; les espaces vides entre les virgules ne sont pas pris en charge.
- Différence par rapport à NewMoveXY : MoveXYZ reçoit la hauteur cible comme troisième argument. NewMoveXY a un troisième argument de Optimized ; Vous ne pouvez pas y transférer d'altitude. Callback est absent du MoveXYZ dans ce runtime.
- L'itinéraire appartient à la procédure qui l'a démarré : son arrêt d'urgence annule le trajet automatique restant. Si un autre parcours ou un autre utilisateur a déjà remplacé l'itinéraire, l'annulation du propriétaire précédent n'affecte pas le nouvel itinéraire. Les étapes déjà envoyées ne sont pas rappelées.
- SetBadLocation et SetBadObject sont appliqués comme un instantané des interdictions actuelles de runtime au démarrage de l'itinéraire. Ils sont sauvegardés lors de son recalcul interne. La modification ou l'effacement des listes affecte l'itinéraire suivant, plutôt que d'écraser celui déjà en cours.
- Après avoir accepté la demande, l'appel attend sur le fil de script. La recherche et le recalcul initiaux sont effectués sur le flux de jeu par portions : un maximum d'expansion de nœud 32 et un budget souple d'environ 1 ms par portion. Une vérification complexe de cellule ou une lecture de carte peut dépasser ce budget. Entre les portions, le client continue de mettre à jour ; la limite de recherche complète reste les nœuds 10000.
- timeout est compté une fois la demande acceptée et inclut les parties ultérieures de recherche et de recalcul. stopOnStuck ne considère pas une recherche active comme un personnage bloqué ; Une fois la planification terminée, aucun changement de position n'est à nouveau pris en compte. Le 1/0 final vérifie les coordonnées réelles, et pas seulement l'état de préparation du chemin.
- Le résultat prend en compte la position locale du client ; une correction ultérieure du serveur est toujours possible. L'exécution de commandes de mouvement concurrentes à partir de différentes routines modifie l'itinéraire global du personnage.
- Les paramètres moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost et moveBetweenTwoCorners affectent les performances. Les valeurs explicites avoidMobiles/openDoors remplacent les valeurs correspondantes pour cet appel.
- Le résultat 0 n’indique pas la cause exacte. Vérifiez les coordonnées, la connexion, l'endurance et le journal ; ne répétez pas le mouvement à l'infini sans WAIT et une limite de tentatives.
- Le bridge réel conserve l’identifiant, les instances joueur/Pathfinder/carte et l’index de carte. Une nouvelle demande, un changement de contexte ou un échec définitif donne 0 ; la propriété est revérifiée après lecture des coordonnées et le dernier callback. Timeout, maxSteps et callback=0 arrêtent seulement la demande conservée, jamais un nouveau trajet étranger. Un Blocked temporaire avec rétablissement encore actif conserve la propriété et l’attente. Les bridges legacy externes sans IApiMovementOwnershipBridge gardent leur mécanisme compatible.
- Le Pathfinder commun conserve au plus 8 exclusions temporaires de transitions dirigées X/Y/Z pendant 2000 ms, seulement après un déplacement refusé appartenant à la demande active. Les rotations, séquences inconnues, resynchronisations et demandes anciennes ou étrangères ne créent pas cet indice. Une nouvelle demande externe ou la perte du contexte carte/joueur les efface. La recherche dans la géométrie chargée essaie un détour ; elle ne connaît pas tous les obstacles serveur. Sans progression X/Y/Z du joueur, au plus 8 recalculs internes sont permis, espacés d’au moins 40 ms. L’absence de trajet complet ou l’épuisement du budget termine le trajet. La tâche de coordonnées finit après traitement des pas envoyés ; Follow mobile peut réessayer après son délai.

### Fonctions internes : de l'appel au résultat

Vous trouverez ci-dessous la chaîne de clients réelle. Il s'agit d'une description des fonctions internes du C#, et non des commandes supplémentaires du BASIC. Les exemples de fonctions de déclenchement, notamment GoToPoint et AfterStep, sont déclarés dans leur intégralité dans la section Exemples.

#### 1. CompactMoveXYZ

Analyse les arguments 6..10 avec une cible explicite Z. Comprend Optimized à l'intérieur ; Ce formulaire ne contient pas la chaîne callback.

Transfère les valeurs préparées vers MoveToCanonical. Il s'agit d'une méthode C# interne ; son nom ne peut pas être appelé comme commande UO.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactMoveXYZ`.

#### 2. MoveToCanonical

MoveToCanonical lit LastMovementRequestId après acceptation de MoveTo. IsMovementRequestCurrent vérifie identifiant/contexte ; rétablissement actif et Completed sont valides, Blocked final/Cancelled/Invalidated ne le sont pas. StopMovementRequest vérifie identifiant/contexte avant StopAutoWalkIfRequestGeneration. Une cible déjà atteinte ne crée pas de demande.

Le bridge réel conserve l’identifiant, les instances joueur/Pathfinder/carte et l’index de carte. Une nouvelle demande, un changement de contexte ou un échec définitif donne 0 ; la propriété est revérifiée après lecture des coordonnées et le dernier callback. Timeout, maxSteps et callback=0 arrêtent seulement la demande conservée, jamais un nouveau trajet étranger. Un Blocked temporaire avec rétablissement encore actif conserve la propriété et l’attente. Les bridges legacy externes sans IApiMovementOwnershipBridge gardent leur mécanisme compatible.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `MoveToCanonical`.

#### 3. MoveTo

Transmet les paramètres du thread de script au thread de jeu via Invoke. Crée un instantané SetBadLocation/SetBadObject, appelle Pathfinder.WalkTo et mémorise la génération d'itinéraire pour l'annulation par le propriétaire.

Renvoie 1 si WalkTo a accepté l'itinéraire, sinon 0. Il s'agit d'un résultat intermédiaire : l'équipe elle-même attend toujours la fin et vérifie l'objectif.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MoveTo`.

#### 4. WalkTo

Accepte les règles de cible, de tolérance, de marche/course, de porte/coin/personnage, le coût et les interdictions. Rejette le personnage manquant, la paralysie et l'endurance insuffisante. Arrête l'itinéraire précédent, efface la recherche, sélectionne le départ, enregistre les paramètres.

Les appels du script, de l'interface, du suiveur et de la requête du serveur incluent incremental : BeginPathSearch prépare la recherche, AdvancePathSearch effectue la première partie. true peut indiquer une recherche en attente acceptée ; le mouvement ne commence qu'après un voyage complet. L'ancien mode synchrone C# est conservé pour des raisons de compatibilité avec le PluginHost natif.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `WalkTo`.

#### 5. ResetSearchNodes

Il n'y a pas d'arguments. Réinitialise les nœuds utilisés, les index d'état ouvert/fermé, la file d'attente prioritaire, les emplacements libres et la longueur du chemin.

Il n'y a pas de valeur de retour. Les objets nœuds déjà alloués sont réutilisés ; cela réduit les réallocations de mémoire mais ne modifie pas le débit.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `ResetSearchNodes`.

#### 6. SetSearchStart

Il n'y a pas d'arguments. Obtient GetEndPosition - la position après les étapes déjà mises en file d'attente et la direction actuelle.

Enregistre le démarrage X/Y/Z/direction et la carte. Lors du recalcul de ProcessAutoWalk, il attend d'abord que la file d'attente se libère ; si la position de départ ou la carte change entre les portions, la recherche recommence à partir du point actuel.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `SetSearchStart`.

#### 7. FindPath

Accepte maxNodes. Wrapper compatible synchrone : appelle BeginPathSearch, puis AdvancePathSearch jusqu'à la fin. Les appels client de base utilisent des morceaux via ProcessAutoWalk et n'appellent pas ce wrapper.

true - le chemin complet est construit ; false - chemin introuvable dans les limites. Ce mode C# peut prendre en charge l'intégralité de la recherche en un seul appel et est enregistré pour le contrat de plugin natif existant.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `FindPath`.

#### 8. BeginPathSearch

Accepte le général maxNodes. Efface l'indicateur de résultat, crée un nœud de départ avec X/Y/Z/direction, définit le score et enregistre la position de recherche actuelle.

Il n'y a pas de valeur de retour : le statut devient pending. Si le démarrage se situe déjà dans les tolérances X/Y/Z, il enregistre immédiatement le chemin à un point et l'état de réussite. Aucun paquet de mouvement n'est envoyé ici.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `BeginPathSearch`.

#### 9. AdvancePathSearch

Aucun argument : continue la recherche enregistrée. Étend le maximum 32 du nœud jusqu'à OpenNodes/FindCheapestNode. Après environ 1 ms, il revient entre les extensions, laissant la file d'attente, les parents et le nœud actuel pour la prochaine mise à jour.

Lors de la récupération d'une cible, il restaure le chemin complet le long de Parent, y compris le début, et marque le succès. Lorsque la file d’attente ou la limite totale est épuisée, cela marque un échec. Laisse pending jusqu’à la fin. Le budget temps est doux : l'expansion et la lecture en cours de la géométrie se termine en premier.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `AdvancePathSearch`.

#### 10. OpenNodes

Accepte le PathNode actuel. Essaie huit directions via CanWalk. Si le contrôle change de direction au lieu de celle demandée, un tel voisin n'est pas ajouté.

Pour un voisin valide, appelle AddNodeToList ; true signifie qu'au moins un ajout n'a pas signalé de débordement. Ce n’est pas un signe que l’objectif final est atteint.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `OpenNodes`.

#### 11. CanWalk

Accepte la direction et X/Y/Z via le lien. GetNewXY sélectionne une cellule adjacente ; CalculateNewZ vérifie les hauteurs et les objets, puis prend en compte les règles d'angle diagonal.

Renvoie la perméabilité bool et peut changer de direction/coordonnées. Par conséquent, OpenNodes et ValidatePathLookahead vérifient non seulement true, mais également la coïncidence avec la direction et le point requis.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CanWalk`.

#### 12. GetNewXY

Accepte la direction numérique, X et Y par référence. Selon le tableau de direction, ajoute un décalage d'une cellule.

Modifications X/Y ; n'envoie rien au serveur et ne vérifie pas les hauteurs ou les obstacles.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `GetNewXY`.

#### 13. CalculateNewZ

Accepte la destination X/Y, la source Z par référence et direction. Prend en compte le bannissement de cellule appliqué et le mode personnage : normal, mort/GM, volant ou hippocampe. CalculateMinMaxZ calcule les limites de levage, CreateItemList collecte les surfaces et les obstacles.

Vérifie le dégagement et la surface autorisés, en cas de succès, écrit le Z approprié et renvoie true. false signifie qu'aucun laissez-passer local n'est autorisé ; le serveur peut avoir des règles supplémentaires.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CalculateNewZ`.

#### 14. CalculateMinMaxZ

Obtient les limites de hauteur de référence, les coordonnées/hauteur, la direction et le mode de mouvement. A partir de la cellule initiale, des surfaces et des ponts, il clarifie les limites inférieures et supérieures de la marche.

Renvoie la limite supérieure calculée et met à jour les arguments minZ/maxZ ; s'il n'y a pas de géométrie source, renvoie 0. Il s'agit d'un calcul de géométrie auxiliaire, et non d'un numéro d'étage ou d'une commande de mouvement prête à l'emploi.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CalculateMinMaxZ`.

#### 15. CreateItemList

Obtient la liste réutilisable PathObject, la cellule et le mode de mouvement. Collecte des objets/personnages au sol, statiques et chargés avec des drapeaux de hauteur et de passage, de surface, de pont et de diagonale.

false — la cellule source n'a pas été obtenue à partir de la carte ; true - la collecte est terminée, le contenu de la liste est vérifié séparément. Les filtres dépendent des drapeaux de caractères, tiledata, des paramètres de passage et des ouvertures de porte ; la fonction ne charge pas tout le monde des serveurs inconnus.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CreateItemList`.

#### 16. NodeKey

Reçoit X/Y/Z et la direction. Génère une clé d'état pour un dictionnaire et un ensemble.

Si le prix de virage est non nul, active la direction ; sinon, la direction dans la clé est 0. De cette façon, des coordonnées identiques avec différentes pénalités de rotation futures ne sont pas combinées par erreur.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `NodeKey`.

#### 17. MovementCost

Obtient le nœud parent, la nouvelle direction de pas et le type de bord. Pour les scripts, l'étape directe est 10, l'étape diagonale est 14. Si la direction a changé, ajoute moveTurnCost, limité à l'intérieur de WalkTo à 100000.

Renvoie le coût d'un bord. Il s'agit d'unités de poids internes, et non de millisecondes, ni du nombre de pas déjà effectués, ni de la vitesse de course.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `MovementCost`.

#### 18. GetGoalDistCost

Obtient un point de candidat. dx=max(0,abs(goalX-X)-accuracy), dy=max(0,abs(goalY-Y)-accuracy). Pour les scripts h=(10*max(dx,dy)+4*min(dx,dy))*multiplier/100 avec division entière et limite supérieure.

Lorsque Optimized=TRUE, moveHeuristicMult est pris (93 par défaut, 1 minimum) ; avec FALSE, 1 est utilisé. La hauteur est vérifiée lors de la sélection d'une cible et de la passabilité, plutôt que d'être ajoutée à cette heuristique. Si la valeur est supérieure à 100, le coût optimal n'est plus garanti.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `GetGoalDistCost`.

#### 19. AddNodeToList

Obtient le type de liste, la direction, X/Y/Z, le parent et le type de bord. Les états fermés ne sont pas réajoutés. Pour l'état ouvert, cela laisse un coût inférieur g ; pour un nouveau, alloue ou réutilise un emplacement. Une fois fermé, transfère les données vers un nœud fermé stable.

Enregistre Parent et f=g+h, ajoute la priorité à la file d'attente. Renvoie l'index, -1 s'il n'y a pas assez d'espace. Le dictionnaire/ensemble remplace la recherche linéaire sur les cellules 10000.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `AddNodeToList`.

#### 20. FindCheapestNode

Récupère la priorité minimale de la file d'attente, en ignorant les entrées obsolètes après qu'un emplacement a été dévalué ou réutilisé. Vérifie l'index d'état actuel.

Ferme le nœud ; ce n’est que maintenant que l’objectif est atteint. Renvoie l'index d'un nœud fermé ou -1. Trouver une cible parmi les voisins ne suffit pas pour sélectionner le meilleur itinéraire.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `FindCheapestNode`.

#### 21. ValidatePathLookahead

Accepte l'index de chemin et la position prévue X/Y/Z. Vérifie jusqu'à 4 les cellules suivantes à Optimized=TRUE, une à FALSE, appelant séquentiellement CanWalk.

true - toutes les directions vérifiées et X/Y/Z coïncidaient avec le plan ; false - doit être recalculé. Il s'agit de tester une partie d'un chemin déjà construit, plutôt que de limiter la portée de la cible entière.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `ValidatePathLookahead`.

#### 22. NotifyWalkDenied

Reçoit le StepInfo sauvegardé avant le vidage de la file. Seul un déplacement refusé de la demande courante et du même joueur/carte ajoute une transition XYZ dirigée à la liste de 8 entrées maximum pour 2000 ms. Marque _replanRequested si AutoWalking ; recherche et envoi viennent ensuite.

```csharp
if (AutoWalking)
    _replanRequested = true;
```

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `NotifyWalkDenied`.

#### 23. RebuildPathFromCurrentPosition

Refuse l’absence du joueur ou 8 essais sans progression de ses X/Y/Z. Conserve cible et règles, réinitialise la recherche, actualise le départ, incrémente le compteur et attend au moins 40 ms avant le prochain recalcul. true accepte une recherche par portions, pas un trajet complet ; false refuse le recalcul ou la recherche synchrone.

true accepte une recherche par portions, pas un trajet complet ; false refuse le recalcul ou la recherche synchrone.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `RebuildPathFromCurrentPosition`.

#### 24. ProcessAutoWalk

Vérifie la présence du personnage, la connexion/endurance, la pertinence du départ et de la carte ; Lors du recalcul, il attend la fin de la file d'attente et cooldown. Effectue une partie d'une recherche incomplète. Jusqu'à ce que le chemin soit prêt, aucune étape n'est envoyée. Ensuite, il respecte la limite Walker, aligne l'index sur GetEndPosition et appelle ValidatePathLookahead.

Lorsque openDoors essaie d'ouvrir la porte suivante via TryOpenDoor, Player.Walk le fait également. Un échec d'étape locale demande un recalcul. Cette procédure est appelée par le client lors des mises à jour ; il ne lance pas une boucle sans fin d'envoi de paquets.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `ProcessAutoWalk`.

#### 25. StopAutoWalk

Arrête le chemin automatique et la recherche incomplète, modifie la génération, efface les paramètres, les interdictions et l'indicateur de recalcul. Les mises à jour ultérieures ne peuvent pas reprendre une recherche annulée.

Ne rappelle pas les étapes déjà envoyées au serveur. Par conséquent, l’arrêt de la demande n’équivaut pas à un retour en arrière instantané de la position.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalk`.

#### 26. StopAutoWalkIfGeneration

Obtient le numéro de génération d'itinéraire stocké.

Arrête le chemin uniquement si la génération correspond. L'annulation d'un ancien script n'annule pas le nouvel itinéraire de l'autre propriétaire.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalkIfGeneration`.

#### 27. IsMovementRequestCurrent

MoveToCanonical lit LastMovementRequestId après acceptation de MoveTo. IsMovementRequestCurrent vérifie identifiant/contexte ; rétablissement actif et Completed sont valides, Blocked final/Cancelled/Invalidated ne le sont pas. StopMovementRequest vérifie identifiant/contexte avant StopAutoWalkIfRequestGeneration. Une cible déjà atteinte ne crée pas de demande.

Le bridge réel conserve l’identifiant, les instances joueur/Pathfinder/carte et l’index de carte. Une nouvelle demande, un changement de contexte ou un échec définitif donne 0 ; la propriété est revérifiée après lecture des coordonnées et le dernier callback. Timeout, maxSteps et callback=0 arrêtent seulement la demande conservée, jamais un nouveau trajet étranger. Un Blocked temporaire avec rétablissement encore actif conserve la propriété et l’attente. Les bridges legacy externes sans IApiMovementOwnershipBridge gardent leur mécanisme compatible.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `IsMovementRequestCurrent`.

#### 28. StopMovementRequest

MoveToCanonical lit LastMovementRequestId après acceptation de MoveTo. IsMovementRequestCurrent vérifie identifiant/contexte ; rétablissement actif et Completed sont valides, Blocked final/Cancelled/Invalidated ne le sont pas. StopMovementRequest vérifie identifiant/contexte avant StopAutoWalkIfRequestGeneration. Une cible déjà atteinte ne crée pas de demande.

Le bridge réel conserve l’identifiant, les instances joueur/Pathfinder/carte et l’index de carte. Une nouvelle demande, un changement de contexte ou un échec définitif donne 0 ; la propriété est revérifiée après lecture des coordonnées et le dernier callback. Timeout, maxSteps et callback=0 arrêtent seulement la demande conservée, jamais un nouveau trajet étranger. Un Blocked temporaire avec rétablissement encore actif conserve la propriété et l’attente. Les bridges legacy externes sans IApiMovementOwnershipBridge gardent leur mécanisme compatible.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `StopMovementRequest`.

Les optimisations ont ici une signification spécifique : file d'attente prioritaire, index d'état, réutilisation des nœuds, vérification des cellules proches et recalcul limité. Ils n'augmentent pas la vitesse autorisée par le serveur. Les curseurs de traversée pour le mouvement manuel de la souris sont un mécanisme différent ; Optimized et moveHeuristicMult ne remplacent pas ces curseurs.


## Exemples

### Cellule voisine à la même hauteur

```vb
# Cellule voisine à la même hauteur
#
# Déplace le personnage vers un point du monde avec des tolérances horizontales et verticales distinctes.
#
# Integer 1 - à la fin du contrôle, le caractère se trouve dans la tolérance spécifiée X/Y/Z, y compris lorsque
# était déjà là avant l'appel. Integer 0 - coordonnées invalides, échec du lancement, point non atteint
# ou une condition d'arrêt déclenchée. Il ne s'agit pas du nombre d'étapes ou de serial ; en cas d'annulation d'urgence
# la procédure est abandonnée au lieu de renvoyer 0 normalement.

SUB Main()
    # x/y/z - point cible. accuracyXY=0 et accuracyZ=0 nécessitent une position précise.
    # running=FALSE - marche. Si la surface adjacente a une hauteur différente, le résultat peut être 0.

    VAR ok = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, FALSE)
    UO.Print(STR(ok))
END SUB
```

**Explication des paramètres et du déroulement:**

- x/y/z - point cible. accuracyXY=0 et accuracyZ=0 nécessitent une position précise.
- running=FALSE - marche. Si la surface adjacente a une hauteur différente, le résultat peut être 0.

### Approchez-vous du point à la hauteur souhaitée et vérifiez le résultat

```vb
# Approchez-vous du point à la hauteur souhaitée et vérifiez le résultat
#
# Déplace le personnage vers un point du monde avec des tolérances horizontales et verticales distinctes.
#
# Integer 1 - à la fin du contrôle, le caractère se trouve dans la tolérance spécifiée X/Y/Z, y compris lorsque
# était déjà là avant l'appel. Integer 0 - coordonnées invalides, échec du lancement, point non atteint
# ou une condition d'arrêt déclenchée. Il ne s'agit pas du nombre d'étapes ou de serial ; en cas d'annulation d'urgence
# la procédure est abandonnée au lieu de renvoyer 0 normalement.

SUB Main()
    # Préparation : le personnage doit être dans le jeu, et le point doit exister sur la carte actuelle.
    # 1279/540/20 - coordonnées d'entraînement : remplacez-les par votre point accessible, y compris l'altitude réelle
    # surfaces.
    # 1. destinationX=1279 — le premier argument, la coordonnée mondiale X de la cible.
    # 2. destinationY=540 — deuxième argument, coordonnée mondiale Y de la cible.
    # 3. destinationZ=20 - troisième argument, hauteur. L'équipe doit trouver un passage ou un escalier ;
    # la valeur 20 en elle-même n'est pas transférée au sol.
    # 4. accuracyXY=1 vous permet de terminer dans une cellule le long de chaque horizontale
    # coordonner. La cellule adjacente en diagonale convient également.
    # 5. accuracyZ=2 autorise des hauteurs allant de 18 à 22 inclus. Associez X/Y à un autre étage
    # pas assez pour réussir.
    # 6. running=TRUE requêtes en cours d'exécution. Pour la marche, remplacez TRUE par FALSE.
    # 7. timeout=8000 limite l'attente après le démarrage d'un itinéraire à huit secondes. Après
    # Pendant ce temps, alors que le mouvement est encore en cours, la commande l'arrête et renvoie 0.
    # 8. maxSteps=100 limite le nombre de changements de position constatés. Ce n'est pas un nombre exact
    # cellules passées : plusieurs étapes peuvent être effectuées entre les sondages.
    # 9. avoidMobiles=TRUE interdit le passage par les caractères pris en compte lors du calcul de l'itinéraire.
    # 10. openDoors=TRUE permet de tenter d'ouvrir des portes en cours de route. Une porte verrouillée ou des restrictions
    # Cet indicateur ne contourne pas le serveur.
    # reached reçoit Integer 1 ou 0 après la fin de l'appel. IF reached = 1 exécute le branchement
    # succès; ELSE gère l'échec d'atteindre la cible sans répéter sans cesse la commande.
    # La dernière ligne imprime le X/Y/Z actuel pour vérification. En cas d'arrêt d'urgence de la procédure
    # les autres lignes, y compris cette sortie, ne sont pas exécutées.

    VAR destinationX = 1279
    VAR destinationY = 540
    VAR destinationZ = 20
    VAR accuracyXY = 1
    VAR accuracyZ = 2
    VAR running = TRUE
    VAR timeout = 8000
    VAR maxSteps = 100
    VAR avoidMobiles = TRUE
    VAR openDoors = TRUE
    VAR reached = UO.MoveXYZ(destinationX, destinationY, destinationZ, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors)
    IF reached = 1 THEN
        UO.Print('Destination reached')
    ELSE
        UO.Print('Destination not reached; check the path and limits')
    END IF
    UO.Print('Position: ' + STR(UO.GetX()) + ',' + STR(UO.GetY()) + ',' + STR(UO.GetZ()))
END SUB
```

**Explication des paramètres et du déroulement:**

- Préparation : le personnage doit être dans le jeu, et le point doit exister sur la carte actuelle. 1279/540/20 - coordonnées d'entraînement : remplacez-les par votre point accessible, incluant la hauteur réelle de la surface.
- 1. destinationX=1279 — le premier argument, la coordonnée mondiale X de la cible.
- 2. destinationY=540 — deuxième argument, coordonnée mondiale Y de la cible.
- 3. destinationZ=20 - troisième argument, hauteur. L'équipe doit trouver un passage ou un escalier ; la valeur 20 en elle-même n'est pas transférée au sol.
- 4. accuracyXY=1 vous permet de terminer dans une cellule le long de chaque coordonnée horizontale. La cellule adjacente en diagonale convient également.
- 5. accuracyZ=2 autorise des hauteurs allant de 18 à 22 inclus. Un match X/Y à un autre étage ne suffit pas pour réussir.
- 6. running=TRUE requêtes en cours d'exécution. Pour la marche, remplacez TRUE par FALSE.
- 7. timeout=8000 limite l'attente après le démarrage d'un itinéraire à huit secondes. Passé ce délai, alors que le mouvement est encore en cours, la commande l'arrête et renvoie 0.
- 8. maxSteps=100 limite le nombre de changements de position constatés. Ce n'est pas le nombre exact de carrés parcourus ; plusieurs étapes peuvent se produire entre les sondages.
- 9. avoidMobiles=TRUE interdit le passage par les caractères pris en compte lors du calcul de l'itinéraire.
- 10. openDoors=TRUE permet de tenter d'ouvrir des portes en cours de route. Cet indicateur ne contourne pas une porte verrouillée ou les restrictions du serveur.
- reached reçoit Integer 1 ou 0 après la fin de l'appel. IF reached = 1 exécute la branche réussie ; ELSE gère l'échec d'un objectif sans répéter sans cesse la commande.
- La dernière ligne imprime le X/Y/Z actuel pour vérification. Si la procédure est abandonnée, aucune autre ligne, y compris cette sortie, n'est exécutée.

### Courir avec des limites et une interdiction d'ouvrir les portes

```vb
# Courir avec des limites et une interdiction d'ouvrir les portes
#
# Déplace le personnage vers un point du monde avec des tolérances horizontales et verticales distinctes.
#
# Integer 1 - à la fin du contrôle, le caractère se trouve dans la tolérance spécifiée X/Y/Z, y compris lorsque
# était déjà là avant l'appel. Integer 0 - coordonnées invalides, échec du lancement, point non atteint
# ou une condition d'arrêt déclenchée. Il ne s'agit pas du nombre d'étapes ou de serial ; en cas d'annulation d'urgence
# la procédure est abandonnée au lieu de renvoyer 0 normalement.

SUB Main()
    # x/y/z=1445/1690/0; accuracyXY=1, accuracyZ=3; running=TRUE.
    # timeout=5000, maxSteps=60 déplacements observés, avoidMobiles=TRUE et openDoors=FALSE.

    VAR ok = UO.MoveXYZ(1445, 1690, 0, 1, 3, TRUE, 5000, 60, TRUE, FALSE)
    UO.Print('Result: ' + STR(ok))
END SUB
```

**Explication des paramètres et du déroulement:**

- x/y/z=1445/1690/0; accuracyXY=1, accuracyZ=3; running=TRUE.
- timeout=5000, maxSteps=60 déplacements observés, avoidMobiles=TRUE et openDoors=FALSE.

### Fonction prête à l'emploi avec commentaires à l'intérieur du script

```vb
# GoToPoint est notre fonction auxiliaire, pas une commande distincte API.
# Copiez l'intégralité de l'exemple dans un fichier .sc et exécutez Main.
# Remplacez les coordonnées disponibles sur la carte actuelle du personnage.
#
# x, y - coordonnées du monde de destination.
# z - hauteur de la surface, pas numéro d'étage.
# accuracyXY est l'écart admissible pour X et Y dans les cellules.
# accuracyZ - écart de hauteur admissible.
# running - TRUE : en cours d'exécution ; FALSE : marcher.
# Retour : Integer 1 = TRUE - objectif atteint, 0 = FALSE - non atteint.
# Un arrêt d'urgence interrompt la procédure au lieu de renvoyer 0.
FUNCTION GoToPoint(x, y, z, accuracyXY, accuracyZ, running)
    # Restrictions supplémentaires pour cet exemple particulier.
    # timeout - millisecondes à attendre après avoir accepté l'itinéraire.
    VAR timeout = 8000
    # maxSteps — limite des changements de position observés, pas des paquets.
    VAR maxSteps = 100
    # TRUE - n'ouvre pas la voie à travers les caractères comptés.
    VAR avoidMobiles = TRUE
    # TRUE - autorise les tentatives d'ouverture de portes en cours de route.
    VAR openDoors = TRUE

    # Dans MoveXYZ, le client calcule et exécute l'itinéraire.
    # Le nouvel obstacle peut entraîner un recomptage limité.
    # L'appel attend la fin du mouvement, puis vérifie X/Y et Z.
    VAR reached = UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors)

    # Nous renvoyons le résultat à la procédure appelante Main.
    RETURN reached
END FUNCTION

SUB Main()
    # Cible X=1279, Y=540, Z=20 ; remplacez par votre point.
    # Tolérances : cage 1 selon X/Y, unités 2 selon Z ; TRUE - en cours d'exécution.
    VAR reached = GoToPoint(1279, 540, 20, 1, 2, TRUE)

    # Vous ne pouvez continuer l'action sur la cible qu'après succès.
    # = TRUE équivaut à = 1 ; = FALSE équivaut à = 0.
    IF reached = TRUE THEN
        UO.Print('Destination reached')
    ELSE
        # On ne boucle pas la répétition : on vérifie le chemin et les restrictions.
        UO.Print('Destination not reached')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Les lignes avec # sont des commentaires Basic : elles sont enregistrées lors de la copie et ne sont pas exécutées. L'exemple contient les deux parties nécessaires : la fonction GoToPoint et la procédure d'exécution Main.
- Les six paramètres de GoToPoint sont transmis à MoveXYZ sans modification. Quatre paramètres supplémentaires sont spécifiés à l'intérieur de la fonction : 8000 ms, 100 changements de position observés, contournement de caractères et ouverture de portes.
- Pour cet objectif, 1279/540/20 avec tolérances 1/2 conviennent X=1278..1280, Y=539..541, Z=18..22. Un point situé à une autre altitude au-delà de 18..22 n'est pas considéré comme atteint.
- Il s'agit d'un wrapper autour de la commande réelle, et non d'une seconde implémentation de la recherche de chemin dans le script. Il n'appelle pas de GetPathArray supplémentaire et ne déclenche pas de tentatives infinies. Si ce n'est pas le cas, la procédure appelante reçoit 0 et choisit sa propre action ultérieure.

## Vitesse normale de déplacement

Intervalle minimal par pas : à pied — marche 400 ms, course 200 ms ; monté — marche 200 ms, course 100 ms.

Ce sont les limites du client, pas des réglages du serveur détectés automatiquement. Les modes de vitesse du serveur et le vol sont traités séparément. Les temporisations du script peuvent ralentir le déplacement, sans abaisser ces limites.

Pas, trajets, Follow, souris/clavier et carte partagent la file du personnage. Changer de trajet, tourner ou recevoir une correction de position du serveur ne supprime pas le délai restant après une demande de pas. Un retard ne provoque pas une rafale de rattrapage. Confirmations, obstacles et mauvaise connexion peuvent ralentir le déplacement.

---

[ru](API-UO-MoveXYZ) · [en](API-UO-MoveXYZ-en) · [uk](API-UO-MoveXYZ-uk) · [de](API-UO-MoveXYZ-de) · [fr](API-UO-MoveXYZ-fr) · [it](API-UO-MoveXYZ-it) · [es](API-UO-MoveXYZ-es) · [zh-tw](API-UO-MoveXYZ-zh-tw) · [ja](API-UO-MoveXYZ-ja) · [ko](API-UO-MoveXYZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
