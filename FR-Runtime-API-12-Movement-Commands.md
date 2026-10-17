[Українська](Runtime-API-12-Movement-Commands) · [Русский](RU-Runtime-API-12-Movement-Commands) · [English](EN-Runtime-API-12-Movement-Commands) · [Deutsch](DE-Runtime-API-12-Movement-Commands) · [Français](FR-Runtime-API-12-Movement-Commands) · [Italiano](IT-Runtime-API-12-Movement-Commands) · [Español](ES-Runtime-API-12-Movement-Commands) · [繁體中文](ZH-TW-Runtime-API-12-Movement-Commands) · [日本語](JA-Runtime-API-12-Movement-Commands) · [한국어](KO-Runtime-API-12-Movement-Commands)

# Runtime API — Commandes de mouvement

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-addstep"></a>
### [UO.AddStep](FR-UO-Topic-movement#uo-addstep)

[Mouvement](FR-UO-Topic-movement)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-cancelmove"></a>
### [UO.CancelMove](FR-UO-Topic-movement#uo-cancelmove)

[Mouvement](FR-UO-Topic-movement)

Désactive l'autorisation de mouvements supplémentaires par le script via MoveOff.


<a id="api-uo-fixwalk"></a>
### [UO.FixWalk](FR-UO-Topic-movement#uo-fixwalk)

[Mouvement](FR-UO-Topic-movement)

Imprime un avis indiquant que le correctif client natif existant FixWalk n'est pas requis par ClassicUO.


<a id="api-uo-getdirection"></a>
### [UO.GetDirection](FR-UO-Topic-movement#uo-getdirection)

[Mouvement](FR-UO-Topic-movement)

Lit la direction du caractère à partir du modèle client.


<a id="api-uo-getnextstepz"></a>
### [UO.GetNextStepZ](FR-UO-Topic-world-geometry#uo-getnextstepz)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Calcule la hauteur estimée de la prochaine marche dans la direction spécifiée.


<a id="api-uo-getwalkmounttimer"></a>
### [UO.GetWalkMountTimer](FR-UO-Topic-movement#uo-getwalkmounttimer)

[Mouvement](FR-UO-Topic-movement)

Affiche l'intervalle configuré d'un pas de marche à cheval en millisecondes. Utile pour vérifier le mode, estimer le timing et enregistrer le réglage avant de ralentir temporairement.


<a id="api-uo-getwalkunmounttimer"></a>
### [UO.GetWalkUnmountTimer](FR-UO-Topic-movement#uo-getwalkunmounttimer)

[Mouvement](FR-UO-Topic-movement)

Affiche l'intervalle configuré d'un pas de marche en millisecondes. Utile pour vérifier le mode, estimer le timing et enregistrer le réglage avant de ralentir temporairement.


<a id="api-uo-laststepquseddoor"></a>
### [UO.LastStepQUsedDoor](FR-UO-Topic-movement#uo-laststepquseddoor)

[Mouvement](FR-UO-Topic-movement)

Lit ou modifie manuellement l'indicateur de tentative d'ouverture de porte de la dernière commande StepQ.


<a id="api-uo-massmove"></a>
### [UO.MassMove](FR-UO-Topic-items#uo-massmove)

[Objets](FR-UO-Topic-items)

Permet un transfert de masse unique d'éléments du type sélectionné. Après avoir activé MassMove, faites glisser un élément approprié avec la souris : le conteneur source en est déterminé. D'autres éléments de ce type provenant de la même source suivent automatiquement. Le troisième paramètre est TYPE/Graphic, pas le ID de l'élément. Tous les formulaires incluent l'attente du premier transfert manuel ; la destination explicite précise où il ira.


<a id="api-uo-masspricemove"></a>
### [UO.MassPriceMove](FR-UO-Topic-shops-vendors#uo-masspricemove)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Permet le transfert de masse d'articles d'un TYPE avec tarification automatique dans l'inventaire de votre fournisseur. La source est déterminée par le premier transfert manuel. Chaque pile est entièrement transférée et est considérée comme un élément ; après sa demande de prix, le client répond et continue ensuite la file d'attente.


<a id="api-uo-move"></a>
### [UO.Move](FR-UO-Topic-movement#uo-move)

[Mouvement](FR-UO-Topic-movement)

Lit s'il existe un itinéraire automatique ou des étapes de caractère qui ne sont pas encore terminées.


<a id="api-uo-movebetweentwocorners"></a>
### [UO.moveBetweenTwoCorners](FR-UO-Topic-movement-Part-2#uo-movebetweentwocorners)

[Mouvement](FR-UO-Topic-movement)

Résolution diagonale avec deux carrés latéraux bloqués.


<a id="api-uo-moveboat"></a>
### [UO.MoveBoat](FR-UO-Topic-boats#uo-moveboat)

[Bateaux](FR-UO-Topic-boats)

Demande la direction et la vitesse du bateau.


<a id="api-uo-moveexitondisconnect"></a>
### [UO.moveExitOnDisconnect](FR-UO-Topic-movement-Part-2#uo-moveexitondisconnect)

[Mouvement](FR-UO-Topic-movement)

Arrêter/refuser le mouvement lorsque la connexion est déconnectée.


<a id="api-uo-moveheuristicmult"></a>
### [UO.moveHeuristicMult](FR-UO-Topic-movement-Part-2#uo-moveheuristicmult)

[Mouvement](FR-UO-Topic-movement)

Multiplicateur heuristique Pathfinder en pourcentage.


<a id="api-uo-moveitem"></a>
### [UO.MoveItem](FR-UO-Topic-items-Part-2#uo-moveitem)

[Objets](FR-UO-Topic-items)

Transporte un objet/une pile spécifique par serial : capturé et déposé dans un conteneur ou sur le sol.


<a id="api-uo-moveitems"></a>
### [UO.MoveItems](FR-UO-Topic-items-Part-2#uo-moveitems)

[Objets](FR-UO-Topic-items)

Transfère tous les éléments appropriés directement d’un conteneur à un autre ou au sol. Les éléments sont sélectionnés par graphic et hue ; chaque pile est transférée entièrement. Il s'agit de transporter des objets, pas de marcher avec un personnage ou d'activer interactivement MassMove.


<a id="api-uo-moveoff"></a>
### [UO.MoveOff](FR-UO-Topic-movement#uo-moveoff)

[Mouvement](FR-UO-Topic-movement)

Désactive les étapes clés PMove compatibles.


<a id="api-uo-moveon"></a>
### [UO.MoveOn](FR-UO-Topic-movement#uo-moveon)

[Mouvement](FR-UO-Topic-movement)

Active les étapes clés PMove compatibles.


<a id="api-uo-moverstop"></a>
### [UO.MoverStop](FR-UO-Topic-movement#uo-moverstop)

[Mouvement](FR-UO-Topic-movement)

Arrête l'itinéraire automatique de Pathfinder.


<a id="api-uo-moveturncost"></a>
### [UO.moveTurnCost](FR-UO-Topic-movement-Part-2#uo-moveturncost)

[Mouvement](FR-UO-Topic-movement)

Coût supplémentaire du changement de direction lors de la recherche d'un chemin.


<a id="api-uo-movexy"></a>
### [UO.MoveXY](FR-UO-Topic-movement#uo-movexy)

[Mouvement](FR-UO-Topic-movement)

Déplace le personnage vers X/Y avec cinq paramètres requis et attend le résultat.


<a id="api-uo-movexyz"></a>
### [UO.MoveXYZ](FR-UO-Topic-movement#uo-movexyz)

[Mouvement](FR-UO-Topic-movement)

Déplace le personnage vers un point du monde avec des tolérances horizontales et verticales distinctes.


<a id="api-uo-pmove"></a>
### [UO.PMove](FR-UO-Topic-movement-Part-2#uo-pmove)

[Mouvement](FR-UO-Topic-movement)

Commande de déplacement compatible vers X/Y via des étapes clés distinctes avec une limite de 30 secondes.


<a id="api-uo-predicteddirection"></a>
### [UO.PredictedDirection](FR-UO-Topic-movement-Part-2#uo-predicteddirection)

[Mouvement](FR-UO-Topic-movement)

Lit le côté de la direction prédite après les pas déjà mis en file d'attente du personnage.


<a id="api-uo-removeearrings"></a>
### [UO.RemoveEarrings](FR-UO-Topic-character-Part-4#uo-removeearrings)

[Personnage](FR-UO-Topic-character)

Demande la suppression d’un élément de la couche Ear.


<a id="api-uo-removefigure"></a>
### [UO.RemoveFigure](FR-UO-Topic-client-ui#uo-removefigure)

[Client UI](FR-UO-Topic-client-ui)

Supprime une figure de carte locale par son ID.


<a id="api-uo-removefromparty"></a>
### [UO.RemoveFromParty](FR-UO-Topic-party#uo-removefromparty)

[Groupe](FR-UO-Topic-party)

Demande la suppression d'un membre du groupe par serial.


<a id="api-uo-removehat"></a>
### [UO.RemoveHat](FR-UO-Topic-character-Part-4#uo-removehat)

[Personnage](FR-UO-Topic-character)

Demande la suppression d’un élément de la couche Hat.


<a id="api-uo-removeneckless"></a>
### [UO.RemoveNeckless](FR-UO-Topic-character-Part-4#uo-removeneckless)

[Personnage](FR-UO-Topic-character)

Demande qu’un élément soit supprimé du calque Neck.


<a id="api-uo-removering"></a>
### [UO.RemoveRing](FR-UO-Topic-character-Part-4#uo-removering)

[Personnage](FR-UO-Topic-character)

Demande la suppression d’un élément de la couche Ring.


<a id="api-uo-removeuserstatic"></a>
### [UO.RemoveUserStatic](FR-UO-Topic-world-geometry-Part-2#uo-removeuserstatic)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Supprime l'enregistrement statique de l'utilisateur à ID.


<a id="api-uo-specmove"></a>
### [UO.Specmove](FR-UO-Topic-combat#uo-specmove)

[Combat](FR-UO-Topic-combat)

Envoie une requête en une étape directement au pont.


<a id="api-uo-step"></a>
### [UO.Step](FR-UO-Topic-movement-Part-2#uo-step)

[Mouvement](FR-UO-Topic-movement)

Demande une seule étape/rotation et, si une étape a été envoyée, attend la confirmation du serveur.


<a id="api-uo-stepq"></a>
### [UO.StepQ](FR-UO-Topic-movement-Part-2#uo-stepq)

[Mouvement](FR-UO-Topic-movement)

Demande une étape dans la file d'attente ; le formulaire complémentaire peut attendre que la file d'attente se libère et soit confirmée.


<a id="api-uo-stopboat"></a>
### [UO.StopBoat](FR-UO-Topic-boats#uo-stopboat)

[Bateaux](FR-UO-Topic-boats)

Demande au bateau de s'arrêter.

[UO.LimitMove](FR-API-UO-LimitMove) — Limite de distance du déplacement. UO.LimitMove limite la distance à la destination : 2000 par défaut, zéro sans limite. Les limites cachées de 4096 pas/nœuds et 10000 nœuds sont supprimées. Le travail se déroule par tranches interruptibles. GetPathArray respecte le seuil d’endurance moveThroughNPC et moveOpenDoor.
