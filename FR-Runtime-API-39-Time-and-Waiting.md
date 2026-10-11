[Українська](Runtime-API-39-Time-and-Waiting) · [Русский](RU-Runtime-API-39-Time-and-Waiting) · [English](EN-Runtime-API-39-Time-and-Waiting) · [Deutsch](DE-Runtime-API-39-Time-and-Waiting) · [Français](FR-Runtime-API-39-Time-and-Waiting) · [Italiano](IT-Runtime-API-39-Time-and-Waiting) · [Español](ES-Runtime-API-39-Time-and-Waiting) · [繁體中文](ZH-TW-Runtime-API-39-Time-and-Waiting) · [日本語](JA-Runtime-API-39-Time-and-Waiting) · [한국어](KO-Runtime-API-39-Time-and-Waiting)

# Runtime API - Temps et attente

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-addrecall"></a>
### [UO.AddRecall](FR-API-UO-AddRecall)

[Magie](FR-UO-Topic-magic)

La commande est utilisée pour ajouter une charge de recharge au runbook Object standard.

<a id="api-uo-callsub"></a>
### [UO.CallSub](FR-API-UO-CallSub)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Transmet le nom de la procédure au gestionnaire de script à exécuter. La procédure doit être accessible au client ; l'existence peut être vérifiée par SubExists. N'accepte pas le corps du programme à la place du nom.

<a id="api-uo-connectedtime"></a>
### [UO.ConnectedTime](FR-API-UO-ConnectedTime)

[Client et connexion](FR-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-date"></a>
### [UO.Date](FR-API-UO-Date)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Renvoie un nombre de la forme YYMMDD, où DD est le jour, MM est le mois, YY est l'année (les prochaines années ne comportent qu'un chiffre sur deux)

<a id="api-uo-disconnectedtime"></a>
### [UO.DisconnectedTime](FR-API-UO-DisconnectedTime)

[Client et connexion](FR-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-exec"></a>
### [UO.Exec](FR-API-UO-Exec)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Dans le fichier de script chargé, exécute la fonction name.

<a id="api-uo-getping"></a>
### [UO.GetPing](FR-API-UO-GetPing)

[Client et connexion](FR-UO-Topic-client-connection)

Sans argument, renvoie le ServerPing stocké à partir des statistiques de connexion. Un formulaire avec un délai d'attente lance un test ping sur la connexion client et attend une réponse jusqu'au délai spécifié en millisecondes. Ne pas confondre avec la fonction distincte ICMP Ping sur un nœud arbitraire.

<a id="api-uo-getrunmounttimer"></a>
### [UO.GetRunMountTimer](FR-API-UO-GetRunMountTimer)

[Mouvement](FR-UO-Topic-movement)

Renvoie le délai (en millisecondes) entre les pas lors d'une course à cheval (à cheval, etc.).

<a id="api-uo-getrununmounttimer"></a>
### [UO.GetRunUnMountTimer](FR-API-UO-GetRunUnMountTimer)

[Mouvement](FR-UO-Topic-movement)

Renvoie le délai (en millisecondes) entre les pas lors d'une course à pied (sans monture), utilisé par les fonctions Move* et Step*.

<a id="api-uo-getscriptname"></a>
### [UO.GetScriptName](FR-API-UO-GetScriptName)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptscount"></a>
### [UO.GetScriptsCount](FR-API-UO-GetScriptsCount)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptslist"></a>
### [UO.GetScriptsList](FR-API-UO-GetScriptsList)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptstate"></a>
### [UO.GetScriptState](FR-API-UO-GetScriptState)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-hide"></a>
### [UO.Hide](FR-API-UO-Hide)

[Client UI](FR-UO-Topic-client-ui)

Sans argument, permet à un réticule de masquer localement un élément ou un personnage. Hide(serial) masque l'objet chargé spécifié côté client. Vous ne pouvez pas vous cacher. L'objet serveur n'est pas supprimé, la compétence Masquage n'est pas appliquée ; les mises à jour du serveur peuvent rendre l'objet à nouveau visible.

<a id="api-uo-linetime"></a>
### [UO.LineTime](FR-API-UO-LineTime)

[Journal](FR-UO-Topic-journal)

Renvoie l'horodatage de la ligne de journal trouvée via JournalTimestamp ; si aucune chaîne n'est trouvée - 0. Ce n'est pas la durée de l'attente. Les unités correspondent aux horodatages des journaux de ce runtime.

<a id="api-uo-openide"></a>
### [UO.OpenIDE](FR-API-UO-OpenIDE)

[Client UI](FR-UO-Topic-client-ui)

Ouvre l'éditeur C#. Sans argument, ouvre une fenêtre d'éditeur standard ; avec chemin - le fichier spécifié. Le chemin relatif est résolu à partir du répertoire Autoload, le chemin absolu est utilisé directement.

<a id="api-uo-pauseresumescript"></a>
### [UO.PauseResumeScript](FR-API-UO-PauseResumeScript)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-setrunmounttimer"></a>
### [UO.SetRunMountTimer](FR-API-UO-SetRunMountTimer)

[Mouvement](FR-UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **running while mounted**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setrununmounttimer"></a>
### [UO.SetRunUnmountTimer](FR-API-UO-SetRunUnmountTimer)

[Mouvement](FR-UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **running on foot**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setscriptname"></a>
### [UO.SetScriptName](FR-API-UO-SetScriptName)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-startscript"></a>
### [UO.StartScript](FR-API-UO-StartScript)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stopallscripts"></a>
### [UO.StopAllScripts](FR-API-UO-StopAllScripts)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stopscript"></a>
### [UO.StopScript](FR-API-UO-StopScript)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-subexists"></a>
### [UO.SubExists](FR-API-UO-SubExists)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Renvoie 1 si le manager C# trouve une procédure avec le nom donné, 0 sinon. La présence d’une procédure ne signifie pas qu’elle est déjà en cours.

<a id="api-uo-terminate"></a>
### [UO.Terminate](FR-API-UO-Terminate)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Arrête une procédure trouvée par le manager C# par son nom. S'il n'y est pas, cela ne fait rien. La commande n'arrête pas Windows ni ne ferme l'intégralité du client.

<a id="api-uo-time"></a>
### [UO.Time](FR-API-UO-Time)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Renvoie un nombre de la forme HHMMSS, où SS est la seconde, MM est la minute, YY est l'heure.

<a id="api-uo-timer"></a>
### [UO.Timer](FR-API-UO-Timer)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Renvoie le temps écoulé depuis l'exécution en dixièmes de seconde sous la forme int. La différence 10 correspond à environ une seconde. Diffère de Timer() sans UO., qui renvoie les secondes sous la forme double. La valeur est limitée à la plage int pour des périodes de fonctionnement très longues.

<a id="api-uo-updatefigure"></a>
### [UO.UpdateFigure](FR-API-UO-UpdateFigure)

[Client UI](FR-UO-Topic-client-ui)

Replaces the stored geometry/style/text for an existing figure and the next World Map render uses the updated values.

<a id="api-uo-UO.Wait"></a>
### UO.Wait

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Suspend l’exécution du script pendant la durée spécifiée.

<a id="api-uo-waiting"></a>
### [UO.Waiting](FR-API-UO-Waiting)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Détermine si le réticule de l'une des commandes UO.Wait*, telle que WaitTargetObject, ou telle que Cast 'Flame', est activé
