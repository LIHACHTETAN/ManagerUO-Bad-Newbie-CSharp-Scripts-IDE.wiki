# UO.Follow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Permet le suivi en arrière-plan du caractère chargé/NPC ou le déplacement vers le point X, Y, Z. Pendant la conduite, le client vérifie les conditions d'arrêt transmises ; le script continue son exécution immédiatement après l'appel.

## Syntaxe exacte

```text
UO.Follow() -> Integer
UO.Follow(target:Any) -> Integer
UO.Follow(target:Any, distance:Any) -> Integer
UO.Follow(target:Any, distance:Any, running:Any) -> Integer
UO.Follow(target:Any, distance:Any, running:Any, stopConditions:Any) -> Integer
UO.Follow(x:Any, y:Any, z:Any, distance:Any, running:Any) -> Integer
UO.Follow(x:Any, y:Any, z:Any, distance:Any, running:Any, stopConditions:Any) -> Integer
```

## Paramètres

- `target` — Caractère Serial/NPC : Integer, hex/chaîne décimale, lasttarget ou un nom préalablement enregistré via AddObject. Ce ne sont pas des graphic/type ni des coordonnées. Vous ne pouvez pas vous suivre ni suivre un objet. 0 arrête de suivre. Sans arguments, Follow() l'arrête également ; la vue n'apparaît pas.
- `distance` — Tolérance pour X/Y dans les cellules : maximum |dx| et |dy|. Pour le caractère Integer 1..18, 1 par défaut ; la différence entre Z et 16 est acceptable. Pour le point Integer 0..18, l'argument est obligatoire : 0 nécessite l'exactitude de X/Y, 2 permet de s'arrêter dans deux cellules ; Z devrait correspondre exactement. Une valeur non valide ne remplace pas le comportement précédent.
- `running` — Valeur compatible Boolean : true/1-course à pied, false/0-marche ; par défaut true. Les limites de vitesse, d'endurance, de paralysie et d'obstacles du serveur demeurent. L'indicateur n'accélère pas les étapes du serveur.
- `stopConditions` — Tableau facultatif de conditions d'arrêt : quatrième argument pour le caractère, sixième pour les coordonnées. Chaque élément est un tableau d'exactement trois valeurs [field, comparison, threshold]. field et comparison - lignes, threshold - Integer/Decimal ; Les true/false (1/0) conviennent aux drapeaux. Le déclenchement de TOUTE condition est terminé par Follow (OR). Un tableau vide n'ajoute pas de conditions. Le nombre d'éléments n'est pas limité par les éléments fixes 3/5/10, mais est limité par la mémoire ; Les grandes listes sont vérifiées par morceaux. Les champs et unités autorisés sont répertoriés ci-dessous ; un champ inconnu, un opérateur ou une forme de tableau non valide provoque une erreur avant de remplacer l'ancien Follow.
- `x` — Uniquement les formulaires avec des arguments 5/6 : coordonnées du monde entier sur la carte actuelle, 0..65535 et à l'intérieur des limites de la carte chargée. Ce ne sont pas des coordonnées de fenêtre/gump et non serial. Il n'y a pas de transfert vers une autre carte.
- `y` — Uniquement les formulaires avec des arguments 5/6 : coordonnées du monde entier sur la carte actuelle, 0..65535 et à l'intérieur des limites de la carte chargée. Ce ne sont pas des coordonnées de fenêtre/gump et non serial. Il n'y a pas de transfert vers une autre carte.
- `z` — Uniquement les formulaires avec des arguments 5/6 : hauteur mondiale entière -128..127. Cette hauteur est nécessaire à la réalisation, précisez donc Z la surface disponible du sol souhaité. Il n'y a pas de valeurs distinctes « n'importe quel Z » ni de sélection automatique de la hauteur.

## Retour

Integer 1 (true) — le mode suivant a été accepté par le client ou une demande d'arrêt a été exécutée ; Integer 0 (false) - aucun personnage approprié n'est chargé, le joueur est indisponible/mort, la cible est hors de vue, la distance est incorrecte ou le client ne soutient pas l'équipe. Ce n'est pas le résultat de l'arrivée, ni serial, ni le nombre de pas. Autorisé IF result = 1 et IF result = true. Des erreurs de type/nom d'objet inconnu peuvent provoquer une erreur de script. Pour les coordonnées, 0 signifie également X/Y/Z ou tolérance non valide. 1 signifie accepter uniquement la tâche en arrière-plan ; l'arrivée et l'occupation future doivent encore être confirmées.

## Comportement

- Exactement un mode Follow par client : caractère ou coordonnées. Un appel réussi remplace à nouveau la cible et les paramètres. Un défi raté n'annule pas l'objectif précédent. Pour suivre un personnage, il doit déjà être dans la liste chargée Mobiles au sein de ClientViewRange ; le point de coordonnées peut être plus éloigné que la vue.
- En atteignant distance à proximité du personnage, la marche s'arrête, mais le mode reste activé et reprend le mouvement lorsque la cible s'éloigne. Près du point de coordonnées, la tâche est complètement terminée si la tolérance X/Y et la tolérance exacte Z sont respectées. La commande ne signale pas l'accessibilité garantie de la route au démarrage.
- Follow(), Follow(0), MoverStop(), un mouvement manuel de la souris/flèche, une nouvelle route de script ou le suivi d'un client standard arrêtera ce mode. TerminateAll/Terminate("all") l'arrête également. L'annulation du script propriétaire toujours en cours d'exécution l'arrête Follow.
- Les deux modes se terminent lorsque la carte ou le personnage change, que le joueur meurt ou que la connexion est déconnectée. Le suivi du personnage s'arrête également lorsque la cible disparaît de la mémoire/de la vue. L'apparition ultérieure d'une cible ne déclenche pas automatiquement le mode : un nouveau Follow est nécessaire.
- La fermeture de IDE n’arrête pas le mode. L'achèvement normal du script en cours d'exécution laisse Follow activé. Une pause de script n'est pas en soi une pause pour ce mode client ; avant de faire une pause, utilisez Follow(0) lorsque le mouvement doit être arrêté.
- Pathfinder recherche le chemin par portions sur le thread du jeu ; une recherche en cours n’est pas relancée. Les mises à jour ordinaires du trajet mobile sont espacées d’au moins 500 ms. Après un refus ou une fin de trajet sans rapprochement, les trois premiers délais sont de 1000 ms, puis 2000, 4000 et au plus 5000 ms. Une modification de X/Y/Z du joueur ou de la cible remet le compteur d’échecs à zéro ; une cible déplacée peut réduire l’attente à 500 ms. Il n’y a pas de limite totale de tentatives pour une cible mobile valide : le mode peut rester actif sans mouvement ; utilisez elapsed ou arrêtez-le explicitement. Une tâche de coordonnées se termine après un échec définitif du trajet.
- Follow ne lance pas de recherche de cible manquante, ne se téléporte pas et n'ouvre pas les portes tout seul. Les étapes déjà envoyées au serveur peuvent se terminer après une commande d'arrêt. Dans l'option Classic sans Basic IDE, la commande de script n'est pas disponible.
- Champs Distance/Temps : distance — distance actuelle jusqu'à la cible dans les cellules max(abs(dx),abs(dy)) ; height est la différence absolue Z en unités mondiales ; elapsed - millisecondes depuis l'adoption de ce Follow. distance > 12 s'arrête lorsque vous vous déplacez plus loin que les cellules 12, elapsed >= 30000 - après les secondes 30. Les Follow répétés et réussis recommencent à compter.
- L'état de votre personnage : self.hp / self.mana / self.stam - valeurs actuelles ; self.hppercent / self.manapercent / self.stampercent - pourcentages de 0..100 par rapport au maximum correspondant. Un maximum inconnu (<=0) signifie une valeur inconnue : la condition pour cette caractéristique ne fonctionne pas et ne reçoit pas le 0 fictif.
- Champs logiques de votre personnage : self.poisoned (empoisonné), self.paralyzed (paralysé), self.hidden (caché). Valeurs 1/0. Par exemple, self.paralyzed = true arrête de suivre lorsqu'il est paralysé.
- Champs cibles : target.dead - mobile mort, target.hidden - masqué, target.visible - visible pour le client (pas CheckLOS), target.hp / target.hppercent - HP/intérêt chargé. Si HP max est inconnu, la condition HP ne se déclenche pas. Le serveur peut envoyer l'échelle relative HP du personnage de quelqu'un d'autre, donc hppercent est plus pratique pour elle.
- Champs cibles supplémentaires : target.notoriety - statut 0..7 (0 inconnu, 1 Innocent, 2 Ally, 3 Gray, 4 Criminal, 5 Enemy, 6 Murderer, 7 Invulnerable); target.body — graphic numérique du corps. Ce ne sont pas des vêtements type. Par exemple, target.notoriety <> 2 arrête la prise en charge lorsque le statut Ally est perdu.
- Opérateurs : "=", "<>", "<", "<=", ">", ">=". L'égalité est exacte ; pour les intérêts, vous avez généralement besoin d’un seuil de <= ou >=. Les champs ne sont pas sensibles à la casse. Les conditions sont des données, non exécutables par les lignes BASIC : les commandes arbitraires ou les noms de fonctions dans field ne sont pas appelés.
- Une copie des conditions est capturée lors de l'appel, y compris les seuils numériques. La modification du tableau/variable source ne met pas à jour le mode ; répétez Follow avec le nouveau tableau. Un mode annulé ne reprend pas lui-même lorsque la condition n'est plus remplie.
- Les conditions sont vérifiées à la fois pendant le mouvement et lorsque le personnage se trouve déjà près de la cible. Une liste régulière comprenant jusqu'à des éléments 64 est vérifiée dans une image de jeu, la vérification suivante n'a pas lieu avant après 250 ms. La plus grande liste contient des éléments 64 par image, puis une pause de 250 ms. Le champ elapsed peut s'arrêter après le seuil pendant la durée du contrôle/trame : ce n'est pas un temporisateur précis.
- Tant que la première vérification de la liste entière n'est pas terminée, un nouvel itinéraire ne commence pas. Si la condition est déjà remplie, Follow renverra 1 pour la demande acceptée, puis s'arrêtera à la mise à jour sans la première étape. Des paquets de pas du mouvement précédent peuvent avoir déjà été envoyés.
- Les nouvelles conditions ne désactivent pas les motifs d'arrêt obligatoires : perte de cible/joueur/carte/connexion, décès du joueur, annulation du propriétaire, Terminate all et mouvement manuel/autre. Le code du script n'est pas exécuté sur le fil de jeu ; Seules les valeurs locales répertoriées sont vérifiées.
- Formes de coordonnées : Follow(x,y,z,distance,running) et Follow(x,y,z,distance,running,stopConditions). Les cinq premiers arguments sont requis. Follow(x,y,z) n'est pas une notation de coordonnées abrégée : les trois arguments signifient toujours target,distance,running.
- En mode coordonnées, distance dans la condition signifie la distance restante le long de X/Y jusqu'au point, height est la différence absolue par rapport à son Z ; Les elapsed et tous les self.* fonctionnent comme d'habitude. Les champs target.* ne sont pas valides : le point n'a pas de HP, de corps ou de statut. Essayer de les transmettre provoque une erreur de script jusqu'à ce que l'ancien mode soit remplacé.
- Les conditions sont vérifiées avant le premier itinéraire, lors de son calcul et pendant le déplacement du personnage. Le déclenchement de n'importe quelle condition supprime la tâche et annule le chemin qui lui appartient. La fréquence et le traitement des grandes listes sont les mêmes que pour suivre un caractère ; les étapes déjà envoyées au serveur peuvent se terminer.
- La tâche de coordonnées se termine lorsque le point est atteint ou lorsque la recherche et le mouvement échouent/se terminent sans l'atteindre. Les tentatives infinies vers un point inaccessible ne sont pas déclenchées. Les recalculs internes habituels de Pathfinder en cas d'obstacles sont conservés. Une fois terminé, quitter l'emplacement ne reprend pas la tâche.
- Si Pathfinder a déjà envoyé les dernières étapes et terminé le chemin, mais que ces étapes sont toujours en cours d'exécution/en attente de confirmation, la tâche continue de vérifier les conditions. La file d'attente des étapes envoyées elle-même n'est pas effacée : elle doit être traitée par le mécanisme normal de déplacement et de confirmation du serveur.
- La liste peut être assemblée via List.Add en DO...LOOP ou FOR, puis transmise une fois à checks.ToArray() comme dernier argument du formulaire approprié. Il n'est pas nécessaire d'appeler à nouveau Follow à chaque itération : cela remplace le mode et réinitialise elapsed. Le nombre de lignes n'est pas limité à un petit nombre, mais l'ensemble des field pris en charge est limité aux champs répertoriés ci-dessus.
- Pour vos propres calculs et combinaisons ET/OU, utilisez la boucle BASIC habituelle : LOOP UNTIL (condition1) OrElse (condition2), et pour une exécution simultanée - AndAlso et parenthèses. LOOP termine uniquement la boucle, donc après cela, appelez explicitement UO.Follow(0), de préférence sur Finally. Cette boucle et ses vérifications existent pendant l'exécution du script ; le tableau stopConditions est vérifié par le client lui-même même après l'achèvement normal du script.
- Après 2000 ms sans changement de X/Y/Z du joueur, Follow mobile peut demander un nouveau trajet vers une cible immobile. Ce contrôle attend l’échéance du prochain essai, la fin de la recherche, le vidage de Player.Steps et de la file Walker, ainsi que l’autorisation du prochain pas. Il respecte une cadence lente et les confirmations en attente ; les pas envoyés ne sont pas effacés. Follow à coordonnées ne lance pas cette boucle externe indéfinie : Pathfinder assure son rétablissement limité.
- Le Pathfinder commun conserve au plus 8 exclusions temporaires de transitions dirigées X/Y/Z pendant 2000 ms, seulement après un déplacement refusé appartenant à la demande active. Les rotations, séquences inconnues, resynchronisations et demandes anciennes ou étrangères ne créent pas cet indice. Une nouvelle demande externe ou la perte du contexte carte/joueur les efface. La recherche dans la géométrie chargée essaie un détour ; elle ne connaît pas tous les obstacles serveur. Sans progression X/Y/Z du joueur, au plus 8 recalculs internes sont permis, espacés d’au moins 40 ms. L’absence de trajet complet ou l’épuisement du budget termine le trajet. La tâche de coordonnées finit après traitement des pas envoyés ; Follow mobile peut réessayer après son délai.
- Le contrôleur compare l’identifiant de sa demande de déplacement, pas seulement AutoWalking : une fin normale de trajet n’est pas une commande étrangère. StopOwnedPath transmet l’identifiant à StopAutoWalkIfRequestGeneration. Une nouvelle demande externe termine l’ancien Follow ; son arrêt n’annule pas le nouveau trajet étranger.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. InjectionApiUO

Le constructeur enregistre sept formes de UO.Follow : argument 0..4 pour le caractère/arrêt, 5/6 pour le point. Dans les formulaires 4/6, vérifie un ensemble de conditions.

Via IApiFollowBridge / IApiConditionalFollowBridge / IApiCoordinateFollowBridge, il transmet une demande au client et renvoie Integer 1 / 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `InjectionApiUO`.

#### 2. Follow

Sur le fil du jeu, il vérifie la disponibilité du Basic et lance la manette.

Désactive le suivi par défaut précédent après avoir accepté un nouvel objectif.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Follow`.

#### 3. Start

Vérifie la cible et la distance, se souvient de la carte, du joueur et du propriétaire.

Remplace le mode précédent uniquement après une vérification réussie.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Start`.

#### 4. Update

Pathfinder recherche le chemin par portions sur le thread du jeu ; une recherche en cours n’est pas relancée. Les mises à jour ordinaires du trajet mobile sont espacées d’au moins 500 ms. Après un refus ou une fin de trajet sans rapprochement, les trois premiers délais sont de 1000 ms, puis 2000, 4000 et au plus 5000 ms. Une modification de X/Y/Z du joueur ou de la cible remet le compteur d’échecs à zéro ; une cible déplacée peut réduire l’attente à 500 ms. Il n’y a pas de limite totale de tentatives pour une cible mobile valide : le mode peut rester actif sans mouvement ; utilisez elapsed ou arrêtez-le explicitement. Une tâche de coordonnées se termine après un échec définitif du trajet.

Après 2000 ms sans changement de X/Y/Z du joueur, Follow mobile peut demander un nouveau trajet vers une cible immobile. Ce contrôle attend l’échéance du prochain essai, la fin de la recherche, le vidage de Player.Steps et de la file Walker, ainsi que l’autorisation du prochain pas. Il respecte une cadence lente et les confirmations en attente ; les pas envoyés ne sont pas effacés. Follow à coordonnées ne lance pas cette boucle externe indéfinie : Pathfinder assure son rétablissement limité.

Près de la cible, il arrête le chemin et attend son prochain mouvement, en maintenant le mode.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Update`.

#### 5. Stop

Invoque StopOwnedPath et purifie la cible/propriétaire.

Le contrôleur compare l’identifiant de sa demande de déplacement, pas seulement AutoWalking : une fin normale de trajet n’est pas une commande étrangère. StopOwnedPath transmet l’identifiant à StopAutoWalkIfRequestGeneration. Une nouvelle demande externe termine l’ancien Follow ; son arrêt n’annule pas le nouveau trajet étranger.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Stop`.

#### 6. Parse

Sur le fil de script, il vérifie un tableau de chaînes, de noms de champs, d'opérateurs et de seuils numériques.

Crée des conditions immuables ; l'erreur ne remplace pas le mode précédent.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/FollowStopCondition.cs`; функция `Parse`.

#### 7. CheckStopConditions

Avant de planifier le mouvement, il ne vérifie pas plus que les conditions 64 par image ; après une passe complète, attend 250 ms.

La première correspondance appelle Stop ; les grandes listes ne sont pas entièrement traitées dans une seule image.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `CheckStopConditions`.

#### 8. StartAt

Vérifie les coordonnées, la tolérance, l'état du joueur et la compatibilité des conditions ; enregistre un point sur la carte actuelle.

Renvoie un signe d'acceptation de la tâche ; nous n’en sommes pas encore au point.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `StartAt`.

#### 9. Update

Vérifie les conditions avant de planifier et pendant un voyage actif. Transmet Pathfinder exact Z et tolérance X/Y.

Lorsqu'un chemin est atteint, arrêté ou échoue, il efface la tâche ; le numéro de piste protège le nouveau mouvement.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Update`.

#### 10. DelayRetry

Incrémente _failedPlans jusqu’à 32 : c’est une borne du compteur, pas du nombre d’essais. Les trois premiers échecs donnent 1000 ms, puis 2000, 4000 et 5000 ms. Écrit _nextPlan = now + delay, sans chercher ni envoyer de pas.

```csharp
_nextPlan = now + delay;
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `DelayRetry`.

#### 11. NotifyWalkDenied

Reçoit le StepInfo sauvegardé avant le vidage de la file. Seul un déplacement refusé de la demande courante et du même joueur/carte ajoute une transition XYZ dirigée à la liste de 8 entrées maximum pour 2000 ms. Marque _replanRequested si AutoWalking ; recherche et envoi viennent ensuite.

```csharp
if (AutoWalking)
    _replanRequested = true;
```

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `NotifyWalkDenied`.

#### 12. RebuildPathFromCurrentPosition

Refuse l’absence du joueur ou 8 essais sans progression de ses X/Y/Z. Conserve cible et règles, réinitialise la recherche, actualise le départ, incrémente le compteur et attend au moins 40 ms avant le prochain recalcul. true accepte une recherche par portions, pas un trajet complet ; false refuse le recalcul ou la recherche synchrone.

true accepte une recherche par portions, pas un trajet complet ; false refuse le recalcul ou la recherche synchrone.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `RebuildPathFromCurrentPosition`.

Aucun nouveau thread ou boucle d'attente n'est créé pour chaque Follow. Le contrôleur est mis à jour avec le gestionnaire de scripts, quelle que soit la fenêtre IDE ouverte.


## Exemples

### Courir après la dernière cible

```vb
SUB Main()
    # Tout d'abord, sélectionnez le personnage/NPC avec une cible de jeu normale.
    VAR leader = UO.GetSerial("lasttarget")
    # Uniquement target : distance=1, running=true.
    VAR accepted = UO.Follow(leader)
    IF accepted = true THEN
        UO.Print("Following is enabled; script continues")
    ELSE
        UO.Print("Select a loaded nearby character")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- leader - serial de la dernière cible. L'unité confirme l'acceptation du régime, pas l'arrivée. Après END SUB, le mode continue de fonctionner jusqu'à ce que la cible s'arrête/perde.

### Marchez sur trois places, puis arrêtez-vous

```vb
SUB Main()
    VAR leader = UO.GetSerial("lasttarget")
    # target = leader, distance = cellules 3, running = false.
    IF UO.Follow(leader, 3, false) = 1 THEN
        # Le script est libre de faire d'autres travaux. Ici, nous attendons les secondes 10.
        WAIT(10000)
        UO.Follow(0)
        UO.Print("Following stopped")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- WAIT est mesuré en millisecondes. Follow(0) désactive le mode de suivi général ; les mouvements ultérieurs de la cible ne provoquent plus de mouvement.

### Limitez le temps de trajet et garantissez de l'éteindre

```vb
SUB Main()
    # Le nom leader est préalablement stocké via AddObject.
    VAR leader = UO.GetSerial("leader")
    IF UO.Follow(leader, 2, true) = 0 THEN
        UO.Print("Cannot start following")
        RETURN
    END IF
    TRY
        VAR attempts = 0
        WHILE attempts < 20 AND UO.Exists(leader)
            # Nous ne rééditons pas Follow dans un cycle - le mode observe déjà la cible.
            WAIT(500)
            attempts = attempts + 1
        WEND
    FINALLY
        # Sans arguments, arrêtez. Il ne s’agit pas de choisir un nouvel objectif.
        UO.Follow()
    END TRY
END SUB
```

**Explication des paramètres et du déroulement:**

- distance=2, running=true ; attentes maximales de 20 pour 500 ms. Exists vérifie la présence d'un objet, mais pas l'accessibilité du chemin. FINALLY arrête le mode en sortie/erreur normale ; L'annulation d'urgence du propriétaire est également gérée par le client.

### Arrêtez-vous par distance, votre HP ou l'heure

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Fonction personnalisée : crée une seule ligne de condition.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR leader = UO.GetSerial("lasttarget")
    DIM conditions[2] # Trois conditions : indices 0, 1, 2.
    conditions[0] = StopWhen("distance", ">", 12)
    conditions[1] = StopWhen("self.hppercent", "<=", 40)
    conditions[2] = StopWhen("elapsed", ">=", 30000)
    # distance=2 voici la distance de suivi, pas la limite 12 qui est plus élevée.
    VAR accepted = UO.Follow(leader, 2, true, conditions)
    IF accepted = 0 THEN
        UO.Print("Cannot follow this target")
    END IF
    # Le script se termine, le client continue le support et les vérifications.
END SUB
```

**Explication des paramètres et du déroulement:**

- Arrêt pour TOUTE condition : la cible est plus loin que les cellules 12 OU notre HP n'est pas plus que 40% OU 30 les secondes se sont écoulées. Ce n'est pas AND. StopWhen est donné dans son intégralité, il peut être déplacé vers Include. L’un signifie l’acceptation, pas l’arrivée.

### Ajouter des conditions via une liste sans taille prédéfinie

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Fonction personnalisée : crée une seule ligne de condition.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR checks = List()
    checks.Add(StopWhen("target.hidden", "=", true))
    checks.Add(StopWhen("target.dead", "=", true))
    checks.Add(StopWhen("target.notoriety", "<>", 2))
    checks.Add(StopWhen("self.stam", "<=", 5))
    checks.Add(StopWhen("height", ">", 16))
    # Vous pouvez ajouter checks.Add(...) pour d'autres conditions/seuils.
    VAR leader = UO.GetSerial("lasttarget")
    VAR conditions = checks.ToArray()
    UO.Follow(leader, 2, false, conditions)
END SUB
```

**Explication des paramètres et du déroulement:**

- Nous nous arrêtons si la cible a disparu/est morte/n'est plus Ally, s'il ne reste plus que l'endurance de 5, ou si la différence de Z a dépassé 16. false signifie marcher. ToArray transmet une liste de lignes de condition ; la taille n'est pas précisée à l'avance. Si la cible n'est plus Ally, le mouvement ne commencera pas.

### Suivez jusqu'à l'approche, puis désactivez complètement le mode

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Fonction personnalisée : crée une seule ligne de condition.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    DIM conditions[1]
    conditions[0] = StopWhen("distance", "<=", 3)
    conditions[1] = StopWhen("elapsed", ">=", 15000)
    # Le Follow régulier près de la cible reste actif. État distance<=3
    # désactive complètement le mode : on ne suit plus le départ ultérieur de la cible.
    UO.Follow(UO.GetSerial("lasttarget"), 1, true, conditions)
END SUB
```

**Explication des paramètres et du déroulement:**

- Distance maintenue 1, condition d'arrêt <=3 ; vérifier chaque ms 250 peut remarquer la réussite avec un retard. Le délai d'attente ms du 15000 ne permet pas une prise en charge indéfinie. Renvoyer Follow signifie toujours acceptation, sans atteindre trois cases.

### Collecte des conditions dans DO ... LOOP : arrêt au statut 5 ou 6

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Fonction personnalisée : crée une seule ligne de condition.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    # Editez la liste : il y a ici deux statuts, mais vous pouvez en ajouter d'autres.
    VAR statuses = List()
    statuses.Add(5) # Enemy.
    statuses.Add(6) # Murderer.
    VAR checks = List()
    VAR index = 0
    DO WHILE index < statuses.Count()
        checks.Add(StopWhen("target.notoriety", "=", statuses[index]))
        index += 1
    LOOP
    # Nous ajoutons des conditions d'un autre type à la liste construite.
    checks.Add(StopWhen("self.hppercent", "<=", 40))
    checks.Add(StopWhen("elapsed", ">=", 30000))
    # Un seul appel définit la liste entière, pas seulement la dernière ligne.
    VAR accepted = UO.Follow(UO.GetSerial("lasttarget"), 2, true, checks.ToArray())
    IF accepted = 0 THEN
        UO.Print("Select a loaded nearby character")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- DO WHILE collecte une condition distincte pour chaque élément de statuses. Arrêtez-vous à l'état 5 OU 6, possédez HP <=40% OU après 30000 ms. Un statuses vide sautera la boucle, mais les deux conditions suivantes resteront. Ajoutez de nouvelles lignes jusqu'à Follow ; une modification ultérieure de List ne modifie pas la copie déjà installée. Pour les contrôles background, le corps de la boucle n'a pas besoin d'être répété.

### Expressions propres dans LOOP UNTIL et arrêt obligatoire dans Finally

```vb
FUNCTION StopEscort(leader, startedAt)
    # Fonction de script, pas de chaîne de champ stopConditions.
    # HP est ici exprimé en unités de santé et non en pourcentage.
    RETURN (UO.GetDistance(leader) > 12) OrElse (UO.GetHP("self") <= 30) OrElse (Now() - startedAt >= 30000)
END FUNCTION

SUB Main()
    VAR leader = UO.GetSerial("lasttarget")
    VAR startedAt = Now() # Millisecondes ; pas UO.Timer().
    # Nous vérifions également avant la première étape/attente.
    # GetSerial renvoie la chaîne hex, nous la comparons donc à la chaîne zéro.
    IF leader = "0x00000000" OrElse StopEscort(leader, startedAt) THEN
        RETURN
    END IF
    IF UO.Follow(leader, 2, true) = 0 THEN
        RETURN
    END IF
    TRY
        DO
            UO.Wait(250) # Nous n'interrogeons pas le jeu en continu sans attendre.
        LOOP UNTIL StopEscort(leader, startedAt)
    FINALLY
        # Quitter LOOP ne désactive pas en soi le suivi en arrière-plan.
        UO.Follow(0)
    END TRY
END SUB
```

**Explication des paramètres et du déroulement:**

- StopEscort(leader, startedAt) renvoie 1/0 compatible Boolean : la cible est plus loin que les cellules 12 OU ses propres secondes HP <=30 OU 30 se sont écoulées. Ajoutez OrElse (another_condition) ; pour une combinaison obligatoire de deux contrôles, utiliser (conditionA AndAlso conditionB). Un HP inconnu peut être lu comme 0 ; l'exemple refuse alors de démarrer. Pendant l'exécution du script, il vérifie les expressions environ toutes les 250 ms ; la pause du script met ces vérifications en pause. Finally envoie un arrêt en cas de sortie/erreur normale ; L'annulation du propriétaire est également suivie par le client. Si la cible a disparu et que le client a déjà arrêté Follow, ce cycle se terminera selon ses conditions, au plus tard au contrôle du timeout. Pour travailler après END SUB, utilisez le quatrième argument comme dans les exemples précédents.

### Courez jusqu'à l'exact X, Y, Z

```vb
SUB Main()
    # Remplacez les coordonnées et Z par un point accessible sur votre carte.
    # distance=0 : exact X/Y ; running=true : en cours d'exécution.
    VAR accepted = UO.Follow(1445, 1690, 0, 0, true)
    IF accepted = 0 THEN
        UO.Print("Coordinate task was not accepted")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Cinq arguments : X=1445, Y=1690, Z=0, tolérance X/Y=0, exécutez. Le retour du 1 indique l'acceptation et l'arrivée non terminée. Une fois sur place, la tâche s'éteindra complètement. Pour arrêter manuellement plus tôt, appelez UO.Follow(0).

### Au point avec un arrêt selon votre HP, paralysie ou temps

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Fonction personnalisée : crée une seule ligne de condition.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR checks = List()
    checks.Add(StopWhen("self.hppercent", "<=", 40))
    checks.Add(StopWhen("self.paralyzed", "=", true))
    checks.Add(StopWhen("elapsed", ">=", 30000))
    # Un seul défi : pointer, entrer dans deux cellules, courir, toute la gamme des conditions.
    UO.Follow(1445, 1690, 0, 2, true, checks.ToArray())
    # END SUB ne désactive pas les contrôles des clients pendant le voyage.
END SUB
```

**Explication des paramètres et du déroulement:**

- À HP <=40%, paralysie ou après 30 secondes, le client arrête le chemin en cours. Sinon, la tâche se terminera dans deux cellules X/Y de (1445,1690), strictement à Z=0. Les contrôles se poursuivent à la fois pendant la recherche de chemin et pendant le déplacement ; Il ne s'agit pas d'un contrôle unique avant le départ. target.* ne s’applique pas ici.

### Allez droit au but, mais terminez l'escorte trois cellules avant elle

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # Fonction personnalisée : crée une seule ligne de condition.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR checks = List()
    checks.Add(StopWhen("distance", "<=", 3))
    checks.Add(StopWhen("height", ">", 16))
    checks.Add(StopWhen("elapsed", ">=", 20000))
    # Le point se trouve à dix cellules à l’est de la position actuelle.
    VAR x = UO.GetX("self") + 10
    VAR y = UO.GetY("self")
    VAR z = UO.GetZ("self")
    UO.Follow(x, y, z, 0, false, checks.ToArray())
END SUB
```

**Explication des paramètres et du déroulement:**

- distance=0 dans l'appel spécifie une arrivée exacte, mais la condition distance<=3 termine la tâche plus tôt, lorsque le prochain contrôle remarque une telle distance. false signifie marcher. La différence Z>16 ou 20000 ms arrête également la tâche. La direction ne garantit pas la praticabilité ; remplacez le décalage par votre point d'itinéraire.

## Vitesse normale de déplacement

Intervalle minimal par pas : à pied — marche 400 ms, course 200 ms ; monté — marche 200 ms, course 100 ms.

Ce sont les limites du client, pas des réglages du serveur détectés automatiquement. Les modes de vitesse du serveur et le vol sont traités séparément. Les temporisations du script peuvent ralentir le déplacement, sans abaisser ces limites.

Pas, trajets, Follow, souris/clavier et carte partagent la file du personnage. Changer de trajet, tourner ou recevoir une correction de position du serveur ne supprime pas le délai restant après une demande de pas. Un retard ne provoque pas une rafale de rattrapage. Confirmations, obstacles et mauvaise connexion peuvent ralentir le déplacement.

---

[ru](API-UO-Follow) · [en](API-UO-Follow-en) · [uk](API-UO-Follow-uk) · [de](API-UO-Follow-de) · [fr](API-UO-Follow-fr) · [it](API-UO-Follow-it) · [es](API-UO-Follow-es) · [zh-tw](API-UO-Follow-zh-tw) · [ja](API-UO-Follow-ja) · [ko](API-UO-Follow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
