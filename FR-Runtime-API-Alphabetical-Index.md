[Українська](Runtime-API-Alphabetical-Index) · [Русский](RU-Runtime-API-Alphabetical-Index) · [English](EN-Runtime-API-Alphabetical-Index) · [Deutsch](DE-Runtime-API-Alphabetical-Index) · [Français](FR-Runtime-API-Alphabetical-Index) · [Italiano](IT-Runtime-API-Alphabetical-Index) · [Español](ES-Runtime-API-Alphabetical-Index) · [繁體中文](ZH-TW-Runtime-API-Alphabetical-Index) · [日本語](JA-Runtime-API-Alphabetical-Index) · [한국어](KO-Runtime-API-Alphabetical-Index)

# Jeu API UO : index alphabétique

[Événements du client de jeu](FR-CSharp-Events#uo-client-events)



[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Tous les noms C# enregistrés sont présentés sur des cartes séparées. La casse du nom dans C# est significative ; la signature et les valeurs acceptables sont indiquées sur la carte.

[Quand utiliser les commandes UO](FR-API-When-to-Use)

<!-- UO-ALPHABET-NAV -->
<!-- UO-PURPOSE-SUMMARIES -->

[A](#uo-letter-a) · [B](#uo-letter-b) · [C](#uo-letter-c) · [D](#uo-letter-d) · [E](#uo-letter-e) · [F](#uo-letter-f) · [G](#uo-letter-g) · [H](#uo-letter-h) · [I](#uo-letter-i) · [J](#uo-letter-j) · [K](#uo-letter-k) · [L](#uo-letter-l) · [M](#uo-letter-m) · [N](#uo-letter-n) · [O](#uo-letter-o) · [P](#uo-letter-p) · [Q](#uo-letter-q) · [R](#uo-letter-r) · [S](#uo-letter-s) · [T](#uo-letter-t) · [U](#uo-letter-u) · [V](#uo-letter-v) · [W](#uo-letter-w) · [X](#uo-letter-x) · [Y](#uo-letter-y) · [Z](#uo-letter-z)

<a name="uo-letter-a"></a>

## A

- [UO.ActivateHandle](FR-UO-Topic-client-ui#uo-activatehandle) — Demande à Windows/SDL d'amener la fenêtre client actuelle au premier plan.
- [UO.AddChatUserIgnore](FR-UO-Topic-speech-chat#uo-addchatuserignore) — Ajoute le nom de l'expéditeur à la liste de filtrage des messages du journal local. Le filtre fonctionne sur ce client et n'envoie pas de requête au serveur.
- [UO.AddDir](FR-UO-Topic-movement#uo-adddir) — La valeur est ajoutée à la liste `AddDir` de l'état d'exécution actuel.
- [UO.AddFigure](FR-UO-Topic-client-ui#uo-addfigure) — Ajoute une figure locale à la carte du monde ClassicUO et renvoie son identifiant. Le chiffre est stocké côté client, le serveur de jeu n'est pas averti.
- [UO.AddFindList](FR-UO-Topic-search#uo-addfindlist) — Ajoute la règle type/hue à l'ensemble nommé pour UO.FindList.
- [UO.AddGate](FR-UO-Topic-magic#uo-addgate) — La valeur est ajoutée à la liste `AddGate` de l'état d'exécution actuel.
- [UO.AddGumpIgnoreByID](FR-UO-Topic-gumps#uo-addgumpignorebyid) — Ajoute le Gump numérique ID à la liste d'exceptions locales utilisée par `UO.GetGumpInfo`.
- [UO.AddGumpIgnoreBySerial](FR-UO-Topic-gumps#uo-addgumpignorebyserial) — Ajoute serial gump à la liste d'exceptions locales utilisée par `UO.GetGumpInfo`.
- [UO.AddIgnoreList](FR-UO-Topic-search#uo-addignorelist) — Prépare un ensemble nommé d'éléments qui doivent être ignorés lors de la recherche : par exemple, ne sélectionnez pas l'or ou ne sélectionnez pas les éléments d'une certaine couleur.
- [UO.AddJournalIgnore](FR-UO-Topic-journal#uo-addjournalignore) — Ajoute un filtre de texte local pour les entrées du journal de jeu ClassicUO.
- [UO.AddObject](FR-UO-Topic-items#uo-addobject) — Stocke un objet nommé serial pour une utilisation ultérieure par les scripts.
- [UO.AddRecall](FR-UO-Topic-magic#uo-addrecall) — La valeur est ajoutée à la liste `AddRecall` de l'état d'exécution actuel.
- [UO.AddStep](FR-UO-Topic-movement#uo-addstep) — Chaque appel ajoute une représentation sous forme de chaîne de l'argument à la liste `AddStep` de l'état d'exécution actuel.
- [UO.AddToJournal](FR-UO-Topic-journal#uo-addtojournal) — Affiche un message local sur la progression du script ou la condition d'arrêt. Vous le voyez, pas les autres joueurs.
- [UO.AddToSystemJournal](FR-UO-Topic-journal#uo-addtosystemjournal) — Affiche un message local sur la progression du script ou la condition d'arrêt. Vous le voyez, pas les autres joueurs.
- [UO.AddToSystemJournalEx](FR-UO-Topic-journal#uo-addtosystemjournalex) — Affiche une ligne locale dans la fenêtre de jeu et se connecte avec un affichage approximatif de la conception spécifiée. Utile pour les messages de diagnostic de script distinctifs.
- [UO.AddType](FR-UO-Topic-items#uo-addtype) — Stocke un nom convivial pour l'élément ou le type de graphique de corps mobile.
- [UO.AddUserStatic](FR-UO-Topic-world-geometry#uo-adduserstatic) — Ajoute une entrée statique personnalisée à l'état du script local.
- [UO.Alarm](FR-UO-Topic-sound-visual-environment#uo-alarm) — Imprime le mot Alarm dans le syslog local ClassicUO. À utiliser comme note sur l'occurrence d'une condition dans le script.
- [UO.Alive](FR-UO-Topic-character#uo-alive) — Vérifie la présence d'un objet sans signe de mort.
- [UO.AllPrice](FR-UO-Topic-shops-vendors#uo-allprice) — Permet la saisie automatique du prix après avoir placé un article dans l'inventaire de votre fournisseur.
- [UO.AlwaysRun](FR-UO-Topic-movement#uo-alwaysrun) — course permanente de cette exécution.
- [UO.ApiNameExists](FR-UO-Topic-diagnostics-introspection#uo-apinameexists) — Vérifie l'enregistrement du nom de la fonction native appelée.
- [UO.ApiParameterExists](FR-UO-Topic-diagnostics-introspection#uo-apiparameterexists) — Vérifie si une valeur d'exécution ou un objet nommé est enregistré.
- [UO.ApiSignatureExists](FR-UO-Topic-diagnostics-introspection#uo-apisignatureexists) — Teste l'enregistrement d'un nom avec le nombre d'arguments donné.
- [UO.Arm](FR-UO-Topic-character#uo-arm) — Restaure un ensemble nommé d'armes et de boucliers précédemment enregistré.
- [UO.Armor](FR-UO-Topic-character#uo-armor) — Lit le champ de résistance du personnage actuel : armure physique/résistance.
- [UO.Attack](FR-UO-Topic-combat#uo-attack) — Dirige une demande d'attaque vers un serial spécifique.
- [UO.AttackNearest](FR-UO-Topic-combat#uo-attacknearest) — Sélectionne une cible de combat appropriée et la transmet au gestionnaire d'attaque.
- [UO.AutoBuy](FR-UO-Topic-shops-vendors#uo-autobuy) — Crée, remplace ou supprime une règle dans la liste default de cette exécution.
- [UO.AutoBuyDelay](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) — Lire sans argument ; modifier avec un argument — délai des achats automatiques.
- [UO.AutoBuyEnabled](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) — Lire sans argument ; modifier avec un argument — achat automatique.
- [UO.AutoBuyEx](FR-UO-Topic-shops-vendors#uo-autobuyex) — Crée, remplace ou supprime une règle dans la liste default de cette exécution.
- [UO.AutoBuyLists](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) — Lire sans argument ; modifier avec un argument — listes de règles d’achat.
- [UO.AutoBuyRules](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) — Lire sans argument ; modifier avec un argument — règles d’achat.
- [UO.AutoCloseDoorDelayMs](FR-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) — Lire sans argument ; modifier avec un argument — délai de fermeture des portes.
- [UO.AutoCloseDoors](FR-UO-Topic-gameplay-settings#uo-autoclosedoors) — Lire sans argument ; modifier avec un argument — fermeture des portes derrière le joueur.
- [UO.AutoloadFile](FR-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) — Lire sans argument ; modifier avec un argument — sélection du fichier de démarrage.
- [UO.AutoLootBagSerial](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) — Lire sans argument ; modifier avec un argument — sac de destination du butin.
- [UO.AutoLootDelay](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) — Lire sans argument ; modifier avec un argument — délai de ramassage du butin.
- [UO.AutoLootEnabled](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) — Lire sans argument ; modifier avec un argument — ramassage automatique du butin.
- [UO.AutoLootFromGround](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) — Lire sans argument ; modifier avec un argument — ramassage au sol.
- [UO.AutoLootLists](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) — Lire sans argument ; modifier avec un argument — listes de règles de butin.
- [UO.AutoLootRange](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) — Lire sans argument ; modifier avec un argument — rayon de ramassage.
- [UO.AutoLootRules](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) — Lire sans argument ; modifier avec un argument — règles de butin.
- [UO.AutoMenu](FR-UO-Topic-menus-context-menus#uo-automenu) — À chaque mise à jour, le client recherche un menu ouvert contenant `prompt` dans son titre et un élément contenant `choice`, sans tenir compte de la casse.
- [UO.AutoNavigateAroundObstacles](FR-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) — Lire sans argument ; modifier avec un argument — évitement des obstacles pour Step.
- [UO.AutoSell](FR-UO-Topic-shops-vendors#uo-autosell) — Crée, remplace ou supprime une règle dans la liste default de cette exécution.
- [UO.AutoSellDelay](FR-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) — Lire sans argument ; modifier avec un argument — délai des ventes automatiques.
- [UO.AutoSellEnabled](FR-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) — Lire sans argument ; modifier avec un argument — vente automatique.
- [UO.AutoSellLists](FR-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) — Lire sans argument ; modifier avec un argument — listes de règles de vente.
- [UO.AutoSellRules](FR-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) — Lire sans argument ; modifier avec un argument — règles de vente.

<a name="uo-letter-b"></a>

## B

- [UO.Backpack](FR-UO-Topic-containers#uo-backpack) — Renvoie le ID du sac à dos équipé du personnage actuel.
- [UO.BandageSelf](FR-UO-Topic-combat#uo-bandageself) — Place le personnage comme cible UO.Wait et utilise un bandage de type `0x0E21` sélectionné dans le sac à dos.
- [UO.BookClearText](FR-UO-Topic-books#uo-bookcleartext) — Supprime le texte de toutes les pages d'un livre modifiable ouvert, en préservant le titre et l'auteur.
- [UO.BookGetPageText](FR-UO-Topic-books#uo-bookgetpagetext) — Lit le texte d'une page du dernier livre ouvert.
- [UO.BookSetHeader](FR-UO-Topic-books#uo-booksetheader) — Spécifie le titre et l'auteur du livre modifiable ouvert.
- [UO.BookSetPageText](FR-UO-Topic-books#uo-booksetpagetext) — Remplace le texte d'une page d'un livre modifiable ouvert.
- [UO.BookSetText](FR-UO-Topic-books#uo-booksettext) — Écrit le texte de la première page d'un livre modifiable ouvert.
- [UO.Bow](FR-UO-Topic-speech-chat#uo-bow) — Envoie l'action du personnage à l'arc via GameActions.EmoteAction.
- [UO.Buy](FR-UO-Topic-shops-vendors#uo-buy) — Crée, remplace ou supprime une règle dans la liste default de cette exécution.

<a name="uo-letter-c"></a>

## C

- [UO.CalcDir](FR-UO-Topic-movement#uo-calcdir) — Calcule la direction d'un point du monde à un autre. Le personnage ne bouge pas.
- [UO.CallSub](FR-UO-Topic-scripts-runtime#uo-callsub) — Lance le délégué C# précédemment enregistré dans l'exécution en cours via RegisterRoutine(nom, gestionnaire).
- [UO.CancelAllMenuHooks](FR-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) — Supprime tous les hooks automatiques enregistrés des anciens menus du serveur client.
- [UO.CancelGump](FR-UO-Topic-gumps#uo-cancelgump) — Ferme le serveur Gump sélectionné via un résolveur compatible CloseSimpleGump.
- [UO.CancelMenu](FR-UO-Topic-menus-context-menus#uo-cancelmenu) — Supprime tous les hooks automatiques enregistrés des anciens menus du serveur client.
- [UO.CancelMove](FR-UO-Topic-movement#uo-cancelmove) — Désactive l'autorisation de mouvements supplémentaires par le script via MoveOff.
- [UO.CancelTarget](FR-UO-Topic-targeting#uo-canceltarget) — Annule le curseur actif et efface les réponses préparées en forme de croix.
- [UO.CancelTrade](FR-UO-Topic-trade#uo-canceltrade) — Annule l'échange sélectionné et ferme sa fenêtre.
- [UO.CancelWaitTarget](FR-UO-Topic-targeting#uo-cancelwaittarget) — Efface les réponses préparées en forme de croix.
- [UO.CanChangeName](FR-UO-Topic-mobiles#uo-canchangename) — Vérifie le signe connu du client concernant la capacité de renommer le mobile.
- [UO.Cast](FR-UO-Topic-magic#uo-cast) — Demande l'utilisation d'un sort par nom.
- [UO.CastAbility](FR-UO-Topic-magic#uo-castability) — Bascule la capacité actuellement sélectionnée de l'arme actuelle via UseAbility : appeler à nouveau une capacité déjà sélectionnée la désélectionne.
- [UO.CastToObject](FR-UO-Topic-magic#uo-casttoobject) — Place une cible d'objet en attente et envoie un sort par nom ou numérique ID.
- [UO.ChangeJournalLength](FR-UO-Topic-journal#uo-changejournallength) — Modifie la limite de l'historique des journaux client conservée.
- [UO.ChangeProfile](FR-UO-Topic-profiles-configuration#uo-changeprofile) — Modifie le profil sélectionné pour la prochaine connexion auto-client lorsque la session est déconnectée.
- [UO.CharacterTitle](FR-UO-Topic-character#uo-charactertitle) — Lit le titre du personnage.
- [UO.CharName](FR-UO-Topic-character#uo-charname) — Lit le nom du personnage.
- [UO.CharPrint](FR-UO-Topic-client-ui#uo-charprint) — Crée une inscription visible uniquement par vous au-dessus de l'objet chargé : par exemple, une marque de la cible sélectionnée ou un avertissement au-dessus de votre personnage.
- [UO.CharTitle](FR-UO-Topic-character#uo-chartitle) — Lit le titre du personnage.
- [UO.CheckLag](FR-UO-Topic-client-connection#uo-checklag) — Vérifie si une nouvelle réponse du serveur de jeu a été reçue dans le délai imparti. Pratique avant de poursuivre le script après un délai réseau.
- [UO.CheckLOS](FR-UO-Topic-world-geometry#uo-checklos) — Vérifie la praticabilité locale d'une ligne entre deux points de la carte via CheckPortableLineOfSight.
- [UO.CircleTrans](FR-UO-Topic-client-ui#uo-circletrans) — Lit ou modifie le paramètre de cercle de transparence du profil actif.
- [UO.ClearBadLocationList](FR-UO-Topic-search#uo-clearbadlocationlist) — Supprime toutes les paires enregistrées par SetBadLocation.
- [UO.ClearBadObjectList](FR-UO-Topic-search#uo-clearbadobjectlist) — Supprime toutes les règles type/hue/radius ajoutées par SetBadObject dans le runtime actuel.
- [UO.ClearChatUserIgnore](FR-UO-Topic-speech-chat#uo-clearchatuserignore) — Supprime tous les filtres de nom d'expéditeur insensibles à la casse JournalManager.
- [UO.ClearClassMask](FR-UO-Topic-combat#uo-clearclassmask) — Supprime une règle d'équipement personnalisée ou toutes les règles du runtime de script actuel. Utile avant de reconfigurer des ensembles ou de désactiver la priorité temporaire.
- [UO.ClearContextMenu](FR-UO-Topic-menus-context-menus#uo-clearcontextmenu) — Supprime le modèle de menu contextuel local actuel.
- [UO.ClearFigures](FR-UO-Topic-client-ui#uo-clearfigures) — Supprime toutes les formes de carte personnalisées et leurs entrées d'exécution.
- [UO.ClearFindList](FR-UO-Topic-search#uo-clearfindlist) — Supprime les définitions d'un ensemble de recherche nommé ou de tous les ensembles AddFindList du runtime actuel. Utilisé avant de reconfigurer les filtres pour empêcher l’accumulation de règles.
- [UO.ClearGumpsIgnore](FR-UO-Topic-gumps#uo-cleargumpsignore) — Efface les deux ensembles de runtime gump ID et gump serial ignorés.
- [UO.ClearIgnoreList](FR-UO-Topic-search#uo-clearignorelist) — Réinitialise les exceptions de recherche.
- [UO.ClearInfoWindow](FR-UO-Topic-client-ui#uo-clearinfowindow) — Efface les lignes de la fenêtre de texte du client.
- [UO.ClearJournal](FR-UO-Topic-journal#uo-clearjournal) — Supprime les lignes du journal local partagé.
- [UO.ClearJournalIgnore](FR-UO-Topic-journal#uo-clearjournalignore) — Supprime tous les filtres de texte JournalManager.
- [UO.ClearShopList](FR-UO-Topic-shops-vendors#uo-clearshoplist) — Vide les règles d’achat/vente de ce propriétaire et désactive les deux automatismes.
- [UO.ClearSystemJournal](FR-UO-Topic-journal#uo-clearsystemjournal) — Supprime les lignes avec le nom d'auteur System.
- [UO.ClearUserStatics](FR-UO-Topic-world-geometry#uo-clearuserstatics) — Supprime toutes les entrées d’exécution statique utilisateur et les objets du gestionnaire statique local.
- [UO.Click](FR-UO-Topic-mouse-keyboard#uo-click) — Envoie un simple clic sur un objet via GameActions.SingleClick.
- [UO.ClickOnObject](FR-UO-Topic-items#uo-clickonobject) — Envoie un simple clic sur un objet via GameActions.SingleClick.
- [UO.ClientHide](FR-UO-Topic-client-ui#uo-clienthide) — Masque serial un objet chargé ou un autre personnage dans l'affichage ClassicUO uniquement, y compris les conteneurs, les poupées en papier et les objets équipés.
- [UO.ClientInfo](FR-UO-Topic-diagnostics-introspection#uo-clientinfo) — Lit de brèves informations sur le client en cours d’exécution.
- [UO.ClientMarkChar](FR-UO-Topic-client-ui#uo-clientmarkchar) — Met à jour les étiquettes client LastTarget et/ou LastAttack.
- [UO.ClientPath](FR-UO-Topic-profiles-configuration#uo-clientpath) — Renvoie le répertoire d'installation/exécutable du client.
- [UO.ClientPrint](FR-UO-Topic-client-ui#uo-clientprint) — Affiche un message local sur la progression du script ou la condition d'arrêt. Vous le voyez, pas les autres joueurs.
- [UO.ClientPrintEx](FR-UO-Topic-client-ui#uo-clientprintex) — Crée une inscription visible uniquement par vous au-dessus de l'objet chargé : par exemple, une marque de la cible sélectionnée ou un avertissement au-dessus de votre personnage.
- [UO.ClientProfilePath](FR-UO-Topic-profiles-configuration#uo-clientprofilepath) — Renvoie le répertoire du profil client actuel.
- [UO.ClientRequestObjectTarget](FR-UO-Topic-targeting#uo-clientrequestobjecttarget) — Ouvre un réticule local pour sélectionner manuellement un élément ou un personnage.
- [UO.ClientRequestTileTarget](FR-UO-Topic-targeting#uo-clientrequesttiletarget) — Ouvre un réticule local pour sélectionner manuellement un point/une tuile ou un objet.
- [UO.ClientTargetResponse](FR-UO-Topic-targeting#uo-clienttargetresponse) — Copie le résultat du dernier ClientRequest* local dans un tableau.
- [UO.ClientTargetResponsePresent](FR-UO-Topic-targeting#uo-clienttargetresponsepresent) — Vérifie si une réponse a été reçue à la dernière demande de sélection locale.
- [UO.CloseClientGump](FR-UO-Topic-gumps#uo-closeclientgump) — Supprime les gumps du serveur local dont le ServerSerial correspond au ID transmis.
- [UO.CloseClientUIWindow](FR-UO-Topic-client-ui#uo-closeclientuiwindow) — Ferme la fenêtre client locale du type spécifié pour un objet spécifique.
- [UO.CloseHandle](FR-UO-Topic-client-ui#uo-closehandle) — Demande à l’application client actuelle de quitter via Client.Game.Exit.
- [UO.CloseMenu](FR-UO-Topic-menus-context-menus#uo-closemenu) — Annule tous les anciens menus actifs du serveur via CancelForBadNewbie.
- [UO.CloseSimpleGump](FR-UO-Topic-client-ui#uo-closesimplegump) — Ferme localement un serveur Gump qui peut être fermé par un index strict.
- [UO.CloseUO](FR-UO-Topic-client-connection#uo-closeuo) — Demande à l’application client actuelle de quitter via Client.Game.Exit.
- [UO.ColdResist](FR-UO-Topic-character#uo-coldresist) — Lit le champ de résistance du personnage actuel : froid.
- [UO.ColorPrint](FR-UO-Topic-client-ui#uo-colorprint) — Affiche un message local sur la progression du script ou la condition d'arrêt. Vous le voyez, pas les autres joueurs.
- [UO.CommandPrefix](FR-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) — Lire sans argument ; modifier avec un argument — préfixe des commandes du chat.
- [UO.ConColor](FR-UO-Topic-client-ui#uo-concolor) — Définit UO hue pour les messages système ultérieurs de ce runtime de script.
- [UO.ConfirmTrade](FR-UO-Topic-trade#uo-confirmtrade) — Définit l’indicateur de consentement personnalisé sur l’échange sélectionné.
- [UO.Connect](FR-UO-Topic-client-connection#uo-connect) — Demande la connexion ou la reconnexion de la session client en cours.
- [UO.Connected](FR-UO-Topic-client-connection#uo-connected) — Vérifie si la session en cours est dans le monde du jeu et si sa connexion au jeu est ouverte. À utiliser avant une action de personnage ou en attendant l'entrée.
- [UO.ConnectedTime](FR-UO-Topic-client-connection#uo-connectedtime) — Renvoie le tampon du calendrier de la dernière entrée réussie du personnage dans le monde.
- [UO.ConsoleEntryReply](FR-UO-Topic-menus-context-menus#uo-consoleentryreply) — Répond avec du texte à l'invite du serveur actif via MessageManager.SendServerPromptResponse.
- [UO.ConsoleEntryUnicodeReply](FR-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) — Répond avec du texte à l'invite du serveur actif via MessageManager.SendServerPromptResponse.
- [UO.ConsolePrint](FR-UO-Topic-client-ui#uo-consoleprint) — Affiche un message local sur la progression du script ou la condition d'arrêt. Vous le voyez, pas les autres joueurs.
- [UO.ContainerOf](FR-UO-Topic-containers#uo-containerof) — Lit le parent immédiat de l'élément.
- [UO.ContainerOff](FR-UO-Topic-containers#uo-containeroff) — Réinitialise le conteneur d’exécution de réception désigné.
- [UO.ConvertIntegerToFlags](FR-UO-Topic-world-geometry#uo-convertintegertoflags) — Analyse un masque numérique d'indicateurs de tuiles en un tableau de noms d'énumération TileFlag.
- [UO.Count](FR-UO-Topic-search#uo-count) — Effectue une recherche et résume les unités des éléments trouvés.
- [UO.CountEx](FR-UO-Topic-search#uo-countex) — Compte les unités directement dans le conteneur, sans parcourir les sacs imbriqués.
- [UO.CountGround](FR-UO-Topic-search#uo-countground) — Effectue une recherche et résume les unités des éléments trouvés.

<a name="uo-letter-d"></a>

## D

- [UO.Date](FR-UO-Topic-scripts-runtime#uo-date) — Lit la date du calendrier local de l'ordinateur avec le numéro YYMMDD. Utile pour nommer une série d’activités quotidiennes ou détecter des changements de date.
- [UO.Dead](FR-UO-Topic-character#uo-dead) — Vérifie la mort du personnage.
- [UO.DeleteFindList](FR-UO-Topic-search#uo-deletefindlist) — Supprime toutes les définitions qui correspondent au préfixe list, list/type ou list/type/color spécifié.
- [UO.DeleteIgnoreList](FR-UO-Topic-search#uo-deleteignorelist) — Supprime l'intégralité du filtre nommé ou les règles sélectionnées qu'il contient.
- [UO.DeleteJournal](FR-UO-Topic-journal#uo-deletejournal) — Supprime les lignes du journal local partagé.
- [UO.DeleteObject](FR-UO-Topic-items#uo-deleteobject) — Supprime le nom de l'objet stocké de la table d'exécution.
- [UO.Dex](FR-UO-Topic-character#uo-dex) — Lit l'agilité actuelle (Dexterity, DEX) du personnage.
- [UO.Dexterity](FR-UO-Topic-character#uo-dexterity) — Lit l'agilité actuelle (Dexterity, DEX) du personnage.
- [UO.Dir](FR-UO-Topic-movement#uo-dir) — Lit la direction du caractère à partir du modèle client.
- [UO.Direction](FR-UO-Topic-movement#uo-direction) — Lit la direction du caractère à partir du modèle client.
- [UO.Disarm](FR-UO-Topic-character#uo-disarm) — Supprime les armes et les boucliers des mains : couches 1 et 2. N'affecte pas les vêtements.
- [UO.Disconnect](FR-UO-Topic-client-connection#uo-disconnect) — Déconnecte le transport client actuel ou installé et prépare les scripts pour la reconnexion.
- [UO.DisconnectedTime](FR-UO-Topic-client-connection#uo-disconnectedtime) — Renvoie le tampon du calendrier de la dernière fois que la connexion au jeu a été perdue.
- [UO.Dismount](FR-UO-Topic-character#uo-dismount) — Mount et Dismount envoient une requête d’utilisation sans double-clic manuel ni attaque en mode combat. int est le serial actuel de l’objet sur la couche Mount, pas un succès.
- [UO.Dist](FR-UO-Topic-world-geometry#uo-dist) — Calcule la distance en cellules entre deux points du monde : la plus grande des différences absolues entre X et Y.
- [UO.Drag](FR-UO-Topic-items#uo-drag) — Élève un élément spécifique au curseur ; un formulaire distinct à quatre arguments fait glisser la souris dans une fenêtre Windows.
- [UO.DragItem](FR-UO-Topic-items#uo-dragitem) — Récupère un élément spécifique et s'en souvient pour DropItem ce runtime.
- [UO.Dress](FR-UO-Topic-character#uo-dress) — Restaure un ensemble de vêtements nommé précédemment enregistré.
- [UO.DressSavedSet](FR-UO-Topic-character#uo-dresssavedset) — Restaure un ensemble de vêtements enregistré en appelant UO.SetDress() sans nom.
- [UO.DressSpeed](FR-UO-Topic-character#uo-dressspeed) — Lit ou définit la pause entre les opérations d'habillage/déshabillage dans l'exécution en cours. Permet d'éviter d'envoyer une série d'actions trop rapidement pour les règles du serveur.
- [UO.Drop](FR-UO-Topic-items#uo-drop) — Effectue un transfert complet de l'élément spécifié, par défaut au sol sous le personnage.
- [UO.DropCheckCoord](FR-UO-Topic-items#uo-dropcheckcoord) — Lit ou modifie la vérification de la plage de coordonnées lors du dépôt d'objets au sol.
- [UO.DropDelay](FR-UO-Topic-items#uo-dropdelay) — Lit ou modifie le délai d'exécution GrabDelay utilisé par les transferts d'éléments.
- [UO.DropHere](FR-UO-Topic-items#uo-drophere) — Transfère l'intégralité de l'élément/de la pile spécifié au sol au point actuel du personnage.
- [UO.DropItem](FR-UO-Topic-items#uo-dropitem) — Réinitialise un élément précédemment récupéré avec succès par Drag/DragItem dans le même runtime.
- [UO.Dump](FR-UO-Topic-diagnostics-introspection#uo-dump) — Imprime un instantané de diagnostic d'un objet connu du client.
- [UO.Dye](FR-UO-Topic-items#uo-dye) — Utilise l'élément de coloration transféré ; le deuxième argument prédéfinit l'objet UO.Wait-target.

<a name="uo-letter-e"></a>

## E

- [UO.EasyObject](FR-UO-Topic-items#uo-easyobject) — Stocke le nom de l'objet sans requête cible interactive.
- [UO.EmoteAction](FR-UO-Topic-speech-chat#uo-emoteaction) — Envoie le nom de la chaîne d'action/animation du personnage à GameActions.EmoteAction.
- [UO.EmptyContainer](FR-UO-Topic-items#uo-emptycontainer) — Transfère tout le contenu direct d'un coffre, d'un sac ou d'un cadavre vers le conteneur spécifié.
- [UO.EnergyResist](FR-UO-Topic-character#uo-energyresist) — Lit le champ de résistance du personnage actuel : énergie.
- [UO.Equip](FR-UO-Topic-character#uo-equip) — Équipe l'élément sélectionné au calque spécifié de votre personnage.
- [UO.EquipDressSet](FR-UO-Topic-character#uo-equipdressset) — Autre nom DressSavedSet : restaure le même ensemble de vêtements sans nom.
- [UO.EquipItems](FR-UO-Topic-character#uo-equipitems) — Équipez-vous d'un objet ou d'un ensemble d'objets. La couche de chaque article est déterminée par ses données portables, de sorte que l'article peut être enfilé à partir d'un sac à dos.
- [UO.EquipLastWeapon](FR-UO-Topic-character#uo-equiplastweapon) — Demande le rééquipement des derniers éléments enregistrés de droite et de gauche.
- [UO.EquipT](FR-UO-Topic-character#uo-equipt) — Cherche un objet dans le sac par identifiant graphique et demande de l’équiper sur la couche choisie.
- [UO.Equipt](FR-UO-Topic-character#uo-equipt-integer) — Demande d’équiper un objet par couche numérique et identifiant graphique. Indique si le client a accepté la demande.
- [UO.EUO2ID](FR-UO-Topic-conversion-compatibility#uo-euo2id) — Décode la notation littérale EasyUO en base 26 avec A=0.
- [UO.EUO2Inj](FR-UO-Topic-conversion-compatibility#uo-euo2inj) — Décode la notation littérale EasyUO en base 26 avec A=0.
- [UO.EUO2Type](FR-UO-Topic-conversion-compatibility#uo-euo2type) — Décode la notation littérale EasyUO en base 26 avec A=0.
- [UO.Exec](FR-UO-Topic-scripts-runtime#uo-exec) — Exécute une commande de jeu de texte ou exécute un délégué C# enregistré ou un fichier C# chargé.
- [UO.Exists](FR-UO-Topic-items#uo-exists) — Vérifie la présence d'un objet non supprimé dans le monde local du client.
- [UO.ExtChangeProfile](FR-UO-Topic-profiles-configuration#uo-extchangeprofile) — Modifie le profil sélectionné pour la prochaine connexion auto-client lorsque la session est déconnectée.
- [UO.ExtendedInfo](FR-UO-Topic-diagnostics-introspection#uo-extendedinfo) — Renvoie quatre champs de la configuration actuelle de la connexion client.

<a name="uo-letter-f"></a>

## F

- [UO.FillInfoWindow](FR-UO-Topic-client-ui#uo-fillinfowindow) — Ajoute une ligne à une fenêtre de texte et l'affiche.
- [UO.FillNewWindow](FR-UO-Topic-client-ui#uo-fillnewwindow) — Remplace le contenu de la fenêtre de texte du client par le texte fourni et affiche la fenêtre.
- [UO.FilterSpeech](FR-UO-Topic-speech-chat#uo-filterspeech) — Active ou désactive le filtre vocal du client.
- [UO.FilterWeather](FR-UO-Topic-sound-visual-environment#uo-filterweather) — Active ou désactive le filtre météo client.
- [UO.FindAnyType](FR-UO-Topic-search#uo-findanytype) — Trouve le mobile chargé le plus proche avec l'un des corps graphic donnés.
- [UO.FindAtCoord](FR-UO-Topic-search#uo-findatcoord) — Recherche les objets du monde chargés sur une tuile X/Y exacte de la carte actuelle.
- [UO.FindByNotoriety](FR-UO-Topic-search#uo-findbynotoriety) — Trouve l'autre personnage/NPC le plus proche avec l'un des statuts de notoriété spécifiés.
- [UO.FindCount](FR-UO-Topic-search#uo-findcount) — Lit le nombre de un dans la pile spécifiée si ID est passé. La forme sans arguments conserve une signification particulière : le nombre d'objets de la dernière recherche.
- [UO.FindDistance](FR-UO-Topic-search#uo-finddistance) — Lit ou modifie le rayon de recherche horizontal par défaut.
- [UO.FindFullQuantity](FR-UO-Topic-search#uo-findfullquantity) — Lit le nombre total d'unités dans le dernier instantané de recherche.
- [UO.FindItem](FR-UO-Topic-search#uo-finditem) — Lit serial du premier résultat de la dernière recherche régulière.
- [UO.FindList](FR-UO-Topic-search#uo-findlist) — Recherche des éléments téléchargés ou des mobiles sur plusieurs type/hue.
- [UO.FindMan](FR-UO-Topic-search-Part-2#uo-findman) — Trouve un serial par notoriété, distance, hauteur, corps et hue. Utilisé pour présélectionner une cible sans attaque automatique.
- [UO.FindMobile](FR-UO-Topic-search-Part-2#uo-findmobile) — Recherche le personnage/créature chargé le plus proche à l'aide de filtres de chaîne communs. Le joueur lui-même est exclu.
- [UO.FindNotoriety](FR-UO-Topic-search-Part-2#uo-findnotoriety) — Recherche un autre mobile un par un body/type et une notoriété autorisée.
- [UO.FindQuantity](FR-UO-Topic-search-Part-2#uo-findquantity) — Lit la quantité actuelle dans le premier résultat de recherche.
- [UO.FindType](FR-UO-Topic-search-Part-2#uo-findtype) — Recherche parmi les éléments et personnages déjà téléchargés par le client.
- [UO.FindTypeEx](FR-UO-Topic-search-Part-2#uo-findtypeex) — Recherche un graphique et une couleur dans un conteneur ou au sol et renvoie celui trouvé ID.
- [UO.FindTypesArrayEx](FR-UO-Topic-search-Part-2#uo-findtypesarrayex) — En un seul parcours, il recherche différents graphiques, couleurs et conteneurs et renvoie celui trouvé ID. La liste complète est lue via GetFoundItems.
- [UO.FindVertical](FR-UO-Topic-search-Part-2#uo-findvertical) — Lit ou modifie la différence de hauteur autorisée dans la recherche par défaut.
- [UO.FireResist](FR-UO-Topic-character#uo-fireresist) — Lit le champ de résistance du personnage actuel : le feu.
- [UO.Flying](FR-UO-Topic-character#uo-flying) — Vérifie si le personnage vole actuellement.
- [UO.Follow](FR-UO-Topic-movement#uo-follow) — Permet le suivi en arrière-plan du caractère chargé/NPC ou du mouvement vers le point X, Y, Z.
- [UO.FollowAccuracyZ](FR-API-UO-FollowAccuracyZ) — Lit ou définit l’écart maximal de hauteur Z pour `Follow` à partir de l’identifiant d’un personnage ou d’un PNJ.
- [UO.Followers](FR-UO-Topic-mobiles#uo-followers) — Aide à décider à l'avance si le personnage dispose de suffisamment d'espace pour la prochaine créature apprivoisée ou invoquée.
- [UO.FollowersMax](FR-UO-Topic-mobiles#uo-followersmax) — Aide à décider à l'avance si le personnage dispose de suffisamment d'espace pour la prochaine créature apprivoisée ou invoquée.
- [UO.FollowState](FR-API-UO-FollowState) — Renvoie l’état de l’itinéraire Follow qui appartient à l’exécution en cours du script.
- [UO.FontColor](FR-UO-Topic-client-ui#uo-fontcolor) — Définit hue au UO.UOAMessage local suivant de ce script. Ne change pas la couleur de la parole du personnage, ni le thème normal UO.Print, InfoFindList ou IDE.
- [UO.Forget](FR-UO-Topic-items#uo-forget) — Sans message, supprime le nom stocké des objets d'exécution.
- [UO.FoundedParamId](FR-UO-Topic-journal#uo-foundedparamid) — Renvoie le numéro de l’alternative au modèle de recherche correspondant.
- [UO.Frozen](FR-UO-Topic-character#uo-frozen) — Vérifie l'indicateur de paralysie du personnage connu du client.
- [UO.FunRunning](FR-UO-Topic-scripts-runtime#uo-funrunning) — Vérifie si le rappel C# enregistré avec le nom spécifié est exécuté. Le résultat 1 active la pause manuelle ; une tâche terminée ou annulée donne 0.

<a name="uo-letter-g"></a>

## G

- [UO.GameServerIPString](FR-UO-Topic-client-connection#uo-gameserveripstring) — Lit l'adresse du serveur configurée à partir des paramètres globaux du client.
- [UO.GetAbilityID](FR-UO-Topic-combat#uo-getabilityid) — Résout un nom de capacité d'arme ou une chaîne numérique dans le répertoire client ID.
- [UO.GetAbilityName](FR-UO-Topic-combat#uo-getabilityname) — Renvoie le nom de la capacité d'une arme depuis son répertoire ID.
- [UO.GetActiveAbility](FR-UO-Topic-combat#uo-getactiveability) — Lit le nom de la capacité de combat activée de votre personnage.
- [UO.GetAlive](FR-UO-Topic-character#uo-getalive) — Vérifie la présence d'un objet sans signe de mort.
- [UO.GetAltName](FR-UO-Topic-items#uo-getaltname) — Lit le titre du personnage connu du client : par exemple, profession ou signature après le nom.
- [UO.GetArmor](FR-UO-Topic-character#uo-getarmor) — Lit le champ de résistance du personnage actuel : armure physique/résistance.
- [UO.GetArrayLength](FR-UO-Topic-files-json-data#uo-getarraylength) — Compte les cellules du tableau immédiat pour une itération limitée et une lecture d'index sécurisée.
- [UO.GetARStatus](FR-UO-Topic-character#uo-getarstatus) — Lit l'indicateur de reconnexion automatique de la session de gestionnaire actuelle ou du client global.
- [UO.GetAutoBuyDelay](FR-UO-Topic-shops-vendors#uo-getautobuydelay) — délai des achats automatiques.
- [UO.GetAutoSellDelay](FR-UO-Topic-shops-vendors#uo-getautoselldelay) — délai des ventes automatiques.
- [UO.GetBuffBarInfo](FR-UO-Topic-buffs-effects#uo-getbuffbarinfo) — Renvoie un instantané des icônes de buff du personnage actuel.
- [UO.GetCharsListForShard](FR-UO-Topic-client-connection#uo-getcharslistforshard) — Renvoie les noms de caractères de la partition actuelle connus du client.
- [UO.GetCliloc](FR-UO-Topic-localization#uo-getcliloc) — Lit le texte des propriétés de l'objet fini à partir de OPL. GetTooltip et GetCliloc sont des synonymes.
- [UO.GetClilocByID](FR-UO-Topic-localization#uo-getclilocbyid) — Traduit le modèle cliloc à partir des fichiers de jeu et remplace les paramètres transmis.
- [UO.GetColdResist](FR-UO-Topic-character#uo-getcoldresist) — Lit le champ de résistance du personnage actuel : froid.
- [UO.GetColor](FR-UO-Topic-items#uo-getcolor) — Lit l'objet hue et le formate sous forme de chaîne hexadécimale.
- [UO.GetContent](FR-UO-Topic-containers#uo-getcontent) — Lit le contenu direct d'un conteneur ou d'objets chargés au sol.
- [UO.GetContextMenu](FR-UO-Topic-menus-context-menus#uo-getcontextmenu) — Lit les chaînes d'éléments du modèle de menu contextuel actuel.
- [UO.GetDead](FR-UO-Topic-character#uo-getdead) — Vérifie la mort du personnage.
- [UO.GetDex](FR-UO-Topic-character#uo-getdex) — Lit l'agilité actuelle (Dexterity, DEX) du personnage.
- [UO.GetDexterity](FR-UO-Topic-character#uo-getdexterity) — Lit l'agilité actuelle (Dexterity, DEX) du personnage.
- [UO.GetDir](FR-UO-Topic-movement#uo-getdir) — Lit la direction du caractère à partir du modèle client.
- [UO.GetDirection](FR-UO-Topic-movement#uo-getdirection) — Lit la direction du caractère à partir du modèle client.
- [UO.GetDistance](FR-UO-Topic-world-geometry#uo-getdistance) — Mesure la distance dans les cellules en fonction des différences X/Y maximales. Il s’agit d’une estimation géométrique sans recherche de chemin.
- [UO.GetEasyUO](FR-UO-Topic-profiles-configuration#uo-geteasyuo) — Lit une chaîne du registre Windows de l'utilisateur EasyUO.
- [UO.GetEnergyResist](FR-UO-Topic-character#uo-getenergyresist) — Lit le champ de résistance du personnage actuel : énergie.
- [UO.GetEquipment](FR-UO-Topic-character-Part-2#uo-getequipment) — Lit la liste des équipements sur les couches d'objets non nulles.
- [UO.GetFindedList](FR-UO-Topic-search-Part-2#uo-getfindedlist) — Crée une copie de la liste ID de la dernière recherche normale.
- [UO.GetFireResist](FR-UO-Topic-character-Part-2#uo-getfireresist) — Lit le champ de résistance du personnage actuel : le feu.
- [UO.GetFlags](FR-UO-Topic-items#uo-getflags) — Lit le masque de bits Entity.Flags à partir d’un objet local connu.
- [UO.GetFlying](FR-UO-Topic-character-Part-2#uo-getflying) — Vérifie si le personnage vole actuellement.
- [UO.GetFollowers](FR-UO-Topic-mobiles#uo-getfollowers) — Aide à décider à l'avance si le personnage dispose de suffisamment d'espace pour la prochaine créature apprivoisée ou invoquée.
- [UO.GetFollowersMax](FR-UO-Topic-mobiles#uo-getfollowersmax) — Aide à décider à l'avance si le personnage dispose de suffisamment d'espace pour la prochaine créature apprivoisée ou invoquée.
- [UO.GetFoundedText](FR-UO-Topic-journal#uo-getfoundedtext) — Renvoie le texte de l'entrée de journal sélectionnée.
- [UO.GetFoundedTextColor](FR-UO-Topic-journal#uo-getfoundedtextcolor) — Renvoie la couleur de l'entrée de journal sélectionnée.
- [UO.GetFoundedTextID](FR-UO-Topic-journal#uo-getfoundedtextid) — Renvoie le numéro de l’alternative au modèle de recherche correspondant.
- [UO.GetFoundedTextIndex](FR-UO-Topic-journal#uo-getfoundedtextindex) — Renvoie l'index actuel de l'entrée sélectionnée, si elle est toujours stockée dans le journal.
- [UO.GetFoundedTextSerial](FR-UO-Topic-journal#uo-getfoundedtextserial) — Renvoie serial l'auteur de l'entrée de journal sélectionnée.
- [UO.GetFoundedTextTimer](FR-UO-Topic-journal#uo-getfoundedtexttimer) — Renvoie l'horodatage en millisecondes de l'entrée de journal sélectionnée.
- [UO.GetFoundItems](FR-UO-Topic-search-Part-2#uo-getfounditems) — Crée une copie de la liste ID de la dernière recherche normale.
- [UO.GetFrozen](FR-UO-Topic-character-Part-2#uo-getfrozen) — Vérifie l'indicateur de paralysie du personnage connu du client.
- [UO.GetGlobal](FR-UO-Topic-profiles-configuration#uo-getglobal) — Lit par clé une valeur textuelle partagée entre scripts et profils.
- [UO.GetGlobalShared](FR-API-UO-GetGlobalShared) — Lit par clé une valeur textuelle partagée entre scripts et profils.
- [UO.GetGold](FR-UO-Topic-character-Part-2#uo-getgold) — Lit la quantité d'or à partir du statut actuel du personnage.
- [UO.GetGraphic](FR-UO-Topic-items#uo-getgraphic) — Lit le graphic d'un élément ou le body d'un caractère et le renvoie en texte hexadécimal.
- [UO.GetGump](FR-UO-Topic-gumps#uo-getgump) — Lit un champ du serveur Gump sélectionné. Vous permet de définir explicitement le sélecteur de fenêtre.
- [UO.GetGumpButtonsDescription](FR-UO-Topic-gumps#uo-getgumpbuttonsdescription) — Renvoie les descriptions des boutons Gump du serveur standard.
- [UO.GetGumpCount](FR-UO-Topic-gumps#uo-getgumpcount) — Version courte GetGumpsCount : nombre de gumps de serveur actifs.
- [UO.GetGumpFullLines](FR-UO-Topic-gumps#uo-getgumpfulllines) — Renvoie les descriptions de tous les éléments vivants, y compris les gumps de serveur imbriqués.
- [UO.GetGumpID](FR-UO-Topic-gumps#uo-getgumpid) — Lit l'ID de type de fenêtre GumpID à partir de l'index Gump du serveur.
- [UO.GetGumpInfo](FR-UO-Topic-gumps#uo-getgumpinfo) — Renvoie un instantané cohérent des identifiants et des éléments d'un seul serveur Gump.
- [UO.GetGumpsCount](FR-UO-Topic-gumps#uo-getgumpscount) — Renvoie le nombre de Gumps de serveur actifs.
- [UO.GetGumpSerial](FR-UO-Topic-gumps#uo-getgumpserial) — Lit le propriétaire de l'instance/de la fenêtre serial par index Gump du serveur.
- [UO.GetGumpShortLines](FR-UO-Topic-gumps#uo-getgumpshortlines) — Renvoie les descriptions des éléments de texte et des boutons du serveur Gump.
- [UO.GetGumpTextLines](FR-UO-Topic-gumps#uo-getgumptextlines) — Renvoie les textes non vides des étiquettes, HTML, les champs de saisie et les étiquettes des commutateurs Gump du serveur.
- [UO.GetHidden](FR-UO-Topic-character-Part-2#uo-gethidden) — Teste la furtivité du personnage.
- [UO.GetHP](FR-UO-Topic-character-Part-2#uo-gethp) — Lit l’état de santé actuel à partir du modèle local.
- [UO.GetIgnoreList](FR-UO-Topic-search-Part-2#uo-getignorelist) — Affiche le ID spécifique ajouté au filtre serial via Ignore.
- [UO.GetInfo](FR-UO-Topic-diagnostics-introspection#uo-getinfo) — Renvoie le nom du caractère uniquement pour le sélecteur de caractère exact.
- [UO.GetInt](FR-UO-Topic-character-Part-2#uo-getint) — Lit l'intelligence actuelle (Intelligence, INT) du personnage.
- [UO.GetIntelligence](FR-UO-Topic-character-Part-2#uo-getintelligence) — Lit l'intelligence actuelle (Intelligence, INT) du personnage.
- [UO.GetJournal](FR-UO-Topic-journal#uo-getjournal) — Lit le texte d'une ligne à l'index actuel et sélectionne cette entrée pour GetFoundedText/Line*.
- [UO.GetJournalColor](FR-UO-Topic-journal#uo-getjournalcolor) — Lit le champ hue de la ligne à l'index actuel sans modifier l'entrée sélectionnée.
- [UO.GetJournalSerial](FR-UO-Topic-journal#uo-getjournalserial) — Lit le champ serial de la ligne à l'index actuel sans modifier l'entrée sélectionnée.
- [UO.GetLandscapeTile](FR-UO-Topic-world-geometry#uo-getlandscapetile) — Lit le terrain d'une cellule de la carte actuelle.
- [UO.GetLandTileAt](FR-UO-Topic-world-geometry#uo-getlandtileat) — Renvoie l'enregistrement foncier étendu de la cellule sélectionnée.
- [UO.GetLandTileData](FR-UO-Topic-world-geometry#uo-getlandtiledata) — Lit l'enregistrement de référence foncière étendu à partir des données de tuiles.
- [UO.GetLandTilesArray](FR-UO-Topic-world-geometry#uo-getlandtilesarray) — Recherche les tuiles de terrain à graphic/type dans un rectangle.
- [UO.GetLandTilesArrayEx](FR-UO-Topic-world-geometry#uo-getlandtilesarrayex) — Recherche les tuiles de terrain à graphic/type dans un rectangle.
- [UO.GetLastMenuItems](FR-UO-Topic-menus-context-menus#uo-getlastmenuitems) — Lit les éléments de l'ancien menu du serveur déjà ouvert.
- [UO.GetLayer](FR-UO-Topic-items#uo-getlayer) — Lit le nom de la couche d’équipement occupée par un objet.
- [UO.GetLayerCount](FR-UO-Topic-world-geometry#uo-getlayercount) — Compte les enregistrements de géométrie non terrestre dans une cellule.
- [UO.GetLife](FR-UO-Topic-character-Part-2#uo-getlife) — Lit l’état de santé actuel à partir du modèle local.
- [UO.GetLocked](FR-UO-Topic-items#uo-getlocked) — Vérifie la paralysie mobile.
- [UO.GetLuck](FR-UO-Topic-character-Part-2#uo-getluck) — Lit le compteur de statut de votre personnage : points de chance.
- [UO.GetMana](FR-UO-Topic-character-Part-2#uo-getmana) — Lit le mana actuel du modèle local.
- [UO.GetMapCell](FR-UO-Topic-world-geometry#uo-getmapcell) — Lit graphic, les drapeaux de hauteur et de terre dans une case de la carte.
- [UO.GetMaxHP](FR-UO-Topic-character-Part-2#uo-getmaxhp) — Lit la santé maximale du modèle local.
- [UO.GetMaxLife](FR-UO-Topic-character-Part-2#uo-getmaxlife) — Lit la santé maximale du modèle local.
- [UO.GetMaxMana](FR-UO-Topic-character-Part-2#uo-getmaxmana) — Lit le mana maximum du modèle local.
- [UO.GetMaxStam](FR-UO-Topic-character-Part-2#uo-getmaxstam) — Lit l'endurance maximale du modèle local.
- [UO.GetMaxStamina](FR-UO-Topic-character-Part-2#uo-getmaxstamina) — Lit l'endurance maximale du modèle local.
- [UO.GetMaxWeight](FR-UO-Topic-character-Part-2#uo-getmaxweight) — Lit le compteur de statut de votre personnage : poids maximum en pierres.
- [UO.GetMenuItems](FR-UO-Topic-menus-context-menus#uo-getmenuitems) — Lit les éléments de l'ancien menu du serveur déjà ouvert.
- [UO.GetMenuItemsEx](FR-UO-Topic-menus-context-menus#uo-getmenuitemsex) — Lit les éléments de l'ancien menu du serveur déjà ouvert.
- [UO.GetMobile](FR-UO-Topic-mobiles#uo-getmobile) — Collecte un enregistrement compact des propriétés une par une ID.
- [UO.GetMobiles](FR-UO-Topic-mobiles#uo-getmobiles) — Obtient un tableau ID de caractères chargés correspondants/NPC.
- [UO.GetMultiAllParts](FR-UO-Topic-multis-houses#uo-getmultiallparts) — Lit les enregistrements d'un composant d'une maison.
- [UO.GetMultiPartsAtPosition](FR-UO-Topic-multis-houses#uo-getmultipartsatposition) — Lit les composants des maisons dans la cellule mondiale spécifiée.
- [UO.GetMultis](FR-UO-Topic-multis-houses#uo-getmultis) — Liste des objets chargés reconnus par le client comme home/multi.
- [UO.GetName](FR-UO-Topic-items#uo-getname) — Lit le nom d'un élément ou d'un personnage connu du client.
- [UO.GetNextStepZ](FR-UO-Topic-world-geometry#uo-getnextstepz) — Calcule la hauteur estimée de la prochaine marche dans la direction spécifiée.
- [UO.GetNotoriety](FR-UO-Topic-mobiles#uo-getnotoriety) — Lit la réputation du personnage à partir du modèle client.
- [UO.GetParalisa](FR-UO-Topic-character-Part-2#uo-getparalisa) — Vérifie l'indicateur de paralysie du personnage connu du client.
- [UO.GetParalysed](FR-UO-Topic-character-Part-2#uo-getparalysed) — Vérifie l'indicateur de paralysie du personnage connu du client.
- [UO.GetParalyzed](FR-UO-Topic-character-Part-2#uo-getparalyzed) — Vérifie l'indicateur de paralysie du personnage connu du client.
- [UO.GetParent](FR-UO-Topic-containers#uo-getparent) — Lit le parent immédiat de l'élément.
- [UO.GetPathArray](FR-UO-Topic-movement#uo-getpatharray) — Renvoie le chemin depuis la position actuelle du personnage vers X/Y sans effectuer de déplacement.
- [UO.GetPathArray3D](FR-UO-Topic-movement#uo-getpatharray3d) — Calcule un tableau du chemin complet entre deux points dans le monde avec contrôle de la hauteur et filtres supplémentaires.
- [UO.GetPauseScriptOnDisconnectStatus](FR-UO-Topic-scripts-runtime#uo-getpausescriptondisconnectstatus) — Lit la règle de pause à la déconnexion du propriétaire de l'exécution C# courante.
- [UO.GetPetsCurrent](FR-UO-Topic-mobiles#uo-getpetscurrent) — Aide à décider à l'avance si le personnage dispose de suffisamment d'espace pour la prochaine créature apprivoisée ou invoquée.
- [UO.GetPetsMax](FR-UO-Topic-mobiles#uo-getpetsmax) — Aide à décider à l'avance si le personnage dispose de suffisamment d'espace pour la prochaine créature apprivoisée ou invoquée.
- [UO.GetPhysicalResist](FR-UO-Topic-character-Part-2#uo-getphysicalresist) — Lit le champ de résistance du personnage actuel : armure physique/résistance.
- [UO.GetPing](FR-UO-Topic-client-connection#uo-getping) — Lit le délai de réponse du serveur de jeu. Sans argument, utilise la dernière dimension ; avec un délai d'attente demande une nouvelle réponse.
- [UO.GetPlayerStatusText](FR-UO-Topic-character-Part-2#uo-getplayerstatustext) — Génère un court texte du nom et de la santé de l'objet.
- [UO.GetPoisoned](FR-UO-Topic-character-Part-2#uo-getpoisoned) — Vérifie l'empoisonnement du personnage.
- [UO.GetPoisonResist](FR-UO-Topic-character-Part-2#uo-getpoisonresist) — Lit le champ de résistance du personnage actuel : poison.
- [UO.GetPrice](FR-UO-Topic-shops-vendors#uo-getprice) — Lit le Item.Price connu du client pour l'article serial.
- [UO.GetProfile](FR-UO-Topic-profiles-configuration#uo-getprofile) — Lit la description du caractère public que le serveur envoie pour la fenêtre Profil.
- [UO.GetQuantity](FR-UO-Topic-items#uo-getquantity) — Lit le nombre d'unités dans une pile d'éléments.
- [UO.GetQuestArrow](FR-UO-Topic-quests-virtues#uo-getquestarrow) — Lit la position de la flèche de la tâche serveur. Permet au script de savoir où pointe la flèche reçue du serveur ; Elle ne lit pas la commande Track.
- [UO.GetRace](FR-UO-Topic-character-Part-2#uo-getrace) — Lit la race du personnage à partir du modèle client.
- [UO.GetResist](FR-UO-Topic-character-Part-2#uo-getresist) — Lit l'une des résistances de votre personnage à l'aide d'un sélecteur numérique ou de chaîne.
- [UO.GetResistCold](FR-UO-Topic-character-Part-2#uo-getresistcold) — Lit le champ de résistance du personnage actuel : froid.
- [UO.GetResistEnergy](FR-UO-Topic-character-Part-2#uo-getresistenergy) — Lit le champ de résistance du personnage actuel : énergie.
- [UO.GetResistFire](FR-UO-Topic-character-Part-2#uo-getresistfire) — Lit le champ de résistance du personnage actuel : le feu.
- [UO.GetResistPhysical](FR-UO-Topic-character-Part-2#uo-getresistphysical) — Lit le champ de résistance du personnage actuel : armure physique/résistance.
- [UO.GetResistPoison](FR-UO-Topic-character-Part-2#uo-getresistpoison) — Lit le champ de résistance du personnage actuel : poison.
- [UO.GetRun](FR-UO-Topic-movement#uo-getrun) — Vérifie le drapeau en marche dans la dernière direction connue du mobile.
- [UO.GetRunMountTimer](FR-UO-Topic-movement#uo-getrunmounttimer) — Affiche l'intervalle configuré d'un pas de course d'un cheval en millisecondes. Utile pour vérifier le mode, estimer le timing et enregistrer le réglage avant de ralentir temporairement.
- [UO.GetRunUnMountTimer](FR-UO-Topic-movement#uo-getrununmounttimer) — Affiche l'intervalle configuré d'un pas de marche en millisecondes. Utile pour vérifier le mode, estimer le timing et enregistrer le réglage avant de ralentir temporairement.
- [UO.GetScriptName](FR-UO-Topic-scripts-runtime#uo-getscriptname) — Lit le nom d’affichage de l’exécution active.
- [UO.GetScriptPath](FR-UO-Topic-scripts-runtime#uo-getscriptpath) — Lit le chemin du fichier source de démarrage actif.
- [UO.GetScriptsCount](FR-UO-Topic-scripts-runtime#uo-getscriptscount) — Compte les exécutions actives dans ce client.
- [UO.GetScriptsList](FR-UO-Topic-scripts-runtime#uo-getscriptslist) — Renvoie les index de script numériques actuels.
- [UO.GetScriptState](FR-UO-Topic-scripts-runtime#uo-getscriptstate) — Lit l'état d'exécution par index.
- [UO.GetSerial](FR-UO-Topic-items#uo-getserial) — Résout le nom de l'objet en son serial et formate serial sous forme de chaîne hexadécimale.
- [UO.GetSex](FR-UO-Topic-character-Part-3#uo-getsex) — Lit le code de sexe et de race à partir du modèle client.
- [UO.GetShopList](FR-UO-Topic-shops-vendors#uo-getshoplist) — Lit les produits de la dernière offre active du vendeur NPC. Vous permet de vérifier le type, la quantité et le prix avant d'acheter ou de vendre.
- [UO.GetSkillCap](FR-UO-Topic-skills#uo-getskillcap) — Lit la limite de compétences reçue du serveur.
- [UO.GetSkillCurrentValue](FR-UO-Topic-skills#uo-getskillcurrentvalue) — Lit la valeur effective de la compétence avec les modificateurs.
- [UO.GetSkillLockState](FR-UO-Topic-skills#uo-getskilllockstate) — Lit le mode de changement de compétence locale.
- [UO.GetSkillValue](FR-UO-Topic-skills#uo-getskillvalue) — Lit la valeur de base de la compétence sans modificateurs.
- [UO.GetStam](FR-UO-Topic-character-Part-3#uo-getstam) — Lit l'endurance actuelle du modèle local.
- [UO.GetStamina](FR-UO-Topic-character-Part-3#uo-getstamina) — Lit l'endurance actuelle du modèle local.
- [UO.GetStaticArt](FR-UO-Topic-world-geometry#uo-getstaticart) — Obtient une seule image graphique à partir des fichiers graphiques Ultima Online installés et la renvoie en mémoire au format BMP.
- [UO.GetStaticTileAt](FR-UO-Topic-world-geometry#uo-getstatictileat) — Renvoie un enregistrement étendu d'un enregistrement au-dessus du sol de la cellule sélectionnée.
- [UO.GetStaticTileData](FR-UO-Topic-world-geometry#uo-getstatictiledata) — Lit l'entrée de référence étendue statique graphic à partir de TileData.
- [UO.GetStaticTiles](FR-UO-Topic-world-geometry#uo-getstatictiles) — Lit les entrées au-dessus du sol dans une cellule de la carte actuelle.
- [UO.GetStaticTilesArray](FR-UO-Topic-world-geometry#uo-getstatictilesarray) — Recherche les entrées Statique/Multi/Item par graphic/type dans un rectangle.
- [UO.GetStaticTilesArrayEx](FR-UO-Topic-world-geometry#uo-getstatictilesarrayex) — Recherche les entrées Statique/Multi/Item par graphic/type dans un rectangle.
- [UO.GetStatLockState](FR-UO-Topic-character-Part-3#uo-getstatlockstate) — Lit le mode de changement des caractéristiques locales.
- [UO.GetStatus](FR-UO-Topic-character-Part-3#uo-getstatus) — Envoie une requête au serveur pour l'état du mobile spécifié.
- [UO.GetStr](FR-UO-Topic-character-Part-3#uo-getstr) — Lit la puissance actuelle (Strength, Str) du personnage.
- [UO.GetStrength](FR-UO-Topic-character-Part-3#uo-getstrength) — Lit la puissance actuelle (Strength, Str) du personnage.
- [UO.GetSurfaceZ](FR-UO-Topic-world-geometry#uo-getsurfacez) — Lit la hauteur moyenne de la surface du sol dans une cellule.
- [UO.GetTileFlags](FR-UO-Topic-world-geometry#uo-gettileflags) — Lit le masque de bits de propriété graphic à partir de l'entrée de données de tuile.
- [UO.GetTileHeight](FR-UO-Topic-world-geometry#uo-gettileheight) — Lit la hauteur graphic à partir de l'entrée de données de tuile.
- [UO.GetTileLayer](FR-UO-Topic-world-geometry#uo-gettilelayer) — Lit le numéro de couche d'équipement à partir de l'entrée de données de tuile.
- [UO.GetTileName](FR-UO-Topic-world-geometry#uo-gettilename) — Lit le nom graphic à partir de l'entrée de données de tuile.
- [UO.GetTileXYM](FR-UO-Topic-world-geometry#uo-gettilexym) — Lit le graphic ID correspondant à partir de la chaîne d'objets de la cellule de la carte de jeu actuellement chargée.
- [UO.GetTitle](FR-UO-Topic-character-Part-3#uo-gettitle) — Lit le titre du personnage connu du client : par exemple, profession ou signature après le nom.
- [UO.GetTooltip](FR-UO-Topic-items#uo-gettooltip) — Lit le texte des propriétés de l'objet fini à partir de OPL. GetTooltip et GetCliloc sont des synonymes.
- [UO.GetTooltipRec](FR-UO-Topic-items#uo-gettooltiprec) — Lit les propriétés structurées : cliloc ID et les paramètres de chaque entrée OPL.
- [UO.GetTradeContainer](FR-UO-Topic-trade#uo-gettradecontainer) — Renvoie le numérique serial de l'un des deux conteneurs d'échange.
- [UO.GetTradeOpponent](FR-UO-Topic-trade#uo-gettradeopponent) — Renvoie le numérique serial du caractère partenaire.
- [UO.GetTradeOpponentName](FR-UO-Topic-trade#uo-gettradeopponentname) — Renvoie le nom du partenaire reçu ainsi que la fenêtre d'échange.
- [UO.GetType](FR-UO-Topic-items#uo-gettype) — Lit le numérique graphic d'un élément ou body d'un caractère.
- [UO.GetUserCodepage](FR-UO-Topic-localization#uo-getusercodepage) — Renvoie Encoding.Default.CodePage sans lire les paramètres de profil.
- [UO.GetUserStatic](FR-UO-Topic-world-geometry#uo-getuserstatic) — Lit un enregistrement statique utilisateur enregistré.
- [UO.GetUserStatics](FR-UO-Topic-world-geometry#uo-getuserstatics) — Lit l'état.UserStatics.
- [UO.GetWalkMountTimer](FR-UO-Topic-movement#uo-getwalkmounttimer) — Affiche l'intervalle configuré d'un pas de marche à cheval en millisecondes. Utile pour vérifier le mode, estimer le timing et enregistrer le réglage avant de ralentir temporairement.
- [UO.GetWalkUnmountTimer](FR-UO-Topic-movement#uo-getwalkunmounttimer) — Affiche l'intervalle configuré d'un pas de marche en millisecondes. Utile pour vérifier le mode, estimer le timing et enregistrer le réglage avant de ralentir temporairement.
- [UO.GetWeaponAbilities](FR-UO-Topic-combat#uo-getweaponabilities) — Bridge lit Player.Abilities, applique ((byte)valeur & 0x7F), stocke ID positif dans l'ordre d'origine.
- [UO.GetWeight](FR-UO-Topic-character-Part-3#uo-getweight) — Lit le compteur de statut de votre personnage : poids actuel en pierres.
- [UO.GetWord](FR-UO-Topic-files-json-data#uo-getword) — Obtient un seul mot ou champ à partir du texte. Utile pour analyser les coordonnées, une liste de priorités ou les paramètres de script enregistrés.
- [UO.GetWordCount](FR-UO-Topic-files-json-data#uo-getwordcount) — Compte les champs de texte non vides. Vous permet de vérifier le nombre de coordonnées avant l'analyse et de déterminer les limites d'énumération de la liste.
- [UO.GetWorldCell](FR-UO-Topic-world-geometry#uo-getworldcell) — Lit les enregistrements au sol étendus, les enregistrements en surface et les éléments du monde chargés dans la zone sélectionnée.
- [UO.GetWorldItems](FR-UO-Topic-search-Part-2#uo-getworlditems) — Renvoie un tableau ID d'éléments du monde ou du conteneur sélectionné.
- [UO.GetWorldNum](FR-UO-Topic-world-geometry#uo-getworldnum) — Lit le numéro de carte actuel à partir du modèle client.
- [UO.GetWorldTilesArray](FR-UO-Topic-world-geometry#uo-getworldtilesarray) — Lit les enregistrements au sol étendus, les enregistrements en surface et les éléments du monde chargés dans la zone sélectionnée.
- [UO.GetX](FR-UO-Topic-world-geometry#uo-getx) — Lit le champ X de l'objet chargé ou du caractère actuel.
- [UO.GetY](FR-UO-Topic-world-geometry#uo-gety) — Lit le champ Y de l'objet chargé ou du caractère actuel.
- [UO.GetYellowBar](FR-UO-Topic-character-Part-3#uo-getyellowbar) — Vérifie le mobile du drapeau de la barre de santé jaune.
- [UO.GetZ](FR-UO-Topic-world-geometry-Part-2#uo-getz) — Lit le champ Z de l'objet chargé ou du caractère actuel.
- [UO.GListClear](FR-UO-Topic-profiles-configuration#uo-glistclear) — Efface toute la liste temporaire avant une nouvelle série d'actions.
- [UO.GListGet](FR-UO-Topic-profiles-configuration#uo-glistget) — Lit une valeur dans une liste temporaire par nom de règle ou de compteur.
- [UO.GListPosName](FR-UO-Topic-profiles-configuration#uo-glistposname) — Lit le nom de l'enregistrement par sa position pour énumérer les règles.
- [UO.GListPosValue](FR-UO-Topic-profiles-configuration#uo-glistposvalue) — Lit la valeur d'une entrée par position, telle que graphic, à partir d'une liste pré-remplie.
- [UO.GListSet](FR-UO-Topic-profiles-configuration#uo-glistset) — Écrit une valeur nommée dans une liste temporaire : par exemple, graphic règles de butin ou compteur d'objets traités.
- [UO.GListSize](FR-UO-Topic-profiles-configuration#uo-glistsize) — Compte les entrées nommées dans une liste temporaire pour vérifier le vide ou limiter la force brute.
- [UO.GlobalChatActiveChannel](FR-UO-Topic-speech-chat#uo-globalchatactivechannel) — Lit ChatManager.CurrentChannelName.
- [UO.GlobalChatChannelsList](FR-UO-Topic-speech-chat#uo-globalchatchannelslist) — Bridge renvoie ChatManager.Channels.Keys.OrderBy(nom => nom).
- [UO.GlobalChatJoinChannel](FR-UO-Topic-speech-chat#uo-globalchatjoinchannel) — Demande l’entrée dans le canal de discussion mondial.
- [UO.GlobalChatLeaveChannel](FR-UO-Topic-speech-chat#uo-globalchatleavechannel) — Demande de quitter le canal de discussion mondial.
- [UO.GlobalChatSendMsg](FR-UO-Topic-speech-chat#uo-globalchatsendmsg) — Envoie un message au chat global.
- [UO.Gold](FR-UO-Topic-character-Part-3#uo-gold) — Lit la quantité d'or à partir du statut actuel du personnage.
- [UO.Grab](FR-UO-Topic-items#uo-grab) — Transfère un élément vers le conteneur spécifié/récepteur ou ouvre la sélection d'éléments.
- [UO.Ground](FR-UO-Topic-containers#uo-ground) — Renvoie un indicatif de terrain spécial pour le paramètre de conteneur de recherche ou la destination de transfert.
- [UO.GumpAutoCheckBox](FR-UO-Topic-gumps#uo-gumpautocheckbox) — Définit la valeur de l'élément une fois dans le premier Gump de serveur approprié ; si l'élément n'existe pas encore, enregistre l'attente.
- [UO.GumpAutoRadiobutton](FR-UO-Topic-gumps#uo-gumpautoradiobutton) — Définit la valeur de l'élément une fois dans le premier Gump de serveur approprié ; si l'élément n'existe pas encore, enregistre l'attente.
- [UO.GumpAutoTextEntry](FR-UO-Topic-gumps#uo-gumpautotextentry) — Définit la valeur de l'élément une fois dans le premier Gump de serveur approprié ; si l'élément n'existe pas encore, enregistre l'attente.
- [UO.GumpExists](FR-UO-Topic-gumps#uo-gumpexists) — Vérifie la présence d'un serveur Gump à l'aide d'un sélecteur ou de la paire exacte serial/GumpID.
- [UO.GumpObject](FR-UO-Topic-gumps#uo-gumpobject) — Sélectionne un serveur Gump existant pour les appels ultérieurs.

<a name="uo-letter-h"></a>

## H

- [UO.Help](FR-UO-Topic-diagnostics-introspection#uo-help) — Affiche une aide locale sur C# Scripts IDE.
- [UO.HelpRequest](FR-UO-Topic-client-ui#uo-helprequest) — Demande le menu d'aide du serveur.
- [UO.Hex2Int](FR-UO-Topic-conversion-compatibility#uo-hex2int) — Convertit une valeur numérique ou un texte numérique en int.
- [UO.Hidden](FR-UO-Topic-character-Part-3#uo-hidden) — Teste la furtivité du personnage.
- [UO.Hide](FR-UO-Topic-client-ui#uo-hide) — Hide masque localement un objet chargé sans utiliser Hiding.
- [UO.HighJournal](FR-UO-Topic-journal#uo-highjournal) — Renvoie l'index de journal maximum disponible.
- [UO.HP](FR-UO-Topic-character-Part-3#uo-hp) — Lit l’état de santé actuel à partir du modèle local.
- [UO.HTTP_Body](FR-UO-Topic-http#uo-http_body) — Lit le texte de la dernière réponse HTTP de ce script.
- [UO.HTTP_Get](FR-UO-Topic-http#uo-http_get) — Charge les données sur HTTP/HTTPS. Convient pour lire les paramètres de votre service ou recevoir un fichier ; ne gère pas la connexion du jeu et n'exécute pas le code téléchargé.
- [UO.HTTP_Header](FR-UO-Topic-http#uo-http_header) — Lit les en-têtes de la dernière réponse HTTP de ce script : par exemple, Content-Type, pour connaître le format de données déclaré.
- [UO.HTTP_Post](FR-UO-Topic-http#uo-http_post) — Envoie un texte à son service HTTP en utilisant la méthode POST et renvoie le texte de réponse.

<a name="uo-letter-i"></a>

## I

- [UO.Ignore](FR-UO-Topic-search-Part-2#uo-ignore) — Ajoute ou supprime serial de la liste des ignorés de recherche normale.
- [UO.IgnoreDistanceCheck](FR-UO-Topic-gameplay-settings#uo-ignoredistancecheck) — Lire sans argument ; modifier avec un argument — désactivation de la vérification locale de distance.
- [UO.IgnoreOff](FR-UO-Topic-search-Part-2#uo-ignoreoff) — Supprime un serial de la liste des ignorés normaux.
- [UO.IgnoreReset](FR-UO-Topic-search-Part-2#uo-ignorereset) — Efface la liste normale des serial ignorés.
- [UO.IgnoreStaminaCheck](FR-UO-Topic-gameplay-settings#uo-ignorestaminacheck) — Lire sans argument ; modifier avec un argument — désactivation du seuil local d’endurance.
- [UO.Info](FR-UO-Topic-diagnostics-introspection#uo-info) — Affiche les données d’un objet ou d’une créature chargée. Un script reçoit le rapport sous forme de texte.
- [UO.InfoColor](FR-UO-Topic-diagnostics-introspection#uo-infocolor) — Indique la couleur d’un objet ou d’un personnage. Sans argument, le chat demande une cible et le script lit la dernière.
- [UO.InfoFindList](FR-UO-Topic-search-Part-2#uo-infofindlist) — Affiche les entrées de la liste de recherche et leur nombre.
- [UO.InfoGump](FR-UO-Topic-diagnostics-introspection#uo-infogump) — Inspecte une fenêtre ouverte par ID ou indice. Sans argument, sélectionne la dernière.
- [UO.InfoGumps](FR-UO-Topic-diagnostics-introspection#uo-infogumps) — Énumère les fenêtres de jeu ouvertes.
- [UO.InfoTile](FR-UO-Topic-diagnostics-introspection#uo-infotile) — Indique les propriétés d’une case. Sans argument, un script lit la case sous le personnage.
- [UO.Inj2EUO](FR-UO-Topic-conversion-compatibility#uo-inj2euo) — Encode le numéro de bit 32 serial avec les lettres A..Z pour EasyUO.
- [UO.InJournal](FR-UO-Topic-journal#uo-injournal) — Recherche un message dans le journal local et enregistre l'enregistrement trouvé avec ses champs.
- [UO.InJournalBetweenTimes](FR-UO-Topic-journal#uo-injournalbetweentimes) — Recherche une chaîne entre deux horodatages d'exécution et stocke l'entrée correspondante la plus récente.
- [UO.InParty](FR-UO-Topic-party#uo-inparty) — Vérifie la présence d'un groupe actuel en fonction du statut de partie du client.
- [UO.Int](FR-UO-Topic-character-Part-3#uo-int) — Lit l'intelligence actuelle (Intelligence, INT) du personnage.
- [UO.Int2Hex](FR-UO-Topic-conversion-compatibility#uo-int2hex) — Formate int sous forme de chaîne hexadécimale serial.
- [UO.Intelligence](FR-UO-Topic-character-Part-3#uo-intelligence) — Lit l'intelligence actuelle (Intelligence, INT) du personnage.
- [UO.InviteToParty](FR-UO-Topic-party#uo-invitetoparty) — Demande une invitation pour qu'un personnage rejoigne le groupe.
- [UO.IsActiveSpellAbility](FR-UO-Topic-magic#uo-isactivespellability) — Vérifie si le serveur a signalé l'état actif de la capacité/du sort sélectionné. Utile avant de réactiver une capacité canalisée. Il n'allume rien, ne lance ni ne sélectionne de cible.
- [UO.IsAlive](FR-UO-Topic-character-Part-3#uo-isalive) — Vérifie la présence d'un objet sans signe de mort.
- [UO.IsContainer](FR-UO-Topic-containers#uo-iscontainer) — Vérifie l'indicateur Conteneur dans les données de tuile du type graphique de l'élément chargé.
- [UO.IsDead](FR-UO-Topic-character-Part-3#uo-isdead) — Vérifie la mort du personnage.
- [UO.IsFemale](FR-UO-Topic-character-Part-3#uo-isfemale) — Vérifie le signe du sexe féminin mobile.
- [UO.IsFlying](FR-UO-Topic-character-Part-3#uo-isflying) — Vérifie si le personnage vole actuellement.
- [UO.IsFrozen](FR-UO-Topic-character-Part-3#uo-isfrozen) — Vérifie l'indicateur de paralysie du personnage connu du client.
- [UO.IsGump](FR-UO-Topic-gumps#uo-isgump) — Vérifie s'il existe au moins un serveur Gump actif.
- [UO.IsGumpCanBeClosed](FR-UO-Topic-gumps#uo-isgumpcanbeclosed) — Vérifie si la fermeture locale par clic droit du serveur Gump est autorisée.
- [UO.IsHidden](FR-UO-Topic-character-Part-3#uo-ishidden) — Teste la furtivité du personnage.
- [UO.IsHouse](FR-UO-Topic-multis-houses#uo-ishouse) — Vérifie le drapeau multi pour un objet chargé : une maison, un navire ou une autre structure multi-tuiles.
- [UO.IsMineTile](FR-UO-Topic-world-geometry-Part-2#uo-isminetile) — Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.
- [UO.IsMovable](FR-UO-Topic-items#uo-ismovable) — Vérifie les signes locaux de portabilité d'un élément connu à l'aide des règles de sélection Classic UO.
- [UO.IsMoving](FR-UO-Topic-movement#uo-ismoving) — Lit le déplacement actuel du personnage sur la carte du client.
- [UO.IsNPC](FR-UO-Topic-mobiles#uo-isnpc-explicit) — Vérifie si l’ID désigne une créature ou un joueur chargé.
- [UO.IsNpc](FR-UO-Topic-mobiles#uo-isnpc) — Vérifie si une créature ou un joueur est chargé. Sans argument, vérifie votre personnage.
- [UO.IsObjectExists](FR-UO-Topic-items#uo-isobjectexists) — Vérifie la présence d'un objet non supprimé dans le monde local du client.
- [UO.IsOnline](FR-UO-Topic-client-connection#uo-isonline) — Vérifie si la session en cours est dans le monde du jeu et si sa connexion au jeu est ouverte. À utiliser avant une action de personnage ou en attendant l'entrée.
- [UO.IsParalysed](FR-UO-Topic-character-Part-3#uo-isparalysed) — Vérifie l'indicateur de paralysie du personnage connu du client.
- [UO.IsParalyzed](FR-UO-Topic-character-Part-3#uo-isparalyzed) — Vérifie l'indicateur de paralysie du personnage connu du client.
- [UO.IsPoisoned](FR-UO-Topic-character-Part-3#uo-ispoisoned) — Vérifie l'empoisonnement du personnage.
- [UO.IsRunning](FR-UO-Topic-movement#uo-isrunning) — Vérifie le drapeau en marche dans la dernière direction connue du mobile.
- [UO.IsTrade](FR-UO-Topic-trade#uo-istrade) — Vérifie une fenêtre d’échange sécurisée ouverte.
- [UO.IsTreeTile](FR-UO-Topic-world-geometry-Part-2#uo-istreetile) — Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.
- [UO.IsWaitTargetActive](FR-UO-Topic-targeting#uo-iswaittargetactive) — Vérifie si les réponses préparées restent dans la file d'attente cible.
- [UO.IsWarMode](FR-UO-Topic-combat#uo-iswarmode) — Vérifie la position de combat du mobile.
- [UO.IsWaterTile](FR-UO-Topic-world-geometry-Part-2#uo-iswatertile) — Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.
- [UO.IsWorldCellPassable](FR-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable) — Vérifie une transition vers une cellule mondiale adjacente et renvoie le drapeau praticable ainsi que la hauteur.
- [UO.IsYellowHits](FR-UO-Topic-character-Part-3#uo-isyellowhits) — Vérifie le mobile du drapeau de la barre de santé jaune.

<a name="uo-letter-j"></a>

## J

- [UO.Journal](FR-UO-Topic-journal#uo-journal) — Lit le texte d'une ligne à l'index actuel et sélectionne cette entrée pour GetFoundedText/Line*.
- [UO.JournalColor](FR-UO-Topic-journal#uo-journalcolor) — Lit le champ hue de la ligne à l'index actuel sans modifier l'entrée sélectionnée.
- [UO.JournalSerial](FR-UO-Topic-journal#uo-journalserial) — Lit le champ serial de la ligne à l'index actuel sans modifier l'entrée sélectionnée.
- [UO.JournalTimer](FR-UO-Topic-journal#uo-journaltimer) — Lit le champ d'horodatage d'une ligne à l'index actuel sans modifier l'entrée sélectionnée.

<a name="uo-letter-k"></a>

## K

- [UO.KeepGumpOpen](FR-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) — maintien d’une fenêtre de jeu ouverte.
- [UO.KeyPress](FR-UO-Topic-mouse-keyboard#uo-keypress) — Synthétise une ou plusieurs pressions de touches virtuelles.

<a name="uo-letter-l"></a>

## L

- [UO.LastAttack](FR-UO-Topic-combat#uo-lastattack) — Lit serial de la dernière cible d'attaque.
- [UO.LastContainer](FR-UO-Topic-containers#uo-lastcontainer) — Lit serial du dernier conteneur.
- [UO.LastGump](FR-UO-Topic-gumps#uo-lastgump) — Lit un champ du serveur Gump sélectionné. Utilise la fenêtre sélectionnée par ce script ou le dernier élément de la liste courante.
- [UO.LastJournalMessage](FR-UO-Topic-journal#uo-lastjournalmessage) — Lit le texte de la dernière entrée du journal local.
- [UO.LastMessage](FR-UO-Topic-journal#uo-lastmessage) — Lit le texte de la dernière entrée du journal local.
- [UO.LastObject](FR-UO-Topic-items#uo-lastobject) — Lit serial du dernier objet utilisé.
- [UO.LastStatus](FR-UO-Topic-character-Part-3#uo-laststatus) — Renvoie serial du dernier objet pour lequel le client a accepté le statut.
- [UO.LastStatusX](FR-UO-Topic-character-Part-3#uo-laststatusx) — Renvoie la coordonnée X stockée du dernier objet d'état accepté.
- [UO.LastStatusY](FR-UO-Topic-character-Part-3#uo-laststatusy) — Renvoie la coordonnée Y stockée du dernier objet d'état accepté.
- [UO.LastStepQUsedDoor](FR-UO-Topic-movement#uo-laststepquseddoor) — Lit ou modifie manuellement l'indicateur de tentative d'ouverture de porte de la dernière commande StepQ.
- [UO.LastTarget](FR-UO-Topic-targeting#uo-lasttarget) — Lit serial du dernier objet cible enregistré.
- [UO.LastTargetX](FR-UO-Topic-targeting#uo-lasttargetx) — Lit la coordonnée X enregistrée lorsque la dernière cible a été sélectionnée.
- [UO.LastTargetY](FR-UO-Topic-targeting#uo-lasttargety) — Lit la coordonnée Y enregistrée lorsque la dernière cible a été sélectionnée.
- [UO.LastTile](FR-UO-Topic-targeting#uo-lasttile) — Lit la dernière cible de tuile enregistrée.
- [UO.Launch](FR-UO-Topic-scripts-runtime#uo-launch) — Lance un programme externe ou ouvre un document via Windows.
- [UO.LClick](FR-UO-Topic-mouse-keyboard#uo-lclick) — Synthétise un simple clic de souris : bouton gauche.
- [UO.LDblClick](FR-UO-Topic-mouse-keyboard#uo-ldblclick) — Synthétise un double clic de souris : bouton gauche.
- [UO.Life](FR-UO-Topic-character-Part-3#uo-life) — Lit l’état de santé actuel à partir du modèle local.
- [UO.Light](FR-UO-Topic-sound-visual-environment#uo-light) — Définit localement l’éclairage global du client.
- [UO.LimitMove](FR-API-UO-LimitMove) — UO.LimitMove() renvoie la distance maximale à la destination en cases.
- [UO.LineCount](FR-UO-Topic-journal#uo-linecount) — Lit le nombre de lignes correspondantes de la dernière recherche.
- [UO.LineID](FR-UO-Topic-journal#uo-lineid) — Renvoie le chiffre serial de l'auteur de l'entrée de journal sélectionnée.
- [UO.LineIndex](FR-UO-Topic-journal#uo-lineindex) — Renvoie l'index actuel de l'entrée sélectionnée, si elle est toujours stockée dans le journal.
- [UO.LineMsgType](FR-UO-Topic-journal#uo-linemsgtype) — Renvoie le type de message réseau de l'entrée de journal sélectionnée.
- [UO.LineName](FR-UO-Topic-journal#uo-linename) — Renvoie le nom de l'auteur de l'entrée de journal sélectionnée.
- [UO.LineTextColor](FR-UO-Topic-journal#uo-linetextcolor) — Renvoie la couleur numérique de l'entrée de journal sélectionnée.
- [UO.LineTextFont](FR-UO-Topic-journal#uo-linetextfont) — Renvoie la police de l'entrée de journal sélectionnée.
- [UO.LineTime](FR-UO-Topic-journal#uo-linetime) — Renvoie l'horodatage du calendrier de l'entrée de journal sélectionnée.
- [UO.LineType](FR-UO-Topic-journal#uo-linetype) — Renvoie la catégorie de texte de l'entrée de journal sélectionnée.
- [UO.LoadHotkeys](FR-UO-Topic-profiles-configuration#uo-loadhotkeys) — Charge les macros et les raccourcis clavier enregistrés.
- [UO.LOSOptions](FR-UO-Topic-world-geometry-Part-2#uo-losoptions) — Lit ou enregistre le runtime du masque de paramètres local LOS.
- [UO.LowJournal](FR-UO-Topic-journal#uo-lowjournal) — Renvoie l'index de journal minimum disponible.
- [UO.Luck](FR-UO-Topic-character-Part-3#uo-luck) — Lit le compteur de statut de votre personnage : points de chance.

<a name="uo-letter-m"></a>

## M

- [UO.MakeFakeItem](FR-UO-Topic-items#uo-makefakeitem) — Crée ou modifie uniquement un élément client local.
- [UO.Mana](FR-UO-Topic-character-Part-3#uo-mana) — Lit le mana actuel du modèle local.
- [UO.MassMove](FR-UO-Topic-items#uo-massmove) — Permet un transfert de masse unique d'éléments du type sélectionné.
- [UO.MassPriceMove](FR-UO-Topic-shops-vendors#uo-masspricemove) — Permet le transfert de masse d'articles d'un TYPE avec tarification automatique dans l'inventaire de votre fournisseur.
- [UO.MaxHP](FR-UO-Topic-character-Part-3#uo-maxhp) — Lit la santé maximale du modèle local.
- [UO.MaxLife](FR-UO-Topic-character-Part-3#uo-maxlife) — Lit la santé maximale du modèle local.
- [UO.MaxMana](FR-UO-Topic-character-Part-3#uo-maxmana) — Lit le mana maximum du modèle local.
- [UO.MaxStam](FR-UO-Topic-character-Part-3#uo-maxstam) — Lit l'endurance maximale du modèle local.
- [UO.MaxStamina](FR-UO-Topic-character-Part-4#uo-maxstamina) — Lit l'endurance maximale du modèle local.
- [UO.MaxWeight](FR-UO-Topic-character-Part-4#uo-maxweight) — Lit le compteur de statut de votre personnage : poids maximum en pierres.
- [UO.MenuHookPresent](FR-UO-Topic-menus-context-menus#uo-menuhookpresent) — `UO.MenuHookPresent()` retire les inscriptions expirées et renvoie `1` si le client possède une règle active, quel que soit son propriétaire, sinon `0`.
- [UO.MenuPresent](FR-UO-Topic-menus-context-menus#uo-menupresent) — MenuPresent appelle directement WaitingMenu.
- [UO.Messenger](FR-UO-Topic-http#uo-messenger) — Crée un objet pour les notifications textuelles et la réception de messages Telegram, Discord ou Viber.
- [UO.MFGI](FR-UO-Topic-search-Part-2#uo-mfgi) — Imprime la liste actuelle des résultats de recherche.
- [UO.MobileCanBeRenamed](FR-UO-Topic-mobiles#uo-mobilecanberenamed) — Vérifie le signe connu du client concernant la capacité de renommer le mobile.
- [UO.Morph](FR-UO-Topic-client-ui#uo-morph) — Modifie localement le graphic du personnage actuel.
- [UO.Mount](FR-UO-Topic-character-Part-4#uo-mount) — Mount et Dismount envoient une requête d’utilisation sans double-clic manuel ni attaque en mode combat. int est le serial actuel de l’objet sur la couche Mount, pas un succès.
- [UO.Move](FR-UO-Topic-movement#uo-move) — Lit le déplacement actuel du personnage sur la carte du client.
- [UO.moveBetweenTwoCorners](FR-UO-Topic-movement-Part-2#uo-movebetweentwocorners) — Résolution diagonale avec deux carrés latéraux bloqués.
- [UO.MoveBoat](FR-UO-Topic-boats#uo-moveboat) — Demande la direction et la vitesse du bateau.
- [UO.moveCheckStamina](FR-UO-Topic-movement-Part-2#uo-movecheckstamina) — endurance minimale de déplacement de cette exécution.
- [UO.moveExitOnDisconnect](FR-UO-Topic-movement-Part-2#uo-moveexitondisconnect) — Arrêter/refuser le mouvement lorsque la connexion est déconnectée.
- [UO.moveHeuristicMult](FR-UO-Topic-movement-Part-2#uo-moveheuristicmult) — Multiplicateur heuristique Pathfinder en pourcentage.
- [UO.moveHiddenObstacleRadius](FR-API-UO-moveHiddenObstacleRadius) — Lit ou règle le rayon de contournement des obstacles invisibles pour l’exécution en cours. La valeur initiale est de 10 cases.
- [UO.MoveItem](FR-UO-Topic-items-Part-2#uo-moveitem) — Transporte un objet/une pile spécifique par serial : capturé et déposé dans un conteneur ou sur le sol.
- [UO.MoveItems](FR-UO-Topic-items-Part-2#uo-moveitems) — Transfère tous les éléments appropriés directement d’un conteneur à un autre ou au sol.
- [UO.MoveOff](FR-UO-Topic-movement#uo-moveoff) — Modifie l'indicateur MoveEnabled dans l'état d'exécution. Il ne s'agit pas d'un verrouillage de caractères universel : MoveXYZ, Step et la souris ne sont pas contrôlés par ce flag.
- [UO.MoveOn](FR-UO-Topic-movement#uo-moveon) — Modifie l'indicateur MoveEnabled dans l'état d'exécution. Il ne s'agit pas d'un verrouillage de caractères universel : MoveXYZ, Step et la souris ne sont pas contrôlés par ce flag.
- [UO.moveOpenDoor](FR-UO-Topic-movement-Part-2#uo-moveopendoor) — Tentatives d'ouvrir les portes dans le sens de la marche.
- [UO.MoverStop](FR-UO-Topic-movement#uo-moverstop) — Arrête l'itinéraire automatique de Pathfinder.
- [UO.moveThroughCorner](FR-UO-Topic-movement-Part-2#uo-movethroughcorner) — Résolution de la diagonale entre les cellules avec une cellule latérale bloquée.
- [UO.moveThroughNPC](FR-UO-Topic-movement-Part-2#uo-movethroughnpc) — Autoriser les tentatives de passage à travers les personnages.
- [UO.moveTurnCost](FR-UO-Topic-movement-Part-2#uo-moveturncost) — Coût supplémentaire du changement de direction lors de la recherche d'un chemin.
- [UO.MoveXY](FR-UO-Topic-movement#uo-movexy) — Déplace le personnage vers X/Y avec cinq paramètres requis et attend le résultat.
- [UO.MoveXYZ](FR-UO-Topic-movement#uo-movexyz) — Déplace le personnage vers un point du monde avec des tolérances horizontales et verticales distinctes.
- [UO.Moving](FR-UO-Topic-movement#uo-moving) — Lit le déplacement actuel du personnage sur la carte du client.
- [UO.Msg](FR-UO-Topic-speech-chat#uo-msg) — Affiche un message local sur la progression du script ou la condition d'arrêt. Vous le voyez, pas les autres joueurs.

<a name="uo-letter-n"></a>

## N

- [UO.Name](FR-UO-Topic-items-Part-2#uo-name) — Lit le nom du personnage.
- [UO.Notoriety](FR-UO-Topic-mobiles#uo-notoriety) — Lit la réputation du personnage à partir du modèle client.
- [UO.NumGumpButton](FR-UO-Topic-gumps#uo-numgumpbutton) — Active un bouton Gump de serveur existant en fonction de l'index de fenêtre strict et de l'ID de bouton exact.
- [UO.NumGumpCheckBox](FR-UO-Topic-gumps#uo-numgumpcheckbox) — Définit l'état de l'indicateur dans le serveur Gump par index.
- [UO.NumGumpRadiobutton](FR-UO-Topic-gumps#uo-numgumpradiobutton) — Définit l'état d'un bouton radio dans un serveur Gump par index.
- [UO.NumGumpTextEntry](FR-UO-Topic-gumps#uo-numgumptextentry) — Définit le texte du champ de saisie dans le serveur Gump par index.

<a name="uo-letter-o"></a>

## O

- [UO.ObjAtLayer](FR-UO-Topic-character-Part-4#uo-objatlayer) — Trouve un élément sur la couche spécifiée de l'équipement de votre propre personnage.
- [UO.ObjAtLayerEx](FR-UO-Topic-character-Part-4#uo-objatlayerex) — Lit un élément/conteneur dans le calque spécifié pour le caractère chargé spécifié.
- [UO.ObstacleLookAhead](FR-UO-Topic-gameplay-settings#uo-obstaclelookahead) — Lire sans argument ; modifier avec un argument — anticipation du trajet.
- [UO.ObstacleScanDistance](FR-UO-Topic-gameplay-settings#uo-obstaclescandistance) — Lire sans argument ; modifier avec un argument — budget latéral de contournement.
- [UO.Online](FR-UO-Topic-client-connection#uo-online) — Vérifie si la session en cours est dans le monde du jeu et si sa connexion au jeu est ouverte. À utiliser avant une action de personnage ou en attendant l'entrée.
- [UO.OpenContainer](FR-UO-Topic-containers#uo-opencontainer) — Demandes d'ouverture d'un conteneur.
- [UO.OpenDoor](FR-UO-Topic-movement-Part-2#uo-opendoor) — Demande que la porte soit ouverte pour le personnage.
- [UO.OpenIDE](FR-UO-Topic-client-ui#uo-openide) — Bridge.OpenIDE prépare le chemin demandé, puis Invoke appelle BadNewbieScriptEditorGump.Open(_world,requested). Le script du fichier n'est pas exécuté par la commande OpenIDE.

<a name="uo-letter-p"></a>

## P

- [UO.Paralyzed](FR-UO-Topic-character-Part-4#uo-paralyzed) — Vérifie l'indicateur de paralysie du personnage connu du client.
- [UO.PartyAcceptInvite](FR-UO-Topic-party#uo-partyacceptinvite) — Accepte l'invitation enregistrée au groupe.
- [UO.PartyCanLootMe](FR-UO-Topic-party#uo-partycanlootme) — Change si les membres du groupe sont autorisés à retirer des objets d'un cadavre.
- [UO.PartyDeclineInvite](FR-UO-Topic-party#uo-partydeclineinvite) — Refuse une invitation de groupe enregistrée.
- [UO.PartyLeave](FR-UO-Topic-party#uo-partyleave) — Demande au personnage actuel de quitter le groupe.
- [UO.PartyMembersList](FR-UO-Topic-party#uo-partymemberslist) — Bridge filtre les entrées Party.Members non vides et les stocke serial dans l'ordre de la liste.
- [UO.PartyPrivateMessageTo](FR-UO-Topic-party#uo-partyprivatemessageto) — Envoie un message privé à un membre du groupe.
- [UO.PartySay](FR-UO-Topic-party#uo-partysay) — Envoie un message à l'ensemble du groupe.
- [UO.PauseResumeScript](FR-UO-Topic-scripts-runtime#uo-pauseresumescript) — Active/désactive la pause manuelle d'une exécution active. Utilisez-le pour arrêter temporairement l'exploitation minière ou une autre procédure sans perdre sa progression actuelle.
- [UO.PauseScriptsOnDisconnect](FR-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) — Lire sans argument ; modifier avec un argument — pause après une perte de connexion.
- [UO.PetsCurrent](FR-UO-Topic-mobiles#uo-petscurrent) — Aide à décider à l'avance si le personnage dispose de suffisamment d'espace pour la prochaine créature apprivoisée ou invoquée.
- [UO.PetsMax](FR-UO-Topic-mobiles#uo-petsmax) — Aide à décider à l'avance si le personnage dispose de suffisamment d'espace pour la prochaine créature apprivoisée ou invoquée.
- [UO.PhysicalResist](FR-UO-Topic-character-Part-4#uo-physicalresist) — Lit le champ de résistance du personnage actuel : armure physique/résistance.
- [UO.Picking](FR-UO-Topic-items-Part-2#uo-picking) — Vérifie si le curseur du client est occupé par un élément ramassé.
- [UO.PlayWav](FR-UO-Topic-sound-visual-environment#uo-playwav) — Lit un fichier audio local.
- [UO.Poison](FR-UO-Topic-character-Part-4#uo-poison) — Utilise la compétence Empoisonnement, si nécessaire, sur une cible donnée.
- [UO.Poisoned](FR-UO-Topic-character-Part-4#uo-poisoned) — Vérifie l'empoisonnement du personnage.
- [UO.PoisonResist](FR-UO-Topic-character-Part-4#uo-poisonresist) — Lit le champ de résistance du personnage actuel : poison.
- [UO.PredictedDirection](FR-UO-Topic-movement-Part-2#uo-predicteddirection) — Lit le côté de la direction prédite après les pas déjà mis en file d'attente du personnage.
- [UO.PredictedX](FR-UO-Topic-movement-Part-2#uo-predictedx) — Lit la coordonnée X prédite après les pas déjà mis en file d'attente du personnage.
- [UO.PredictedY](FR-UO-Topic-movement-Part-2#uo-predictedy) — Lit la coordonnée Y prédite après les pas déjà mis en file d'attente du personnage.
- [UO.PredictedZ](FR-UO-Topic-movement-Part-2#uo-predictedz) — Lit la hauteur Z prévue après les pas déjà mis en file d'attente du personnage.
- [UO.Press](FR-UO-Topic-mouse-keyboard#uo-press) — Synthétise une ou plusieurs pressions de touches virtuelles.
- [UO.Print](FR-UO-Topic-client-ui#uo-print) — Affiche un message local sur la progression du script ou la condition d'arrêt. Vous le voyez, pas les autres joueurs.
- [UO.PrivateGetTile](FR-UO-Topic-world-geometry-Part-2#uo-privategettile) — Recherche le premier graphic dans la plage donnée dans la cellule locale.
- [UO.ProfileName](FR-UO-Topic-profiles-configuration#uo-profilename) — Lit le nom du profil actuel.
- [UO.ProfileShardName](FR-UO-Topic-profiles-configuration#uo-profileshardname) — Lit le nom du fragment.
- [UO.ProxyIP](FR-UO-Topic-proxy#uo-proxyip) — Lit l'adresse proxy du profil actuel pour vérifier l'itinéraire sélectionné avant de se connecter.
- [UO.ProxyPort](FR-UO-Topic-proxy#uo-proxyport) — Lit le port proxy du profil actuel pour vérifier la paire adresse/port.

<a name="uo-letter-q"></a>

## Q

- [UO.QuestRequest](FR-UO-Topic-quests-virtues#uo-questrequest) — Demande le menu des tâches du serveur.

<a name="uo-letter-r"></a>

## R

- [UO.Race](FR-UO-Topic-character-Part-4#uo-race) — Lit la race du personnage à partir du modèle client.
- [UO.Random](FR-UO-Topic-files-json-data#uo-random) — Renvoie un entier aléatoire. La nouvelle forme UO.Random(min, max) sélectionne le nombre FROM min TO max inclus.
- [UO.RClick](FR-UO-Topic-mouse-keyboard#uo-rclick) — Synthétise un simple clic de souris : bouton droit.
- [UO.RDblClick](FR-UO-Topic-mouse-keyboard#uo-rdblclick) — Synthétise un double clic de souris : bouton droit.
- [UO.ReadStaticsXY](FR-UO-Topic-world-geometry-Part-2#uo-readstaticsxy) — Lit les enregistrements statiques plats de la carte actuelle dans la cellule.
- [UO.ReceiveObjectName](FR-UO-Topic-items-Part-2#uo-receiveobjectname) — Demande le nom d'un objet avec une requête en un seul clic.
- [UO.RemoveEarrings](FR-UO-Topic-character-Part-4#uo-removeearrings) — Demande la suppression d’un élément de la couche Ear.
- [UO.RemoveFigure](FR-UO-Topic-client-ui#uo-removefigure) — Supprime une figure de carte locale par son ID.
- [UO.RemoveFromParty](FR-UO-Topic-party#uo-removefromparty) — Demande la suppression d'un membre du groupe par serial.
- [UO.RemoveHat](FR-UO-Topic-character-Part-4#uo-removehat) — Demande la suppression d’un élément de la couche Hat.
- [UO.RemoveNeckless](FR-UO-Topic-character-Part-4#uo-removeneckless) — Demande qu’un élément soit supprimé du calque Neck.
- [UO.RemoveRing](FR-UO-Topic-character-Part-4#uo-removering) — Demande la suppression d’un élément de la couche Ring.
- [UO.RemoveUserStatic](FR-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) — Supprime l'enregistrement statique de l'utilisateur à ID.
- [UO.Rename](FR-UO-Topic-mobiles#uo-rename) — Demande un changement de nom de personnage/animal.
- [UO.RenameMobile](FR-UO-Topic-mobiles#uo-renamemobile) — Demande un changement de nom de personnage/animal.
- [UO.ReqProfile](FR-UO-Topic-profiles-configuration#uo-reqprofile) — Imprime le texte du profil connu du personnage.
- [UO.RequestContextMenu](FR-UO-Topic-menus-context-menus#uo-requestcontextmenu) — Demande le menu contextuel de l'objet.
- [UO.RequestStats](FR-UO-Topic-character-Part-4#uo-requeststats) — Demande le statut du personnage par serial.
- [UO.ReqVirtuesGump](FR-UO-Topic-quests-virtues#uo-reqvirtuesgump) — Demande la fenêtre des vertus d'un personnage.
- [UO.Resend](FR-UO-Topic-client-connection#uo-resend) — Envoie une demande pour resynchroniser le monde.
- [UO.ResetProfile](FR-UO-Topic-profiles-configuration#uo-resetprofile) — Réinitialise le profil actif aux valeurs par défaut.
- [UO.ResistCold](FR-UO-Topic-character-Part-4#uo-resistcold) — Lit le champ de résistance du personnage actuel : froid.
- [UO.ResistEnergy](FR-UO-Topic-character-Part-4#uo-resistenergy) — Lit le champ de résistance du personnage actuel : énergie.
- [UO.ResistFire](FR-UO-Topic-character-Part-4#uo-resistfire) — Lit le champ de résistance du personnage actuel : le feu.
- [UO.ResistPhysical](FR-UO-Topic-character-Part-4#uo-resistphysical) — Lit le champ de résistance du personnage actuel : armure physique/résistance.
- [UO.ResistPoison](FR-UO-Topic-character-Part-4#uo-resistpoison) — Lit le champ de résistance du personnage actuel : poison.

<a name="uo-letter-s"></a>

## S

- [UO.Salute](FR-UO-Topic-speech-chat#uo-salute) — Demande une animation de salutation.
- [UO.SaveConfig](FR-UO-Topic-profiles-configuration#uo-saveconfig) — Enregistre le profil ClassicUO actuel.
- [UO.SaveHotkeys](FR-UO-Topic-profiles-configuration#uo-savehotkeys) — Enregistre les macros et les raccourcis clavier.
- [UO.Say](FR-UO-Topic-speech-chat#uo-say) — Envoie le discours normal du personnage au serveur : par exemple, une adresse à un banquier ou une commande à un animal de compagnie.
- [UO.SayU](FR-UO-Topic-speech-chat#uo-sayu) — Envoie le discours normal du personnage au serveur : par exemple, une adresse à un banquier ou une commande à un animal de compagnie.
- [UO.ScanInt](FR-UO-Topic-conversion-compatibility#uo-scanint) — Recherche le premier nombre double/hex signé dans la chaîne, en commençant à la position.
- [UO.SelectGump](FR-UO-Topic-gumps#uo-selectgump) — Sélectionne un serveur Gump existant pour les appels ultérieurs.
- [UO.SelectIgnoreList](FR-UO-Topic-search-Part-2#uo-selectignorelist) — Active/désactive le filtre de recherche nommé actif.
- [UO.Self](FR-UO-Topic-character-Part-4#uo-self) — Renvoie ID du caractère actuel.
- [UO.Sell](FR-UO-Topic-shops-vendors#uo-sell) — Crée, remplace ou supprime une règle dans la liste default de cette exécution.
- [UO.SendGumpSelect](FR-UO-Topic-gumps#uo-sendgumpselect) — Envoie le ButtonID pour le serveur sélectionné.
- [UO.SendShopReply](FR-UO-Topic-shops-vendors#uo-sendshopreply) — Envoie la sélection de produits à la dernière offre active du vendeur NPC. Le sens de la transaction est déterminé par l'offre : acheter à NPC ou lui vendre.
- [UO.ServerPrint](FR-UO-Topic-client-ui#uo-serverprint) — Affiche un message local sur la progression du script ou la condition d'arrêt. Vous le voyez, pas les autres joueurs.
- [UO.Set](FR-UO-Topic-profiles-configuration#uo-set) — Modifie l'un des trois paramètres hérités.
- [UO.SetARExtParams](FR-UO-Topic-character-Part-4#uo-setarextparams) — Spécifie un serveur dans la liste des fragments et un caractère pour une connexion ultérieure. Utile lorsque le script doit être reconnecté par un certain personnage du même compte.
- [UO.SetArm](FR-UO-Topic-character-Part-4#uo-setarm) — Mémorise l'arme et le bouclier actuels dans un ensemble nommé.
- [UO.SetARStatus](FR-UO-Topic-character-Part-4#uo-setarstatus) — Active ou désactive la reconnexion automatique.
- [UO.SetAutoBuyDelay](FR-UO-Topic-shops-vendors#uo-setautobuydelay) — délai des achats automatiques.
- [UO.SetAutoSellDelay](FR-UO-Topic-shops-vendors#uo-setautoselldelay) — délai des ventes automatiques.
- [UO.SetBadLocation](FR-UO-Topic-search-Part-2#uo-setbadlocation) — Ajoute X/Y à la liste des cellules interdites pour les itinéraires suivants MoveXY, MoveXYZ et requêtes GetPathArray/GetPathArray3D.
- [UO.SetBadObject](FR-UO-Topic-search-Part-2#uo-setbadobject) — Exclut des itinéraires et interroge les chemins des cellules autour des objets du monde chargés sélectionnés par graphic et hue.
- [UO.SetCatchBag](FR-UO-Topic-containers#uo-setcatchbag) — Sélectionne le conteneur de destination des objets déplacés par `Grab`.
- [UO.SetClassMask](FR-UO-Topic-combat#uo-setclassmask) — Crée ou remplace une classe d'équipement personnalisée pour classMask dans UO.AttackNearest. Vous choisissez un nom et des choses graphic/type ; les titres de poste intégrés ne sont pas requis.
- [UO.SetContextMenuHook](FR-UO-Topic-menus-context-menus#uo-setcontextmenuhook) — Enregistre une sélection unique d’un élément de menu contextuel.
- [UO.SetDefault](FR-UO-Topic-profiles-configuration#uo-setdefault) — Enregistre l'alias nommé serial dans l'état d'exécution.
- [UO.SetDress](FR-UO-Topic-character-Part-4#uo-setdress) — Se souvient des vêtements et armures actuellement portés pour une restauration ultérieure.
- [UO.SetDressSpeed](FR-UO-Topic-character-Part-4#uo-setdressspeed) — Définit une pause entre les demandes de changement de vêtements.
- [UO.SetEasyUO](FR-UO-Topic-profiles-configuration#uo-seteasyuo) — Écrit une valeur de chaîne dans le registre Windows EasyUO.
- [UO.SetEvent](FR-UO-Topic-scripts-runtime#uo-setevent) — Active ou désactive la surveillance des changements dans l'état du personnage et vous permet de sélectionner une réaction unique ou répétitive.
- [UO.SetEventProc](FR-UO-Topic-scripts-runtime#uo-seteventproc) — Désigne une procédure que le client exécutera lorsqu'un état observé change : par exemple, lorsque la santé est perdue, que le mana change ou qu'un nouveau mobile apparaît.
- [UO.SetGlobal](FR-UO-Topic-profiles-configuration#uo-setglobal) — Enregistre une valeur textuelle par clé pour les scripts et profils.
- [UO.SetGlobalShared](FR-API-UO-SetGlobalShared) — Enregistre une valeur textuelle par clé pour les scripts et profils.
- [UO.SetGump](FR-UO-Topic-gumps#uo-setgump) — Modifie le champ d'un serveur Gump existant.
- [UO.SetJournalLine](FR-UO-Topic-journal#uo-setjournalline) — Modifie le texte d'une ligne ; un formulaire distinct à un argument spécifie la limite inférieure de la recherche.
- [UO.SetMulPath](FR-UO-Topic-profiles-configuration#uo-setmulpath) — Enregistre la chaîne de chemin mulPath au moment de l'exécution.
- [UO.SetPauseScriptOnDisconnectStatus](FR-UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus) — Modifie la règle de pause à la déconnexion du propriétaire de l'exécution C# courante.
- [UO.SetRec](FR-UO-Topic-record-playback#uo-setrec) — Prépare l'enregistrement de la prochaine commande héritée UO.
- [UO.SetReceivingContainer](FR-UO-Topic-containers#uo-setreceivingcontainer) — Définit le conteneur de réception pour le futur Grab.
- [UO.SetRunMountTimer](FR-UO-Topic-movement-Part-2#uo-setrunmounttimer) — Définit l'intervalle de pas pour courir à cheval.
- [UO.SetRunUnmountTimer](FR-UO-Topic-movement-Part-2#uo-setrununmounttimer) — Définit l'intervalle de foulée de marche.
- [UO.SetScriptName](FR-UO-Topic-scripts-runtime#uo-setscriptname) — Modifie le nom d'affichage d'une exécution active. Aide à faire la distinction entre les tâches en cours d'exécution dans la liste et via GetScriptName.
- [UO.SetSeason](FR-UO-Topic-sound-visual-environment#uo-setseason) — Modifie localement la saison affichée.
- [UO.SetShowZ](FR-UO-Topic-client-ui#uo-setshowz) — Modifie le runtime du drapeau local showZ.
- [UO.SetSilentMode](FR-UO-Topic-client-ui#uo-setsilentmode) — Modifie le runtime du drapeau local SilentMode.
- [UO.SetSkillLockState](FR-UO-Topic-skills#uo-setskilllockstate) — Demande un changement en mode compétence.
- [UO.SetStatLockState](FR-UO-Topic-character-Part-4#uo-setstatlockstate) — Demande un changement de mode caractéristique.
- [UO.SetStatState](FR-UO-Topic-character-Part-4#uo-setstatstate) — Demande un changement de mode caractéristique.
- [UO.SetWalkMountTimer](FR-UO-Topic-movement-Part-2#uo-setwalkmounttimer) — Définit l'intervalle de pas pour la marche à cheval.
- [UO.SetWalkUnmountTimer](FR-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) — Définit l'intervalle de pas de marche. Utilisez-le pour ralentir intentionnellement ou revenir à la vitesse standard.
- [UO.SetWarMode](FR-UO-Topic-combat#uo-setwarmode) — Demande le mode combat ou pacifique du personnage.
- [UO.Sex](FR-UO-Topic-character-Part-4#uo-sex) — Lit le code de sexe et de race à partir du modèle client.
- [UO.ShardName](FR-UO-Topic-client-connection#uo-shardname) — Lit le nom du fragment.
- [UO.ShardPath](FR-UO-Topic-client-connection#uo-shardpath) — Lit le chemin du profil actuel.
- [UO.Shop](FR-UO-Topic-shops-vendors#uo-shop) — Imprime une liste locale des lignes commerciales.
- [UO.ShowJournal](FR-UO-Topic-client-ui#uo-showjournal) — Ouvre une fenêtre de journal du client local.
- [UO.ShutdownWindows](FR-UO-Topic-conversion-compatibility#uo-shutdownwindows) — Rejette toujours une tentative d’arrêt de Windows à partir d’un script.
- [UO.SingleProcedureExecution](FR-UO-Topic-gameplay-settings#uo-singleprocedureexecution) — Lire sans argument ; modifier avec un argument — admission d’une seule procédure.
- [UO.SingleProcedurePerFile](FR-UO-Topic-gameplay-settings#uo-singleprocedureperfile) — Lire sans argument ; modifier avec un argument — exécution séquentielle des procédures d’un fichier.
- [UO.SkillLockState](FR-UO-Topic-skills#uo-skilllockstate) — Demande un changement en mode compétence.
- [UO.SkillVal](FR-UO-Topic-skills#uo-skillval) — Lit la valeur héritée d'une compétence ou son mode/croissance.
- [UO.Snap](FR-UO-Topic-client-ui#uo-snap) — Enregistre un instantané de la fenêtre graphique du client.
- [UO.Snoop](FR-UO-Topic-skills#uo-snoop) — Utilise un conteneur/objet, demandant généralement qu'il soit ouvert.
- [UO.Sound](FR-UO-Topic-sound-visual-environment#uo-sound) — Lit le son sur ID à partir des ressources client.
- [UO.Specmove](FR-UO-Topic-combat#uo-specmove) — Envoie une requête en une étape directement au pont.
- [UO.Stam](FR-UO-Topic-character-Part-4#uo-stam) — Lit l'endurance actuelle du modèle local.
- [UO.Stamina](FR-UO-Topic-character-Part-4#uo-stamina) — Lit l'endurance actuelle du modèle local.
- [UO.StartScript](FR-UO-Topic-scripts-runtime#uo-startscript) — Lance un script C# depuis son chemin et renvoie le nombre d’exécutions actives ou un code d’erreur.
- [UO.StealthCnt](FR-UO-Topic-skills#uo-stealthcnt) — Lit le compteur de décalage de furtivité local du personnage.
- [UO.Step](FR-UO-Topic-movement-Part-2#uo-step) — Demande une seule étape/rotation et, si une étape a été envoyée, attend la confirmation du serveur.
- [UO.StepQ](FR-UO-Topic-movement-Part-2#uo-stepq) — Demande une étape dans la file d'attente ; le formulaire complémentaire peut attendre que la file d'attente se libère et soit confirmée.
- [UO.StopAllScripts](FR-UO-Topic-scripts-runtime#uo-stopallscripts) — Fonctionne uniquement avec les exécutions de la session en cours.
- [UO.StopBoat](FR-UO-Topic-boats#uo-stopboat) — Demande au bateau de s'arrêter.
- [UO.StopScript](FR-UO-Topic-scripts-runtime#uo-stopscript) — Demande l’annulation d’un lancement actif, y compris celui en pause. À utiliser lorsque cette exécution doit être terminée plutôt que de continuer plus tard.
- [UO.Str](FR-UO-Topic-character-Part-4#uo-str) — Lit la force actuelle (Strength) du personnage.
- [UO.Strength](FR-UO-Topic-character-Part-4#uo-strength) — Lit la puissance actuelle (Strength, Str) du personnage.
- [UO.SubExists](FR-UO-Topic-scripts-runtime#uo-subexists) — Vérifie si le délégué C# avec le nom spécifié est enregistré avec l'exécution en cours.

<a name="uo-letter-t"></a>

## T

- [UO.Target](FR-UO-Topic-targeting#uo-target) — Annule/définit la cible attendue ou envoie un paquet cible explicite.
- [UO.TargetByResource](FR-UO-Topic-targeting#uo-targetbyresource) — Recherche un élément à graphic, prépare une cible donnée et utilise l'élément trouvé.
- [UO.TargetID](FR-UO-Topic-targeting#uo-targetid) — Lit l'ID du curseur cible actuel.
- [UO.Targeting](FR-UO-Topic-targeting#uo-targeting) — Vérifie un curseur de sélection de cible actif dans le client.
- [UO.TargetPresent](FR-UO-Topic-targeting#uo-targetpresent) — Vérifie un curseur de sélection de cible actif dans le client.
- [UO.TargetToObject](FR-UO-Topic-targeting#uo-targettoobject) — Répond immédiatement à un objet serial cible de serveur déjà actif.
- [UO.TargetToTile](FR-UO-Topic-targeting#uo-targettotile) — Répond immédiatement à une cible de serveur déjà active avec les coordonnées des tuiles.
- [UO.TargetToXYZ](FR-UO-Topic-targeting#uo-targettoxyz) — Répond immédiatement à une cible de serveur déjà active avec les coordonnées des tuiles.
- [UO.Terminate](FR-UO-Topic-scripts-runtime#uo-terminate) — Demande l’arrêt d’une exécution nommée, de la dernière ou de toutes les exécutions.
- [UO.TerminateAll](FR-UO-Topic-scripts-runtime#uo-terminateall) — Demande l’arrêt de toutes les exécutions de la session.
- [UO.TextClear](FR-UO-Topic-client-ui#uo-textclear) — Efface le tampon de la fenêtre de texte locale.
- [UO.TextClose](FR-UO-Topic-client-ui#uo-textclose) — Ferme la fenêtre de texte locale, en enregistrant le tampon.
- [UO.TextOpen](FR-UO-Topic-client-ui#uo-textopen) — Ouvre une fenêtre de texte locale.
- [UO.TextPrint](FR-UO-Topic-client-ui#uo-textprint) — Ajoute une ligne à une fenêtre de texte locale et l'ouvre.
- [UO.TicksAnim](FR-UO-Topic-sound-visual-environment#uo-ticksanim) — Lit la marque enregistrée TicksAnim.
- [UO.TicksDead](FR-UO-Topic-character-Part-4#uo-ticksdead) — Lit ou marque un décès constaté pour la première fois.
- [UO.TicksSkill](FR-UO-Topic-skills#uo-ticksskill) — Lit la marque enregistrée TicksSkill.
- [UO.TicksSpell](FR-UO-Topic-magic#uo-ticksspell) — Lit la marque enregistrée TicksSpell.
- [UO.TicksTarget](FR-UO-Topic-targeting#uo-tickstarget) — Lit le dernier horodatage de provisionnement de la cible via WaitTargetObject/WaitTargetTile et leurs shells appelants.
- [UO.TicksUse](FR-UO-Topic-items-Part-2#uo-ticksuse) — Lit la marque enregistrée TicksUse.
- [UO.Time](FR-UO-Topic-scripts-runtime#uo-time) — Lit l'heure locale de l'ordinateur en utilisant le numéro HHMMSS. Pratique pour sélectionner la durée de fonctionnement autorisée, pas pour mesurer la durée.
- [UO.Timer](FR-UO-Topic-scripts-runtime#uo-timer) — Lit la durée d'exécution de l'exécution actuelle en dixièmes de seconde. Convient à vos propres retards et marques d'action.
- [UO.ToggleFly](FR-UO-Topic-character-Part-4#uo-togglefly) — Demande de changer le vol de votre propre Gargouille : du sol au vol, du vol au sol.
- [UO.Track](FR-UO-Topic-skills#uo-track) — Crée ou supprime une flèche locale vers les coordonnées. Aide à marquer le lieu de retour. Ne déclenche pas la compétence Pistage, ne recherche pas de créatures et ne déplace pas le personnage.
- [UO.TradeCheck](FR-UO-Topic-trade#uo-tradecheck) — Lit les indicateurs de consentement ; le formulaire à trois paramètres modifie également sa propre case à cocher.
- [UO.TradeContainer](FR-UO-Topic-trade#uo-tradecontainer) — Renvoie serial de son conteneur d'échange sous forme de chaîne hexadécimale.
- [UO.TradeCount](FR-UO-Topic-trade#uo-tradecount) — Renvoie le nombre de fenêtres d'échange ouvertes.
- [UO.TradeName](FR-UO-Topic-trade#uo-tradename) — Renvoie le nom du partenaire de la fenêtre d'échange par index à partir de zéro.
- [UO.TradeOpponent](FR-UO-Topic-trade#uo-tradeopponent) — Renvoie serial du conteneur partenaire sous forme de chaîne hexadécimale ; ce n'est pas un caractère ID.

<a name="uo-letter-u"></a>

## U

- [UO.Undress](FR-UO-Topic-character-Part-5#uo-undress) — Supprime les vêtements et les armures des calques 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Les mains, les cheveux, la barbe, le sac à dos, la monture et la banque ne sont pas concernés.
- [UO.Unequip](FR-UO-Topic-character-Part-5#uo-unequip) — Supprime son objet du calque spécifié dans son propre sac à dos.
- [UO.UnequipItems](FR-UO-Topic-character-Part-5#uo-unequipitems) — Prend les objets personnels répertoriés dans le sac à dos. ID de l'élément de quelqu'un d'autre ne supprime pas votre élément du même calque.
- [UO.UnsetArm](FR-UO-Topic-character-Part-5#uo-unsetarm) — Supprime une entrée pour un ensemble d'armes nommé sans désarmer le personnage.
- [UO.UnsetCatchBag](FR-UO-Topic-containers#uo-unsetcatchbag) — Efface le conteneur de réception pour Grab.
- [UO.UnsetDress](FR-UO-Topic-character-Part-5#uo-unsetdress) — Supprime une entrée pour un ensemble de vêtements nommé sans supprimer les éléments.
- [UO.UnsetReceivingContainer](FR-UO-Topic-containers#uo-unsetreceivingcontainer) — Efface le conteneur de réception enregistré.
- [UO.UOAMessage](FR-UO-Topic-speech-chat#uo-uoamessage) — Imprime un message local à ClassicUO avec hue défini sur UO.FontColor. Convient aux notifications de script concernant l'inventaire, l'état de l'itinéraire ou l'achèvement d'une étape.
- [UO.UOSay](FR-UO-Topic-speech-chat#uo-uosay) — Envoie le discours normal du personnage au serveur : par exemple, une adresse à un banquier ou une commande à un animal de compagnie.
- [UO.UOSayColor](FR-UO-Topic-speech-chat#uo-uosaycolor) — Envoie le discours normal du personnage au serveur : par exemple, une adresse à un banquier ou une commande à un animal de compagnie.
- [UO.UpdateFigure](FR-UO-Topic-client-ui#uo-updatefigure) — Remplace la description d'une figure de carte locale existante.
- [UO.UpdateObject](FR-UO-Topic-items-Part-2#uo-updateobject) — Demande une mise à jour d'un objet déjà chargé.
- [UO.UseAbility](FR-UO-Topic-combat#uo-useability) — Demande la capacité disponible pour l’arme actuelle.
- [UO.UseFromGround](FR-UO-Topic-items-Part-2#uo-usefromground) — Recherche un objet du graphic donné sur le terrain/dans le monde et appelle immédiatement son application.
- [UO.UseItemOnMobile](FR-UO-Topic-items-Part-2#uo-useitemonmobile) — Prépare la cible du personnage et utilise l'objet.
- [UO.UseObject](FR-UO-Topic-items-Part-2#uo-useobject) — Demande l'utilisation d'un objet par serial. Le pont appelle GameActions.DoubleClick ; L'article n'est pas recherché pour type.
- [UO.UseOtherPaperdollScroll](FR-UO-Topic-character-Part-5#uo-useotherpaperdollscroll) — Utilise le serial spécifié via bridge.UseObject, ouvrant généralement la poupée de papier du personnage.
- [UO.UsePrimaryAbility](FR-UO-Topic-combat#uo-useprimaryability) — Invoque la capacité principale de l'arme.
- [UO.UseProxy](FR-UO-Topic-proxy#uo-useproxy) — Vérifie si cette session est configurée pour se connecter via un proxy.
- [UO.UseRec](FR-UO-Topic-record-playback#uo-userec) — Répète la commande héritée enregistrée UO.
- [UO.UserObject](FR-UO-Topic-items-Part-2#uo-userobject) — Active serialOrName à GetObject et appelle UseObject. Le nom de la chaîne est un alias d'objet, pas le nom graphic/type.
- [UO.UserStaticExists](FR-UO-Topic-world-geometry-Part-2#uo-userstaticexists) — Vérifie la présence de ID dans les enregistrements statiques utilisateur.
- [UO.UseSecondaryAbility](FR-UO-Topic-combat#uo-usesecondaryability) — Invoque une capacité d'arme supplémentaire.
- [UO.UseSelfPaperdollScroll](FR-UO-Topic-character-Part-5#uo-useselfpaperdollscroll) — Utilise le personnage actuel, ouvrant généralement une paperdoll.
- [UO.UseSkill](FR-UO-Topic-skills#uo-useskill) — Demande au serveur d'utiliser la compétence par son nom.
- [UO.UseType](FR-UO-Topic-items-Part-2#uo-usetype) — Trouve un élément du graphic/type souhaité et l'applique.
- [UO.UseVirtue](FR-UO-Topic-quests-virtues#uo-usevirtue) — Demande l’application de la vertu.
- [UO.UseWorldObject](FR-UO-Topic-items-Part-2#uo-useworldobject) — Active serialOrName à GetObject et appelle UseObject. Le nom de la chaîne est un alias d'objet, pas le nom graphic/type.

<a name="uo-letter-v"></a>

## V

- [UO.VendorMenu](FR-UO-Topic-shops-vendors#uo-vendormenu) — Utilise un vendeur ou enregistre un crochet de menu permanent.
- [UO.Version](FR-UO-Topic-diagnostics-introspection#uo-version) — Imprime le nom et la version d'exécution du produit.
- [UO.ViewRange](FR-UO-Topic-gameplay-settings#uo-viewrange) — Lire sans argument ; modifier avec un argument — portée de visibilité demandée.

<a name="uo-letter-w"></a>

## W

- [UO.Wait](FR-UO-Topic-scripts-runtime#uo-wait) — Met en pause le script en cours pendant le nombre de millisecondes spécifié. Utile entre les vérifications d'état répétées pour empêcher le script de s'exécuter en boucle continue.
- [UO.WaitForClientTargetResponse](FR-UO-Topic-targeting#uo-waitforclienttargetresponse) — Attend la fin de la sélection locale ClientRequestObjectTarget/ClientRequestTileTarget.
- [UO.WaitForTarget](FR-UO-Topic-targeting#uo-waitfortarget) — Attend que le curseur cible actif apparaisse dans le délai imparti.
- [UO.WaitGump](FR-UO-Topic-gumps#uo-waitgump) — Enregistre une séquence de réponses uniques aux boutons. Le script continue de s'exécuter immédiatement ; l'absence de fenêtre n'entraîne pas de délai de 30-seconde.
- [UO.WaitGumpCheck](FR-UO-Topic-gumps#uo-waitgumpcheck) — Modifie jusqu'à trois champs de case à cocher du Gump actuel.
- [UO.WaitGumpEntry](FR-UO-Topic-gumps#uo-waitgumpentry) — Modifie jusqu'à trois champs de saisie de texte du Gump actuel.
- [UO.Waiting](FR-UO-Topic-scripts-runtime#uo-waiting) — Vérifie si les réponses préparées restent dans la file d'attente cible.
- [UO.WaitingForJournalText](FR-UO-Topic-journal-Part-2#uo-waitingforjournaltext) — Attend du texte avec des modes de comparaison supplémentaires et un lancement optionnel de compétences/objets.
- [UO.WaitingForMenu](FR-UO-Topic-menus-context-menus#uo-waitingformenu) — Le nombre requis d'apparitions du menu du serveur est limité.
- [UO.WaitingMenu](FR-UO-Topic-menus-context-menus#uo-waitingmenu) — Lit _world.ServerMenus.Snapshot().Length != 0.
- [UO.WaitJournalLine](FR-UO-Topic-journal-Part-2#uo-waitjournalline) — Attend un message approprié dans le journal local.
- [UO.WaitJournalLineSystem](FR-UO-Topic-journal-Part-2#uo-waitjournallinesystem) — Attend un message approprié avec le nom de l'auteur du système.
- [UO.WaitMenu](FR-UO-Topic-menus-context-menus#uo-waitmenu) — Chaque paire titre/élément ajoute une règle à usage unique ; les formes à 2/4/6 arguments créent respectivement 1/2/3 règles.
- [UO.WaitTarget](FR-UO-Topic-targeting#uo-waittarget) — Place serial dans la file d'attente de la prochaine demande de cible, ou sélectionne une cible à l'aide de filtres.
- [UO.WaitTargetGround](FR-UO-Topic-targeting#uo-waittargetground) — Recherche un élément à graphic/hue et le place dans la file d'attente de la cible suivante.
- [UO.WaitTargetLast](FR-UO-Topic-targeting#uo-waittargetlast) — Prépare une réponse à la prochaine cible du serveur via l'alias lasttarget.
- [UO.WaitTargetObject](FR-UO-Topic-targeting#uo-waittargetobject) — Prépare une ou deux réponses serial consécutives aux vues du serveur.
- [UO.WaitTargetObjectType](FR-UO-Topic-targeting#uo-waittargetobjecttype) — Prépare deux cibles séquentielles : un objet donné et un objet trouvé au sol.
- [UO.WaitTargetSelf](FR-UO-Topic-targeting#uo-waittargetself) — Prépare une réponse à la prochaine cible du serveur via l'alias self.
- [UO.WaitTargetTile](FR-UO-Topic-targeting#uo-waittargettile) — Prépare une cible de coordonnées avec des graphiques de tuiles facultatifs.
- [UO.WaitTargetType](FR-UO-Topic-targeting#uo-waittargettype) — Recherche un élément à graphic/hue et le place dans la file d'attente de la cible suivante.
- [UO.WaitTargetXYZ](FR-UO-Topic-targeting#uo-waittargetxyz) — Prépare une cible de coordonnées avec graphic=0 pour la prochaine vue du serveur.
- [UO.WaitTextEntry](FR-UO-Topic-menus-context-menus#uo-waittextentry) — Essaie d'écrire du texte dans la saisie de texte du Gump actuel.
- [UO.WarMode](FR-UO-Topic-combat#uo-warmode) — Lit ou interroge le mode de combat du personnage.
- [UO.WarTargetID](FR-UO-Topic-combat#uo-wartargetid) — Lit serial de la dernière cible d'attaque.
- [UO.WearItem](FR-UO-Topic-character-Part-5#uo-wearitem) — Équipe l'élément sélectionné sur la couche numérique de votre personnage.
- [UO.Weight](FR-UO-Topic-character-Part-5#uo-weight) — Lit le compteur de statut de votre personnage : poids actuel en pierres.
- [UO.WorldNum](FR-UO-Topic-world-geometry-Part-2#uo-worldnum) — Lit le numéro de carte actuel à partir du modèle client.

<a name="uo-letter-x"></a>

## X

- [UO.X](FR-UO-Topic-world-geometry-Part-2#uo-x) — Lit la coordonnée X à partir du modèle client.

<a name="uo-letter-y"></a>

## Y

- [UO.Y](FR-UO-Topic-world-geometry-Part-2#uo-y) — Lit la coordonnée Y à partir du modèle client.

<a name="uo-letter-z"></a>

## Z

- [UO.Z](FR-UO-Topic-world-geometry-Part-2#uo-z) — Lit la hauteur Z à partir du modèle client.

<!-- GAMEPLAY-API -->

## État d’exécution et paramètres de jeu

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)
