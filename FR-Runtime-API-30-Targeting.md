[Українська](Runtime-API-30-Targeting) · [Русский](RU-Runtime-API-30-Targeting) · [English](EN-Runtime-API-30-Targeting) · [Deutsch](DE-Runtime-API-30-Targeting) · [Français](FR-Runtime-API-30-Targeting) · [Italiano](IT-Runtime-API-30-Targeting) · [Español](ES-Runtime-API-30-Targeting) · [繁體中文](ZH-TW-Runtime-API-30-Targeting) · [日本語](JA-Runtime-API-30-Targeting) · [한국어](KO-Runtime-API-30-Targeting)

# Runtime API — Cible et entier

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-canceltarget"></a>
### [UO.CancelTarget](FR-UO-Topic-targeting#uo-canceltarget)

[Targeting](FR-UO-Topic-targeting)

Remplace le curseur cible actuel s'il est actif.

<a id="api-uo-cancelwaittarget"></a>
### [UO.CancelWaitTarget](FR-UO-Topic-targeting#uo-cancelwaittarget)

[Targeting](FR-UO-Topic-targeting)

Annule le piège cible actuel (défini via WaitTargetObject, WaitTargetXYZ, WaitTargetTile, etc.)

<a id="api-uo-clientrequestobjecttarget"></a>
### [UO.ClientRequestObjectTarget](FR-UO-Topic-targeting#uo-clientrequestobjecttarget)

[Targeting](FR-UO-Topic-targeting)

Ouvre le réticule de sélection d'élément/personnage local de l'utilisateur. Réinitialise la réponse précédente. Il ne s’agit pas d’une attente en forme de réticule du serveur ni d’une cible automatique. Lisez le résultat via ClientTargetResponse après ClientTargetResponsePresent/WaitForClientTargetResponse. Le choix du terrain n’est pas pris comme un objet ; le rappel périmé de la requête précédente est ignoré.

<a id="api-uo-clientrequesttiletarget"></a>
### [UO.ClientRequestTileTarget](FR-UO-Topic-targeting#uo-clientrequesttiletarget)

[Targeting](FR-UO-Topic-targeting)

Ouvre la vue locale de l'utilisateur, qui permet la sélection de tuiles et d'objets. La réponse passe par ClientTargetResponse ; la nouvelle requête réinitialise l'ancienne réponse.

<a id="api-uo-clienttargetresponse"></a>
### [UO.ClientTargetResponse](FR-UO-Topic-targeting#uo-clienttargetresponse)

[Targeting](FR-UO-Topic-targeting)

Renvoie une copie du tableau [serial, graphic, x, y, z]. Pour la terre/statique, serial est égal à 0. Avant la réponse, en cas d'annulation ou de sélection inappropriée, le tableau est vide. Vérifiez d’abord sa longueur ; le fait qu'une sélection soit complétée ne garantit pas cinq éléments.

<a id="api-uo-clienttargetresponsepresent"></a>
### [UO.ClientTargetResponsePresent](FR-UO-Topic-targeting#uo-clienttargetresponsepresent)

[Targeting](FR-UO-Topic-targeting)

Renvoie 1 si le rappel de la dernière sélection de l'utilisateur est déjà terminé, sinon 0. L'achèvement peut signifier l'annulation ; vérifiez la longueur de ClientTargetResponse() séparément.

<a id="api-uo-iswaittargetactive"></a>
### [UO.IsWaitTargetActive](FR-UO-Topic-targeting#uo-iswaittargetactive)

[Targeting](FR-UO-Topic-targeting)

Renvoie true si le piège de la cible est actuellement armé, c'est-à-dire qu'un appel précédent WaitTargetObject, WaitTargetSelf, WaitTargetLast, WaitTargetTile, WaitTargetXYZ, WaitTargetType ou WaitTargetGround a mis en file d'attente une réponse à la cible, qui n'a pas encore fonctionné.

<a id="api-uo-target"></a>
### [UO.Target](FR-UO-Topic-targeting#uo-target)

[Targeting](FR-UO-Topic-targeting)

Différentes surcharges effectuent différentes opérations. Target() annule la cible actuelle/préparée. Target(object) met l'objet en file d'attente comme WaitTargetObject. Target(targetKey,target) envoie une réponse de protocole avec un ID cible explicite ; la cible peut être serial, un objet nommé ou la chaîne 'lasttile'. Les sept arguments spécifient targetKey, object, targetType, graphic/type, x,y,z ; targetType=0 — objet, 1 — cellule. Pour un script normal, WaitTargetObject/WaitTargetTile sont préférés : targetKey pour un formulaire de bas niveau doit correspondre à la requête du serveur.

<a id="api-uo-targetbyresource"></a>
### [UO.TargetByResource](FR-UO-Topic-targeting#uo-targetbyresource)

[Targeting](FR-UO-Topic-targeting)

Envoie un paquet « cible par ressource » au serveur, ciblant l'objet spécifié avec le type de ressource.

<a id="api-uo-targetid"></a>
### [UO.TargetID](FR-UO-Topic-targeting#uo-targetid)

[Targeting](FR-UO-Topic-targeting)

Renvoie ID du curseur cible actuel.

<a id="api-uo-targeting"></a>
### [UO.Targeting](FR-UO-Topic-targeting#uo-targeting)

[Targeting](FR-UO-Topic-targeting)

Renvoie 1 si le moteur de ciblage serveur/client TargetManager est actuellement actif, 0 sinon. La vérification ne sélectionne pas de cible et ne met pas en file d'attente une réponse.

<a id="api-uo-targetpresent"></a>
### [UO.TargetPresent](FR-UO-Topic-targeting#uo-targetpresent)

[Targeting](FR-UO-Topic-targeting)

Renvoie 1 si le moteur de ciblage serveur/client TargetManager est actuellement actif, 0 sinon. La vérification ne sélectionne pas de cible et ne met pas en file d'attente une réponse.

<a id="api-uo-targettoobject"></a>
### [UO.TargetToObject](FR-UO-Topic-targeting#uo-targettoobject)

[Targeting](FR-UO-Topic-targeting)

Dans cette version, appelle WaitTargetObject et place serial dans la file d'attente des réponses. Par conséquent, l’équipe peut préparer une réponse avant même que la vue du serveur n’apparaisse. Il n'y a pas de valeur de retour ; l'envoi d'une réponse ne garantit pas le succès de l'action du serveur.

<a id="api-uo-targettotile"></a>
### [UO.TargetToTile](FR-UO-Topic-targeting#uo-targettotile)

[Targeting](FR-UO-Topic-targeting)

Met en file d'attente le type de réponse, x, y, z vers la cible du serveur via WaitTargetTile. Le nom TargetToTile ne signifie pas nécessairement une réponse immédiate : s'il n'y a pas encore de vue, la réponse reste préparée.

<a id="api-uo-targettoxyz"></a>
### [UO.TargetToXYZ](FR-UO-Topic-targeting#uo-targettoxyz)

[Targeting](FR-UO-Topic-targeting)

Place les coordonnées x, y, z dans la file d'attente de réponses cible du serveur avec graphic/type=0. Les coordonnées de la carte du jeu sont utilisées, pas les pixels de l'écran.

<a id="api-uo-tickstarget"></a>
### [UO.TicksTarget](FR-UO-Topic-targeting#uo-tickstarget)

[Targeting](FR-UO-Topic-targeting)

Renvoie la valeur enregistrée de UO.Timer au moment où la cible a été préparée dans les commandes correspondantes. L'unité est le dixième de seconde ; n'est pas un viseur ID.

<a id="api-uo-waitforclienttargetresponse"></a>
### [UO.WaitForClientTargetResponse](FR-UO-Topic-targeting#uo-waitforclienttargetresponse)

[Targeting](FR-UO-Topic-targeting)

Attend que l'utilisateur termine la dernière sélection locale : 1 - rappel reçu, 0 - timeout. Paramètre en millisecondes, pas d'interrogation ne dépassant pas 25 ms. L'annulation met également fin à la requête, alors vérifiez le tableau ClientTargetResponse().

<a id="api-uo-waitfortarget"></a>
### [UO.WaitForTarget](FR-UO-Topic-targeting#uo-waitfortarget)

[Targeting](FR-UO-Topic-targeting)

N'attend pas plus que le nombre de millisecondes spécifié pour que le réticule du serveur apparaisse. Renvoie 1 si la portée est présente et 0 si le délai est expiré. Un délai d'attente nul ou négatif signifie une vérification sans longue attente. La période d'interrogation dans cette version n'est pas supérieure à 25 ms ; la déclaration de l'ancien manuel concernant 100 ms ne s'applique pas ici. Ne sélectionne pas d'objet et ne définit pas de cible automatique. Le général TargetManager est vérifié : le curseur de sélection locale actif peut également influencer le résultat. N'utilisez pas ClientRequestObjectTarget pour attendre une requête du serveur.

<a id="api-uo-waittarget"></a>
### [UO.WaitTarget](FR-UO-Topic-targeting#uo-waittarget)

[Targeting](FR-UO-Topic-targeting)

Sélection automatique compacte de la cible. L'objet spécifique serial/named est directement mis en file d'attente. Les valeurs 0 et -1 permettent la recherche par caractères/éléments chargés avec les filtres type, couleur, distance, notoriété, le plus proche et maxZ ; Ignore est pris en compte. S'il n'y a pas de correspondance, la cible préparée est effacée. L'équipe ne commence pas à lancer ou à utiliser l'objet.

<a id="api-uo-waittargetground"></a>
### [UO.WaitTargetGround](FR-UO-Topic-targeting#uo-waittargetground)

[Targeting](FR-UO-Topic-targeting)

Recherche un élément chargé au sol en fonction des graphiques et de la couleur facultative, puis le place serial dans la file d'attente cible. Il s’agit d’une recherche d’un élément, pas d’une tuile de carte statique. S'il n'y a aucun résultat, annule la réponse automatique suivante.

<a id="api-uo-waittargetlast"></a>
### [UO.WaitTargetLast](FR-UO-Topic-targeting#uo-waittargetlast)

[Targeting](FR-UO-Topic-targeting)

Place lasttarget dans la file d'attente de réponses vers la cible du serveur. Assurez-vous que la dernière cible est toujours valide.

<a id="api-uo-waittargetobject"></a>
### [UO.WaitTargetObject](FR-UO-Topic-targeting#uo-waittargetobject)

[Targeting](FR-UO-Topic-targeting)

Place serial dans la file d'attente de réponses vers la cible du serveur. Si la vue est déjà disponible, le gestionnaire peut réagir immédiatement ; sinon, la cible attend la prochaine vue. Deux arguments spécifient une séquence de deux objets. Cette commande ne déclenche pas l'action elle-même (lancement, utilisation d'un outil ou d'une compétence). La forme chaîne résout les objets nommés, tels que self et lasttarget.

<a id="api-uo-waittargetobjecttype"></a>
### [UO.WaitTargetObjectType](FR-UO-Topic-targeting#uo-waittargetobjecttype)

[Targeting](FR-UO-Topic-targeting)

Prépare une séquence de deux cibles : un identifiant d'objet explicitement spécifié et un objet graphique de type/couleur trouvé au sol. Si l'un des objets n'est pas trouvé, la prochaine cible automatique est annulée.

<a id="api-uo-waittargetself"></a>
### [UO.WaitTargetSelf](FR-UO-Topic-targeting#uo-waittargetself)

[Targeting](FR-UO-Topic-targeting)

Place le caractère actuel dans la file d'attente de réponses pour le réticule du serveur. Équivalent à WaitTargetObject("self").

<a id="api-uo-waittargettile"></a>
### [UO.WaitTargetTile](FR-UO-Topic-targeting#uo-waittargettile)

[Targeting](FR-UO-Topic-targeting)

Place les coordonnées des vignettes dans la file d'attente de réponses pour la cible du serveur. La forme à un argument n'accepte que la chaîne « lasttile ». Si la dernière tuile est manquante, la réponse automatique suivante est annulée. La forme x, y, z utilise graphic/type=0 ; la forme type,x,y,z permet de spécifier des graphiques. Utilisez des coordonnées cartographiques et une altitude valides ; Il ne s'agit pas d'une commande de sélection de terrain avec la souris.

<a id="api-uo-waittargettype"></a>
### [UO.WaitTargetType](FR-UO-Topic-targeting#uo-waittargettype)

[Targeting](FR-UO-Topic-targeting)

Recherche un élément du graphique donné dans le sac à dos, y compris le contenu chargé des sous-conteneurs, et place le serial trouvé dans la file d'attente cible. La couleur omise est -1 (n'importe quelle couleur). Si un élément est manquant, il le signale et annule la réponse automatique suivante.
