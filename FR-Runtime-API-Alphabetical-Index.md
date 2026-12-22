[Українська](Runtime-API-Alphabetical-Index) · [Русский](RU-Runtime-API-Alphabetical-Index) · [English](EN-Runtime-API-Alphabetical-Index) · [Deutsch](DE-Runtime-API-Alphabetical-Index) · [Français](FR-Runtime-API-Alphabetical-Index) · [Italiano](IT-Runtime-API-Alphabetical-Index) · [Español](ES-Runtime-API-Alphabetical-Index) · [繁體中文](ZH-TW-Runtime-API-Alphabetical-Index) · [日本語](JA-Runtime-API-Alphabetical-Index) · [한국어](KO-Runtime-API-Alphabetical-Index)

# Jeu API UO : index alphabétique

[Événements du client de jeu](FR-CSharp-Events#uo-client-events)



[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Tous les noms C# enregistrés sont présentés sur des cartes séparées. La casse du nom dans C# est significative ; la signature et les valeurs acceptables sont indiquées sur la carte.

[Quand utiliser les commandes UO](FR-API-When-to-Use)

<!-- UO-ALPHABET-NAV -->
<!-- UO-PURPOSE-SUMMARIES -->

[A](FR-Runtime-API-Alphabetical-Index#uo-letter-a) · [B](FR-Runtime-API-Alphabetical-Index#uo-letter-b) · [C](FR-Runtime-API-Alphabetical-Index#uo-letter-c) · [D](FR-Runtime-API-Alphabetical-Index#uo-letter-d) · [E](FR-Runtime-API-Alphabetical-Index#uo-letter-e) · [F](FR-Runtime-API-Alphabetical-Index#uo-letter-f) · [G](FR-Runtime-API-Alphabetical-Index#uo-letter-g) · [H](FR-Runtime-API-Alphabetical-Index#uo-letter-h) · [I](FR-Runtime-API-Alphabetical-Index#uo-letter-i) · [J](FR-Runtime-API-Alphabetical-Index#uo-letter-j) · [K](FR-Runtime-API-Alphabetical-Index#uo-letter-k) · [L](FR-Runtime-API-Alphabetical-Index#uo-letter-l) · [M](FR-Runtime-API-Alphabetical-Index#uo-letter-m) · [N](FR-Runtime-API-Alphabetical-Index#uo-letter-n) · [O](FR-Runtime-API-Alphabetical-Index#uo-letter-o) · [P](FR-Runtime-API-Alphabetical-Index#uo-letter-p) · [Q](FR-Runtime-API-Alphabetical-Index#uo-letter-q) · [R](FR-Runtime-API-Alphabetical-Index#uo-letter-r) · [S](FR-Runtime-API-Alphabetical-Index#uo-letter-s) · [T](FR-Runtime-API-Alphabetical-Index#uo-letter-t) · [U](FR-Runtime-API-Alphabetical-Index#uo-letter-u) · [V](FR-Runtime-API-Alphabetical-Index#uo-letter-v) · [W](FR-Runtime-API-Alphabetical-Index#uo-letter-w) · [X](FR-Runtime-API-Alphabetical-Index#uo-letter-x) · [Y](FR-Runtime-API-Alphabetical-Index#uo-letter-y) · [Z](FR-Runtime-API-Alphabetical-Index#uo-letter-z)

<a name="uo-letter-a"></a>

## A

- [UO.ActivateHandle](FR-UO-Commands-01#entry-api-uo-activatehandle) — Demande à Windows/SDL d'amener la fenêtre client actuelle au premier plan.
- [UO.AddChatUserIgnore](FR-UO-Commands-01#entry-api-uo-addchatuserignore) — Ajoute le nom de l'expéditeur à la liste de filtrage des messages du journal local. Le filtre fonctionne sur ce client et n'envoie pas de requête au serveur.
- [UO.AddDir](FR-UO-Commands-01#entry-api-uo-adddir) — La valeur est ajoutée à la liste `AddDir` de l'état d'exécution actuel.
- [UO.AddFigure](FR-UO-Commands-01#entry-api-uo-addfigure) — Ajoute une figure locale à la carte du monde ClassicUO et renvoie son identifiant. Le chiffre est stocké côté client, le serveur de jeu n'est pas averti.
- [UO.AddFindList](FR-UO-Commands-01#entry-api-uo-addfindlist) — Ajoute la règle type/hue à l'ensemble nommé pour UO.FindList.
- [UO.AddGate](FR-UO-Commands-01#entry-api-uo-addgate) — La valeur est ajoutée à la liste `AddGate` de l'état d'exécution actuel.
- [UO.AddGumpIgnoreByID](FR-UO-Commands-01#entry-api-uo-addgumpignorebyid) — Ajoute le Gump numérique ID à la liste d'exceptions locales utilisée par `UO.GetGumpInfo`.
- [UO.AddGumpIgnoreBySerial](FR-UO-Commands-01#entry-api-uo-addgumpignorebyserial) — Ajoute serial gump à la liste d'exceptions locales utilisée par `UO.GetGumpInfo`.
- [UO.AddIgnoreList](FR-UO-Commands-01#entry-api-uo-addignorelist) — Prépare un ensemble nommé d'éléments qui doivent être ignorés lors de la recherche : par exemple, ne sélectionnez pas l'or ou ne sélectionnez pas les éléments d'une certaine couleur.
- [UO.AddJournalIgnore](FR-UO-Commands-01#entry-api-uo-addjournalignore) — Ajoute un filtre de texte local pour les entrées du journal de jeu ClassicUO.
- [UO.AddObject](FR-UO-Commands-01#entry-api-uo-addobject) — Stocke un objet nommé serial pour une utilisation ultérieure par les scripts.
- [UO.AddRecall](FR-UO-Commands-01#entry-api-uo-addrecall) — La valeur est ajoutée à la liste `AddRecall` de l'état d'exécution actuel.
- [UO.AddStep](FR-UO-Commands-01#entry-api-uo-addstep) — Chaque appel ajoute une représentation sous forme de chaîne de l'argument à la liste `AddStep` de l'état d'exécution actuel.
- [UO.AddToJournal](FR-UO-Commands-01#entry-api-uo-addtojournal) — Affiche un message local sur la progression du script ou la condition d'arrêt. Vous le voyez, pas les autres joueurs.
- [UO.AddToSystemJournal](FR-UO-Commands-01#entry-api-uo-addtosystemjournal) — Affiche un message local sur la progression du script ou la condition d'arrêt. Vous le voyez, pas les autres joueurs.
- [UO.AddToSystemJournalEx](FR-UO-Commands-01#entry-api-uo-addtosystemjournalex) — Affiche une ligne locale dans la fenêtre de jeu et se connecte avec un affichage approximatif de la conception spécifiée. Utile pour les messages de diagnostic de script distinctifs.
- [UO.AddType](FR-UO-Commands-01#entry-api-uo-addtype) — Stocke un nom convivial pour l'élément ou le type de graphique de corps mobile.
- [UO.AddUserStatic](FR-UO-Commands-01#entry-api-uo-adduserstatic) — Ajoute une entrée statique personnalisée à l'état du script local.
- [UO.Alarm](FR-UO-Commands-01#entry-api-uo-alarm) — Imprime le mot Alarm dans le syslog local ClassicUO. À utiliser comme note sur l'occurrence d'une condition dans le script.
- [UO.Alive](FR-UO-Commands-01#entry-api-uo-alive) — Vérifie la présence d'un objet sans signe de mort.
- [UO.AllPrice](FR-UO-Commands-01#entry-api-uo-allprice) — Permet la saisie automatique du prix après avoir placé un article dans l'inventaire de votre fournisseur.
- [UO.AlwaysRun](FR-UO-Commands-01#entry-api-uo-alwaysrun) — course permanente de cette exécution.
- [UO.ApiNameExists](FR-UO-Commands-01#entry-api-uo-apinameexists) — Vérifie l'enregistrement du nom de la fonction native appelée.
- [UO.ApiParameterExists](FR-UO-Commands-01#entry-api-uo-apiparameterexists) — Vérifie si une valeur d'exécution ou un objet nommé est enregistré.
- [UO.ApiSignatureExists](FR-UO-Commands-01#entry-api-uo-apisignatureexists) — Teste l'enregistrement d'un nom avec le nombre d'arguments donné.
- [UO.Arm](FR-UO-Commands-01#entry-api-uo-arm) — Restaure un ensemble nommé d'armes et de boucliers précédemment enregistré.
- [UO.Armor](FR-UO-Commands-01#entry-api-uo-armor) — Lit le champ de résistance du personnage actuel : armure physique/résistance.
- [UO.Attack](FR-UO-Commands-01#entry-api-uo-attack) — Dirige une demande d'attaque vers un serial spécifique.
- [UO.AttackNearest](FR-UO-Commands-02#entry-api-uo-attacknearest) — Sélectionne une cible de combat appropriée et la transmet au gestionnaire d'attaque.
- [UO.AutoBuy](FR-UO-Commands-02#entry-api-uo-autobuy) — Crée, remplace ou supprime une règle dans la liste default de cette exécution.
- [UO.AutoBuyDelay](FR-UO-Commands-02#entry-api-uo-autobuydelay) — Lire sans argument ; modifier avec un argument — délai des achats automatiques.
- [UO.AutoBuyEnabled](FR-UO-Commands-02#entry-api-uo-autobuyenabled) — Lire sans argument ; modifier avec un argument — achat automatique.
- [UO.AutoBuyEx](FR-UO-Commands-02#entry-api-uo-autobuyex) — Crée, remplace ou supprime une règle dans la liste default de cette exécution.
- [UO.AutoBuyLists](FR-UO-Commands-02#entry-api-uo-autobuylists) — Lire sans argument ; modifier avec un argument — listes de règles d’achat.
- [UO.AutoBuyRules](FR-UO-Commands-02#entry-api-uo-autobuyrules) — Lire sans argument ; modifier avec un argument — règles d’achat.
- [UO.AutoCloseDoorDelayMs](FR-UO-Commands-02#entry-api-uo-autoclosedoordelayms) — Lire sans argument ; modifier avec un argument — délai de fermeture des portes.
- [UO.AutoCloseDoors](FR-UO-Commands-02#entry-api-uo-autoclosedoors) — Lire sans argument ; modifier avec un argument — fermeture des portes derrière le joueur.
- [UO.AutoloadFile](FR-UO-Commands-02#entry-api-uo-autoloadfile) — Lire sans argument ; modifier avec un argument — sélection du fichier de démarrage.
- [UO.AutoLootBagSerial](FR-UO-Commands-02#entry-api-uo-autolootbagserial) — Lire sans argument ; modifier avec un argument — sac de destination du butin.
- [UO.AutoLootDelay](FR-UO-Commands-02#entry-api-uo-autolootdelay) — Lire sans argument ; modifier avec un argument — délai de ramassage du butin.
- [UO.AutoLootEnabled](FR-UO-Commands-02#entry-api-uo-autolootenabled) — Lire sans argument ; modifier avec un argument — ramassage automatique du butin.
- [UO.AutoLootFromGround](FR-UO-Commands-02#entry-api-uo-autolootfromground) — Lire sans argument ; modifier avec un argument — ramassage au sol.
- [UO.AutoLootLists](FR-UO-Commands-02#entry-api-uo-autolootlists) — Lire sans argument ; modifier avec un argument — listes de règles de butin.
- [UO.AutoLootRange](FR-UO-Commands-02#entry-api-uo-autolootrange) — Lire sans argument ; modifier avec un argument — rayon de ramassage.
- [UO.AutoLootRules](FR-UO-Commands-02#entry-api-uo-autolootrules) — Lire sans argument ; modifier avec un argument — règles de butin.
- [UO.AutoMenu](FR-UO-Commands-02#entry-api-uo-automenu) — À chaque mise à jour, le client recherche un menu ouvert contenant `prompt` dans son titre et un élément contenant `choice`, sans tenir compte de la casse.
- [UO.AutoNavigateAroundObstacles](FR-UO-Commands-02#entry-api-uo-autonavigatearoundobstacles) — Lire sans argument ; modifier avec un argument — évitement des obstacles pour Step.
- [UO.AutoSell](FR-UO-Commands-02#entry-api-uo-autosell) — Crée, remplace ou supprime une règle dans la liste default de cette exécution.
- [UO.AutoSellDelay](FR-UO-Commands-02#entry-api-uo-autoselldelay) — Lire sans argument ; modifier avec un argument — délai des ventes automatiques.
- [UO.AutoSellEnabled](FR-UO-Commands-02#entry-api-uo-autosellenabled) — Lire sans argument ; modifier avec un argument — vente automatique.
- [UO.AutoSellLists](FR-UO-Commands-02#entry-api-uo-autoselllists) — Lire sans argument ; modifier avec un argument — listes de règles de vente.
- [UO.AutoSellRules](FR-UO-Commands-02#entry-api-uo-autosellrules) — Lire sans argument ; modifier avec un argument — règles de vente.

<a name="uo-letter-b"></a>

## B

- [UO.Backpack](FR-UO-Commands-02#entry-api-uo-backpack) — Renvoie le ID du sac à dos équipé du personnage actuel.
- [UO.BandageSelf](FR-UO-Commands-02#entry-api-uo-bandageself) — Place le personnage comme cible UO.Wait et utilise un bandage de type `0x0E21` sélectionné dans le sac à dos.
- [UO.BookClearText](FR-UO-Commands-02#entry-api-uo-bookcleartext) — Supprime le texte de toutes les pages d'un livre modifiable ouvert, en préservant le titre et l'auteur.
- [UO.BookGetPageText](FR-UO-Commands-02#entry-api-uo-bookgetpagetext) — Lit le texte d'une page du dernier livre ouvert.
- [UO.BookSetHeader](FR-UO-Commands-02#entry-api-uo-booksetheader) — Spécifie le titre et l'auteur du livre modifiable ouvert.
- [UO.BookSetPageText](FR-UO-Commands-02#entry-api-uo-booksetpagetext) — Remplace le texte d'une page d'un livre modifiable ouvert.
- [UO.BookSetText](FR-UO-Commands-02#entry-api-uo-booksettext) — Écrit le texte de la première page d'un livre modifiable ouvert.
- [UO.Bow](FR-UO-Commands-02#entry-api-uo-bow) — Envoie l'action du personnage à l'arc via GameActions.EmoteAction.
- [UO.Buy](FR-UO-Commands-02#entry-api-uo-buy) — Crée, remplace ou supprime une règle dans la liste default de cette exécution.

<a name="uo-letter-c"></a>

## C

- [UO.CalcDir](FR-UO-Commands-03#entry-api-uo-calcdir) — Calcule la direction d'un point du monde à un autre. Le personnage ne bouge pas.
- [UO.CallSub](FR-UO-Commands-03#entry-api-uo-callsub) — Lance le délégué C# précédemment enregistré dans l'exécution en cours via RegisterRoutine(nom, gestionnaire).
- [UO.CancelAllMenuHooks](FR-UO-Commands-03#entry-api-uo-cancelallmenuhooks) — Supprime tous les hooks automatiques enregistrés des anciens menus du serveur client.
- [UO.CancelGump](FR-API-UO-CancelGump) — Ferme le serveur Gump sélectionné via un résolveur compatible CloseSimpleGump.
- [UO.CancelMenu](FR-API-UO-CancelMenu) — Supprime tous les hooks automatiques enregistrés des anciens menus du serveur client.
- [UO.CancelMove](FR-UO-Commands-03#entry-api-uo-cancelmove) — Désactive l'autorisation de mouvements supplémentaires par le script via MoveOff.
- [UO.CancelTarget](FR-API-UO-CancelTarget) — Annule le curseur actif et efface les réponses préparées en forme de croix.
- [UO.CancelTrade](FR-UO-Commands-03#entry-api-uo-canceltrade) — Annule l'échange sélectionné et ferme sa fenêtre.
- [UO.CancelWaitTarget](FR-UO-Commands-03#entry-api-uo-cancelwaittarget) — Efface les réponses préparées en forme de croix.
- [UO.CanChangeName](FR-UO-Commands-03#entry-api-uo-canchangename) — Vérifie le signe connu du client concernant la capacité de renommer le mobile.
- [UO.Cast](FR-UO-Commands-03#entry-api-uo-cast) — Demande l'utilisation d'un sort par nom.
- [UO.CastAbility](FR-UO-Commands-03#entry-api-uo-castability) — Bascule la capacité actuellement sélectionnée de l'arme actuelle via UseAbility : appeler à nouveau une capacité déjà sélectionnée la désélectionne.
- [UO.CastToObject](FR-UO-Commands-03#entry-api-uo-casttoobject) — Place une cible d'objet en attente et envoie un sort par nom ou numérique ID.
- [UO.ChangeJournalLength](FR-UO-Commands-03#entry-api-uo-changejournallength) — Modifie la limite de l'historique des journaux client conservée.
- [UO.ChangeProfile](FR-UO-Commands-03#entry-api-uo-changeprofile) — Modifie le profil sélectionné pour la prochaine connexion auto-client lorsque la session est déconnectée.
- [UO.CharacterTitle](FR-UO-Commands-03#entry-api-uo-charactertitle) — Lit le titre du personnage.
- [UO.CharName](FR-UO-Commands-03#entry-api-uo-charname) — Lit le nom du personnage.
- [UO.CharPrint](FR-UO-Commands-03#entry-api-uo-charprint) — Crée une inscription visible uniquement par vous au-dessus de l'objet chargé : par exemple, une marque de la cible sélectionnée ou un avertissement au-dessus de votre personnage.
- [UO.CharTitle](FR-UO-Commands-03#entry-api-uo-chartitle) — Lit le titre du personnage.
- [UO.CheckLag](FR-UO-Commands-03#entry-api-uo-checklag) — Vérifie si une nouvelle réponse du serveur de jeu a été reçue dans le délai imparti. Pratique avant de poursuivre le script après un délai réseau.
- [UO.CheckLOS](FR-UO-Commands-03#entry-api-uo-checklos) — Vérifie la praticabilité locale d'une ligne entre deux points de la carte via CheckPortableLineOfSight.
- [UO.CircleTrans](FR-UO-Commands-03#entry-api-uo-circletrans) — Lit ou modifie le paramètre de cercle de transparence du profil actif.
- [UO.ClearBadLocationList](FR-UO-Commands-03#entry-api-uo-clearbadlocationlist) — Supprime toutes les paires enregistrées par SetBadLocation.
- [UO.ClearBadObjectList](FR-UO-Commands-03#entry-api-uo-clearbadobjectlist) — Supprime toutes les règles type/hue/radius ajoutées par SetBadObject dans le runtime actuel.
- [UO.ClearChatUserIgnore](FR-UO-Commands-03#entry-api-uo-clearchatuserignore) — Supprime tous les filtres de nom d'expéditeur insensibles à la casse JournalManager.
- [UO.ClearClassMask](FR-UO-Commands-03#entry-api-uo-clearclassmask) — Supprime une règle d'équipement personnalisée ou toutes les règles du runtime de script actuel. Utile avant de reconfigurer des ensembles ou de désactiver la priorité temporaire.
- [UO.ClearContextMenu](FR-UO-Commands-03#entry-api-uo-clearcontextmenu) — Supprime le modèle de menu contextuel local actuel.
- [UO.ClearFigures](FR-UO-Commands-03#entry-api-uo-clearfigures) — Supprime toutes les formes de carte personnalisées et leurs entrées d'exécution.
- [UO.ClearFindList](FR-UO-Commands-03#entry-api-uo-clearfindlist) — Supprime les définitions d'un ensemble de recherche nommé ou de tous les ensembles AddFindList du runtime actuel. Utilisé avant de reconfigurer les filtres pour empêcher l’accumulation de règles.
- [UO.ClearGumpsIgnore](FR-UO-Commands-03#entry-api-uo-cleargumpsignore) — Efface les deux ensembles de runtime gump ID et gump serial ignorés.
- [UO.ClearIgnoreList](FR-UO-Commands-03#entry-api-uo-clearignorelist) — Réinitialise les exceptions de recherche.
- [UO.ClearInfoWindow](FR-UO-Commands-03#entry-api-uo-clearinfowindow) — Efface les lignes de la fenêtre de texte du client.
- [UO.ClearJournal](FR-UO-Commands-03#entry-api-uo-clearjournal) — Supprime les lignes du journal local partagé.
- [UO.ClearJournalIgnore](FR-UO-Commands-03#entry-api-uo-clearjournalignore) — Supprime tous les filtres de texte JournalManager.
- [UO.ClearShopList](FR-UO-Commands-04#entry-api-uo-clearshoplist) — Vide les règles d’achat/vente de ce propriétaire et désactive les deux automatismes.
- [UO.ClearSystemJournal](FR-UO-Commands-04#entry-api-uo-clearsystemjournal) — Supprime les lignes avec le nom d'auteur System.
- [UO.ClearUserStatics](FR-UO-Commands-04#entry-api-uo-clearuserstatics) — Supprime toutes les entrées d’exécution statique utilisateur et les objets du gestionnaire statique local.
- [UO.Click](FR-UO-Commands-04#entry-api-uo-click) — Envoie un simple clic sur un objet via GameActions.SingleClick.
- [UO.ClickOnObject](FR-UO-Commands-04#entry-api-uo-clickonobject) — Envoie un simple clic sur un objet via GameActions.SingleClick.
- [UO.ClientHide](FR-UO-Commands-04#entry-api-uo-clienthide) — Masque serial un objet chargé ou un autre personnage dans l'affichage ClassicUO uniquement, y compris les conteneurs, les poupées en papier et les objets équipés.
- [UO.ClientInfo](FR-UO-Commands-04#entry-api-uo-clientinfo) — Lit de brèves informations sur le client en cours d’exécution.
- [UO.ClientMarkChar](FR-UO-Commands-04#entry-api-uo-clientmarkchar) — Met à jour les étiquettes client LastTarget et/ou LastAttack.
- [UO.ClientPath](FR-UO-Commands-04#entry-api-uo-clientpath) — Renvoie le répertoire d'installation/exécutable du client.
- [UO.ClientPrint](FR-UO-Commands-04#entry-api-uo-clientprint) — Affiche un message local sur la progression du script ou la condition d'arrêt. Vous le voyez, pas les autres joueurs.
- [UO.ClientPrintEx](FR-UO-Commands-04#entry-api-uo-clientprintex) — Crée une inscription visible uniquement par vous au-dessus de l'objet chargé : par exemple, une marque de la cible sélectionnée ou un avertissement au-dessus de votre personnage.
- [UO.ClientProfilePath](FR-UO-Commands-04#entry-api-uo-clientprofilepath) — Renvoie le répertoire du profil client actuel.
- [UO.ClientRequestObjectTarget](FR-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) — Ouvre un réticule local pour sélectionner manuellement un élément ou un personnage.
- [UO.ClientRequestTileTarget](FR-UO-Commands-04#entry-api-uo-clientrequesttiletarget) — Ouvre un réticule local pour sélectionner manuellement un point/une tuile ou un objet.
- [UO.ClientTargetResponse](FR-UO-Commands-04#entry-api-uo-clienttargetresponse) — Copie le résultat du dernier ClientRequest* local dans un tableau.
- [UO.ClientTargetResponsePresent](FR-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) — Vérifie si une réponse a été reçue à la dernière demande de sélection locale.
- [UO.CloseClientGump](FR-UO-Commands-04#entry-api-uo-closeclientgump) — Supprime les gumps du serveur local dont le ServerSerial correspond au ID transmis.
- [UO.CloseClientUIWindow](FR-UO-Commands-04#entry-api-uo-closeclientuiwindow) — Ferme la fenêtre client locale du type spécifié pour un objet spécifique.
- [UO.CloseHandle](FR-UO-Commands-04#entry-api-uo-closehandle) — Demande à l’application client actuelle de quitter via Client.Game.Exit.
- [UO.CloseMenu](FR-UO-Commands-04#entry-api-uo-closemenu) — Annule tous les anciens menus actifs du serveur via CancelForBadNewbie.
- [UO.CloseSimpleGump](FR-UO-Commands-04#entry-api-uo-closesimplegump) — Ferme localement un serveur Gump qui peut être fermé par un index strict.
- [UO.CloseUO](FR-UO-Commands-04#entry-api-uo-closeuo) — Demande à l’application client actuelle de quitter via Client.Game.Exit.
- [UO.ColdResist](FR-UO-Commands-04#entry-api-uo-coldresist) — Lit le champ de résistance du personnage actuel : froid.
- [UO.ColorPrint](FR-UO-Commands-04#entry-api-uo-colorprint) — Affiche un message local sur la progression du script ou la condition d'arrêt. Vous le voyez, pas les autres joueurs.
- [UO.CommandPrefix](FR-UO-Commands-04#entry-api-uo-commandprefix) — Lire sans argument ; modifier avec un argument — préfixe des commandes du chat.
- [UO.ConColor](FR-UO-Commands-04#entry-api-uo-concolor) — Définit UO hue pour les messages système ultérieurs de ce runtime de script.
- [UO.ConfirmTrade](FR-UO-Commands-04#entry-api-uo-confirmtrade) — Définit l’indicateur de consentement personnalisé sur l’échange sélectionné.
- [UO.Connect](FR-API-UO-Connect) — Demande la connexion ou la reconnexion de la session client en cours.
- [UO.Connected](FR-API-UO-Connected) — Vérifie si la session en cours est dans le monde du jeu et si sa connexion au jeu est ouverte. À utiliser avant une action de personnage ou en attendant l'entrée.
- [UO.ConnectedTime](FR-UO-Commands-04#entry-api-uo-connectedtime) — Renvoie le tampon du calendrier de la dernière entrée réussie du personnage dans le monde.
- [UO.ConsoleEntryReply](FR-UO-Commands-04#entry-api-uo-consoleentryreply) — Répond avec du texte à l'invite du serveur actif via MessageManager.SendServerPromptResponse.
- [UO.ConsoleEntryUnicodeReply](FR-UO-Commands-04#entry-api-uo-consoleentryunicodereply) — Répond avec du texte à l'invite du serveur actif via MessageManager.SendServerPromptResponse.
- [UO.ConsolePrint](FR-UO-Commands-04#entry-api-uo-consoleprint) — Affiche un message local sur la progression du script ou la condition d'arrêt. Vous le voyez, pas les autres joueurs.
- [UO.ContainerOf](FR-UO-Commands-04#entry-api-uo-containerof) — Lit le parent immédiat de l'élément.
- [UO.ContainerOff](FR-UO-Commands-04#entry-api-uo-containeroff) — Réinitialise le conteneur d’exécution de réception désigné.
- [UO.ConvertIntegerToFlags](FR-UO-Commands-04#entry-api-uo-convertintegertoflags) — Analyse un masque numérique d'indicateurs de tuiles en un tableau de noms d'énumération TileFlag.
- [UO.Count](FR-UO-Commands-05#entry-api-uo-count) — Effectue une recherche et résume les unités des éléments trouvés.
- [UO.CountEx](FR-API-UO-CountEx) — Compte les unités directement dans le conteneur, sans parcourir les sacs imbriqués.
- [UO.CountGround](FR-UO-Commands-05#entry-api-uo-countground) — Effectue une recherche et résume les unités des éléments trouvés.

<a name="uo-letter-d"></a>

## D

- [UO.Date](FR-UO-Commands-05#entry-api-uo-date) — Lit la date du calendrier local de l'ordinateur avec le numéro YYMMDD. Utile pour nommer une série d’activités quotidiennes ou détecter des changements de date.
- [UO.Dead](FR-UO-Commands-05#entry-api-uo-dead) — Vérifie la mort du personnage.
- [UO.DeleteFindList](FR-UO-Commands-05#entry-api-uo-deletefindlist) — Supprime toutes les définitions qui correspondent au préfixe list, list/type ou list/type/color spécifié.
- [UO.DeleteIgnoreList](FR-UO-Commands-05#entry-api-uo-deleteignorelist) — Supprime l'intégralité du filtre nommé ou les règles sélectionnées qu'il contient.
- [UO.DeleteJournal](FR-UO-Commands-05#entry-api-uo-deletejournal) — Supprime les lignes du journal local partagé.
- [UO.DeleteObject](FR-UO-Commands-05#entry-api-uo-deleteobject) — Supprime le nom de l'objet stocké de la table d'exécution.
- [UO.Dex](FR-UO-Commands-05#entry-api-uo-dex) — Lit l'agilité actuelle (Dexterity, DEX) du personnage.
- [UO.Dexterity](FR-UO-Commands-05#entry-api-uo-dexterity) — Lit l'agilité actuelle (Dexterity, DEX) du personnage.
- [UO.Dir](FR-UO-Commands-05#entry-api-uo-dir) — Lit la direction du caractère à partir du modèle client.
- [UO.Direction](FR-UO-Commands-05#entry-api-uo-direction) — Lit la direction du caractère à partir du modèle client.
- [UO.Disarm](FR-UO-Commands-05#entry-api-uo-disarm) — Supprime les armes et les boucliers des mains : couches 1 et 2. N'affecte pas les vêtements.
- [UO.Disconnect](FR-API-UO-Disconnect) — Déconnecte le transport client actuel ou installé et prépare les scripts pour la reconnexion.
- [UO.DisconnectedTime](FR-API-UO-DisconnectedTime) — Renvoie le tampon du calendrier de la dernière fois que la connexion au jeu a été perdue.
- [UO.Dismount](FR-API-UO-Dismount) — Mount et Dismount envoient une requête d’utilisation sans double-clic manuel ni attaque en mode combat. int est le serial actuel de l’objet sur la couche Mount, pas un succès.
- [UO.Dist](FR-UO-Commands-05#entry-api-uo-dist) — Calcule la distance en cellules entre deux points du monde : la plus grande des différences absolues entre X et Y.
- [UO.Drag](FR-UO-Commands-05#entry-api-uo-drag) — Élève un élément spécifique au curseur ; un formulaire distinct à quatre arguments fait glisser la souris dans une fenêtre Windows.
- [UO.DragItem](FR-UO-Commands-05#entry-api-uo-dragitem) — Récupère un élément spécifique et s'en souvient pour DropItem ce runtime.
- [UO.Dress](FR-UO-Commands-05#entry-api-uo-dress) — Restaure un ensemble de vêtements nommé précédemment enregistré.
- [UO.DressSavedSet](FR-UO-Commands-05#entry-api-uo-dresssavedset) — Restaure un ensemble de vêtements enregistré en appelant UO.SetDress() sans nom.
- [UO.DressSpeed](FR-UO-Commands-05#entry-api-uo-dressspeed) — Lit ou définit la pause entre les opérations d'habillage/déshabillage dans l'exécution en cours. Permet d'éviter d'envoyer une série d'actions trop rapidement pour les règles du serveur.
- [UO.Drop](FR-UO-Commands-05#entry-api-uo-drop) — Effectue un transfert complet de l'élément spécifié, par défaut au sol sous le personnage.
- [UO.DropCheckCoord](FR-UO-Commands-05#entry-api-uo-dropcheckcoord) — Lit ou modifie la vérification de la plage de coordonnées lors du dépôt d'objets au sol.
- [UO.DropDelay](FR-UO-Commands-05#entry-api-uo-dropdelay) — Lit ou modifie le délai d'exécution GrabDelay utilisé par les transferts d'éléments.
- [UO.DropHere](FR-UO-Commands-05#entry-api-uo-drophere) — Transfère l'intégralité de l'élément/de la pile spécifié au sol au point actuel du personnage.
- [UO.DropItem](FR-UO-Commands-05#entry-api-uo-dropitem) — Réinitialise un élément précédemment récupéré avec succès par Drag/DragItem dans le même runtime.
- [UO.Dump](FR-UO-Commands-05#entry-api-uo-dump) — Imprime un instantané de diagnostic d'un objet connu du client.
- [UO.Dye](FR-UO-Commands-05#entry-api-uo-dye) — Utilise l'élément de coloration transféré ; le deuxième argument prédéfinit l'objet UO.Wait-target.

<a name="uo-letter-e"></a>

## E

- [UO.EasyObject](FR-UO-Commands-06#entry-api-uo-easyobject) — Stocke le nom de l'objet sans requête cible interactive.
- [UO.EmoteAction](FR-UO-Commands-06#entry-api-uo-emoteaction) — Envoie le nom de la chaîne d'action/animation du personnage à GameActions.EmoteAction.
- [UO.EmptyContainer](FR-UO-Commands-06#entry-api-uo-emptycontainer) — Transfère tout le contenu direct d'un coffre, d'un sac ou d'un cadavre vers le conteneur spécifié.
- [UO.EnergyResist](FR-UO-Commands-06#entry-api-uo-energyresist) — Lit le champ de résistance du personnage actuel : énergie.
- [UO.Equip](FR-UO-Commands-06#entry-api-uo-equip) — Équipe l'élément sélectionné au calque spécifié de votre personnage.
- [UO.EquipDressSet](FR-UO-Commands-06#entry-api-uo-equipdressset) — Autre nom DressSavedSet : restaure le même ensemble de vêtements sans nom.
- [UO.EquipItems](FR-UO-Commands-06#entry-api-uo-equipitems) — Équipez-vous d'un objet ou d'un ensemble d'objets. La couche de chaque article est déterminée par ses données portables, de sorte que l'article peut être enfilé à partir d'un sac à dos.
- [UO.EquipLastWeapon](FR-UO-Commands-06#entry-api-uo-equiplastweapon) — Demande le rééquipement des derniers éléments enregistrés de droite et de gauche.
- [UO.EquipT](FR-UO-Commands-06#entry-api-uo-equipt) — Cherche un objet dans le sac par identifiant graphique et demande de l’équiper sur la couche choisie.
- [UO.Equipt](FR-UO-Commands-06#entry-api-uo-equipt-integer) — Demande d’équiper un objet par couche numérique et identifiant graphique. Indique si le client a accepté la demande.
- [UO.EUO2ID](FR-UO-Commands-06#entry-api-uo-euo2id) — Décode la notation littérale EasyUO en base 26 avec A=0.
- [UO.EUO2Inj](FR-UO-Commands-06#entry-api-uo-euo2inj) — Décode la notation littérale EasyUO en base 26 avec A=0.
- [UO.EUO2Type](FR-UO-Commands-06#entry-api-uo-euo2type) — Décode la notation littérale EasyUO en base 26 avec A=0.
- [UO.Exec](FR-UO-Commands-06#entry-api-uo-exec) — Exécute une commande de jeu de texte ou exécute un délégué C# enregistré ou un fichier C# chargé.
- [UO.Exists](FR-UO-Commands-06#entry-api-uo-exists) — Vérifie la présence d'un objet non supprimé dans le monde local du client.
- [UO.ExtChangeProfile](FR-UO-Commands-06#entry-api-uo-extchangeprofile) — Modifie le profil sélectionné pour la prochaine connexion auto-client lorsque la session est déconnectée.
- [UO.ExtendedInfo](FR-UO-Commands-06#entry-api-uo-extendedinfo) — Renvoie quatre champs de la configuration actuelle de la connexion client.

<a name="uo-letter-f"></a>

## F

- [UO.FillInfoWindow](FR-UO-Commands-06#entry-api-uo-fillinfowindow) — Ajoute une ligne à une fenêtre de texte et l'affiche.
- [UO.FillNewWindow](FR-UO-Commands-06#entry-api-uo-fillnewwindow) — Remplace le contenu de la fenêtre de texte du client par le texte fourni et affiche la fenêtre.
- [UO.FilterSpeech](FR-UO-Commands-06#entry-api-uo-filterspeech) — Active ou désactive le filtre vocal du client.
- [UO.FilterWeather](FR-UO-Commands-06#entry-api-uo-filterweather) — Active ou désactive le filtre météo client.
- [UO.FindAnyType](FR-UO-Commands-07#entry-api-uo-findanytype) — Trouve le mobile chargé le plus proche avec l'un des corps graphic donnés.
- [UO.FindAtCoord](FR-UO-Commands-07#entry-api-uo-findatcoord) — Recherche les objets du monde chargés sur une tuile X/Y exacte de la carte actuelle.
- [UO.FindByNotoriety](FR-UO-Commands-07#entry-api-uo-findbynotoriety) — Trouve l'autre personnage/NPC le plus proche avec l'un des statuts de notoriété spécifiés.
- [UO.FindCount](FR-UO-Commands-07#entry-api-uo-findcount) — Lit le nombre de un dans la pile spécifiée si ID est passé. La forme sans arguments conserve une signification particulière : le nombre d'objets de la dernière recherche.
- [UO.FindDistance](FR-UO-Commands-07#entry-api-uo-finddistance) — Lit ou modifie le rayon de recherche horizontal par défaut.
- [UO.FindFullQuantity](FR-UO-Commands-07#entry-api-uo-findfullquantity) — Lit le nombre total d'unités dans le dernier instantané de recherche.
- [UO.FindItem](FR-UO-Commands-07#entry-api-uo-finditem) — Lit serial du premier résultat de la dernière recherche régulière.
- [UO.FindList](FR-UO-Commands-08#entry-api-uo-findlist) — Recherche des éléments téléchargés ou des mobiles sur plusieurs type/hue.
- [UO.FindMan](FR-UO-Commands-08#entry-api-uo-findman) — Trouve un serial par notoriété, distance, hauteur, corps et hue. Utilisé pour présélectionner une cible sans attaque automatique.
- [UO.FindMobile](FR-UO-Commands-08#entry-api-uo-findmobile) — Recherche le personnage/créature chargé le plus proche à l'aide de filtres de chaîne communs. Le joueur lui-même est exclu.
- [UO.FindNotoriety](FR-UO-Commands-08#entry-api-uo-findnotoriety) — Recherche un autre mobile un par un body/type et une notoriété autorisée.
- [UO.FindQuantity](FR-UO-Commands-08#entry-api-uo-findquantity) — Lit la quantité actuelle dans le premier résultat de recherche.
- [UO.FindType](FR-UO-Commands-08#entry-api-uo-findtype) — Recherche parmi les éléments et personnages déjà téléchargés par le client.
- [UO.FindTypeEx](FR-UO-Commands-08#entry-api-uo-findtypeex) — Recherche un graphique et une couleur dans un conteneur ou au sol et renvoie celui trouvé ID.
- [UO.FindTypesArrayEx](FR-UO-Commands-08#entry-api-uo-findtypesarrayex) — En un seul parcours, il recherche différents graphiques, couleurs et conteneurs et renvoie celui trouvé ID. La liste complète est lue via GetFoundItems.
- [UO.FindVertical](FR-UO-Commands-08#entry-api-uo-findvertical) — Lit ou modifie la différence de hauteur autorisée dans la recherche par défaut.
- [UO.FireResist](FR-UO-Commands-08#entry-api-uo-fireresist) — Lit le champ de résistance du personnage actuel : le feu.
- [UO.Flying](FR-UO-Commands-08#entry-api-uo-flying) — Vérifie si le personnage vole actuellement.
- [UO.Follow](FR-API-UO-Follow) — Permet le suivi en arrière-plan du caractère chargé/NPC ou du mouvement vers le point X, Y, Z.
- [UO.FollowAccuracyZ](FR-API-UO-FollowAccuracyZ) — Lit ou définit l’écart maximal de hauteur Z pour `Follow` à partir de l’identifiant d’un personnage ou d’un PNJ.
- [UO.Followers](FR-UO-Commands-08#entry-api-uo-followers) — Aide à décider à l'avance si le personnage dispose de suffisamment d'espace pour la prochaine créature apprivoisée ou invoquée.
- [UO.FollowersMax](FR-UO-Commands-08#entry-api-uo-followersmax) — Aide à décider à l'avance si le personnage dispose de suffisamment d'espace pour la prochaine créature apprivoisée ou invoquée.
- [UO.FollowState](FR-API-UO-FollowState) — Renvoie l’état de l’itinéraire Follow qui appartient à l’exécution en cours du script.
- [UO.FontColor](FR-UO-Commands-08#entry-api-uo-fontcolor) — Définit hue au UO.UOAMessage local suivant de ce script. Ne change pas la couleur de la parole du personnage, ni le thème normal UO.Print, InfoFindList ou IDE.
- [UO.Forget](FR-UO-Commands-08#entry-api-uo-forget) — Sans message, supprime le nom stocké des objets d'exécution.
- [UO.FoundedParamId](FR-UO-Commands-08#entry-api-uo-foundedparamid) — Renvoie le numéro de l’alternative au modèle de recherche correspondant.
- [UO.Frozen](FR-UO-Commands-08#entry-api-uo-frozen) — Vérifie l'indicateur de paralysie du personnage connu du client.
- [UO.FunRunning](FR-UO-Commands-09#entry-api-uo-funrunning) — Vérifie si le rappel C# enregistré avec le nom spécifié est exécuté. Le résultat 1 active la pause manuelle ; une tâche terminée ou annulée donne 0.

<a name="uo-letter-g"></a>

## G

- [UO.GameServerIPString](FR-UO-Commands-09#entry-api-uo-gameserveripstring) — Lit l'adresse du serveur configurée à partir des paramètres globaux du client.
- [UO.GetAbilityID](FR-UO-Commands-09#entry-api-uo-getabilityid) — Résout un nom de capacité d'arme ou une chaîne numérique dans le répertoire client ID.
- [UO.GetAbilityName](FR-UO-Commands-09#entry-api-uo-getabilityname) — Renvoie le nom de la capacité d'une arme depuis son répertoire ID.
- [UO.GetActiveAbility](FR-UO-Commands-09#entry-api-uo-getactiveability) — Lit le nom de la capacité de combat activée de votre personnage.
- [UO.GetAlive](FR-UO-Commands-09#entry-api-uo-getalive) — Vérifie la présence d'un objet sans signe de mort.
- [UO.GetAltName](FR-UO-Commands-09#entry-api-uo-getaltname) — Lit le titre du personnage connu du client : par exemple, profession ou signature après le nom.
- [UO.GetArmor](FR-UO-Commands-09#entry-api-uo-getarmor) — Lit le champ de résistance du personnage actuel : armure physique/résistance.
- [UO.GetArrayLength](FR-UO-Commands-09#entry-api-uo-getarraylength) — Compte les cellules du tableau immédiat pour une itération limitée et une lecture d'index sécurisée.
- [UO.GetARStatus](FR-UO-Commands-09#entry-api-uo-getarstatus) — Lit l'indicateur de reconnexion automatique de la session de gestionnaire actuelle ou du client global.
- [UO.GetAutoBuyDelay](FR-UO-Commands-09#entry-api-uo-getautobuydelay) — délai des achats automatiques.
- [UO.GetAutoSellDelay](FR-UO-Commands-09#entry-api-uo-getautoselldelay) — délai des ventes automatiques.
- [UO.GetBuffBarInfo](FR-UO-Commands-09#entry-api-uo-getbuffbarinfo) — Renvoie un instantané des icônes de buff du personnage actuel.
- [UO.GetCharsListForShard](FR-UO-Commands-09#entry-api-uo-getcharslistforshard) — Renvoie les noms de caractères de la partition actuelle connus du client.
- [UO.GetCliloc](FR-UO-Commands-09#entry-api-uo-getcliloc) — Lit le texte des propriétés de l'objet fini à partir de OPL. GetTooltip et GetCliloc sont des synonymes.
- [UO.GetClilocByID](FR-UO-Commands-09#entry-api-uo-getclilocbyid) — Traduit le modèle cliloc à partir des fichiers de jeu et remplace les paramètres transmis.
- [UO.GetColdResist](FR-UO-Commands-09#entry-api-uo-getcoldresist) — Lit le champ de résistance du personnage actuel : froid.
- [UO.GetColor](FR-UO-Commands-09#entry-api-uo-getcolor) — Lit l'objet hue et le formate sous forme de chaîne hexadécimale.
- [UO.GetContent](FR-UO-Commands-09#entry-api-uo-getcontent) — Lit le contenu direct d'un conteneur ou d'objets chargés au sol.
- [UO.GetContextMenu](FR-UO-Commands-09#entry-api-uo-getcontextmenu) — Lit les chaînes d'éléments du modèle de menu contextuel actuel.
- [UO.GetDead](FR-UO-Commands-09#entry-api-uo-getdead) — Vérifie la mort du personnage.
- [UO.GetDex](FR-UO-Commands-09#entry-api-uo-getdex) — Lit l'agilité actuelle (Dexterity, DEX) du personnage.
- [UO.GetDexterity](FR-UO-Commands-09#entry-api-uo-getdexterity) — Lit l'agilité actuelle (Dexterity, DEX) du personnage.
- [UO.GetDir](FR-UO-Commands-09#entry-api-uo-getdir) — Lit la direction du caractère à partir du modèle client.
- [UO.GetDirection](FR-UO-Commands-10#entry-api-uo-getdirection) — Lit la direction du caractère à partir du modèle client.
- [UO.GetDistance](FR-UO-Commands-10#entry-api-uo-getdistance) — Mesure la distance dans les cellules en fonction des différences X/Y maximales. Il s’agit d’une estimation géométrique sans recherche de chemin.
- [UO.GetEasyUO](FR-UO-Commands-10#entry-api-uo-geteasyuo) — Lit une chaîne du registre Windows de l'utilisateur EasyUO.
- [UO.GetEnergyResist](FR-UO-Commands-10#entry-api-uo-getenergyresist) — Lit le champ de résistance du personnage actuel : énergie.
- [UO.GetEquipment](FR-UO-Commands-10#entry-api-uo-getequipment) — Lit la liste des équipements sur les couches d'objets non nulles.
- [UO.GetFindedList](FR-UO-Commands-10#entry-api-uo-getfindedlist) — Crée une copie de la liste ID de la dernière recherche normale.
- [UO.GetFireResist](FR-UO-Commands-10#entry-api-uo-getfireresist) — Lit le champ de résistance du personnage actuel : le feu.
- [UO.GetFlags](FR-UO-Commands-10#entry-api-uo-getflags) — Lit le masque de bits Entity.Flags à partir d’un objet local connu.
- [UO.GetFlying](FR-UO-Commands-10#entry-api-uo-getflying) — Vérifie si le personnage vole actuellement.
- [UO.GetFollowers](FR-UO-Commands-10#entry-api-uo-getfollowers) — Aide à décider à l'avance si le personnage dispose de suffisamment d'espace pour la prochaine créature apprivoisée ou invoquée.
- [UO.GetFollowersMax](FR-UO-Commands-10#entry-api-uo-getfollowersmax) — Aide à décider à l'avance si le personnage dispose de suffisamment d'espace pour la prochaine créature apprivoisée ou invoquée.
- [UO.GetFoundedText](FR-UO-Commands-10#entry-api-uo-getfoundedtext) — Renvoie le texte de l'entrée de journal sélectionnée.
- [UO.GetFoundedTextColor](FR-UO-Commands-10#entry-api-uo-getfoundedtextcolor) — Renvoie la couleur de l'entrée de journal sélectionnée.
- [UO.GetFoundedTextID](FR-UO-Commands-10#entry-api-uo-getfoundedtextid) — Renvoie le numéro de l’alternative au modèle de recherche correspondant.
- [UO.GetFoundedTextIndex](FR-UO-Commands-10#entry-api-uo-getfoundedtextindex) — Renvoie l'index actuel de l'entrée sélectionnée, si elle est toujours stockée dans le journal.
- [UO.GetFoundedTextSerial](FR-UO-Commands-10#entry-api-uo-getfoundedtextserial) — Renvoie serial l'auteur de l'entrée de journal sélectionnée.
- [UO.GetFoundedTextTimer](FR-UO-Commands-10#entry-api-uo-getfoundedtexttimer) — Renvoie l'horodatage en millisecondes de l'entrée de journal sélectionnée.
- [UO.GetFoundItems](FR-UO-Commands-10#entry-api-uo-getfounditems) — Crée une copie de la liste ID de la dernière recherche normale.
- [UO.GetFrozen](FR-UO-Commands-10#entry-api-uo-getfrozen) — Vérifie l'indicateur de paralysie du personnage connu du client.
- [UO.GetGlobal](FR-API-UO-GetGlobal) — Lit par clé une valeur textuelle partagée entre scripts et profils.
- [UO.GetGlobalShared](FR-API-UO-GetGlobalShared) — Lit par clé une valeur textuelle partagée entre scripts et profils.
- [UO.GetGold](FR-UO-Commands-10#entry-api-uo-getgold) — Lit la quantité d'or à partir du statut actuel du personnage.
- [UO.GetGraphic](FR-UO-Commands-10#entry-api-uo-getgraphic) — Lit le graphic d'un élément ou le body d'un caractère et le renvoie en texte hexadécimal.
- [UO.GetGump](FR-API-UO-GetGump) — Lit un champ du serveur Gump sélectionné. Vous permet de définir explicitement le sélecteur de fenêtre.
- [UO.GetGumpButtonsDescription](FR-UO-Commands-10#entry-api-uo-getgumpbuttonsdescription) — Renvoie les descriptions des boutons Gump du serveur standard.
- [UO.GetGumpCount](FR-UO-Commands-10#entry-api-uo-getgumpcount) — Version courte GetGumpsCount : nombre de gumps de serveur actifs.
- [UO.GetGumpFullLines](FR-UO-Commands-10#entry-api-uo-getgumpfulllines) — Renvoie les descriptions de tous les éléments vivants, y compris les gumps de serveur imbriqués.
- [UO.GetGumpID](FR-UO-Commands-10#entry-api-uo-getgumpid) — Lit l'ID de type de fenêtre GumpID à partir de l'index Gump du serveur.
- [UO.GetGumpInfo](FR-API-UO-GetGumpInfo) — Renvoie un instantané cohérent des identifiants et des éléments d'un seul serveur Gump.
- [UO.GetGumpsCount](FR-UO-Commands-11#entry-api-uo-getgumpscount) — Renvoie le nombre de Gumps de serveur actifs.
- [UO.GetGumpSerial](FR-UO-Commands-10#entry-api-uo-getgumpserial) — Lit le propriétaire de l'instance/de la fenêtre serial par index Gump du serveur.
- [UO.GetGumpShortLines](FR-UO-Commands-10#entry-api-uo-getgumpshortlines) — Renvoie les descriptions des éléments de texte et des boutons du serveur Gump.
- [UO.GetGumpTextLines](FR-UO-Commands-11#entry-api-uo-getgumptextlines) — Renvoie les textes non vides des étiquettes, HTML, les champs de saisie et les étiquettes des commutateurs Gump du serveur.
- [UO.GetHidden](FR-UO-Commands-11#entry-api-uo-gethidden) — Teste la furtivité du personnage.
- [UO.GetHP](FR-UO-Commands-11#entry-api-uo-gethp) — Lit l’état de santé actuel à partir du modèle local.
- [UO.GetIgnoreList](FR-UO-Commands-11#entry-api-uo-getignorelist) — Affiche le ID spécifique ajouté au filtre serial via Ignore.
- [UO.GetInfo](FR-UO-Commands-11#entry-api-uo-getinfo) — Renvoie le nom du caractère uniquement pour le sélecteur de caractère exact.
- [UO.GetInt](FR-UO-Commands-11#entry-api-uo-getint) — Lit l'intelligence actuelle (Intelligence, INT) du personnage.
- [UO.GetIntelligence](FR-UO-Commands-11#entry-api-uo-getintelligence) — Lit l'intelligence actuelle (Intelligence, INT) du personnage.
- [UO.GetJournal](FR-UO-Commands-11#entry-api-uo-getjournal) — Lit le texte d'une ligne à l'index actuel et sélectionne cette entrée pour GetFoundedText/Line*.
- [UO.GetJournalColor](FR-UO-Commands-11#entry-api-uo-getjournalcolor) — Lit le champ hue de la ligne à l'index actuel sans modifier l'entrée sélectionnée.
- [UO.GetJournalSerial](FR-UO-Commands-11#entry-api-uo-getjournalserial) — Lit le champ serial de la ligne à l'index actuel sans modifier l'entrée sélectionnée.
- [UO.GetLandscapeTile](FR-UO-Commands-11#entry-api-uo-getlandscapetile) — Lit le terrain d'une cellule de la carte actuelle.
- [UO.GetLandTileAt](FR-UO-Commands-11#entry-api-uo-getlandtileat) — Renvoie l'enregistrement foncier étendu de la cellule sélectionnée.
- [UO.GetLandTileData](FR-UO-Commands-11#entry-api-uo-getlandtiledata) — Lit l'enregistrement de référence foncière étendu à partir des données de tuiles.
- [UO.GetLandTilesArray](FR-UO-Commands-11#entry-api-uo-getlandtilesarray) — Recherche les tuiles de terrain à graphic/type dans un rectangle.
- [UO.GetLandTilesArrayEx](FR-UO-Commands-11#entry-api-uo-getlandtilesarrayex) — Recherche les tuiles de terrain à graphic/type dans un rectangle.
- [UO.GetLastMenuItems](FR-UO-Commands-11#entry-api-uo-getlastmenuitems) — Lit les éléments de l'ancien menu du serveur déjà ouvert.
- [UO.GetLayer](FR-UO-Commands-11#entry-api-uo-getlayer) — Lit le nom de la couche d’équipement occupée par un objet.
- [UO.GetLayerCount](FR-UO-Commands-11#entry-api-uo-getlayercount) — Compte les enregistrements de géométrie non terrestre dans une cellule.
- [UO.GetLife](FR-UO-Commands-11#entry-api-uo-getlife) — Lit l’état de santé actuel à partir du modèle local.
- [UO.GetLocked](FR-UO-Commands-11#entry-api-uo-getlocked) — Vérifie la paralysie mobile.
- [UO.GetLuck](FR-UO-Commands-11#entry-api-uo-getluck) — Lit le compteur de statut de votre personnage : points de chance.
- [UO.GetMana](FR-UO-Commands-11#entry-api-uo-getmana) — Lit le mana actuel du modèle local.
- [UO.GetMapCell](FR-UO-Commands-11#entry-api-uo-getmapcell) — Lit graphic, les drapeaux de hauteur et de terre dans une case de la carte.
- [UO.GetMaxHP](FR-UO-Commands-11#entry-api-uo-getmaxhp) — Lit la santé maximale du modèle local.
- [UO.GetMaxLife](FR-UO-Commands-11#entry-api-uo-getmaxlife) — Lit la santé maximale du modèle local.
- [UO.GetMaxMana](FR-UO-Commands-11#entry-api-uo-getmaxmana) — Lit le mana maximum du modèle local.
- [UO.GetMaxStam](FR-UO-Commands-12#entry-api-uo-getmaxstam) — Lit l'endurance maximale du modèle local.
- [UO.GetMaxStamina](FR-UO-Commands-12#entry-api-uo-getmaxstamina) — Lit l'endurance maximale du modèle local.
- [UO.GetMaxWeight](FR-UO-Commands-12#entry-api-uo-getmaxweight) — Lit le compteur de statut de votre personnage : poids maximum en pierres.
- [UO.GetMenuItems](FR-UO-Commands-12#entry-api-uo-getmenuitems) — Lit les éléments de l'ancien menu du serveur déjà ouvert.
- [UO.GetMenuItemsEx](FR-UO-Commands-12#entry-api-uo-getmenuitemsex) — Lit les éléments de l'ancien menu du serveur déjà ouvert.
- [UO.GetMobile](FR-UO-Commands-12#entry-api-uo-getmobile) — Collecte un enregistrement compact des propriétés une par une ID.
- [UO.GetMobiles](FR-UO-Commands-12#entry-api-uo-getmobiles) — Obtient un tableau ID de caractères chargés correspondants/NPC.
- [UO.GetMultiAllParts](FR-UO-Commands-12#entry-api-uo-getmultiallparts) — Lit les enregistrements d'un composant d'une maison.
- [UO.GetMultiPartsAtPosition](FR-UO-Commands-12#entry-api-uo-getmultipartsatposition) — Lit les composants des maisons dans la cellule mondiale spécifiée.
- [UO.GetMultis](FR-UO-Commands-12#entry-api-uo-getmultis) — Liste des objets chargés reconnus par le client comme home/multi.
- [UO.GetName](FR-UO-Commands-12#entry-api-uo-getname) — Lit le nom d'un élément ou d'un personnage connu du client.
- [UO.GetNextStepZ](FR-UO-Commands-12#entry-api-uo-getnextstepz) — Calcule la hauteur estimée de la prochaine marche dans la direction spécifiée.
- [UO.GetNotoriety](FR-UO-Commands-12#entry-api-uo-getnotoriety) — Lit la réputation du personnage à partir du modèle client.
- [UO.GetParalisa](FR-UO-Commands-12#entry-api-uo-getparalisa) — Vérifie l'indicateur de paralysie du personnage connu du client.
- [UO.GetParalysed](FR-UO-Commands-12#entry-api-uo-getparalysed) — Vérifie l'indicateur de paralysie du personnage connu du client.
- [UO.GetParalyzed](FR-UO-Commands-12#entry-api-uo-getparalyzed) — Vérifie l'indicateur de paralysie du personnage connu du client.
- [UO.GetParent](FR-UO-Commands-12#entry-api-uo-getparent) — Lit le parent immédiat de l'élément.
- [UO.GetPathArray](FR-UO-Commands-12#entry-api-uo-getpatharray) — Renvoie le chemin depuis la position actuelle du personnage vers X/Y sans effectuer de déplacement.
- [UO.GetPathArray3D](FR-UO-Commands-12#entry-api-uo-getpatharray3d) — Calcule un tableau du chemin complet entre deux points dans le monde avec contrôle de la hauteur et filtres supplémentaires.
- [UO.GetPauseScriptOnDisconnectStatus](FR-UO-Commands-12#entry-api-uo-getpausescriptondisconnectstatus) — Lit la règle de pause à la déconnexion du propriétaire de l'exécution C# courante.
- [UO.GetPetsCurrent](FR-UO-Commands-12#entry-api-uo-getpetscurrent) — Aide à décider à l'avance si le personnage dispose de suffisamment d'espace pour la prochaine créature apprivoisée ou invoquée.
- [UO.GetPetsMax](FR-UO-Commands-12#entry-api-uo-getpetsmax) — Aide à décider à l'avance si le personnage dispose de suffisamment d'espace pour la prochaine créature apprivoisée ou invoquée.
- [UO.GetPhysicalResist](FR-UO-Commands-13#entry-api-uo-getphysicalresist) — Lit le champ de résistance du personnage actuel : armure physique/résistance.
- [UO.GetPing](FR-UO-Commands-13#entry-api-uo-getping) — Lit le délai de réponse du serveur de jeu. Sans argument, utilise la dernière dimension ; avec un délai d'attente demande une nouvelle réponse.
- [UO.GetPlayerStatusText](FR-UO-Commands-13#entry-api-uo-getplayerstatustext) — Génère un court texte du nom et de la santé de l'objet.
- [UO.GetPoisoned](FR-UO-Commands-13#entry-api-uo-getpoisoned) — Vérifie l'empoisonnement du personnage.
- [UO.GetPoisonResist](FR-UO-Commands-13#entry-api-uo-getpoisonresist) — Lit le champ de résistance du personnage actuel : poison.
- [UO.GetPrice](FR-UO-Commands-13#entry-api-uo-getprice) — Lit le Item.Price connu du client pour l'article serial.
- [UO.GetProfile](FR-UO-Commands-13#entry-api-uo-getprofile) — Lit la description du caractère public que le serveur envoie pour la fenêtre Profil.
- [UO.GetQuantity](FR-UO-Commands-13#entry-api-uo-getquantity) — Lit le nombre d'unités dans une pile d'éléments.
- [UO.GetQuestArrow](FR-UO-Commands-13#entry-api-uo-getquestarrow) — Lit la position de la flèche de la tâche serveur. Permet au script de savoir où pointe la flèche reçue du serveur ; Elle ne lit pas la commande Track.
- [UO.GetRace](FR-UO-Commands-13#entry-api-uo-getrace) — Lit la race du personnage à partir du modèle client.
- [UO.GetResist](FR-UO-Commands-13#entry-api-uo-getresist) — Lit l'une des résistances de votre personnage à l'aide d'un sélecteur numérique ou de chaîne.
- [UO.GetResistCold](FR-UO-Commands-13#entry-api-uo-getresistcold) — Lit le champ de résistance du personnage actuel : froid.
- [UO.GetResistEnergy](FR-UO-Commands-13#entry-api-uo-getresistenergy) — Lit le champ de résistance du personnage actuel : énergie.
- [UO.GetResistFire](FR-UO-Commands-13#entry-api-uo-getresistfire) — Lit le champ de résistance du personnage actuel : le feu.
- [UO.GetResistPhysical](FR-UO-Commands-13#entry-api-uo-getresistphysical) — Lit le champ de résistance du personnage actuel : armure physique/résistance.
- [UO.GetResistPoison](FR-UO-Commands-13#entry-api-uo-getresistpoison) — Lit le champ de résistance du personnage actuel : poison.
- [UO.GetRun](FR-UO-Commands-13#entry-api-uo-getrun) — Vérifie le drapeau en marche dans la dernière direction connue du mobile.
- [UO.GetRunMountTimer](FR-UO-Commands-13#entry-api-uo-getrunmounttimer) — Affiche l'intervalle configuré d'un pas de course d'un cheval en millisecondes. Utile pour vérifier le mode, estimer le timing et enregistrer le réglage avant de ralentir temporairement.
- [UO.GetRunUnMountTimer](FR-UO-Commands-13#entry-api-uo-getrununmounttimer) — Affiche l'intervalle configuré d'un pas de marche en millisecondes. Utile pour vérifier le mode, estimer le timing et enregistrer le réglage avant de ralentir temporairement.
- [UO.GetScriptName](FR-UO-Commands-13#entry-api-uo-getscriptname) — Lit le nom d’affichage de l’exécution active.
- [UO.GetScriptPath](FR-UO-Commands-13#entry-api-uo-getscriptpath) — Lit le chemin du fichier source de démarrage actif.
- [UO.GetScriptsCount](FR-UO-Commands-13#entry-api-uo-getscriptscount) — Compte les exécutions actives dans ce client.
- [UO.GetScriptsList](FR-UO-Commands-13#entry-api-uo-getscriptslist) — Renvoie les index de script numériques actuels.
- [UO.GetScriptState](FR-UO-Commands-13#entry-api-uo-getscriptstate) — Lit l'état d'exécution par index.
- [UO.GetSerial](FR-UO-Commands-13#entry-api-uo-getserial) — Résout le nom de l'objet en son serial et formate serial sous forme de chaîne hexadécimale.
- [UO.GetSex](FR-UO-Commands-13#entry-api-uo-getsex) — Lit le code de sexe et de race à partir du modèle client.
- [UO.GetShopList](FR-UO-Commands-14#entry-api-uo-getshoplist) — Lit les produits de la dernière offre active du vendeur NPC. Vous permet de vérifier le type, la quantité et le prix avant d'acheter ou de vendre.
- [UO.GetSkillCap](FR-UO-Commands-14#entry-api-uo-getskillcap) — Lit la limite de compétences reçue du serveur.
- [UO.GetSkillCurrentValue](FR-UO-Commands-14#entry-api-uo-getskillcurrentvalue) — Lit la valeur effective de la compétence avec les modificateurs.
- [UO.GetSkillLockState](FR-UO-Commands-14#entry-api-uo-getskilllockstate) — Lit le mode de changement de compétence locale.
- [UO.GetSkillValue](FR-UO-Commands-14#entry-api-uo-getskillvalue) — Lit la valeur de base de la compétence sans modificateurs.
- [UO.GetStam](FR-UO-Commands-14#entry-api-uo-getstam) — Lit l'endurance actuelle du modèle local.
- [UO.GetStamina](FR-UO-Commands-14#entry-api-uo-getstamina) — Lit l'endurance actuelle du modèle local.
- [UO.GetStaticArt](FR-UO-Commands-14#entry-api-uo-getstaticart) — Obtient une seule image graphique à partir des fichiers graphiques Ultima Online installés et la renvoie en mémoire au format BMP.
- [UO.GetStaticTileAt](FR-UO-Commands-14#entry-api-uo-getstatictileat) — Renvoie un enregistrement étendu d'un enregistrement au-dessus du sol de la cellule sélectionnée.
- [UO.GetStaticTileData](FR-UO-Commands-14#entry-api-uo-getstatictiledata) — Lit l'entrée de référence étendue statique graphic à partir de TileData.
- [UO.GetStaticTiles](FR-UO-Commands-14#entry-api-uo-getstatictiles) — Lit les entrées au-dessus du sol dans une cellule de la carte actuelle.
- [UO.GetStaticTilesArray](FR-UO-Commands-14#entry-api-uo-getstatictilesarray) — Recherche les entrées Statique/Multi/Item par graphic/type dans un rectangle.
- [UO.GetStaticTilesArrayEx](FR-UO-Commands-14#entry-api-uo-getstatictilesarrayex) — Recherche les entrées Statique/Multi/Item par graphic/type dans un rectangle.
- [UO.GetStatLockState](FR-UO-Commands-14#entry-api-uo-getstatlockstate) — Lit le mode de changement des caractéristiques locales.
- [UO.GetStatus](FR-UO-Commands-14#entry-api-uo-getstatus) — Envoie une requête au serveur pour l'état du mobile spécifié.
- [UO.GetStr](FR-UO-Commands-14#entry-api-uo-getstr) — Lit la puissance actuelle (Strength, Str) du personnage.
- [UO.GetStrength](FR-UO-Commands-14#entry-api-uo-getstrength) — Lit la puissance actuelle (Strength, Str) du personnage.
- [UO.GetSurfaceZ](FR-UO-Commands-14#entry-api-uo-getsurfacez) — Lit la hauteur moyenne de la surface du sol dans une cellule.
- [UO.GetTileFlags](FR-UO-Commands-14#entry-api-uo-gettileflags) — Lit le masque de bits de propriété graphic à partir de l'entrée de données de tuile.
- [UO.GetTileHeight](FR-UO-Commands-14#entry-api-uo-gettileheight) — Lit la hauteur graphic à partir de l'entrée de données de tuile.
- [UO.GetTileLayer](FR-UO-Commands-14#entry-api-uo-gettilelayer) — Lit le numéro de couche d'équipement à partir de l'entrée de données de tuile.
- [UO.GetTileName](FR-UO-Commands-14#entry-api-uo-gettilename) — Lit le nom graphic à partir de l'entrée de données de tuile.
- [UO.GetTileXYM](FR-UO-Commands-14#entry-api-uo-gettilexym) — Lit le graphic ID correspondant à partir de la chaîne d'objets de la cellule de la carte de jeu actuellement chargée.
- [UO.GetTitle](FR-UO-Commands-14#entry-api-uo-gettitle) — Lit le titre du personnage connu du client : par exemple, profession ou signature après le nom.
- [UO.GetTooltip](FR-UO-Commands-14#entry-api-uo-gettooltip) — Lit le texte des propriétés de l'objet fini à partir de OPL. GetTooltip et GetCliloc sont des synonymes.
- [UO.GetTooltipRec](FR-UO-Commands-14#entry-api-uo-gettooltiprec) — Lit les propriétés structurées : cliloc ID et les paramètres de chaque entrée OPL.
- [UO.GetTradeContainer](FR-UO-Commands-15#entry-api-uo-gettradecontainer) — Renvoie le numérique serial de l'un des deux conteneurs d'échange.
- [UO.GetTradeOpponent](FR-UO-Commands-15#entry-api-uo-gettradeopponent) — Renvoie le numérique serial du caractère partenaire.
- [UO.GetTradeOpponentName](FR-UO-Commands-15#entry-api-uo-gettradeopponentname) — Renvoie le nom du partenaire reçu ainsi que la fenêtre d'échange.
- [UO.GetType](FR-UO-Commands-15#entry-api-uo-gettype) — Lit le numérique graphic d'un élément ou body d'un caractère.
- [UO.GetUserCodepage](FR-UO-Commands-15#entry-api-uo-getusercodepage) — Renvoie Encoding.Default.CodePage sans lire les paramètres de profil.
- [UO.GetUserStatic](FR-UO-Commands-15#entry-api-uo-getuserstatic) — Lit un enregistrement statique utilisateur enregistré.
- [UO.GetUserStatics](FR-UO-Commands-15#entry-api-uo-getuserstatics) — Lit l'état.UserStatics.
- [UO.GetWalkMountTimer](FR-UO-Commands-15#entry-api-uo-getwalkmounttimer) — Affiche l'intervalle configuré d'un pas de marche à cheval en millisecondes. Utile pour vérifier le mode, estimer le timing et enregistrer le réglage avant de ralentir temporairement.
- [UO.GetWalkUnmountTimer](FR-UO-Commands-15#entry-api-uo-getwalkunmounttimer) — Affiche l'intervalle configuré d'un pas de marche en millisecondes. Utile pour vérifier le mode, estimer le timing et enregistrer le réglage avant de ralentir temporairement.
- [UO.GetWeaponAbilities](FR-UO-Commands-15#entry-api-uo-getweaponabilities) — Bridge lit Player.Abilities, applique ((byte)valeur & 0x7F), stocke ID positif dans l'ordre d'origine.
- [UO.GetWeight](FR-UO-Commands-15#entry-api-uo-getweight) — Lit le compteur de statut de votre personnage : poids actuel en pierres.
- [UO.GetWord](FR-UO-Commands-15#entry-api-uo-getword) — Obtient un seul mot ou champ à partir du texte. Utile pour analyser les coordonnées, une liste de priorités ou les paramètres de script enregistrés.
- [UO.GetWordCount](FR-UO-Commands-15#entry-api-uo-getwordcount) — Compte les champs de texte non vides. Vous permet de vérifier le nombre de coordonnées avant l'analyse et de déterminer les limites d'énumération de la liste.
- [UO.GetWorldCell](FR-UO-Commands-15#entry-api-uo-getworldcell) — Lit les enregistrements au sol étendus, les enregistrements en surface et les éléments du monde chargés dans la zone sélectionnée.
- [UO.GetWorldItems](FR-UO-Commands-15#entry-api-uo-getworlditems) — Renvoie un tableau ID d'éléments du monde ou du conteneur sélectionné.
- [UO.GetWorldNum](FR-UO-Commands-15#entry-api-uo-getworldnum) — Lit le numéro de carte actuel à partir du modèle client.
- [UO.GetWorldTilesArray](FR-UO-Commands-15#entry-api-uo-getworldtilesarray) — Lit les enregistrements au sol étendus, les enregistrements en surface et les éléments du monde chargés dans la zone sélectionnée.
- [UO.GetX](FR-UO-Commands-15#entry-api-uo-getx) — Lit le champ X de l'objet chargé ou du caractère actuel.
- [UO.GetY](FR-UO-Commands-15#entry-api-uo-gety) — Lit le champ Y de l'objet chargé ou du caractère actuel.
- [UO.GetYellowBar](FR-UO-Commands-15#entry-api-uo-getyellowbar) — Vérifie le mobile du drapeau de la barre de santé jaune.
- [UO.GetZ](FR-UO-Commands-15#entry-api-uo-getz) — Lit le champ Z de l'objet chargé ou du caractère actuel.
- [UO.GListClear](FR-UO-Commands-09#entry-api-uo-glistclear) — Efface toute la liste temporaire avant une nouvelle série d'actions.
- [UO.GListGet](FR-UO-Commands-09#entry-api-uo-glistget) — Lit une valeur dans une liste temporaire par nom de règle ou de compteur.
- [UO.GListPosName](FR-UO-Commands-09#entry-api-uo-glistposname) — Lit le nom de l'enregistrement par sa position pour énumérer les règles.
- [UO.GListPosValue](FR-UO-Commands-09#entry-api-uo-glistposvalue) — Lit la valeur d'une entrée par position, telle que graphic, à partir d'une liste pré-remplie.
- [UO.GListSet](FR-UO-Commands-09#entry-api-uo-glistset) — Écrit une valeur nommée dans une liste temporaire : par exemple, graphic règles de butin ou compteur d'objets traités.
- [UO.GListSize](FR-UO-Commands-09#entry-api-uo-glistsize) — Compte les entrées nommées dans une liste temporaire pour vérifier le vide ou limiter la force brute.
- [UO.GlobalChatActiveChannel](FR-UO-Commands-15#entry-api-uo-globalchatactivechannel) — Lit ChatManager.CurrentChannelName.
- [UO.GlobalChatChannelsList](FR-UO-Commands-15#entry-api-uo-globalchatchannelslist) — Bridge renvoie ChatManager.Channels.Keys.OrderBy(nom => nom).
- [UO.GlobalChatJoinChannel](FR-UO-Commands-15#entry-api-uo-globalchatjoinchannel) — Demande l’entrée dans le canal de discussion mondial.
- [UO.GlobalChatLeaveChannel](FR-UO-Commands-15#entry-api-uo-globalchatleavechannel) — Demande de quitter le canal de discussion mondial.
- [UO.GlobalChatSendMsg](FR-UO-Commands-15#entry-api-uo-globalchatsendmsg) — Envoie un message au chat global.
- [UO.Gold](FR-UO-Commands-15#entry-api-uo-gold) — Lit la quantité d'or à partir du statut actuel du personnage.
- [UO.Grab](FR-UO-Commands-16#entry-api-uo-grab) — Transfère un élément vers le conteneur spécifié/récepteur ou ouvre la sélection d'éléments.
- [UO.Ground](FR-UO-Commands-16#entry-api-uo-ground) — Renvoie un indicatif de terrain spécial pour le paramètre de conteneur de recherche ou la destination de transfert.
- [UO.GumpAutoCheckBox](FR-UO-Commands-16#entry-api-uo-gumpautocheckbox) — Définit la valeur de l'élément une fois dans le premier Gump de serveur approprié ; si l'élément n'existe pas encore, enregistre l'attente.
- [UO.GumpAutoRadiobutton](FR-UO-Commands-16#entry-api-uo-gumpautoradiobutton) — Définit la valeur de l'élément une fois dans le premier Gump de serveur approprié ; si l'élément n'existe pas encore, enregistre l'attente.
- [UO.GumpAutoTextEntry](FR-UO-Commands-16#entry-api-uo-gumpautotextentry) — Définit la valeur de l'élément une fois dans le premier Gump de serveur approprié ; si l'élément n'existe pas encore, enregistre l'attente.
- [UO.GumpExists](FR-UO-Commands-16#entry-api-uo-gumpexists) — Vérifie la présence d'un serveur Gump à l'aide d'un sélecteur ou de la paire exacte serial/GumpID.
- [UO.GumpObject](FR-UO-Commands-16#entry-api-uo-gumpobject) — Sélectionne un serveur Gump existant pour les appels ultérieurs.

<a name="uo-letter-h"></a>

## H

- [UO.Help](FR-UO-Commands-16#entry-api-uo-help) — Affiche une aide locale sur C# Scripts IDE.
- [UO.HelpRequest](FR-UO-Commands-16#entry-api-uo-helprequest) — Demande le menu d'aide du serveur.
- [UO.Hex2Int](FR-UO-Commands-16#entry-api-uo-hex2int) — Convertit une valeur numérique ou un texte numérique en int.
- [UO.Hidden](FR-UO-Commands-16#entry-api-uo-hidden) — Teste la furtivité du personnage.
- [UO.Hide](FR-API-UO-Hide) — Hide masque localement un objet chargé sans utiliser Hiding.
- [UO.HighJournal](FR-UO-Commands-16#entry-api-uo-highjournal) — Renvoie l'index de journal maximum disponible.
- [UO.HP](FR-UO-Commands-16#entry-api-uo-hp) — Lit l’état de santé actuel à partir du modèle local.
- [UO.HTTP_Body](FR-UO-Commands-16#entry-api-uo-http_body) — Lit le texte de la dernière réponse HTTP de ce script.
- [UO.HTTP_Get](FR-UO-Commands-16#entry-api-uo-http_get) — Charge les données sur HTTP/HTTPS. Convient pour lire les paramètres de votre service ou recevoir un fichier ; ne gère pas la connexion du jeu et n'exécute pas le code téléchargé.
- [UO.HTTP_Header](FR-UO-Commands-16#entry-api-uo-http_header) — Lit les en-têtes de la dernière réponse HTTP de ce script : par exemple, Content-Type, pour connaître le format de données déclaré.
- [UO.HTTP_Post](FR-UO-Commands-16#entry-api-uo-http_post) — Envoie un texte à son service HTTP en utilisant la méthode POST et renvoie le texte de réponse.

<a name="uo-letter-i"></a>

## I

- [UO.Ignore](FR-UO-Commands-16#entry-api-uo-ignore) — Ajoute ou supprime serial de la liste des ignorés de recherche normale.
- [UO.IgnoreDistanceCheck](FR-UO-Commands-16#entry-api-uo-ignoredistancecheck) — Lire sans argument ; modifier avec un argument — désactivation de la vérification locale de distance.
- [UO.IgnoreOff](FR-UO-Commands-16#entry-api-uo-ignoreoff) — Supprime un serial de la liste des ignorés normaux.
- [UO.IgnoreReset](FR-UO-Commands-16#entry-api-uo-ignorereset) — Efface la liste normale des serial ignorés.
- [UO.IgnoreStaminaCheck](FR-UO-Commands-16#entry-api-uo-ignorestaminacheck) — Lire sans argument ; modifier avec un argument — désactivation du seuil local d’endurance.
- [UO.Info](FR-API-UO-Info) — Affiche les données d’un objet ou d’une créature chargée. Un script reçoit le rapport sous forme de texte.
- [UO.InfoColor](FR-API-UO-InfoColor) — Indique la couleur d’un objet ou d’un personnage. Sans argument, le chat demande une cible et le script lit la dernière.
- [UO.InfoFindList](FR-API-UO-InfoFindList) — Affiche les entrées de la liste de recherche et leur nombre.
- [UO.InfoGump](FR-API-UO-InfoGump) — Inspecte une fenêtre ouverte par ID ou indice. Sans argument, sélectionne la dernière.
- [UO.InfoGumps](FR-API-UO-InfoGumps) — Énumère les fenêtres de jeu ouvertes.
- [UO.InfoTile](FR-API-UO-InfoTile) — Indique les propriétés d’une case. Sans argument, un script lit la case sous le personnage.
- [UO.Inj2EUO](FR-UO-Commands-16#entry-api-uo-inj2euo) — Encode le numéro de bit 32 serial avec les lettres A..Z pour EasyUO.
- [UO.InJournal](FR-UO-Commands-16#entry-api-uo-injournal) — Recherche un message dans le journal local et enregistre l'enregistrement trouvé avec ses champs.
- [UO.InJournalBetweenTimes](FR-UO-Commands-16#entry-api-uo-injournalbetweentimes) — Recherche une chaîne entre deux horodatages d'exécution et stocke l'entrée correspondante la plus récente.
- [UO.InParty](FR-UO-Commands-16#entry-api-uo-inparty) — Vérifie la présence d'un groupe actuel en fonction du statut de partie du client.
- [UO.Int](FR-UO-Commands-16#entry-api-uo-int) — Lit l'intelligence actuelle (Intelligence, INT) du personnage.
- [UO.Int2Hex](FR-UO-Commands-17#entry-api-uo-int2hex) — Formate int sous forme de chaîne hexadécimale serial.
- [UO.Intelligence](FR-UO-Commands-17#entry-api-uo-intelligence) — Lit l'intelligence actuelle (Intelligence, INT) du personnage.
- [UO.InviteToParty](FR-UO-Commands-17#entry-api-uo-invitetoparty) — Demande une invitation pour qu'un personnage rejoigne le groupe.
- [UO.IsActiveSpellAbility](FR-UO-Commands-17#entry-api-uo-isactivespellability) — Vérifie si le serveur a signalé l'état actif de la capacité/du sort sélectionné. Utile avant de réactiver une capacité canalisée. Il n'allume rien, ne lance ni ne sélectionne de cible.
- [UO.IsAlive](FR-UO-Commands-17#entry-api-uo-isalive) — Vérifie la présence d'un objet sans signe de mort.
- [UO.IsContainer](FR-UO-Commands-17#entry-api-uo-iscontainer) — Vérifie l'indicateur Conteneur dans les données de tuile du type graphique de l'élément chargé.
- [UO.IsDead](FR-UO-Commands-17#entry-api-uo-isdead) — Vérifie la mort du personnage.
- [UO.IsFemale](FR-UO-Commands-17#entry-api-uo-isfemale) — Vérifie le signe du sexe féminin mobile.
- [UO.IsFlying](FR-UO-Commands-17#entry-api-uo-isflying) — Vérifie si le personnage vole actuellement.
- [UO.IsFrozen](FR-UO-Commands-17#entry-api-uo-isfrozen) — Vérifie l'indicateur de paralysie du personnage connu du client.
- [UO.IsGump](FR-UO-Commands-17#entry-api-uo-isgump) — Vérifie s'il existe au moins un serveur Gump actif.
- [UO.IsGumpCanBeClosed](FR-UO-Commands-17#entry-api-uo-isgumpcanbeclosed) — Vérifie si la fermeture locale par clic droit du serveur Gump est autorisée.
- [UO.IsHidden](FR-UO-Commands-17#entry-api-uo-ishidden) — Teste la furtivité du personnage.
- [UO.IsHouse](FR-UO-Commands-17#entry-api-uo-ishouse) — Vérifie le drapeau multi pour un objet chargé : une maison, un navire ou une autre structure multi-tuiles.
- [UO.IsMineTile](FR-UO-Commands-17#entry-api-uo-isminetile) — Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.
- [UO.IsMovable](FR-UO-Commands-17#entry-api-uo-ismovable) — Vérifie les signes locaux de portabilité d'un élément connu à l'aide des règles de sélection Classic UO.
- [UO.IsMoving](FR-UO-Commands-17#entry-api-uo-ismoving) — Lit le déplacement actuel du personnage sur la carte du client.
- [UO.IsNPC](FR-UO-Commands-17#entry-api-uo-isnpc-explicit) — Vérifie si l’ID désigne une créature ou un joueur chargé.
- [UO.IsNpc](FR-UO-Commands-17#entry-api-uo-isnpc) — Vérifie si une créature ou un joueur est chargé. Sans argument, vérifie votre personnage.
- [UO.IsObjectExists](FR-UO-Commands-17#entry-api-uo-isobjectexists) — Vérifie la présence d'un objet non supprimé dans le monde local du client.
- [UO.IsOnline](FR-UO-Commands-17#entry-api-uo-isonline) — Vérifie si la session en cours est dans le monde du jeu et si sa connexion au jeu est ouverte. À utiliser avant une action de personnage ou en attendant l'entrée.
- [UO.IsParalysed](FR-UO-Commands-17#entry-api-uo-isparalysed) — Vérifie l'indicateur de paralysie du personnage connu du client.
- [UO.IsParalyzed](FR-UO-Commands-17#entry-api-uo-isparalyzed) — Vérifie l'indicateur de paralysie du personnage connu du client.
- [UO.IsPoisoned](FR-UO-Commands-17#entry-api-uo-ispoisoned) — Vérifie l'empoisonnement du personnage.
- [UO.IsRunning](FR-UO-Commands-17#entry-api-uo-isrunning) — Vérifie le drapeau en marche dans la dernière direction connue du mobile.
- [UO.IsTrade](FR-UO-Commands-17#entry-api-uo-istrade) — Vérifie une fenêtre d’échange sécurisée ouverte.
- [UO.IsTreeTile](FR-UO-Commands-17#entry-api-uo-istreetile) — Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.
- [UO.IsWaitTargetActive](FR-UO-Commands-18#entry-api-uo-iswaittargetactive) — Vérifie si les réponses préparées restent dans la file d'attente cible.
- [UO.IsWarMode](FR-UO-Commands-18#entry-api-uo-iswarmode) — Vérifie la position de combat du mobile.
- [UO.IsWaterTile](FR-UO-Commands-18#entry-api-uo-iswatertile) — Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.
- [UO.IsWorldCellPassable](FR-UO-Commands-18#entry-api-uo-isworldcellpassable) — Vérifie une transition vers une cellule mondiale adjacente et renvoie le drapeau praticable ainsi que la hauteur.
- [UO.IsYellowHits](FR-UO-Commands-18#entry-api-uo-isyellowhits) — Vérifie le mobile du drapeau de la barre de santé jaune.

<a name="uo-letter-j"></a>

## J

- [UO.Journal](FR-UO-Commands-18#entry-api-uo-journal) — Lit le texte d'une ligne à l'index actuel et sélectionne cette entrée pour GetFoundedText/Line*.
- [UO.JournalColor](FR-UO-Commands-18#entry-api-uo-journalcolor) — Lit le champ hue de la ligne à l'index actuel sans modifier l'entrée sélectionnée.
- [UO.JournalSerial](FR-UO-Commands-18#entry-api-uo-journalserial) — Lit le champ serial de la ligne à l'index actuel sans modifier l'entrée sélectionnée.
- [UO.JournalTimer](FR-UO-Commands-18#entry-api-uo-journaltimer) — Lit le champ d'horodatage d'une ligne à l'index actuel sans modifier l'entrée sélectionnée.

<a name="uo-letter-k"></a>

## K

- [UO.KeepGumpOpen](FR-UO-Commands-18#entry-api-uo-keepgumpopen) — maintien d’une fenêtre de jeu ouverte.
- [UO.KeyPress](FR-UO-Commands-18#entry-api-uo-keypress) — Synthétise une ou plusieurs pressions de touches virtuelles.

<a name="uo-letter-l"></a>

## L

- [UO.LastAttack](FR-API-UO-LastAttack) — Lit serial de la dernière cible d'attaque.
- [UO.LastContainer](FR-API-UO-LastContainer) — Lit serial du dernier conteneur.
- [UO.LastGump](FR-UO-Commands-18#entry-api-uo-lastgump) — Lit un champ du serveur Gump sélectionné. Utilise la fenêtre sélectionnée par ce script ou le dernier élément de la liste courante.
- [UO.LastJournalMessage](FR-UO-Commands-18#entry-api-uo-lastjournalmessage) — Lit le texte de la dernière entrée du journal local.
- [UO.LastMessage](FR-UO-Commands-18#entry-api-uo-lastmessage) — Lit le texte de la dernière entrée du journal local.
- [UO.LastObject](FR-API-UO-LastObject) — Lit serial du dernier objet utilisé.
- [UO.LastStatus](FR-UO-Commands-18#entry-api-uo-laststatus) — Renvoie serial du dernier objet pour lequel le client a accepté le statut.
- [UO.LastStatusX](FR-UO-Commands-18#entry-api-uo-laststatusx) — Renvoie la coordonnée X stockée du dernier objet d'état accepté.
- [UO.LastStatusY](FR-UO-Commands-18#entry-api-uo-laststatusy) — Renvoie la coordonnée Y stockée du dernier objet d'état accepté.
- [UO.LastStepQUsedDoor](FR-UO-Commands-18#entry-api-uo-laststepquseddoor) — Lit ou modifie manuellement l'indicateur de tentative d'ouverture de porte de la dernière commande StepQ.
- [UO.LastTarget](FR-UO-Commands-18#entry-api-uo-lasttarget) — Lit serial du dernier objet cible enregistré.
- [UO.LastTargetX](FR-UO-Commands-18#entry-api-uo-lasttargetx) — Lit la coordonnée X enregistrée lorsque la dernière cible a été sélectionnée.
- [UO.LastTargetY](FR-UO-Commands-18#entry-api-uo-lasttargety) — Lit la coordonnée Y enregistrée lorsque la dernière cible a été sélectionnée.
- [UO.LastTile](FR-UO-Commands-18#entry-api-uo-lasttile) — Lit la dernière cible de tuile enregistrée.
- [UO.Launch](FR-UO-Commands-18#entry-api-uo-launch) — Lance un programme externe ou ouvre un document via Windows.
- [UO.LClick](FR-UO-Commands-18#entry-api-uo-lclick) — Synthétise un simple clic de souris : bouton gauche.
- [UO.LDblClick](FR-UO-Commands-18#entry-api-uo-ldblclick) — Synthétise un double clic de souris : bouton gauche.
- [UO.Life](FR-UO-Commands-18#entry-api-uo-life) — Lit l’état de santé actuel à partir du modèle local.
- [UO.Light](FR-UO-Commands-18#entry-api-uo-light) — Définit localement l’éclairage global du client.
- [UO.LimitMove](FR-API-UO-LimitMove) — UO.LimitMove() renvoie la distance maximale à la destination en cases.
- [UO.LineCount](FR-UO-Commands-18#entry-api-uo-linecount) — Lit le nombre de lignes correspondantes de la dernière recherche.
- [UO.LineID](FR-UO-Commands-18#entry-api-uo-lineid) — Renvoie le chiffre serial de l'auteur de l'entrée de journal sélectionnée.
- [UO.LineIndex](FR-UO-Commands-19#entry-api-uo-lineindex) — Renvoie l'index actuel de l'entrée sélectionnée, si elle est toujours stockée dans le journal.
- [UO.LineMsgType](FR-UO-Commands-19#entry-api-uo-linemsgtype) — Renvoie le type de message réseau de l'entrée de journal sélectionnée.
- [UO.LineName](FR-UO-Commands-19#entry-api-uo-linename) — Renvoie le nom de l'auteur de l'entrée de journal sélectionnée.
- [UO.LineTextColor](FR-UO-Commands-19#entry-api-uo-linetextcolor) — Renvoie la couleur numérique de l'entrée de journal sélectionnée.
- [UO.LineTextFont](FR-UO-Commands-19#entry-api-uo-linetextfont) — Renvoie la police de l'entrée de journal sélectionnée.
- [UO.LineTime](FR-UO-Commands-19#entry-api-uo-linetime) — Renvoie l'horodatage du calendrier de l'entrée de journal sélectionnée.
- [UO.LineType](FR-UO-Commands-19#entry-api-uo-linetype) — Renvoie la catégorie de texte de l'entrée de journal sélectionnée.
- [UO.LoadHotkeys](FR-UO-Commands-19#entry-api-uo-loadhotkeys) — Charge les macros et les raccourcis clavier enregistrés.
- [UO.LOSOptions](FR-UO-Commands-18#entry-api-uo-losoptions) — Lit ou enregistre le runtime du masque de paramètres local LOS.
- [UO.LowJournal](FR-UO-Commands-19#entry-api-uo-lowjournal) — Renvoie l'index de journal minimum disponible.
- [UO.Luck](FR-UO-Commands-19#entry-api-uo-luck) — Lit le compteur de statut de votre personnage : points de chance.

<a name="uo-letter-m"></a>

## M

- [UO.MakeFakeItem](FR-UO-Commands-19#entry-api-uo-makefakeitem) — Crée ou modifie uniquement un élément client local.
- [UO.Mana](FR-UO-Commands-19#entry-api-uo-mana) — Lit le mana actuel du modèle local.
- [UO.MassMove](FR-UO-Commands-19#entry-api-uo-massmove) — Permet un transfert de masse unique d'éléments du type sélectionné.
- [UO.MassPriceMove](FR-UO-Commands-19#entry-api-uo-masspricemove) — Permet le transfert de masse d'articles d'un TYPE avec tarification automatique dans l'inventaire de votre fournisseur.
- [UO.MaxHP](FR-UO-Commands-19#entry-api-uo-maxhp) — Lit la santé maximale du modèle local.
- [UO.MaxLife](FR-UO-Commands-19#entry-api-uo-maxlife) — Lit la santé maximale du modèle local.
- [UO.MaxMana](FR-UO-Commands-19#entry-api-uo-maxmana) — Lit le mana maximum du modèle local.
- [UO.MaxStam](FR-UO-Commands-19#entry-api-uo-maxstam) — Lit l'endurance maximale du modèle local.
- [UO.MaxStamina](FR-UO-Commands-19#entry-api-uo-maxstamina) — Lit l'endurance maximale du modèle local.
- [UO.MaxWeight](FR-UO-Commands-19#entry-api-uo-maxweight) — Lit le compteur de statut de votre personnage : poids maximum en pierres.
- [UO.MenuHookPresent](FR-UO-Commands-19#entry-api-uo-menuhookpresent) — `UO.MenuHookPresent()` retire les inscriptions expirées et renvoie `1` si le client possède une règle active, quel que soit son propriétaire, sinon `0`.
- [UO.MenuPresent](FR-UO-Commands-19#entry-api-uo-menupresent) — MenuPresent appelle directement WaitingMenu.
- [UO.Messenger](FR-UO-Commands-19#entry-api-uo-messenger) — Crée un objet pour les notifications textuelles et la réception de messages Telegram, Discord ou Viber.
- [UO.MFGI](FR-UO-Commands-19#entry-api-uo-mfgi) — Imprime la liste actuelle des résultats de recherche.
- [UO.MobileCanBeRenamed](FR-UO-Commands-20#entry-api-uo-mobilecanberenamed) — Vérifie le signe connu du client concernant la capacité de renommer le mobile.
- [UO.Morph](FR-UO-Commands-20#entry-api-uo-morph) — Modifie localement le graphic du personnage actuel.
- [UO.Mount](FR-API-UO-Mount) — Mount et Dismount envoient une requête d’utilisation sans double-clic manuel ni attaque en mode combat. int est le serial actuel de l’objet sur la couche Mount, pas un succès.
- [UO.Move](FR-API-UO-Move) — Lit le déplacement actuel du personnage sur la carte du client.
- [UO.moveBetweenTwoCorners](FR-UO-Commands-27#entry-api-uo-movebetweentwocorners) — Résolution diagonale avec deux carrés latéraux bloqués.
- [UO.MoveBoat](FR-UO-Commands-20#entry-api-uo-moveboat) — Demande la direction et la vitesse du bateau.
- [UO.moveCheckStamina](FR-UO-Commands-27#entry-api-uo-movecheckstamina) — endurance minimale de déplacement de cette exécution.
- [UO.moveExitOnDisconnect](FR-API-UO-moveExitOnDisconnect) — Arrêter/refuser le mouvement lorsque la connexion est déconnectée.
- [UO.moveHeuristicMult](FR-UO-Commands-27#entry-api-uo-moveheuristicmult) — Multiplicateur heuristique Pathfinder en pourcentage.
- [UO.moveHiddenObstacleRadius](FR-API-UO-moveHiddenObstacleRadius) — Lit ou règle le rayon de contournement des obstacles invisibles pour l’exécution en cours. La valeur initiale est de 10 cases.
- [UO.MoveItem](FR-UO-Commands-20#entry-api-uo-moveitem) — Transporte un objet/une pile spécifique par serial : capturé et déposé dans un conteneur ou sur le sol.
- [UO.MoveItems](FR-UO-Commands-20#entry-api-uo-moveitems) — Transfère tous les éléments appropriés directement d’un conteneur à un autre ou au sol.
- [UO.MoveOff](FR-UO-Commands-20#entry-api-uo-moveoff) — Modifie l'indicateur MoveEnabled dans l'état d'exécution. Il ne s'agit pas d'un verrouillage de caractères universel : MoveXYZ, Step et la souris ne sont pas contrôlés par ce flag.
- [UO.MoveOn](FR-UO-Commands-20#entry-api-uo-moveon) — Modifie l'indicateur MoveEnabled dans l'état d'exécution. Il ne s'agit pas d'un verrouillage de caractères universel : MoveXYZ, Step et la souris ne sont pas contrôlés par ce flag.
- [UO.moveOpenDoor](FR-UO-Commands-27#entry-api-uo-moveopendoor) — Tentatives d'ouvrir les portes dans le sens de la marche.
- [UO.MoverStop](FR-UO-Commands-20#entry-api-uo-moverstop) — Arrête l'itinéraire automatique de Pathfinder.
- [UO.moveThroughCorner](FR-UO-Commands-27#entry-api-uo-movethroughcorner) — Résolution de la diagonale entre les cellules avec une cellule latérale bloquée.
- [UO.moveThroughNPC](FR-UO-Commands-27#entry-api-uo-movethroughnpc) — Autoriser les tentatives de passage à travers les personnages.
- [UO.moveTurnCost](FR-UO-Commands-27#entry-api-uo-moveturncost) — Coût supplémentaire du changement de direction lors de la recherche d'un chemin.
- [UO.MoveXY](FR-API-UO-MoveXY) — Déplace le personnage vers X/Y avec cinq paramètres requis et attend le résultat.
- [UO.MoveXYZ](FR-API-UO-MoveXYZ) — Déplace le personnage vers un point du monde avec des tolérances horizontales et verticales distinctes.
- [UO.Moving](FR-UO-Commands-20#entry-api-uo-moving) — Lit le déplacement actuel du personnage sur la carte du client.
- [UO.Msg](FR-UO-Commands-20#entry-api-uo-msg) — Affiche un message local sur la progression du script ou la condition d'arrêt. Vous le voyez, pas les autres joueurs.

<a name="uo-letter-n"></a>

## N

- [UO.Name](FR-UO-Commands-20#entry-api-uo-name) — Lit le nom du personnage.
- [UO.Notoriety](FR-UO-Commands-20#entry-api-uo-notoriety) — Lit la réputation du personnage à partir du modèle client.
- [UO.NumGumpButton](FR-UO-Commands-20#entry-api-uo-numgumpbutton) — Active un bouton Gump de serveur existant en fonction de l'index de fenêtre strict et de l'ID de bouton exact.
- [UO.NumGumpCheckBox](FR-UO-Commands-20#entry-api-uo-numgumpcheckbox) — Définit l'état de l'indicateur dans le serveur Gump par index.
- [UO.NumGumpRadiobutton](FR-UO-Commands-20#entry-api-uo-numgumpradiobutton) — Définit l'état d'un bouton radio dans un serveur Gump par index.
- [UO.NumGumpTextEntry](FR-UO-Commands-20#entry-api-uo-numgumptextentry) — Définit le texte du champ de saisie dans le serveur Gump par index.

<a name="uo-letter-o"></a>

## O

- [UO.ObjAtLayer](FR-UO-Commands-20#entry-api-uo-objatlayer) — Trouve un élément sur la couche spécifiée de l'équipement de votre propre personnage.
- [UO.ObjAtLayerEx](FR-UO-Commands-20#entry-api-uo-objatlayerex) — Lit un élément/conteneur dans le calque spécifié pour le caractère chargé spécifié.
- [UO.ObstacleLookAhead](FR-UO-Commands-20#entry-api-uo-obstaclelookahead) — Lire sans argument ; modifier avec un argument — anticipation du trajet.
- [UO.ObstacleScanDistance](FR-UO-Commands-20#entry-api-uo-obstaclescandistance) — Lire sans argument ; modifier avec un argument — budget latéral de contournement.
- [UO.Online](FR-UO-Commands-20#entry-api-uo-online) — Vérifie si la session en cours est dans le monde du jeu et si sa connexion au jeu est ouverte. À utiliser avant une action de personnage ou en attendant l'entrée.
- [UO.OpenContainer](FR-API-UO-OpenContainer) — Demandes d'ouverture d'un conteneur.
- [UO.OpenDoor](FR-UO-Commands-20#entry-api-uo-opendoor) — Demande que la porte soit ouverte pour le personnage.
- [UO.OpenIDE](FR-API-UO-OpenIDE) — Bridge.OpenIDE prépare le chemin demandé, puis Invoke appelle BadNewbieScriptEditorGump.Open(_world,requested). Le script du fichier n'est pas exécuté par la commande OpenIDE.

<a name="uo-letter-p"></a>

## P

- [UO.Paralyzed](FR-UO-Commands-20#entry-api-uo-paralyzed) — Vérifie l'indicateur de paralysie du personnage connu du client.
- [UO.PartyAcceptInvite](FR-UO-Commands-20#entry-api-uo-partyacceptinvite) — Accepte l'invitation enregistrée au groupe.
- [UO.PartyCanLootMe](FR-UO-Commands-20#entry-api-uo-partycanlootme) — Change si les membres du groupe sont autorisés à retirer des objets d'un cadavre.
- [UO.PartyDeclineInvite](FR-UO-Commands-20#entry-api-uo-partydeclineinvite) — Refuse une invitation de groupe enregistrée.
- [UO.PartyLeave](FR-UO-Commands-20#entry-api-uo-partyleave) — Demande au personnage actuel de quitter le groupe.
- [UO.PartyMembersList](FR-UO-Commands-20#entry-api-uo-partymemberslist) — Bridge filtre les entrées Party.Members non vides et les stocke serial dans l'ordre de la liste.
- [UO.PartyPrivateMessageTo](FR-UO-Commands-20#entry-api-uo-partyprivatemessageto) — Envoie un message privé à un membre du groupe.
- [UO.PartySay](FR-UO-Commands-20#entry-api-uo-partysay) — Envoie un message à l'ensemble du groupe.
- [UO.PauseResumeScript](FR-API-UO-PauseResumeScript) — Active/désactive la pause manuelle d'une exécution active. Utilisez-le pour arrêter temporairement l'exploitation minière ou une autre procédure sans perdre sa progression actuelle.
- [UO.PauseScriptsOnDisconnect](FR-API-UO-PauseScriptsOnDisconnect) — Lire sans argument ; modifier avec un argument — pause après une perte de connexion.
- [UO.PetsCurrent](FR-UO-Commands-21#entry-api-uo-petscurrent) — Aide à décider à l'avance si le personnage dispose de suffisamment d'espace pour la prochaine créature apprivoisée ou invoquée.
- [UO.PetsMax](FR-UO-Commands-21#entry-api-uo-petsmax) — Aide à décider à l'avance si le personnage dispose de suffisamment d'espace pour la prochaine créature apprivoisée ou invoquée.
- [UO.PhysicalResist](FR-UO-Commands-21#entry-api-uo-physicalresist) — Lit le champ de résistance du personnage actuel : armure physique/résistance.
- [UO.Picking](FR-UO-Commands-21#entry-api-uo-picking) — Vérifie si le curseur du client est occupé par un élément ramassé.
- [UO.PlayWav](FR-UO-Commands-21#entry-api-uo-playwav) — Lit un fichier audio local.
- [UO.Poison](FR-UO-Commands-21#entry-api-uo-poison) — Utilise la compétence Empoisonnement, si nécessaire, sur une cible donnée.
- [UO.Poisoned](FR-UO-Commands-21#entry-api-uo-poisoned) — Vérifie l'empoisonnement du personnage.
- [UO.PoisonResist](FR-UO-Commands-21#entry-api-uo-poisonresist) — Lit le champ de résistance du personnage actuel : poison.
- [UO.PredictedDirection](FR-UO-Commands-21#entry-api-uo-predicteddirection) — Lit le côté de la direction prédite après les pas déjà mis en file d'attente du personnage.
- [UO.PredictedX](FR-UO-Commands-21#entry-api-uo-predictedx) — Lit la coordonnée X prédite après les pas déjà mis en file d'attente du personnage.
- [UO.PredictedY](FR-UO-Commands-21#entry-api-uo-predictedy) — Lit la coordonnée Y prédite après les pas déjà mis en file d'attente du personnage.
- [UO.PredictedZ](FR-UO-Commands-21#entry-api-uo-predictedz) — Lit la hauteur Z prévue après les pas déjà mis en file d'attente du personnage.
- [UO.Press](FR-UO-Commands-21#entry-api-uo-press) — Synthétise une ou plusieurs pressions de touches virtuelles.
- [UO.Print](FR-UO-Commands-21#entry-api-uo-print) — Affiche un message local sur la progression du script ou la condition d'arrêt. Vous le voyez, pas les autres joueurs.
- [UO.PrivateGetTile](FR-UO-Commands-21#entry-api-uo-privategettile) — Recherche le premier graphic dans la plage donnée dans la cellule locale.
- [UO.ProfileName](FR-API-UO-ProfileName) — Lit le nom du profil actuel.
- [UO.ProfileShardName](FR-API-UO-ProfileShardName) — Lit le nom du fragment.
- [UO.ProxyIP](FR-UO-Commands-21#entry-api-uo-proxyip) — Lit l'adresse proxy du profil actuel pour vérifier l'itinéraire sélectionné avant de se connecter.
- [UO.ProxyPort](FR-UO-Commands-21#entry-api-uo-proxyport) — Lit le port proxy du profil actuel pour vérifier la paire adresse/port.

<a name="uo-letter-q"></a>

## Q

- [UO.QuestRequest](FR-UO-Commands-21#entry-api-uo-questrequest) — Demande le menu des tâches du serveur.

<a name="uo-letter-r"></a>

## R

- [UO.Race](FR-UO-Commands-21#entry-api-uo-race) — Lit la race du personnage à partir du modèle client.
- [UO.Random](FR-UO-Commands-21#entry-api-uo-random) — Renvoie un entier aléatoire. La nouvelle forme UO.Random(min, max) sélectionne le nombre FROM min TO max inclus.
- [UO.RClick](FR-UO-Commands-21#entry-api-uo-rclick) — Synthétise un simple clic de souris : bouton droit.
- [UO.RDblClick](FR-UO-Commands-21#entry-api-uo-rdblclick) — Synthétise un double clic de souris : bouton droit.
- [UO.ReadStaticsXY](FR-UO-Commands-21#entry-api-uo-readstaticsxy) — Lit les enregistrements statiques plats de la carte actuelle dans la cellule.
- [UO.ReceiveObjectName](FR-UO-Commands-21#entry-api-uo-receiveobjectname) — Demande le nom d'un objet avec une requête en un seul clic.
- [UO.RemoveEarrings](FR-UO-Commands-21#entry-api-uo-removeearrings) — Demande la suppression d’un élément de la couche Ear.
- [UO.RemoveFigure](FR-UO-Commands-21#entry-api-uo-removefigure) — Supprime une figure de carte locale par son ID.
- [UO.RemoveFromParty](FR-UO-Commands-21#entry-api-uo-removefromparty) — Demande la suppression d'un membre du groupe par serial.
- [UO.RemoveHat](FR-UO-Commands-21#entry-api-uo-removehat) — Demande la suppression d’un élément de la couche Hat.
- [UO.RemoveNeckless](FR-UO-Commands-21#entry-api-uo-removeneckless) — Demande qu’un élément soit supprimé du calque Neck.
- [UO.RemoveRing](FR-UO-Commands-21#entry-api-uo-removering) — Demande la suppression d’un élément de la couche Ring.
- [UO.RemoveUserStatic](FR-UO-Commands-22#entry-api-uo-removeuserstatic) — Supprime l'enregistrement statique de l'utilisateur à ID.
- [UO.Rename](FR-UO-Commands-22#entry-api-uo-rename) — Demande un changement de nom de personnage/animal.
- [UO.RenameMobile](FR-UO-Commands-22#entry-api-uo-renamemobile) — Demande un changement de nom de personnage/animal.
- [UO.ReqProfile](FR-UO-Commands-22#entry-api-uo-reqprofile) — Imprime le texte du profil connu du personnage.
- [UO.RequestContextMenu](FR-UO-Commands-22#entry-api-uo-requestcontextmenu) — Demande le menu contextuel de l'objet.
- [UO.RequestStats](FR-UO-Commands-22#entry-api-uo-requeststats) — Demande le statut du personnage par serial.
- [UO.ReqVirtuesGump](FR-UO-Commands-22#entry-api-uo-reqvirtuesgump) — Demande la fenêtre des vertus d'un personnage.
- [UO.Resend](FR-API-UO-Resend) — Envoie une demande pour resynchroniser le monde.
- [UO.ResetProfile](FR-UO-Commands-22#entry-api-uo-resetprofile) — Réinitialise le profil actif aux valeurs par défaut.
- [UO.ResistCold](FR-UO-Commands-22#entry-api-uo-resistcold) — Lit le champ de résistance du personnage actuel : froid.
- [UO.ResistEnergy](FR-UO-Commands-22#entry-api-uo-resistenergy) — Lit le champ de résistance du personnage actuel : énergie.
- [UO.ResistFire](FR-UO-Commands-22#entry-api-uo-resistfire) — Lit le champ de résistance du personnage actuel : le feu.
- [UO.ResistPhysical](FR-UO-Commands-22#entry-api-uo-resistphysical) — Lit le champ de résistance du personnage actuel : armure physique/résistance.
- [UO.ResistPoison](FR-UO-Commands-22#entry-api-uo-resistpoison) — Lit le champ de résistance du personnage actuel : poison.

<a name="uo-letter-s"></a>

## S

- [UO.Salute](FR-UO-Commands-22#entry-api-uo-salute) — Demande une animation de salutation.
- [UO.SaveConfig](FR-UO-Commands-22#entry-api-uo-saveconfig) — Enregistre le profil ClassicUO actuel.
- [UO.SaveHotkeys](FR-UO-Commands-22#entry-api-uo-savehotkeys) — Enregistre les macros et les raccourcis clavier.
- [UO.Say](FR-UO-Commands-22#entry-api-uo-say) — Envoie le discours normal du personnage au serveur : par exemple, une adresse à un banquier ou une commande à un animal de compagnie.
- [UO.SayU](FR-UO-Commands-22#entry-api-uo-sayu) — Envoie le discours normal du personnage au serveur : par exemple, une adresse à un banquier ou une commande à un animal de compagnie.
- [UO.ScanInt](FR-UO-Commands-22#entry-api-uo-scanint) — Recherche le premier nombre double/hex signé dans la chaîne, en commençant à la position.
- [UO.SelectGump](FR-UO-Commands-22#entry-api-uo-selectgump) — Sélectionne un serveur Gump existant pour les appels ultérieurs.
- [UO.SelectIgnoreList](FR-UO-Commands-22#entry-api-uo-selectignorelist) — Active/désactive le filtre de recherche nommé actif.
- [UO.Self](FR-UO-Commands-22#entry-api-uo-self) — Renvoie ID du caractère actuel.
- [UO.Sell](FR-UO-Commands-22#entry-api-uo-sell) — Crée, remplace ou supprime une règle dans la liste default de cette exécution.
- [UO.SendGumpSelect](FR-UO-Commands-22#entry-api-uo-sendgumpselect) — Envoie le ButtonID pour le serveur sélectionné.
- [UO.SendShopReply](FR-UO-Commands-22#entry-api-uo-sendshopreply) — Envoie la sélection de produits à la dernière offre active du vendeur NPC. Le sens de la transaction est déterminé par l'offre : acheter à NPC ou lui vendre.
- [UO.ServerPrint](FR-UO-Commands-22#entry-api-uo-serverprint) — Affiche un message local sur la progression du script ou la condition d'arrêt. Vous le voyez, pas les autres joueurs.
- [UO.Set](FR-UO-Commands-22#entry-api-uo-set) — Modifie l'un des trois paramètres hérités.
- [UO.SetARExtParams](FR-UO-Commands-22#entry-api-uo-setarextparams) — Spécifie un serveur dans la liste des fragments et un caractère pour une connexion ultérieure. Utile lorsque le script doit être reconnecté par un certain personnage du même compte.
- [UO.SetArm](FR-UO-Commands-23#entry-api-uo-setarm) — Mémorise l'arme et le bouclier actuels dans un ensemble nommé.
- [UO.SetARStatus](FR-UO-Commands-22#entry-api-uo-setarstatus) — Active ou désactive la reconnexion automatique.
- [UO.SetAutoBuyDelay](FR-UO-Commands-23#entry-api-uo-setautobuydelay) — délai des achats automatiques.
- [UO.SetAutoSellDelay](FR-UO-Commands-23#entry-api-uo-setautoselldelay) — délai des ventes automatiques.
- [UO.SetBadLocation](FR-UO-Commands-23#entry-api-uo-setbadlocation) — Ajoute X/Y à la liste des cellules interdites pour les itinéraires suivants MoveXY, MoveXYZ et requêtes GetPathArray/GetPathArray3D.
- [UO.SetBadObject](FR-UO-Commands-23#entry-api-uo-setbadobject) — Exclut des itinéraires et interroge les chemins des cellules autour des objets du monde chargés sélectionnés par graphic et hue.
- [UO.SetCatchBag](FR-UO-Commands-23#entry-api-uo-setcatchbag) — Sélectionne le conteneur de destination des objets déplacés par `Grab`.
- [UO.SetClassMask](FR-UO-Commands-23#entry-api-uo-setclassmask) — Crée ou remplace une classe d'équipement personnalisée pour classMask dans UO.AttackNearest. Vous choisissez un nom et des choses graphic/type ; les titres de poste intégrés ne sont pas requis.
- [UO.SetContextMenuHook](FR-UO-Commands-23#entry-api-uo-setcontextmenuhook) — Enregistre une sélection unique d’un élément de menu contextuel.
- [UO.SetDefault](FR-UO-Commands-23#entry-api-uo-setdefault) — Enregistre l'alias nommé serial dans l'état d'exécution.
- [UO.SetDress](FR-UO-Commands-23#entry-api-uo-setdress) — Se souvient des vêtements et armures actuellement portés pour une restauration ultérieure.
- [UO.SetDressSpeed](FR-UO-Commands-23#entry-api-uo-setdressspeed) — Définit une pause entre les demandes de changement de vêtements.
- [UO.SetEasyUO](FR-UO-Commands-23#entry-api-uo-seteasyuo) — Écrit une valeur de chaîne dans le registre Windows EasyUO.
- [UO.SetEvent](FR-UO-Commands-23#entry-api-uo-setevent) — Active ou désactive la surveillance des changements dans l'état du personnage et vous permet de sélectionner une réaction unique ou répétitive.
- [UO.SetEventProc](FR-UO-Commands-23#entry-api-uo-seteventproc) — Désigne une procédure que le client exécutera lorsqu'un état observé change : par exemple, lorsque la santé est perdue, que le mana change ou qu'un nouveau mobile apparaît.
- [UO.SetGlobal](FR-API-UO-SetGlobal) — Enregistre une valeur textuelle par clé pour les scripts et profils.
- [UO.SetGlobalShared](FR-API-UO-SetGlobalShared) — Enregistre une valeur textuelle par clé pour les scripts et profils.
- [UO.SetGump](FR-UO-Commands-23#entry-api-uo-setgump) — Modifie le champ d'un serveur Gump existant.
- [UO.SetJournalLine](FR-UO-Commands-23#entry-api-uo-setjournalline) — Modifie le texte d'une ligne ; un formulaire distinct à un argument spécifie la limite inférieure de la recherche.
- [UO.SetMulPath](FR-UO-Commands-23#entry-api-uo-setmulpath) — Enregistre la chaîne de chemin mulPath au moment de l'exécution.
- [UO.SetPauseScriptOnDisconnectStatus](FR-UO-Commands-23#entry-api-uo-setpausescriptondisconnectstatus) — Modifie la règle de pause à la déconnexion du propriétaire de l'exécution C# courante.
- [UO.SetRec](FR-UO-Commands-23#entry-api-uo-setrec) — Prépare l'enregistrement de la prochaine commande héritée UO.
- [UO.SetReceivingContainer](FR-UO-Commands-23#entry-api-uo-setreceivingcontainer) — Définit le conteneur de réception pour le futur Grab.
- [UO.SetRunMountTimer](FR-UO-Commands-23#entry-api-uo-setrunmounttimer) — Définit l'intervalle de pas pour courir à cheval.
- [UO.SetRunUnmountTimer](FR-UO-Commands-23#entry-api-uo-setrununmounttimer) — Définit l'intervalle de foulée de marche.
- [UO.SetScriptName](FR-UO-Commands-23#entry-api-uo-setscriptname) — Modifie le nom d'affichage d'une exécution active. Aide à faire la distinction entre les tâches en cours d'exécution dans la liste et via GetScriptName.
- [UO.SetSeason](FR-UO-Commands-23#entry-api-uo-setseason) — Modifie localement la saison affichée.
- [UO.SetShowZ](FR-UO-Commands-23#entry-api-uo-setshowz) — Modifie le runtime du drapeau local showZ.
- [UO.SetSilentMode](FR-UO-Commands-23#entry-api-uo-setsilentmode) — Modifie le runtime du drapeau local SilentMode.
- [UO.SetSkillLockState](FR-UO-Commands-23#entry-api-uo-setskilllockstate) — Demande un changement en mode compétence.
- [UO.SetStatLockState](FR-UO-Commands-24#entry-api-uo-setstatlockstate) — Demande un changement de mode caractéristique.
- [UO.SetStatState](FR-UO-Commands-24#entry-api-uo-setstatstate) — Demande un changement de mode caractéristique.
- [UO.SetWalkMountTimer](FR-UO-Commands-24#entry-api-uo-setwalkmounttimer) — Définit l'intervalle de pas pour la marche à cheval.
- [UO.SetWalkUnmountTimer](FR-UO-Commands-24#entry-api-uo-setwalkunmounttimer) — Définit l'intervalle de pas de marche. Utilisez-le pour ralentir intentionnellement ou revenir à la vitesse standard.
- [UO.SetWarMode](FR-UO-Commands-24#entry-api-uo-setwarmode) — Demande le mode combat ou pacifique du personnage.
- [UO.Sex](FR-UO-Commands-24#entry-api-uo-sex) — Lit le code de sexe et de race à partir du modèle client.
- [UO.ShardName](FR-API-UO-ShardName) — Lit le nom du fragment.
- [UO.ShardPath](FR-API-UO-ShardPath) — Lit le chemin du profil actuel.
- [UO.Shop](FR-UO-Commands-24#entry-api-uo-shop) — Imprime une liste locale des lignes commerciales.
- [UO.ShowJournal](FR-UO-Commands-24#entry-api-uo-showjournal) — Ouvre une fenêtre de journal du client local.
- [UO.ShutdownWindows](FR-UO-Commands-24#entry-api-uo-shutdownwindows) — Rejette toujours une tentative d’arrêt de Windows à partir d’un script.
- [UO.SingleProcedureExecution](FR-API-UO-SingleProcedureExecution) — Lire sans argument ; modifier avec un argument — admission d’une seule procédure.
- [UO.SingleProcedurePerFile](FR-API-UO-SingleProcedurePerFile) — Lire sans argument ; modifier avec un argument — exécution séquentielle des procédures d’un fichier.
- [UO.SkillLockState](FR-UO-Commands-24#entry-api-uo-skilllockstate) — Demande un changement en mode compétence.
- [UO.SkillVal](FR-UO-Commands-24#entry-api-uo-skillval) — Lit la valeur héritée d'une compétence ou son mode/croissance.
- [UO.Snap](FR-UO-Commands-24#entry-api-uo-snap) — Enregistre un instantané de la fenêtre graphique du client.
- [UO.Snoop](FR-UO-Commands-24#entry-api-uo-snoop) — Utilise un conteneur/objet, demandant généralement qu'il soit ouvert.
- [UO.Sound](FR-UO-Commands-24#entry-api-uo-sound) — Lit le son sur ID à partir des ressources client.
- [UO.Specmove](FR-UO-Commands-24#entry-api-uo-specmove) — Envoie une requête en une étape directement au pont.
- [UO.Stam](FR-UO-Commands-24#entry-api-uo-stam) — Lit l'endurance actuelle du modèle local.
- [UO.Stamina](FR-UO-Commands-24#entry-api-uo-stamina) — Lit l'endurance actuelle du modèle local.
- [UO.StartScript](FR-UO-Commands-24#entry-api-uo-startscript) — Lance un script C# depuis son chemin et renvoie le nombre d’exécutions actives ou un code d’erreur.
- [UO.StealthCnt](FR-UO-Commands-24#entry-api-uo-stealthcnt) — Lit le compteur de décalage de furtivité local du personnage.
- [UO.Step](FR-UO-Commands-24#entry-api-uo-step) — Demande une seule étape/rotation et, si une étape a été envoyée, attend la confirmation du serveur.
- [UO.StepQ](FR-UO-Commands-24#entry-api-uo-stepq) — Demande une étape dans la file d'attente ; le formulaire complémentaire peut attendre que la file d'attente se libère et soit confirmée.
- [UO.StopAllScripts](FR-UO-Commands-24#entry-api-uo-stopallscripts) — Fonctionne uniquement avec les exécutions de la session en cours.
- [UO.StopBoat](FR-UO-Commands-24#entry-api-uo-stopboat) — Demande au bateau de s'arrêter.
- [UO.StopScript](FR-UO-Commands-24#entry-api-uo-stopscript) — Demande l’annulation d’un lancement actif, y compris celui en pause. À utiliser lorsque cette exécution doit être terminée plutôt que de continuer plus tard.
- [UO.Str](FR-API-UO-Str) — Lit la force actuelle (Strength) du personnage.
- [UO.Strength](FR-UO-Commands-24#entry-api-uo-strength) — Lit la puissance actuelle (Strength, Str) du personnage.
- [UO.SubExists](FR-UO-Commands-24#entry-api-uo-subexists) — Vérifie si le délégué C# avec le nom spécifié est enregistré avec l'exécution en cours.

<a name="uo-letter-t"></a>

## T

- [UO.Target](FR-UO-Commands-24#entry-api-uo-target) — Annule/définit la cible attendue ou envoie un paquet cible explicite.
- [UO.TargetByResource](FR-UO-Commands-25#entry-api-uo-targetbyresource) — Recherche un élément à graphic, prépare une cible donnée et utilise l'élément trouvé.
- [UO.TargetID](FR-UO-Commands-25#entry-api-uo-targetid) — Lit l'ID du curseur cible actuel.
- [UO.Targeting](FR-UO-Commands-25#entry-api-uo-targeting) — Vérifie un curseur de sélection de cible actif dans le client.
- [UO.TargetPresent](FR-API-UO-TargetPresent) — Vérifie un curseur de sélection de cible actif dans le client.
- [UO.TargetToObject](FR-API-UO-TargetToObject) — Répond immédiatement à un objet serial cible de serveur déjà actif.
- [UO.TargetToTile](FR-API-UO-TargetToTile) — Répond immédiatement à une cible de serveur déjà active avec les coordonnées des tuiles.
- [UO.TargetToXYZ](FR-UO-Commands-25#entry-api-uo-targettoxyz) — Répond immédiatement à une cible de serveur déjà active avec les coordonnées des tuiles.
- [UO.Terminate](FR-UO-Commands-25#entry-api-uo-terminate) — Demande l’arrêt d’une exécution nommée, de la dernière ou de toutes les exécutions.
- [UO.TerminateAll](FR-UO-Commands-25#entry-api-uo-terminateall) — Demande l’arrêt de toutes les exécutions de la session.
- [UO.TextClear](FR-UO-Commands-25#entry-api-uo-textclear) — Efface le tampon de la fenêtre de texte locale.
- [UO.TextClose](FR-UO-Commands-25#entry-api-uo-textclose) — Ferme la fenêtre de texte locale, en enregistrant le tampon.
- [UO.TextOpen](FR-UO-Commands-25#entry-api-uo-textopen) — Ouvre une fenêtre de texte locale.
- [UO.TextPrint](FR-UO-Commands-25#entry-api-uo-textprint) — Ajoute une ligne à une fenêtre de texte locale et l'ouvre.
- [UO.TicksAnim](FR-API-UO-TicksAnim) — Lit la marque enregistrée TicksAnim.
- [UO.TicksDead](FR-UO-Commands-25#entry-api-uo-ticksdead) — Lit ou marque un décès constaté pour la première fois.
- [UO.TicksSkill](FR-API-UO-TicksSkill) — Lit la marque enregistrée TicksSkill.
- [UO.TicksSpell](FR-API-UO-TicksSpell) — Lit la marque enregistrée TicksSpell.
- [UO.TicksTarget](FR-UO-Commands-25#entry-api-uo-tickstarget) — Lit le dernier horodatage de provisionnement de la cible via WaitTargetObject/WaitTargetTile et leurs shells appelants.
- [UO.TicksUse](FR-API-UO-TicksUse) — Lit la marque enregistrée TicksUse.
- [UO.Time](FR-UO-Commands-25#entry-api-uo-time) — Lit l'heure locale de l'ordinateur en utilisant le numéro HHMMSS. Pratique pour sélectionner la durée de fonctionnement autorisée, pas pour mesurer la durée.
- [UO.Timer](FR-UO-Commands-25#entry-api-uo-timer) — Lit la durée d'exécution de l'exécution actuelle en dixièmes de seconde. Convient à vos propres retards et marques d'action.
- [UO.ToggleFly](FR-UO-Commands-25#entry-api-uo-togglefly) — Demande de changer le vol de votre propre Gargouille : du sol au vol, du vol au sol.
- [UO.Track](FR-UO-Commands-25#entry-api-uo-track) — Crée ou supprime une flèche locale vers les coordonnées. Aide à marquer le lieu de retour. Ne déclenche pas la compétence Pistage, ne recherche pas de créatures et ne déplace pas le personnage.
- [UO.TradeCheck](FR-UO-Commands-25#entry-api-uo-tradecheck) — Lit les indicateurs de consentement ; le formulaire à trois paramètres modifie également sa propre case à cocher.
- [UO.TradeContainer](FR-UO-Commands-25#entry-api-uo-tradecontainer) — Renvoie serial de son conteneur d'échange sous forme de chaîne hexadécimale.
- [UO.TradeCount](FR-UO-Commands-25#entry-api-uo-tradecount) — Renvoie le nombre de fenêtres d'échange ouvertes.
- [UO.TradeName](FR-UO-Commands-25#entry-api-uo-tradename) — Renvoie le nom du partenaire de la fenêtre d'échange par index à partir de zéro.
- [UO.TradeOpponent](FR-UO-Commands-25#entry-api-uo-tradeopponent) — Renvoie serial du conteneur partenaire sous forme de chaîne hexadécimale ; ce n'est pas un caractère ID.

<a name="uo-letter-u"></a>

## U

- [UO.Undress](FR-UO-Commands-25#entry-api-uo-undress) — Supprime les vêtements et les armures des calques 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Les mains, les cheveux, la barbe, le sac à dos, la monture et la banque ne sont pas concernés.
- [UO.Unequip](FR-UO-Commands-25#entry-api-uo-unequip) — Supprime son objet du calque spécifié dans son propre sac à dos.
- [UO.UnequipItems](FR-UO-Commands-25#entry-api-uo-unequipitems) — Prend les objets personnels répertoriés dans le sac à dos. ID de l'élément de quelqu'un d'autre ne supprime pas votre élément du même calque.
- [UO.UnsetArm](FR-UO-Commands-25#entry-api-uo-unsetarm) — Supprime une entrée pour un ensemble d'armes nommé sans désarmer le personnage.
- [UO.UnsetCatchBag](FR-UO-Commands-25#entry-api-uo-unsetcatchbag) — Efface le conteneur de réception pour Grab.
- [UO.UnsetDress](FR-UO-Commands-26#entry-api-uo-unsetdress) — Supprime une entrée pour un ensemble de vêtements nommé sans supprimer les éléments.
- [UO.UnsetReceivingContainer](FR-UO-Commands-26#entry-api-uo-unsetreceivingcontainer) — Efface le conteneur de réception enregistré.
- [UO.UOAMessage](FR-UO-Commands-25#entry-api-uo-uoamessage) — Imprime un message local à ClassicUO avec hue défini sur UO.FontColor. Convient aux notifications de script concernant l'inventaire, l'état de l'itinéraire ou l'achèvement d'une étape.
- [UO.UOSay](FR-UO-Commands-25#entry-api-uo-uosay) — Envoie le discours normal du personnage au serveur : par exemple, une adresse à un banquier ou une commande à un animal de compagnie.
- [UO.UOSayColor](FR-UO-Commands-25#entry-api-uo-uosaycolor) — Envoie le discours normal du personnage au serveur : par exemple, une adresse à un banquier ou une commande à un animal de compagnie.
- [UO.UpdateFigure](FR-UO-Commands-26#entry-api-uo-updatefigure) — Remplace la description d'une figure de carte locale existante.
- [UO.UpdateObject](FR-UO-Commands-26#entry-api-uo-updateobject) — Demande une mise à jour d'un objet déjà chargé.
- [UO.UseAbility](FR-UO-Commands-26#entry-api-uo-useability) — Demande la capacité disponible pour l’arme actuelle.
- [UO.UseFromGround](FR-UO-Commands-26#entry-api-uo-usefromground) — Recherche un objet du graphic donné sur le terrain/dans le monde et appelle immédiatement son application.
- [UO.UseItemOnMobile](FR-UO-Commands-26#entry-api-uo-useitemonmobile) — Prépare la cible du personnage et utilise l'objet.
- [UO.UseObject](FR-UO-Commands-26#entry-api-uo-useobject) — Demande l'utilisation d'un objet par serial. Le pont appelle GameActions.DoubleClick ; L'article n'est pas recherché pour type.
- [UO.UseOtherPaperdollScroll](FR-UO-Commands-26#entry-api-uo-useotherpaperdollscroll) — Utilise le serial spécifié via bridge.UseObject, ouvrant généralement la poupée de papier du personnage.
- [UO.UsePrimaryAbility](FR-UO-Commands-26#entry-api-uo-useprimaryability) — Invoque la capacité principale de l'arme.
- [UO.UseProxy](FR-UO-Commands-26#entry-api-uo-useproxy) — Vérifie si cette session est configurée pour se connecter via un proxy.
- [UO.UseRec](FR-UO-Commands-26#entry-api-uo-userec) — Répète la commande héritée enregistrée UO.
- [UO.UserObject](FR-UO-Commands-26#entry-api-uo-userobject) — Active serialOrName à GetObject et appelle UseObject. Le nom de la chaîne est un alias d'objet, pas le nom graphic/type.
- [UO.UserStaticExists](FR-UO-Commands-26#entry-api-uo-userstaticexists) — Vérifie la présence de ID dans les enregistrements statiques utilisateur.
- [UO.UseSecondaryAbility](FR-UO-Commands-26#entry-api-uo-usesecondaryability) — Invoque une capacité d'arme supplémentaire.
- [UO.UseSelfPaperdollScroll](FR-UO-Commands-26#entry-api-uo-useselfpaperdollscroll) — Utilise le personnage actuel, ouvrant généralement une paperdoll.
- [UO.UseSkill](FR-UO-Commands-26#entry-api-uo-useskill) — Demande au serveur d'utiliser la compétence par son nom.
- [UO.UseType](FR-UO-Commands-26#entry-api-uo-usetype) — Trouve un élément du graphic/type souhaité et l'applique.
- [UO.UseVirtue](FR-UO-Commands-26#entry-api-uo-usevirtue) — Demande l’application de la vertu.
- [UO.UseWorldObject](FR-UO-Commands-26#entry-api-uo-useworldobject) — Active serialOrName à GetObject et appelle UseObject. Le nom de la chaîne est un alias d'objet, pas le nom graphic/type.

<a name="uo-letter-v"></a>

## V

- [UO.VendorMenu](FR-UO-Commands-26#entry-api-uo-vendormenu) — Utilise un vendeur ou enregistre un crochet de menu permanent.
- [UO.Version](FR-UO-Commands-26#entry-api-uo-version) — Imprime le nom et la version d'exécution du produit.
- [UO.ViewRange](FR-UO-Commands-26#entry-api-uo-viewrange) — Lire sans argument ; modifier avec un argument — portée de visibilité demandée.

<a name="uo-letter-w"></a>

## W

- [UO.Wait](FR-API-UO-Wait) — Met en pause le script en cours pendant le nombre de millisecondes spécifié. Utile entre les vérifications d'état répétées pour empêcher le script de s'exécuter en boucle continue.
- [UO.WaitForClientTargetResponse](FR-UO-Commands-26#entry-api-uo-waitforclienttargetresponse) — Attend la fin de la sélection locale ClientRequestObjectTarget/ClientRequestTileTarget.
- [UO.WaitForTarget](FR-API-UO-WaitForTarget) — Attend que le curseur cible actif apparaisse dans le délai imparti.
- [UO.WaitGump](FR-API-UO-WaitGump) — Enregistre une séquence de réponses uniques aux boutons. Le script continue de s'exécuter immédiatement ; l'absence de fenêtre n'entraîne pas de délai de 30-seconde.
- [UO.WaitGumpCheck](FR-UO-Commands-26#entry-api-uo-waitgumpcheck) — Modifie jusqu'à trois champs de case à cocher du Gump actuel.
- [UO.WaitGumpEntry](FR-UO-Commands-26#entry-api-uo-waitgumpentry) — Modifie jusqu'à trois champs de saisie de texte du Gump actuel.
- [UO.Waiting](FR-UO-Commands-27#entry-api-uo-waiting) — Vérifie si les réponses préparées restent dans la file d'attente cible.
- [UO.WaitingForJournalText](FR-API-UO-WaitingForJournalText) — Attend du texte avec des modes de comparaison supplémentaires et un lancement optionnel de compétences/objets.
- [UO.WaitingForMenu](FR-API-UO-WaitingForMenu) — Le nombre requis d'apparitions du menu du serveur est limité.
- [UO.WaitingMenu](FR-UO-Commands-27#entry-api-uo-waitingmenu) — Lit _world.ServerMenus.Snapshot().Length != 0.
- [UO.WaitJournalLine](FR-UO-Commands-26#entry-api-uo-waitjournalline) — Attend un message approprié dans le journal local.
- [UO.WaitJournalLineSystem](FR-UO-Commands-26#entry-api-uo-waitjournallinesystem) — Attend un message approprié avec le nom de l'auteur du système.
- [UO.WaitMenu](FR-UO-Commands-27#entry-api-uo-waitmenu) — Chaque paire titre/élément ajoute une règle à usage unique ; les formes à 2/4/6 arguments créent respectivement 1/2/3 règles.
- [UO.WaitTarget](FR-UO-Commands-27#entry-api-uo-waittarget) — Place serial dans la file d'attente de la prochaine demande de cible, ou sélectionne une cible à l'aide de filtres.
- [UO.WaitTargetGround](FR-UO-Commands-27#entry-api-uo-waittargetground) — Recherche un élément à graphic/hue et le place dans la file d'attente de la cible suivante.
- [UO.WaitTargetLast](FR-UO-Commands-27#entry-api-uo-waittargetlast) — Prépare une réponse à la prochaine cible du serveur via l'alias lasttarget.
- [UO.WaitTargetObject](FR-UO-Commands-27#entry-api-uo-waittargetobject) — Prépare une ou deux réponses serial consécutives aux vues du serveur.
- [UO.WaitTargetObjectType](FR-UO-Commands-27#entry-api-uo-waittargetobjecttype) — Prépare deux cibles séquentielles : un objet donné et un objet trouvé au sol.
- [UO.WaitTargetSelf](FR-UO-Commands-27#entry-api-uo-waittargetself) — Prépare une réponse à la prochaine cible du serveur via l'alias self.
- [UO.WaitTargetTile](FR-UO-Commands-27#entry-api-uo-waittargettile) — Prépare une cible de coordonnées avec des graphiques de tuiles facultatifs.
- [UO.WaitTargetType](FR-UO-Commands-27#entry-api-uo-waittargettype) — Recherche un élément à graphic/hue et le place dans la file d'attente de la cible suivante.
- [UO.WaitTargetXYZ](FR-UO-Commands-27#entry-api-uo-waittargetxyz) — Prépare une cible de coordonnées avec graphic=0 pour la prochaine vue du serveur.
- [UO.WaitTextEntry](FR-UO-Commands-27#entry-api-uo-waittextentry) — Essaie d'écrire du texte dans la saisie de texte du Gump actuel.
- [UO.WarMode](FR-UO-Commands-27#entry-api-uo-warmode) — Lit ou interroge le mode de combat du personnage.
- [UO.WarTargetID](FR-API-UO-WarTargetID) — Lit serial de la dernière cible d'attaque.
- [UO.WearItem](FR-UO-Commands-27#entry-api-uo-wearitem) — Équipe l'élément sélectionné sur la couche numérique de votre personnage.
- [UO.Weight](FR-UO-Commands-27#entry-api-uo-weight) — Lit le compteur de statut de votre personnage : poids actuel en pierres.
- [UO.WorldNum](FR-UO-Commands-27#entry-api-uo-worldnum) — Lit le numéro de carte actuel à partir du modèle client.

<a name="uo-letter-x"></a>

## X

- [UO.X](FR-UO-Commands-27#entry-api-uo-x) — Lit la coordonnée X à partir du modèle client.

<a name="uo-letter-y"></a>

## Y

- [UO.Y](FR-UO-Commands-27#entry-api-uo-y) — Lit la coordonnée Y à partir du modèle client.

<a name="uo-letter-z"></a>

## Z

- [UO.Z](FR-UO-Commands-27#entry-api-uo-z) — Lit la hauteur Z à partir du modèle client.

<!-- GAMEPLAY-API -->

## État d’exécution et paramètres de jeu

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)
