[Українська](Runtime-API-12-Movement-Commands) · [Русский](RU-Runtime-API-12-Movement-Commands) · [English](EN-Runtime-API-12-Movement-Commands) · [Deutsch](DE-Runtime-API-12-Movement-Commands) · [Français](FR-Runtime-API-12-Movement-Commands) · [Italiano](IT-Runtime-API-12-Movement-Commands) · [Español](ES-Runtime-API-12-Movement-Commands) · [繁體中文](ZH-TW-Runtime-API-12-Movement-Commands) · [日本語](JA-Runtime-API-12-Movement-Commands) · [한국어](KO-Runtime-API-12-Movement-Commands)

# Runtime API — Commandes de mouvement

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-addstep"></a>
### [UO.AddStep](FR-UO-Topic-movement#uo-addstep)

[Mouvement](FR-UO-Topic-movement)

Ajoute les valeurs transmises à la liste de compatibilité du même nom pour le runtime actuel. Les éléments sont sérialisés via |; Il s'agit d'une modification de la liste locale et non d'une action de jeu indépendante.

<a id="api-uo-cancelmove"></a>
### [UO.CancelMove](FR-UO-Topic-movement#uo-cancelmove)

[Mouvement](FR-UO-Topic-movement)

Empêche tout mouvement ultérieur via le gestionnaire de scripts. CancelMove appelle le même chemin que MoveOff. Pour les commandes de déplacement ultérieures, la résolution peut être restaurée par MoveOn().

<a id="api-uo-fixwalk"></a>
### [UO.FixWalk](FR-UO-Topic-movement#uo-fixwalk)

[Mouvement](FR-UO-Topic-movement)

Commande obsolète pour réparer un autre client natif. Dans ClassicUO, il imprime uniquement un message indiquant qu'un tel correctif n'est pas requis. N'altère pas le mouvement, la parole ou les contenants.

<a id="api-uo-getdirection"></a>
### [UO.GetDirection](FR-UO-Topic-movement#uo-getdirection)

[Mouvement](FR-UO-Topic-movement)

Renvoie la direction (0–7) dans laquelle le mobile avec ObjID fait face.

<a id="api-uo-getnextstepz"></a>
### [UO.GetNextStepZ](FR-UO-Topic-world-geometry#uo-getnextstepz)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Calcule le niveau Z attendu pour l'étape suivante à partir de (CurrX, CurrY) dans la direction (DestX, DestY) dans le monde WorldNum, en commençant à CurrZ.

<a id="api-uo-getwalkmounttimer"></a>
### [UO.GetWalkMountTimer](FR-UO-Topic-movement#uo-getwalkmounttimer)

[Mouvement](FR-UO-Topic-movement)

Renvoie le délai de marche actuel (en millisecondes) utilisé lorsque le personnage est monté et marche.

<a id="api-uo-getwalkunmounttimer"></a>
### [UO.GetWalkUnmountTimer](FR-UO-Topic-movement#uo-getwalkunmounttimer)

[Mouvement](FR-UO-Topic-movement)

Renvoie le délai de marche actuel (en millisecondes) utilisé lorsque le personnage marche.

<a id="api-uo-laststepquseddoor"></a>
### [UO.LastStepQUsedDoor](FR-UO-Topic-movement#uo-laststepquseddoor)

[Mouvement](FR-UO-Topic-movement)

When `moveOpenDoor` is enabled, `StepQ` now probes the actual ClassicUO door in the step direction and updates this state automatically before queuing the step. If no represented door is found, the normal OpenDoor fallback is still attempted but the automatic recognized-door flag remains `0`.

<a id="api-uo-massmove"></a>
### [UO.MassMove](FR-UO-Topic-items#uo-massmove)

[Objets](FR-UO-Topic-items)

Vous permet de dupliquer le mouvement d’un élément de référence avec plusieurs éléments du même type.

<a id="api-uo-masspricemove"></a>
### [UO.MassPriceMove](FR-UO-Topic-shops-vendors#uo-masspricemove)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Pour les fragments dans lesquels le prix d'un article est défini au moment où l'article est placé dans le sac du vendeur (par exemple, AoP, Wolfpack), vous pouvez utiliser la commande MassPriceMove pour définir le prix d'un grand nombre d'articles identiques.

<a id="api-uo-move"></a>
### [UO.Move](FR-UO-Topic-movement#uo-move)

[Mouvement](FR-UO-Topic-movement)

Renvoie l'état de mouvement actuel via IsMoving : 1 - le personnage bouge, 0 - ne bouge pas. N'accepte pas les coordonnées et ne démarre pas la recherche d'itinéraire. Si le résultat est différent de zéro, met à jour TicksAnim. Pour vous déplacer vers un point, utilisez MoveXY, NewMoveXY ou MoveXYZ.

<a id="api-uo-movebetweentwocorners"></a>
### [UO.moveBetweenTwoCorners](FR-UO-Topic-movement-Part-2#uo-movebetweentwocorners)

[Mouvement](FR-UO-Topic-movement)

The getter returns the current flag; the setter stores true/false. The Pathfinder applies it separately from moveThroughCorner when both orthogonal side cells of a diagonal are blocked.

<a id="api-uo-moveboat"></a>
### [UO.MoveBoat](FR-UO-Topic-boats#uo-moveboat)

[Bateaux](FR-UO-Topic-boats)

Contrôle le bateau piloté par le personnage via le contrôle par lots HS (le même mécanisme que le contrôle de la souris dans le client officiel ; lot 0xBF, sous-commande 0x33).

<a id="api-uo-moveexitondisconnect"></a>
### [UO.moveExitOnDisconnect](FR-UO-Topic-movement-Part-2#uo-moveexitondisconnect)

[Mouvement](FR-UO-Topic-movement)

The getter returns the current bool state; the setter normalizes to 0/1. When true, the wrapper and Pathfinder abort on disconnect. When false, out-of-game processing pauses without clearing the route, allowing later continuation after reconnection if the surrounding caller remains active.

<a id="api-uo-moveheuristicmult"></a>
### [UO.moveHeuristicMult](FR-UO-Topic-movement-Part-2#uo-moveheuristicmult)

[Mouvement](FR-UO-Topic-movement)

The getter returns the configured non-negative weight; the setter clamps negative input to 0. MoveTo applies max(1,value). Optimized=true uses that weight in the A* remaining-distance cost; Optimized=false forces an effective value of 1 for that request.

<a id="api-uo-moveitem"></a>
### [UO.MoveItem](FR-UO-Topic-items-Part-2#uo-moveitem)

[Objets](FR-UO-Topic-items)

Déplace un élément vers le conteneur spécifié ou vers le sol.

<a id="api-uo-moveitems"></a>
### [UO.MoveItems](FR-UO-Topic-items-Part-2#uo-moveitems)

[Objets](FR-UO-Topic-items)

Déplace tous les éléments du type et de la couleur spécifiés du conteneur source vers le conteneur de destination.

<a id="api-uo-moveoff"></a>
### [UO.MoveOff](FR-UO-Topic-movement#uo-moveoff)

[Mouvement](FR-UO-Topic-movement)

Empêche tout mouvement ultérieur via le gestionnaire de scripts. CancelMove appelle le même chemin que MoveOff. Pour les commandes de déplacement ultérieures, la résolution peut être restaurée par MoveOn().

<a id="api-uo-moveon"></a>
### [UO.MoveOn](FR-UO-Topic-movement#uo-moveon)

[Mouvement](FR-UO-Topic-movement)

Permet de se déplacer via le gestionnaire de script client. Ne définit pas d'itinéraire et n'envoie pas le personnage vers un point.

<a id="api-uo-moverstop"></a>
### [UO.MoverStop](FR-UO-Topic-movement#uo-moverstop)

[Mouvement](FR-UO-Topic-movement)

Arrête la recherche de chemin/le mouvement du client actuel via StopMoving. Ne fixe pas de nouvel objectif.

<a id="api-uo-moveturncost"></a>
### [UO.moveTurnCost](FR-UO-Topic-movement-Part-2#uo-moveturncost)

[Mouvement](FR-UO-Topic-movement)

The getter returns the stored non-negative cost; the setter clamps negative input to 0. Scripted A* adds this cost whenever a candidate route changes direction after the first step, preferring straighter routes as the value grows.

<a id="api-uo-movexy"></a>
### [UO.MoveXY](FR-UO-Topic-movement#uo-movexy)

[Mouvement](FR-UO-Topic-movement)

Déplace le caractère vers Xdst,Ydst avec la hauteur actuelle et la tolérance de précision. Renvoie 1 uniquement lorsque la tolérance finale est atteinte, sinon 0. Optimisé inclut la vérification des quatre cellules suivantes de l'itinéraire ; sans cela, le plus proche est vérifié. Un A* précalculé est utilisé avec la reprogrammation lorsque les obstacles changent. La précision est limitée aux cellules 0–20, Running est converti en valeur booléenne. Il s'agit d'un mécanisme distinct des curseurs d'exploration manuelle de la souris.

<a id="api-uo-movexyz"></a>
### [UO.MoveXYZ](FR-UO-Topic-movement#uo-movexyz)

[Mouvement](FR-UO-Topic-movement)

Se déplace vers un point 3D x,y,z. accuracyXY — tolérance horizontale (0–20), accuracyZ — tolérance verticale (0–255), fonctionnement — mode de fonctionnement. Renvoie 1 uniquement si les deux tolérances sont atteintes. Dans les formulaires étendus, le timeout est spécifié en ms, maxSteps limite le nombre d'étapes ; 0 signifie aucune restriction supplémentaire. Les avoidMobiles/openDoors omis sont hérités du runtime.

<a id="api-uo-pmove"></a>
### [UO.PMove](FR-UO-Topic-movement-Part-2#uo-pmove)

[Mouvement](FR-UO-Topic-movement)

Déplacement séquentiel hérité vers x, y : choisit la direction, fait un pas et attend 75 ms, en répétant jusqu'à ce que le point soit atteint ou 30 secondes. N’utilise pas le A* complet. La forme à trois arguments accepte z, mais l'implémentation actuelle ne l'utilise pas. Pour tenir compte des hauteurs et des obstacles, utilisez MoveXYZ.

<a id="api-uo-predicteddirection"></a>
### [UO.PredictedDirection](FR-UO-Topic-movement-Part-2#uo-predicteddirection)

[Mouvement](FR-UO-Topic-movement)

Renvoie la direction prévue du personnage en fonction de la trajectoire de mouvement actuelle.

<a id="api-uo-removeearrings"></a>
### [UO.RemoveEarrings](FR-UO-Topic-character-Part-4#uo-removeearrings)

[Personnage](FR-UO-Topic-character)

Retirer les boucles d'oreilles

<a id="api-uo-removefigure"></a>
### [UO.RemoveFigure](FR-UO-Topic-client-ui#uo-removefigure)

[Client UI](FR-UO-Topic-client-ui)

Removes the corresponding client-side overlay from `WorldMapGump` and from C# runtime figure state.

<a id="api-uo-removefromparty"></a>
### [UO.RemoveFromParty](FR-UO-Topic-party#uo-removefromparty)

[Groupe](FR-UO-Topic-party)

Envoie une demande pour exclure le mobile spécifié du groupe (partie).

<a id="api-uo-removehat"></a>
### [UO.RemoveHat](FR-UO-Topic-character-Part-4#uo-removehat)

[Personnage](FR-UO-Topic-character)

Supprime un élément de la couche Chapeau via Unequip. Le résultat dépend de la disponibilité de l'élément et de l'autorisation du serveur pour l'opération.

<a id="api-uo-removeneckless"></a>
### [UO.RemoveNeckless](FR-UO-Topic-character-Part-4#uo-removeneckless)

[Personnage](FR-UO-Topic-character)

Retirez le collier

<a id="api-uo-removering"></a>
### [UO.RemoveRing](FR-UO-Topic-character-Part-4#uo-removering)

[Personnage](FR-UO-Topic-character)

Supprime un élément du calque Ring via Unequip.

<a id="api-uo-removeuserstatic"></a>
### [UO.RemoveUserStatic](FR-UO-Topic-world-geometry-Part-2#uo-removeuserstatic)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Supprime un objet statique personnalisé par son ID des données cartographiques locales.

<a id="api-uo-specmove"></a>
### [UO.Specmove](FR-UO-Topic-combat#uo-specmove)

[Combat](FR-UO-Topic-combat)

Envoie une étape : direction normalisée par AND 7, la course optionnelle permet la course. Il ne s’agit pas de construire un itinéraire vers des coordonnées.

<a id="api-uo-step"></a>
### [UO.Step](FR-UO-Topic-movement-Part-2#uo-step)

[Mouvement](FR-UO-Topic-movement)

Queues the movement request and waits for the ACK/DENY associated with that exact sequence, returning the runtime movement result code.

<a id="api-uo-stepq"></a>
### [UO.StepQ](FR-UO-Topic-movement-Part-2#uo-stepq)

[Mouvement](FR-UO-Topic-movement)

Queues one movement request through PlayerMobile.Walker and returns the real walk sequence/request identifier without waiting for acknowledgement.

<a id="api-uo-stopboat"></a>
### [UO.StopBoat](FR-UO-Topic-boats#uo-stopboat)

[Bateaux](FR-UO-Topic-boats)

Arrête le bateau que conduit le personnage.
