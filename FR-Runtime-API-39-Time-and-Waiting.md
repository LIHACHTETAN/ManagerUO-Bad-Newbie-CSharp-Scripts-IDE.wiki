[Українська](Runtime-API-39-Time-and-Waiting) · [Русский](RU-Runtime-API-39-Time-and-Waiting) · [English](EN-Runtime-API-39-Time-and-Waiting) · [Deutsch](DE-Runtime-API-39-Time-and-Waiting) · [Français](FR-Runtime-API-39-Time-and-Waiting) · [Italiano](IT-Runtime-API-39-Time-and-Waiting) · [Español](ES-Runtime-API-39-Time-and-Waiting) · [繁體中文](ZH-TW-Runtime-API-39-Time-and-Waiting) · [日本語](JA-Runtime-API-39-Time-and-Waiting) · [한국어](KO-Runtime-API-39-Time-and-Waiting)

# Runtime API - Temps et attente

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-addrecall"></a>
### [UO.AddRecall](FR-UO-Topic-magic#uo-addrecall)

[Magie](FR-UO-Topic-magic)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-callsub"></a>
### [UO.CallSub](FR-UO-Topic-scripts-runtime#uo-callsub)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Lance le délégué C# précédemment enregistré dans l'exécution en cours via RegisterRoutine(nom, gestionnaire). L'appel rend le contrôle avant que l'assistant ne termine ; Une tâche enregistrée ne peut s'imposer à elle-même.


<a id="api-uo-connectedtime"></a>
### [UO.ConnectedTime](FR-UO-Topic-client-connection#uo-connectedtime)

[Client et connexion](FR-UO-Topic-client-connection)

Renvoie le tampon du calendrier de la dernière entrée réussie du personnage dans le monde. Vous aide à comprendre si la connexion a changé pendant l'attente ou la pause avant de continuer la même tâche.


<a id="api-uo-date"></a>
### [UO.Date](FR-UO-Topic-scripts-runtime#uo-date)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Lit la date du calendrier local de l'ordinateur avec le numéro YYMMDD. Utile pour nommer une série d’activités quotidiennes ou détecter des changements de date.


<a id="api-uo-disconnectedtime"></a>
### [UO.DisconnectedTime](FR-UO-Topic-client-connection#uo-disconnectedtime)

[Client et connexion](FR-UO-Topic-client-connection)

Renvoie le tampon du calendrier de la dernière fois que la connexion au jeu a été perdue. Il est nécessaire pour diagnostiquer une rupture et estimer la durée d'une connexion terminée, et non pour déterminer le nombre de tentatives de connexion.


<a id="api-uo-exec"></a>
### [UO.Exec](FR-UO-Topic-scripts-runtime#uo-exec)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Exécute une commande de jeu de texte ou exécute un délégué C# enregistré ou un fichier C# chargé.


<a id="api-uo-getping"></a>
### [UO.GetPing](FR-UO-Topic-client-connection#uo-getping)

[Client et connexion](FR-UO-Topic-client-connection)

Lit le délai de réponse du serveur de jeu. Sans argument, utilise la dernière dimension ; avec un délai d'attente demande une nouvelle réponse.


<a id="api-uo-getrunmounttimer"></a>
### [UO.GetRunMountTimer](FR-UO-Topic-movement#uo-getrunmounttimer)

[Mouvement](FR-UO-Topic-movement)

Affiche l'intervalle configuré d'un pas de course d'un cheval en millisecondes. Utile pour vérifier le mode, estimer le timing et enregistrer le réglage avant de ralentir temporairement.


<a id="api-uo-getrununmounttimer"></a>
### [UO.GetRunUnMountTimer](FR-UO-Topic-movement#uo-getrununmounttimer)

[Mouvement](FR-UO-Topic-movement)

Affiche l'intervalle configuré d'un pas de marche en millisecondes. Utile pour vérifier le mode, estimer le timing et enregistrer le réglage avant de ralentir temporairement.


<a id="api-uo-getscriptname"></a>
### [UO.GetScriptName](FR-UO-Topic-scripts-runtime#uo-getscriptname)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Lit le nom d’affichage de l’exécution active.


<a id="api-uo-getscriptscount"></a>
### [UO.GetScriptsCount](FR-UO-Topic-scripts-runtime#uo-getscriptscount)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Compte les exécutions actives dans ce client.


<a id="api-uo-getscriptslist"></a>
### [UO.GetScriptsList](FR-UO-Topic-scripts-runtime#uo-getscriptslist)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Renvoie les index de script numériques actuels.


<a id="api-uo-getscriptstate"></a>
### [UO.GetScriptState](FR-UO-Topic-scripts-runtime#uo-getscriptstate)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Lit l'état d'exécution par index.


<a id="api-uo-hide"></a>
### [UO.Hide](FR-UO-Topic-client-ui#uo-hide)

[Client UI](FR-UO-Topic-client-ui)

Sans argument, permet à un réticule de masquer localement un élément ou un personnage. Hide(serial) masque l'objet chargé spécifié côté client. Vous ne pouvez pas vous cacher. L'objet serveur n'est pas supprimé, la compétence Masquage n'est pas appliquée ; les mises à jour du serveur peuvent rendre l'objet à nouveau visible.

<a id="api-uo-linetime"></a>
### [UO.LineTime](FR-UO-Topic-journal#uo-linetime)

[Journal](FR-UO-Topic-journal)

Renvoie l'horodatage du calendrier de l'entrée de journal sélectionnée.


<a id="api-uo-openide"></a>
### [UO.OpenIDE](FR-UO-Topic-client-ui#uo-openide)

[Client UI](FR-UO-Topic-client-ui)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-pauseresumescript"></a>
### [UO.PauseResumeScript](FR-UO-Topic-scripts-runtime#uo-pauseresumescript)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Active/désactive la pause manuelle d'une exécution active. Utilisez-le pour arrêter temporairement l'exploitation minière ou une autre procédure sans perdre sa progression actuelle.


<a id="api-uo-setrunmounttimer"></a>
### [UO.SetRunMountTimer](FR-UO-Topic-movement-Part-2#uo-setrunmounttimer)

[Mouvement](FR-UO-Topic-movement)

Définit l'intervalle de pas pour courir à cheval. Utilisez-le pour ralentir intentionnellement ou revenir à la vitesse standard. Vous ne pouvez pas accélérer le mouvement au-delà du tempo standard avec cette commande.


<a id="api-uo-setrununmounttimer"></a>
### [UO.SetRunUnmountTimer](FR-UO-Topic-movement-Part-2#uo-setrununmounttimer)

[Mouvement](FR-UO-Topic-movement)

Définit l'intervalle de foulée de marche. Utilisez-le pour ralentir intentionnellement ou revenir à la vitesse standard. Vous ne pouvez pas accélérer le mouvement au-delà du tempo standard avec cette commande.


<a id="api-uo-setscriptname"></a>
### [UO.SetScriptName](FR-UO-Topic-scripts-runtime#uo-setscriptname)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Modifie le nom d'affichage d'une exécution active. Aide à faire la distinction entre les tâches en cours d'exécution dans la liste et via GetScriptName.


<a id="api-uo-startscript"></a>
### [UO.StartScript](FR-UO-Topic-scripts-runtime#uo-startscript)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-stopallscripts"></a>
### [UO.StopAllScripts](FR-UO-Topic-scripts-runtime#uo-stopallscripts)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-stopscript"></a>
### [UO.StopScript](FR-UO-Topic-scripts-runtime#uo-stopscript)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Demande l’annulation d’un lancement actif, y compris celui en pause. À utiliser lorsque cette exécution doit être terminée plutôt que de continuer plus tard.


<a id="api-uo-subexists"></a>
### [UO.SubExists](FR-UO-Topic-scripts-runtime#uo-subexists)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Vérifie si le délégué C# avec le nom spécifié est enregistré avec l'exécution en cours. Il s'agit d'un registre de fonctions de rappel pour une session donnée, sans recherche automatique de méthodes arbitraires par réflexion ; les entrées de fichiers explicitement chargées sont également accessibles par clé.


<a id="api-uo-terminate"></a>
### [UO.Terminate](FR-UO-Topic-scripts-runtime#uo-terminate)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-time"></a>
### [UO.Time](FR-UO-Topic-scripts-runtime#uo-time)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Lit l'heure locale de l'ordinateur en utilisant le numéro HHMMSS. Pratique pour sélectionner la durée de fonctionnement autorisée, pas pour mesurer la durée.


<a id="api-uo-timer"></a>
### [UO.Timer](FR-UO-Topic-scripts-runtime#uo-timer)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Lit la durée d'exécution de l'exécution actuelle en dixièmes de seconde. Convient à vos propres retards et marques d'action.


<a id="api-uo-updatefigure"></a>
### [UO.UpdateFigure](FR-UO-Topic-client-ui#uo-updatefigure)

[Client UI](FR-UO-Topic-client-ui)

Remplace la description d'une figure de carte locale existante.


<a id="api-uo-UO.Wait"></a>
### UO.Wait

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Suspend l’exécution du script pendant la durée spécifiée.

<a id="api-uo-waiting"></a>
### [UO.Waiting](FR-UO-Topic-scripts-runtime#uo-waiting)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Vérifie si les réponses préparées restent dans la file d'attente cible.
