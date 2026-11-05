[Українська](Script-Gameplay-Settings) · [English](EN-Script-Gameplay-Settings) · [Русский](RU-Script-Gameplay-Settings) · [Deutsch](DE-Script-Gameplay-Settings) · [Français](FR-Script-Gameplay-Settings) · [Italiano](IT-Script-Gameplay-Settings) · [Español](ES-Script-Gameplay-Settings) · [繁體中文](ZH-TW-Script-Gameplay-Settings) · [日本語](JA-Script-Gameplay-Settings) · [한국어](KO-Script-Gameplay-Settings)

# État d’exécution et paramètres de jeu

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée. La règle des valeurs initiales concerne un nouveau lancement ordinaire ; un UO.Exec("exec Name") imbriqué copie les réglages actuels du script appelant, et un contexte de lancement fourni explicitement conserve son instantané.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Ce paramètre de l’hôte est partagé pour le personnage ou la session actuelle. Il constitue une exception explicite aux paramètres locaux d’exécution ; le script et le chat modifient la même configuration validée.

Cette politique appartient à la session et à des fenêtres serveur concrètes, pas au Profile graphique. Elle survit à la fin du script et au détachement de l’interface ; la commande correspondante, la fermeture de la fenêtre ou la réinitialisation du monde la supprime.

La case C# IDE graphique commande l’éditeur et non l’exécution du moteur. L’autorisation explicite du module d’une session dans Manager est un contrôle distinct.

## Valeur initiale

Nouvelles configurations : visibilité 18 pour l’interface et les scripts, périmètre graphique 14, IgnoreStamina=true dans des configurations séparées, IgnoreDistance=false et pause après déconnexion=false. Les valeurs enregistrées explicitement restent intactes. Les paramètres explicites, dont moveThroughNPC, ne sont pas remplacés par un réglage graphique.

## Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

## Paramètres

C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case.

Les règles de toutes les listes activées (`Enabled=true`) sont appliquées, quelle que soit la liste affichée par l’éditeur graphique. La liste `default` est conservée ; les références orphelines sont récupérées sous forme de listes désactivées.

| UO | Rôle | Valeur initiale |
| --- | --- | --- |
| [UO.AutoloadFile](FR-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) | sélection du fichier de démarrage | `"autoload.csx"` |
| [UO.BackNewbieAutoBuyDelay](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) | délai des achats automatiques | `3` |
| [UO.BackNewbieAutoBuyEnabled](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) | achat automatique | `false` |
| [UO.BackNewbieAutoBuyLists](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) | listes de règles d’achat | `[{"Id":"default","Name":"Default","Enabled":true}]` |
| [UO.BackNewbieAutoBuyRules](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) | règles d’achat | `[]` |
| [UO.BackNewbieAutoCloseDoorDelayMs](FR-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) | délai de fermeture des portes | `0` |
| [UO.BackNewbieAutoCloseDoors](FR-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) | fermeture des portes derrière le joueur | `false` |
| [UO.BackNewbieAutoLootBagSerial](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) | sac de destination du butin | `0` |
| [UO.BackNewbieAutoLootDelay](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) | délai de ramassage du butin | `600` |
| [UO.BackNewbieAutoLootEnabled](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) | ramassage automatique du butin | `false` |
| [UO.BackNewbieAutoLootFromGround](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) | ramassage au sol | `false` |
| [UO.BackNewbieAutoLootLists](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) | listes de règles de butin | `[{"Id":"default","Name":"Default","Enabled":true}]` |
| [UO.BackNewbieAutoLootRange](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) | rayon de ramassage | `2` |
| [UO.BackNewbieAutoLootRules](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) | règles de butin | `[]` |
| [UO.BackNewbieAutoNavigateAroundObstacles](FR-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) | évitement des obstacles pour Step | `false` |
| [UO.BackNewbieAutoSellDelay](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) | délai des ventes automatiques | `3` |
| [UO.BackNewbieAutoSellEnabled](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) | vente automatique | `false` |
| [UO.BackNewbieAutoSellLists](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) | listes de règles de vente | `[{"Id":"default","Name":"Default","Enabled":true}]` |
| [UO.BackNewbieAutoSellRules](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) | règles de vente | `[]` |
| [UO.BackNewbieObstacleLookAhead](FR-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) | anticipation du trajet | `3` |
| [UO.BackNewbieObstacleScanDistance](FR-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) | budget latéral de contournement | `2` |
| [UO.BackNewbieViewRange](FR-UO-Topic-gameplay-settings#uobacknewbieviewrange) | portée de visibilité demandée | `18` |
| [UO.IgnoreDistanceCheck](FR-UO-Topic-gameplay-settings#uoignoredistancecheck) | désactivation de la vérification locale de distance | `false` |
| [UO.IgnoreStaminaCheck](FR-UO-Topic-gameplay-settings#uoignorestaminacheck) | désactivation du seuil local d’endurance | `true` |
| [UO.KeepGumpOpen](FR-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) | maintien d’une fenêtre de jeu ouverte | `null` |
| [UO.YokoAutoloadFile](FR-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) | sélection du fichier de démarrage | `"autoload.csx"` |
| [UO.YokoCommandPrefix](FR-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) | préfixe des commandes du chat | `","` |
| [UO.YokoPauseScriptsOnDisconnect](FR-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) | pause après une perte de connexion | `false` |
| [UO.YokoSingleProcedureExecution](FR-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) | admission d’une seule procédure | `false` |
| [UO.YokoSingleProcedurePerFile](FR-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) | exécution séquentielle des procédures d’un fichier | `false` |

## Comportement réel

Le client envoie une demande de portée `0xC8` : le maximum entre interface, scripts actifs et portée explicitement réglée dans le chat. La fin d’un propriétaire libère sa demande. La réponse du serveur borne les objets conservés sans modifier les valeurs demandées. `FindDistance` reste distinct.

Pour cette exécution, true fixe `moveCheckStamina=0`, false fixe 1. Le passage entre personnages utilise le seuil distinct `moveThroughNPC`, que GUI IgnoreStamina ne remplace pas. Le serveur peut refuser le mouvement.

Le contrôleur traite une véritable offre du vendeur reçue du serveur, applique les limites de quantité/prix et envoie la demande d’achat/vente. La lecture n’ouvre aucun commerce. Le délai est planifié après la demande ; ce n’est pas Wait et une échéance existante ne change pas. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

Le contrôleur mémorise une porte traversée et les réglages de son propriétaire. Il ferme seulement une porte observée ouverte depuis une position accessible. Stop annule les actions en attente ; le délai ne change aucune règle du serveur.

[Manager : fenêtres, journaux et carte](FR-Manager-Workspace-and-Journals)
