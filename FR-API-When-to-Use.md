# Quand utiliser les commandes UO

[Коли використовувати команди UO](API-When-to-Use) · [When to use UO commands](EN-API-When-to-Use) · [Когда использовать команды UO](RU-API-When-to-Use) · [Wann UO-Befehle sinnvoll sind](DE-API-When-to-Use) · [Quand utiliser les commandes UO](FR-API-When-to-Use) · [Quando usare i comandi UO](IT-API-When-to-Use) · [Cuándo usar los comandos UO](ES-API-When-to-Use) · [何時使用 UO 命令](ZH-TW-API-When-to-Use) · [UO コマンドの使いどころ](JA-API-When-to-Use) · [UO 명령을 쓰는 경우](KO-API-When-to-Use)

[A–Z](FR-Runtime-API-Alphabetical-Index)

## Personnages et objets

| Commande | Situation |
| --- | --- |
| [UO.GetHP](FR-UO-Topic-character-Part-2#uo-gethp) · [UO.GetMaxHP](FR-UO-Topic-character-Part-2#uo-getmaxhp) | Comparez la santé actuelle et maximale à votre seuil avant de soigner ou de battre en retraite. |
| [UO.FindType](FR-UO-Topic-search-Part-2#uo-findtype) · [UO.GetFoundItems](FR-UO-Topic-search-Part-2#uo-getfounditems) | Utilisez FindType pour un type d’objet connu. Consultez aussitôt GetFoundItems si vous voulez tous les résultats de cette recherche. |
| [UO.GetWorldItems](FR-UO-Topic-search-Part-2#uo-getworlditems) | Appelez GetWorldItems une fois pour obtenir la liste filtrée des objets chargés, puis exploitez le résultat. |

## Déplacement et ciblage

| Commande | Situation |
| --- | --- |
| [UO.MoveXY](FR-UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](FR-UO-Topic-movement#uo-movexyz) | Utilisez MoveXY pour une destination X/Y connue. Pour une altitude ou un étage précis, utilisez MoveXYZ. |
| [UO.GetPathArray3D](FR-UO-Topic-movement#uo-getpatharray3d) | Calculez l’itinéraire sans déplacer le personnage pour comparer le nombre de pas ou vérifier qu’une destination est accessible. |
| [UO.Follow](FR-UO-Topic-movement#uo-follow) · [UO.FollowState](FR-API-UO-FollowState) · [UO.MoverStop](FR-UO-Topic-movement#uo-moverstop) | Follow permet d’avancer pendant l’exécution d’un autre code. Suivez son état avec FollowState ou arrêtez-le avec MoverStop. Vérifiez séparément que la destination est atteinte. |
| [UO.moveHiddenObstacleRadius](FR-API-UO-moveHiddenObstacleRadius) | Réglez le rayon avant le déplacement si le pas refusé par le serveur nécessite un détour plus large. Les murs et portes ordinaires suivent les règles habituelles. |
| [UO.WaitTargetObject](FR-UO-Topic-targeting#uo-waittargetobject) · [UO.CancelTarget](FR-UO-Topic-targeting#uo-canceltarget) | Préparez un objet connu pour le prochain ciblage avec WaitTargetObject. CancelTarget efface le curseur qui reste à la fin ou à l’abandon de l’action. |

## Messages, fenêtres et sessions

| Commande | Situation |
| --- | --- |
| [UO.Print](FR-UO-Topic-client-ui#uo-print) · [UO.CharPrint](FR-UO-Topic-client-ui#uo-charprint) · [UO.UOSay](FR-UO-Topic-speech-chat#uo-uosay) | Utilisez `Print` pour afficher l’état du script en bas à gauche du jeu et dans le journal. `CharPrint` affiche le texte au-dessus d’un objet visible. `UOSay` envoie une parole au serveur de jeu. |
| [UO.WaitJournalLine](FR-UO-Topic-journal-Part-2#uo-waitjournalline) · [UO.WaitJournalLineSystem](FR-UO-Topic-journal-Part-2#uo-waitjournallinesystem) | Si une action doit produire une ligne de journal, notez l’heure de départ avant l’action et utilisez `WaitJournalLine`. Choisissez `WaitJournalLineSystem` pour chercher dans les lignes système. Un délai positif en millisecondes limite l’attente, 0 la rend illimitée. |
| [UO.Info](FR-UO-Topic-diagnostics-introspection#uo-info) · [UO.InfoColor](FR-UO-Topic-diagnostics-introspection#uo-infocolor) · [UO.InfoTile](FR-UO-Topic-diagnostics-introspection#uo-infotile) | Utilisez `Info` pour les détails d’un objet, `InfoColor` pour sa teinte et `InfoTile` pour une case de la carte. Sans argument, le client graphique permet de sélectionner une cible. Dans un script, passez le numéro de série ou les coordonnées connus et lisez le texte renvoyé. |
| [UO.WaitForTarget](FR-UO-Topic-targeting#uo-waitfortarget) · [UO.CancelTarget](FR-UO-Topic-targeting#uo-canceltarget) · [UO.CancelWaitTarget](FR-UO-Topic-targeting#uo-cancelwaittarget) | Après une action qui demande un curseur de ciblage, attendez-le avec `WaitForTarget` et une limite en millisecondes. Vérifiez le résultat avant de sélectionner. Si le curseur reste ouvert, `CancelTarget` le ferme et vide la file. `CancelWaitTarget` vide uniquement la file. |
| [UO.WaitMenu](FR-UO-Topic-menus-context-menus#uo-waitmenu) · [UO.CancelMenu](FR-UO-Topic-menus-context-menus#uo-cancelmenu) | Pour choisir une option dans un menu classique, enregistrez le titre et le texte de l’option avec `WaitMenu` avant son ouverture. Cela prépare une réponse automatique. Utilisez `CancelMenu` pour retirer le traitement en attente lorsqu’il devient inutile. |
| [UO.GetGumpsCount](FR-UO-Topic-gumps#uo-getgumpscount) · [UO.GetGumpInfo](FR-UO-Topic-gumps#uo-getgumpinfo) · [UO.NumGumpButton](FR-UO-Topic-gumps#uo-numgumpbutton) | Lorsqu’un gump s’ouvre, obtenez le nombre de fenêtres avec `GetGumpsCount` et identifiez la bonne avec `GetGumpInfo`. Passez son indice actuel et l’identifiant du bouton à `NumGumpButton`. Recherchez de nouveau l’indice si les fenêtres ouvertes changent. |
| [UO.Connect](FR-UO-Topic-client-connection#uo-connect) · [UO.Connected](FR-UO-Topic-client-connection#uo-connected) · [UO.Disconnect](FR-UO-Topic-client-connection#uo-disconnect) | Appelez `Connect` pour demander une connexion manuelle. Vérifiez `Connected` avant d’agir dans le jeu, car la connexion se fait après la demande. `Disconnect` coupe la connexion de jeu, qui peut se rétablir si la reconnexion automatique est activée. |
| [UO.SetARStatus](FR-UO-Topic-character-Part-4#uo-setarstatus) · [UO.SetPauseScriptOnDisconnectStatus](FR-UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus) | Utilisez `SetARStatus(1)` pour permettre la reconnexion automatique. Si les scripts doivent se mettre en pause pendant la coupure, réglez aussi `SetPauseScriptOnDisconnectStatus(1)`. La pause et la reconnexion ont des réglages distincts. |
| [UO.StartScript](FR-UO-Topic-scripts-runtime#uo-startscript) · [UO.GetScriptsList](FR-UO-Topic-scripts-runtime#uo-getscriptslist) · [UO.GetScriptState](FR-UO-Topic-scripts-runtime#uo-getscriptstate) | Utilisez `StartScript` pour lancer un fichier enregistré à partir de son chemin. `0xFFFF` indique un échec. En cas de succès, la fonction renvoie le nombre de scripts. Obtenez les indices actuels pour `GetScriptState` avec `GetScriptsList`. |
| [UO.SetGlobalShared](FR-API-UO-SetGlobalShared) · [UO.GetGlobalShared](FR-API-UO-GetGlobalShared) | Pour partager un petit état entre des profils utilisant le même stockage, écrivez-le avec `SetGlobalShared` et lisez-le avec `GetGlobalShared`. Une clé absente renvoie `N/A`. Écrivez quand la valeur change pour éviter les écritures répétées. |
