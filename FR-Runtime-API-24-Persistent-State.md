[Українська](Runtime-API-24-Persistent-State) · [Русский](RU-Runtime-API-24-Persistent-State) · [English](EN-Runtime-API-24-Persistent-State) · [Deutsch](DE-Runtime-API-24-Persistent-State) · [Français](FR-Runtime-API-24-Persistent-State) · [Italiano](IT-Runtime-API-24-Persistent-State) · [Español](ES-Runtime-API-24-Persistent-State) · [繁體中文](ZH-TW-Runtime-API-24-Persistent-State) · [日本語](JA-Runtime-API-24-Persistent-State) · [한국어](KO-Runtime-API-24-Persistent-State)

# Runtime API — État persistant

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-adddir"></a>
### [UO.AddDir](FR-UO-Topic-movement#uo-adddir)

[Mouvement](FR-UO-Topic-movement)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-addfigure"></a>
### [UO.AddFigure](FR-UO-Topic-client-ui#uo-addfigure)

[Client UI](FR-UO-Topic-client-ui)

Ajoute une figure locale à la carte du monde ClassicUO et renvoie son identifiant. Le chiffre est stocké côté client, le serveur de jeu n'est pas averti.


<a id="api-uo-addgate"></a>
### [UO.AddGate](FR-UO-Topic-magic#uo-addgate)

[Magie](FR-UO-Topic-magic)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-alarm"></a>
### [UO.Alarm](FR-UO-Topic-sound-visual-environment#uo-alarm)

[Sound & Visual Environment](FR-UO-Topic-sound-visual-environment)

Imprime le mot Alarm dans le syslog local ClassicUO. À utiliser comme note sur l'occurrence d'une condition dans le script.

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](FR-UO-Topic-movement#uo-alwaysrun)

[Mouvement](FR-UO-Topic-movement)

Lit ou modifie le paramètre de fonctionnement constant du profil ClassicUO actuel.


<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](FR-UO-Topic-diagnostics-introspection#uo-apinameexists)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

Vérifie l'enregistrement du nom de la fonction native appelée.


<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](FR-UO-Topic-diagnostics-introspection#uo-apiparameterexists)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

Vérifie si une valeur d'exécution ou un objet nommé est enregistré.


<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](FR-UO-Topic-diagnostics-introspection#uo-apisignatureexists)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

Teste l'enregistrement d'un nom avec le nombre d'arguments donné.


<a id="api-uo-arm"></a>
### [UO.Arm](FR-UO-Topic-character#uo-arm)

[Personnage](FR-UO-Topic-character)

Restaure un ensemble nommé d'armes et de boucliers précédemment enregistré.


<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](FR-UO-Topic-shops-vendors#uo-autobuy)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Crée, met à jour ou supprime une règle d'achat automatique dans la liste principale par défaut du profil BadNewbie actuel. La commande configure le traitement futur de l'offre du vendeur NPC ; ne dit pas acheter/vendre, n'ouvre pas de magasin et ne confirme pas la transaction. Procédure complète : [listes des magasins](FR-Shop-Lists).


<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](FR-UO-Topic-shops-vendors#uo-autobuyex)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Crée, met à jour ou supprime une règle d'achat automatique dans la liste principale par défaut du profil BadNewbie actuel. La commande configure le traitement futur de l'offre du vendeur NPC ; ne dit pas acheter/vendre, n'ouvre pas de magasin et ne confirme pas la transaction. Procédure complète : [listes des magasins](FR-Shop-Lists).


<a id="api-uo-autosell"></a>
### [UO.AutoSell](FR-UO-Topic-shops-vendors#uo-autosell)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Crée, met à jour ou supprime une règle de vente automatique dans la liste principale par défaut du profil BadNewbie actuel. La commande configure le traitement futur de l'offre du vendeur NPC ; ne dit pas acheter/vendre, n'ouvre pas de magasin et ne confirme pas la transaction. Procédure complète : [listes des magasins](FR-Shop-Lists).


<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](FR-UO-Topic-combat#uo-bandageself)

[Combat](FR-UO-Topic-combat)

Place le personnage comme cible UO.Wait et utilise un bandage de type `0x0E21` sélectionné dans le sac à dos. L'opération est envoyée par le client et exécutée de manière asynchrone par le serveur.


<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](FR-UO-Topic-books#uo-booksetheader)

[Livres](FR-UO-Topic-books)

Spécifie le titre et l'auteur du livre modifiable ouvert.


<a id="api-uo-bow"></a>
### [UO.Bow](FR-UO-Topic-speech-chat#uo-bow)

[Discours et discussion](FR-UO-Topic-speech-chat)

Envoie l'action du personnage à l'arc via GameActions.EmoteAction.


<a id="api-uo-buy"></a>
### [UO.Buy](FR-UO-Topic-shops-vendors#uo-buy)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Crée, met à jour ou supprime une règle d'achat automatique dans la liste principale par défaut du profil BadNewbie actuel. La commande configure le traitement futur de l'offre du vendeur NPC ; ne dit pas acheter/vendre, n'ouvre pas de magasin et ne confirme pas la transaction. Procédure complète : [listes des magasins](FR-Shop-Lists).


<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](FR-UO-Topic-mobiles#uo-canchangename)

[Personnages et créatures](FR-UO-Topic-mobiles)

Vérifie le signe connu du client concernant la capacité de renommer le mobile.


<a id="api-uo-checklag"></a>
### [UO.CheckLag](FR-UO-Topic-client-connection#uo-checklag)

[Client et connexion](FR-UO-Topic-client-connection)

Vérifie si une nouvelle réponse du serveur de jeu a été reçue dans le délai imparti. Pratique avant de poursuivre le script après un délai réseau.


<a id="api-uo-checklos"></a>
### [UO.CheckLOS](FR-UO-Topic-world-geometry#uo-checklos)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Vérifie la praticabilité locale d'une ligne entre deux points de la carte via CheckPortableLineOfSight.


<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](FR-UO-Topic-client-ui#uo-circletrans)

[Client UI](FR-UO-Topic-client-ui)

Lit ou modifie le paramètre de cercle de transparence du profil actif.


<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](FR-UO-Topic-client-ui#uo-clearfigures)

[Client UI](FR-UO-Topic-client-ui)

Supprime toutes les formes de carte personnalisées et leurs entrées d'exécution.


<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](FR-UO-Topic-client-ui#uo-clearinfowindow)

[Client UI](FR-UO-Topic-client-ui)

Efface les lignes de la fenêtre de texte du client.


<a id="api-uo-closeuo"></a>
### [UO.CloseUO](FR-UO-Topic-client-connection#uo-closeuo)

[Client et connexion](FR-UO-Topic-client-connection)

Demande à l’application client actuelle de quitter via Client.Game.Exit.


<a id="api-uo-concolor"></a>
### [UO.ConColor](FR-UO-Topic-client-ui#uo-concolor)

[Client UI](FR-UO-Topic-client-ui)

Définit UO hue pour les messages système ultérieurs de ce runtime de script.


<a id="api-uo-connect"></a>
### [UO.Connect](FR-UO-Topic-client-connection#uo-connect)

[Client et connexion](FR-UO-Topic-client-connection)

Demande la connexion ou la reconnexion de la session client en cours.


<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](FR-UO-Topic-menus-context-menus#uo-consoleentryreply)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Répond avec du texte à l'invite du serveur actif via MessageManager.SendServerPromptResponse.


<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](FR-UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Répond avec du texte à l'invite du serveur actif via MessageManager.SendServerPromptResponse.


<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](FR-UO-Topic-world-geometry#uo-convertintegertoflags)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Analyse un masque numérique d'indicateurs de tuiles en un tableau de noms d'énumération TileFlag.


<a id="api-uo-disarm"></a>
### [UO.Disarm](FR-UO-Topic-character#uo-disarm)

[Personnage](FR-UO-Topic-character)

Supprime les armes et les boucliers des mains : couches 1 et 2. N'affecte pas les vêtements.


<a id="api-uo-disconnect"></a>
### [UO.Disconnect](FR-UO-Topic-client-connection#uo-disconnect)

[Client et connexion](FR-UO-Topic-client-connection)

Déconnecte le transport client actuel ou installé et prépare les scripts pour la reconnexion.


<a id="api-uo-dismount"></a>
### [UO.Dismount](FR-UO-Topic-character#uo-dismount)

[Personnage](FR-UO-Topic-character)

Descendez de cheval et mettez une « selle » dans votre sac à dos - un objet associé au cheval, voyez-vous.

<a id="api-uo-dist"></a>
### [UO.Dist](FR-UO-Topic-world-geometry#uo-dist)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Calcule la distance en cellules entre deux points du monde : la plus grande des différences absolues entre X et Y.


<a id="api-uo-drag"></a>
### [UO.Drag](FR-UO-Topic-items#uo-drag)

[Objets](FR-UO-Topic-items)

Élève un élément spécifique au curseur ; un formulaire distinct à quatre arguments fait glisser la souris dans une fenêtre Windows.


<a id="api-uo-dump"></a>
### [UO.Dump](FR-UO-Topic-diagnostics-introspection#uo-dump)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

Imprime un instantané de diagnostic d'un objet connu du client.


<a id="api-uo-dye"></a>
### [UO.Dye](FR-UO-Topic-items#uo-dye)

[Objets](FR-UO-Topic-items)

Utilise l'élément de coloration transféré ; le deuxième argument prédéfinit l'objet UO.Wait-target.


<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](FR-UO-Topic-speech-chat#uo-emoteaction)

[Discours et discussion](FR-UO-Topic-speech-chat)

Envoie le nom de la chaîne d'action/animation du personnage à GameActions.EmoteAction.


<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](FR-UO-Topic-conversion-compatibility#uo-euo2id)

[Conversion et compatibilité](FR-UO-Topic-conversion-compatibility)

Décode la notation littérale EasyUO en base 26 avec A=0.


<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](FR-UO-Topic-conversion-compatibility#uo-euo2inj)

[Conversion et compatibilité](FR-UO-Topic-conversion-compatibility)

Décode la notation littérale EasyUO en base 26 avec A=0.


<a id="api-uo-exists"></a>
### [UO.Exists](FR-UO-Topic-items#uo-exists)

[Objets](FR-UO-Topic-items)

Vérifie la présence d'un objet non supprimé dans le monde local du client.


<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](FR-UO-Topic-diagnostics-introspection#uo-extendedinfo)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

Renvoie quatre champs de la configuration actuelle de la connexion client.


<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](FR-UO-Topic-client-ui#uo-fillinfowindow)

[Client UI](FR-UO-Topic-client-ui)

Ajoute une ligne à une fenêtre de texte et l'affiche.


<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](FR-UO-Topic-client-ui#uo-fillnewwindow)

[Client UI](FR-UO-Topic-client-ui)

Efface la fenêtre de texte, ajoute une ligne et l'affiche.


<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](FR-UO-Topic-speech-chat#uo-filterspeech)

[Discours et discussion](FR-UO-Topic-speech-chat)

Active ou désactive le filtre vocal du client.


<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](FR-UO-Topic-sound-visual-environment#uo-filterweather)

[Sound & Visual Environment](FR-UO-Topic-sound-visual-environment)

Active ou désactive le filtre météo client.


<a id="api-uo-flying"></a>
### [UO.Flying](FR-UO-Topic-character#uo-flying)

[Personnage](FR-UO-Topic-character)

Vérifie si le personnage vole actuellement. Ceci est généralement nécessaire pour Gargoyle : par exemple, avant de démarrer un itinéraire ou avant de demander l'autorisation d'un vol. Répond à la question « Mon personnage vole-t-il maintenant ? » sans argument. La commande lit uniquement l'état : elle ne permet pas de voler, d'atterrir ou de déplacer le personnage.


<a id="api-uo-fontcolor"></a>
### [UO.FontColor](FR-UO-Topic-client-ui#uo-fontcolor)

[Client UI](FR-UO-Topic-client-ui)

Définit hue au UO.UOAMessage local suivant de ce script. Ne change pas la couleur de la parole du personnage, ni le thème normal UO.Print, InfoFindList ou IDE.


<a id="api-uo-forget"></a>
### [UO.Forget](FR-UO-Topic-items#uo-forget)

[Objets](FR-UO-Topic-items)

Sans message, supprime le nom stocké des objets d'exécution.


<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](FR-UO-Topic-journal#uo-foundedparamid)

[Journal](FR-UO-Topic-journal)

Renvoie le numéro de l’alternative au modèle de recherche correspondant.


<a id="api-uo-frozen"></a>
### [UO.Frozen](FR-UO-Topic-character#uo-frozen)

[Personnage](FR-UO-Topic-character)

Vérifie l'indicateur de paralysie du personnage connu du client.


<a id="api-uo-funrunning"></a>
### [UO.FunRunning](FR-UO-Topic-scripts-runtime#uo-funrunning)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Vérifie si le rappel C# enregistré avec le nom spécifié est exécuté. Le résultat 1 active la pause manuelle ; une tâche terminée ou annulée donne 0.


<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](FR-UO-Topic-client-connection#uo-gameserveripstring)

[Client et connexion](FR-UO-Topic-client-connection)

Lit l'adresse du serveur configurée à partir des paramètres globaux du client.


<a id="api-uo-getaltname"></a>
### [UO.GetAltName](FR-UO-Topic-items#uo-getaltname)

[Objets](FR-UO-Topic-items)

Lit le titre du personnage connu du client : par exemple, profession ou signature après le nom.


<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](FR-UO-Topic-shops-vendors#uo-getautobuydelay)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Lit le délai d'achat automatique actuel à partir du profil client.


<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](FR-UO-Topic-shops-vendors#uo-getautoselldelay)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Lit le délai de vente automatique actuel à partir du profil client.


<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](FR-UO-Topic-buffs-effects#uo-getbuffbarinfo)

[Buffs et effets](FR-UO-Topic-buffs-effects)

Renvoie un instantané des icônes de buff du personnage actuel.


<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](FR-UO-Topic-localization#uo-getcliloc)

[Localisation](FR-UO-Topic-localization)

Lit le texte des propriétés de l'objet fini à partir de OPL. GetTooltip et GetCliloc sont des synonymes.


<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](FR-UO-Topic-localization#uo-getclilocbyid)

[Localisation](FR-UO-Topic-localization)

Traduit le modèle cliloc à partir des fichiers de jeu et remplace les paramètres transmis.


<a id="api-uo-getcolor"></a>
### [UO.GetColor](FR-UO-Topic-items#uo-getcolor)

[Objets](FR-UO-Topic-items)

Lit l'objet hue et le formate sous forme de chaîne hexadécimale.


<a id="api-uo-getcontent"></a>
### [UO.GetContent](FR-UO-Topic-containers#uo-getcontent)

[Conteneurs](FR-UO-Topic-containers)

Lit le contenu direct d'un conteneur ou d'objets chargés au sol.


<a id="api-uo-getdex"></a>
### [UO.GetDex](FR-UO-Topic-character#uo-getdex)

[Personnage](FR-UO-Topic-character)

Lit l'agilité actuelle (Dexterity, DEX) du personnage.


<a id="api-uo-getdir"></a>
### [UO.GetDir](FR-UO-Topic-movement#uo-getdir)

[Mouvement](FR-UO-Topic-movement)

Lit la direction du caractère à partir du modèle client.


<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](FR-UO-Topic-profiles-configuration#uo-geteasyuo)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Lit une chaîne du registre Windows de l'utilisateur EasyUO.


<a id="api-uo-getflags"></a>
### [UO.GetFlags](FR-UO-Topic-items#uo-getflags)

[Objets](FR-UO-Topic-items)

Lit le masque de bits Entity.Flags à partir d’un objet local connu.


<a id="api-uo-getflying"></a>
### [UO.GetFlying](FR-UO-Topic-character-Part-2#uo-getflying)

[Personnage](FR-UO-Topic-character)

Vérifie si le personnage vole actuellement. Ceci est généralement nécessaire pour Gargoyle : par exemple, avant de démarrer un itinéraire ou avant de demander l'autorisation d'un vol. Répond à la question « Mon personnage vole-t-il maintenant ? » sans argument. La commande lit uniquement l'état : elle ne permet pas de voler, d'atterrir ou de déplacer le personnage.


<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](FR-UO-Topic-character-Part-2#uo-getfrozen)

[Personnage](FR-UO-Topic-character)

Vérifie l'indicateur de paralysie du personnage connu du client.


<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](FR-UO-Topic-items#uo-getgraphic)

[Objets](FR-UO-Topic-items)

Lit le graphic d'un élément ou le body d'un caractère et le renvoie en texte hexadécimal.


<a id="api-uo-getinfo"></a>
### [UO.GetInfo](FR-UO-Topic-diagnostics-introspection#uo-getinfo)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

Renvoie le nom du caractère uniquement pour le sélecteur de caractère exact.


<a id="api-uo-getint"></a>
### [UO.GetInt](FR-UO-Topic-character-Part-2#uo-getint)

[Personnage](FR-UO-Topic-character)

Lit l'intelligence actuelle (Intelligence, INT) du personnage.


<a id="api-uo-getlocked"></a>
### [UO.GetLocked](FR-UO-Topic-items#uo-getlocked)

[Objets](FR-UO-Topic-items)

Vérifie la paralysie mobile.


<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](FR-UO-Topic-world-geometry#uo-getmapcell)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Lit graphic, les drapeaux de hauteur et de terre dans une case de la carte.


<a id="api-uo-getmobile"></a>
### [UO.GetMobile](FR-UO-Topic-mobiles#uo-getmobile)

[Personnages et créatures](FR-UO-Topic-mobiles)

Collecte un enregistrement compact des propriétés une par une ID.


<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](FR-UO-Topic-mobiles#uo-getmobiles)

[Personnages et créatures](FR-UO-Topic-mobiles)

Obtient un tableau ID de caractères chargés correspondants/NPC. Il est nécessaire lorsque le script doit vérifier plusieurs cibles, sélectionner la sienne, calculer l'environnement ou ajouter sa propre condition avant une action.


<a id="api-uo-getname"></a>
### [UO.GetName](FR-UO-Topic-items#uo-getname)

[Objets](FR-UO-Topic-items)

Lit le nom d'un élément ou d'un personnage connu du client.


<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](FR-UO-Topic-character-Part-2#uo-getparalisa)

[Personnage](FR-UO-Topic-character)

Vérifie l'indicateur de paralysie du personnage connu du client.


<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](FR-UO-Topic-character-Part-2#uo-getparalysed)

[Personnage](FR-UO-Topic-character)

Vérifie l'indicateur de paralysie du personnage connu du client.


<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](FR-UO-Topic-character-Part-2#uo-getparalyzed)

[Personnage](FR-UO-Topic-character)

Vérifie l'indicateur de paralysie du personnage connu du client.


<a id="api-uo-getparent"></a>
### [UO.GetParent](FR-UO-Topic-containers#uo-getparent)

[Conteneurs](FR-UO-Topic-containers)

Lit le parent immédiat de l'élément.


<a id="api-uo-getprice"></a>
### [UO.GetPrice](FR-UO-Topic-shops-vendors#uo-getprice)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Lit le Item.Price connu du client pour l'article serial.


<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](FR-UO-Topic-items#uo-getquantity)

[Objets](FR-UO-Topic-items)

Lit le nombre d'unités dans une pile d'éléments.


<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](FR-UO-Topic-quests-virtues#uo-getquestarrow)

[Quêtes et vertus](FR-UO-Topic-quests-virtues)

Lit la position de la flèche de la tâche serveur. Permet au script de savoir où pointe la flèche reçue du serveur ; Elle ne lit pas la commande Track.


<a id="api-uo-getresist"></a>
### [UO.GetResist](FR-UO-Topic-character-Part-2#uo-getresist)

[Personnage](FR-UO-Topic-character)

Lit l'une des résistances de votre personnage à l'aide d'un sélecteur numérique ou de chaîne.


<a id="api-uo-getrun"></a>
### [UO.GetRun](FR-UO-Topic-movement#uo-getrun)

[Mouvement](FR-UO-Topic-movement)

Vérifie le drapeau en marche dans la dernière direction connue du mobile.


<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](FR-UO-Topic-character-Part-3#uo-getstatlockstate)

[Personnage](FR-UO-Topic-character)

Lit le mode de changement des caractéristiques locales.


<a id="api-uo-getstr"></a>
### [UO.GetStr](FR-UO-Topic-character-Part-3#uo-getstr)

[Personnage](FR-UO-Topic-character)

Lit la puissance actuelle (Strength, Str) du personnage.


<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](FR-UO-Topic-world-geometry#uo-getsurfacez)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Lit la hauteur moyenne de la surface du sol dans une cellule.


<a id="api-uo-gettitle"></a>
### [UO.GetTitle](FR-UO-Topic-character-Part-3#uo-gettitle)

[Personnage](FR-UO-Topic-character)

Lit le titre du personnage connu du client : par exemple, profession ou signature après le nom.


<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](FR-UO-Topic-items#uo-gettooltip)

[Objets](FR-UO-Topic-items)

Lit le texte des propriétés de l'objet fini à partir de OPL. GetTooltip et GetCliloc sont des synonymes.


<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](FR-UO-Topic-items#uo-gettooltiprec)

[Objets](FR-UO-Topic-items)

Lit les propriétés structurées : cliloc ID et les paramètres de chaque entrée OPL.


<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](FR-UO-Topic-localization#uo-getusercodepage)

[Localisation](FR-UO-Topic-localization)

Renvoie Encoding.Default.CodePage sans lire les paramètres de profil.


<a id="api-uo-getword"></a>
### [UO.GetWord](FR-UO-Topic-files-json-data#uo-getword)

[Fichiers / JSON / Données](FR-UO-Topic-files-json-data)

Obtient un seul mot ou champ à partir du texte. Utile pour analyser les coordonnées, une liste de priorités ou les paramètres de script enregistrés.


<a id="api-uo-ground"></a>
### [UO.Ground](FR-UO-Topic-containers#uo-ground)

[Conteneurs](FR-UO-Topic-containers)

Renvoie un indicatif de terrain spécial pour le paramètre de conteneur de recherche ou la destination de transfert.


<a id="api-uo-help"></a>
### [UO.Help](FR-UO-Topic-diagnostics-introspection#uo-help)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](FR-UO-Topic-client-ui#uo-helprequest)

[Client UI](FR-UO-Topic-client-ui)

Demande le menu d'aide du serveur.


<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](FR-UO-Topic-conversion-compatibility#uo-hex2int)

[Conversion et compatibilité](FR-UO-Topic-conversion-compatibility)

Convertit une valeur numérique ou un texte numérique en int.


<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](FR-UO-Topic-http#uo-http_body)

[HTTP](FR-UO-Topic-http)

Lit le texte de la dernière réponse HTTP de ce script. Par exemple, après HTTP_Get, vous pouvez analyser JSON avec les paramètres ou comparer la réponse de votre service avec la chaîne attendue. La lecture elle-même ne va pas au réseau.


<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](FR-UO-Topic-http#uo-http_get)

[HTTP](FR-UO-Topic-http)

Charge les données sur HTTP/HTTPS. Convient pour lire les paramètres de votre service ou recevoir un fichier ; ne gère pas la connexion du jeu et n'exécute pas le code téléchargé.


<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](FR-UO-Topic-http#uo-http_header)

[HTTP](FR-UO-Topic-http)

Lit les en-têtes de la dernière réponse HTTP de ce script : par exemple, Content-Type, pour connaître le format de données déclaré. Il ne s'agit pas du corps de la réponse, des en-têtes de requête ou du code numérique HTTP.


<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](FR-UO-Topic-http#uo-http_post)

[HTTP](FR-UO-Topic-http)

Envoie un texte à son service HTTP en utilisant la méthode POST et renvoie le texte de réponse. Par exemple, un script peut signaler un arrêt d'itinéraire. Il ne s'agit pas d'une commande Telegram/Discord toute faite : leur protocole, leur autorisation et leur format de demande nécessitent un support séparé.


<a id="api-uo-info"></a>
### [UO.Info](FR-UO-Topic-diagnostics-introspection#uo-info)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

Sans argument, permet au ciblage local de sélectionner un élément ou un personnage chargé. Après la sélection, la fenêtre C# Object Information s'ouvre et affiche les informations dans le journal. Le formulaire Info(serial) affiche immédiatement le texte sur l'objet spécifié dans le journal et n'ouvre pas l'inspecteur. Si la sélection interactive n'est pas disponible, le formulaire sans argument utilise lasttarget. Pour les tuiles terrestres et statiques, utilisez InfoTile.

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](FR-UO-Topic-diagnostics-introspection#uo-infocolor)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

Enregistre la couleur de l'objet au format hexadécimal 0xHHHH. Sans argument, lasttarget est utilisé ; il n'y a pas de valeur de retour.

<a id="api-uo-inj2euo"></a>
### [UO.Inj2EUO](FR-UO-Topic-conversion-compatibility#uo-inj2euo)

[Conversion et compatibilité](FR-UO-Topic-conversion-compatibility)

Encode le numéro de bit 32 serial avec les lettres A..Z pour EasyUO.


<a id="api-uo-inparty"></a>
### [UO.InParty](FR-UO-Topic-party#uo-inparty)

[Groupe](FR-UO-Topic-party)

Vérifie la présence d'un groupe actuel en fonction du statut de partie du client.


<a id="api-uo-int"></a>
### [UO.Int](FR-UO-Topic-character-Part-3#uo-int)

[Personnage](FR-UO-Topic-character)

Lit l'intelligence actuelle (Intelligence, INT) du personnage.


<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](FR-UO-Topic-conversion-compatibility#uo-int2hex)

[Conversion et compatibilité](FR-UO-Topic-conversion-compatibility)

Formate int sous forme de chaîne hexadécimale serial.


<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](FR-UO-Topic-party#uo-invitetoparty)

[Groupe](FR-UO-Topic-party)

Demande une invitation pour qu'un personnage rejoigne le groupe.


<a id="api-uo-isfemale"></a>
### [UO.IsFemale](FR-UO-Topic-character-Part-3#uo-isfemale)

[Personnage](FR-UO-Topic-character)

Vérifie le signe du sexe féminin mobile.


<a id="api-uo-isflying"></a>
### [UO.IsFlying](FR-UO-Topic-character-Part-3#uo-isflying)

[Personnage](FR-UO-Topic-character)

Vérifie si le personnage vole actuellement. Ceci est généralement nécessaire pour Gargoyle : par exemple, avant de démarrer un itinéraire ou avant de demander l'autorisation d'un vol. Répond à la question « Mon personnage vole-t-il maintenant ? » sans argument. La commande lit uniquement l'état : elle ne permet pas de voler, d'atterrir ou de déplacer le personnage.


<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](FR-UO-Topic-character-Part-3#uo-isfrozen)

[Personnage](FR-UO-Topic-character)

Vérifie l'indicateur de paralysie du personnage connu du client.


<a id="api-uo-ishouse"></a>
### [UO.IsHouse](FR-UO-Topic-multis-houses#uo-ishouse)

[Multis & Maisons](FR-UO-Topic-multis-houses)

Vérifie le drapeau multi pour un objet chargé : une maison, un navire ou une autre structure multi-tuiles.


<a id="api-uo-ismovable"></a>
### [UO.IsMovable](FR-UO-Topic-items#uo-ismovable)

[Objets](FR-UO-Topic-items)

Vérifie les signes locaux de portabilité d'un élément connu à l'aide des règles de sélection Classic UO.


<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](FR-UO-Topic-character-Part-3#uo-isparalysed)

[Personnage](FR-UO-Topic-character)

Vérifie l'indicateur de paralysie du personnage connu du client.


<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](FR-UO-Topic-character-Part-3#uo-isparalyzed)

[Personnage](FR-UO-Topic-character)

Vérifie l'indicateur de paralysie du personnage connu du client.


<a id="api-uo-isrunning"></a>
### [UO.IsRunning](FR-UO-Topic-movement#uo-isrunning)

[Mouvement](FR-UO-Topic-movement)

Vérifie le drapeau en marche dans la dernière direction connue du mobile.


<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](FR-UO-Topic-character-Part-3#uo-isyellowhits)

[Personnage](FR-UO-Topic-character)

Vérifie le mobile du drapeau de la barre de santé jaune.


<a id="api-uo-keypress"></a>
### [UO.KeyPress](FR-UO-Topic-mouse-keyboard#uo-keypress)

[Souris et clavier](FR-UO-Topic-mouse-keyboard)

Synthétise une ou plusieurs pressions de touches virtuelles.


<a id="api-uo-launch"></a>
### [UO.Launch](FR-UO-Topic-scripts-runtime#uo-launch)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-light"></a>
### [UO.Light](FR-UO-Topic-sound-visual-environment#uo-light)

[Sound & Visual Environment](FR-UO-Topic-sound-visual-environment)

Définit localement l’éclairage global du client.


<a id="api-uo-lineid"></a>
### [UO.LineID](FR-UO-Topic-journal#uo-lineid)

[Journal](FR-UO-Topic-journal)

Renvoie le chiffre serial de l'auteur de l'entrée de journal sélectionnée.


<a id="api-uo-lineindex"></a>
### [UO.LineIndex](FR-UO-Topic-journal#uo-lineindex)

[Journal](FR-UO-Topic-journal)

Renvoie l'index actuel de l'entrée sélectionnée, si elle est toujours stockée dans le journal.


<a id="api-uo-linename"></a>
### [UO.LineName](FR-UO-Topic-journal#uo-linename)

[Journal](FR-UO-Topic-journal)

Renvoie le nom de l'auteur de l'entrée de journal sélectionnée.


<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](FR-UO-Topic-world-geometry-Part-2#uo-losoptions)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Lit ou enregistre le runtime du masque de paramètres local LOS.


<a id="api-uo-mfgi"></a>
### [UO.MFGI](FR-UO-Topic-search-Part-2#uo-mfgi)

[Rechercher](FR-UO-Topic-search)

Imprime la liste actuelle des résultats de recherche.


<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](FR-UO-Topic-mobiles#uo-mobilecanberenamed)

[Personnages et créatures](FR-UO-Topic-mobiles)

Vérifie le signe connu du client concernant la capacité de renommer le mobile.


<a id="api-uo-morph"></a>
### [UO.Morph](FR-UO-Topic-client-ui#uo-morph)

[Client UI](FR-UO-Topic-client-ui)

Modifie localement le graphic du personnage actuel.


<a id="api-uo-msg"></a>
### [UO.Msg](FR-UO-Topic-speech-chat#uo-msg)

[Discours et discussion](FR-UO-Topic-speech-chat)

Affiche un message local sur la progression du script ou la condition d'arrêt. Vous le voyez, pas les autres joueurs.


<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](FR-UO-Topic-movement-Part-2#uo-opendoor)

[Mouvement](FR-UO-Topic-movement)

Demande que la porte soit ouverte pour le personnage.


<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](FR-UO-Topic-character-Part-4#uo-paralyzed)

[Personnage](FR-UO-Topic-character)

Vérifie l'indicateur de paralysie du personnage connu du client.


<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](FR-UO-Topic-party#uo-partyacceptinvite)

[Groupe](FR-UO-Topic-party)

Accepte l'invitation enregistrée au groupe.


<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](FR-UO-Topic-party#uo-partycanlootme)

[Groupe](FR-UO-Topic-party)

Change si les membres du groupe sont autorisés à retirer des objets d'un cadavre.


<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](FR-UO-Topic-party#uo-partydeclineinvite)

[Groupe](FR-UO-Topic-party)

Refuse une invitation de groupe enregistrée.


<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](FR-UO-Topic-party#uo-partyleave)

[Groupe](FR-UO-Topic-party)

Demande au personnage actuel de quitter le groupe.


<a id="api-uo-picking"></a>
### [UO.Picking](FR-UO-Topic-items-Part-2#uo-picking)

[Objets](FR-UO-Topic-items)

Vérifie si le curseur du client est occupé par un élément ramassé.


<a id="api-uo-playwav"></a>
### [UO.PlayWav](FR-UO-Topic-sound-visual-environment#uo-playwav)

[Sound & Visual Environment](FR-UO-Topic-sound-visual-environment)

Lit un fichier audio local.


<a id="api-uo-predictedx"></a>
### [UO.PredictedX](FR-UO-Topic-movement-Part-2#uo-predictedx)

[Mouvement](FR-UO-Topic-movement)

Lit la coordonnée X prédite après les pas déjà mis en file d'attente du personnage.


<a id="api-uo-predictedy"></a>
### [UO.PredictedY](FR-UO-Topic-movement-Part-2#uo-predictedy)

[Mouvement](FR-UO-Topic-movement)

Lit la coordonnée Y prédite après les pas déjà mis en file d'attente du personnage.


<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](FR-UO-Topic-movement-Part-2#uo-predictedz)

[Mouvement](FR-UO-Topic-movement)

Lit la hauteur Z prévue après les pas déjà mis en file d'attente du personnage.


<a id="api-uo-press"></a>
### [UO.Press](FR-UO-Topic-mouse-keyboard#uo-press)

[Souris et clavier](FR-UO-Topic-mouse-keyboard)

Synthétise une ou plusieurs pressions de touches virtuelles.


<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](FR-UO-Topic-proxy#uo-proxyip)

[Proxy](FR-UO-Topic-proxy)

Lit l'adresse proxy du profil actuel pour vérifier l'itinéraire sélectionné avant de se connecter.


<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](FR-UO-Topic-proxy#uo-proxyport)

[Proxy](FR-UO-Topic-proxy)

Lit le port proxy du profil actuel pour vérifier la paire adresse/port.


<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](FR-UO-Topic-quests-virtues#uo-questrequest)

[Quêtes et vertus](FR-UO-Topic-quests-virtues)

Demande le menu des tâches du serveur.


<a id="api-uo-random"></a>
### [UO.Random](FR-UO-Topic-files-json-data#uo-random)

[Fichiers / JSON / Données](FR-UO-Topic-files-json-data)

Renvoie un entier aléatoire. La nouvelle forme UO.Random(min, max) sélectionne le nombre FROM min TO max inclus. La forme précédente UO.Random(max) est conservée : elle sélectionne de 0 à max−1. Le résultat peut être stocké dans une variable et utilisé comme délai, coordonnée, index ou condition.


<a id="api-uo-rename"></a>
### [UO.Rename](FR-UO-Topic-mobiles#uo-rename)

[Personnages et créatures](FR-UO-Topic-mobiles)

Demande un changement de nom de personnage/animal.


<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](FR-UO-Topic-mobiles#uo-renamemobile)

[Personnages et créatures](FR-UO-Topic-mobiles)

Demande un changement de nom de personnage/animal.


<a id="api-uo-requeststats"></a>
### [UO.RequestStats](FR-UO-Topic-character-Part-4#uo-requeststats)

[Personnage](FR-UO-Topic-character)

Demande le statut du personnage par serial.


<a id="api-uo-resend"></a>
### [UO.Resend](FR-UO-Topic-client-connection#uo-resend)

[Client et connexion](FR-UO-Topic-client-connection)

Envoie une demande pour resynchroniser le monde.


<a id="api-uo-salute"></a>
### [UO.Salute](FR-UO-Topic-speech-chat#uo-salute)

[Discours et discussion](FR-UO-Topic-speech-chat)

Demande une animation de salutation.


<a id="api-uo-scanint"></a>
### [UO.ScanInt](FR-UO-Topic-conversion-compatibility#uo-scanint)

[Conversion et compatibilité](FR-UO-Topic-conversion-compatibility)

Recherche le premier nombre double/hex signé dans la chaîne, en commençant à la position.


<a id="api-uo-set"></a>
### [UO.Set](FR-UO-Topic-profiles-configuration#uo-set)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Modifie l'un des trois paramètres hérités.


<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](FR-UO-Topic-character-Part-4#uo-setarextparams)

[Personnage](FR-UO-Topic-character)

Spécifie un serveur dans la liste des fragments et un caractère pour une connexion ultérieure. Utile lorsque le script doit être reconnecté par un certain personnage du même compte.


<a id="api-uo-setarm"></a>
### [UO.SetArm](FR-UO-Topic-character-Part-4#uo-setarm)

[Personnage](FR-UO-Topic-character)

Mémorise l'arme et le bouclier actuels dans un ensemble nommé.


<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](FR-UO-Topic-shops-vendors#uo-setautobuydelay)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Définit le délai d'achat automatique et enregistre le profil actuel.


<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](FR-UO-Topic-shops-vendors#uo-setautoselldelay)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Définit le délai de vente automatique et enregistre le profil actuel.


<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](FR-UO-Topic-search-Part-2#uo-setbadlocation)

[Rechercher](FR-UO-Topic-search)

Ajoute X/Y à la liste des cellules interdites pour les itinéraires suivants MoveXY, MoveXYZ et requêtes GetPathArray/GetPathArray3D.


<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](FR-UO-Topic-containers#uo-setcatchbag)

[Conteneurs](FR-UO-Topic-containers)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-setdefault"></a>
### [UO.SetDefault](FR-UO-Topic-profiles-configuration#uo-setdefault)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Enregistre l'alias nommé serial dans l'état d'exécution.


<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](FR-UO-Topic-profiles-configuration#uo-seteasyuo)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Écrit une valeur de chaîne dans le registre Windows EasyUO.


<a id="api-uo-setevent"></a>
### [UO.SetEvent](FR-UO-Topic-scripts-runtime#uo-setevent)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Active ou désactive la surveillance des changements dans l'état du personnage et vous permet de sélectionner une réaction unique ou répétitive. Par exemple, vous pouvez annuler la cible restante une fois après la mort ou recevoir des avertissements concernant une faible endurance. Le gestionnaire est spécifié séparément de la condition ; le script principal doit continuer à exécuter UO.Wait.


<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](FR-UO-Topic-scripts-runtime#uo-seteventproc)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Désigne une procédure que le client exécutera lorsqu'un état observé change : par exemple, lorsque la santé est perdue, que le mana change ou qu'un nouveau mobile apparaît. Permet de séparer la réaction du cycle principal. L'enregistrement lui-même n'exécute rien : le script principal doit rester actif ; Les points de contrôle C#, WaitAsync et UO.Wait gèrent les événements.


<a id="api-uo-setrec"></a>
### [UO.SetRec](FR-UO-Topic-record-playback#uo-setrec)

[Enregistrement / Lecture](FR-UO-Topic-record-playback)

Prépare l'enregistrement de la prochaine commande héritée UO.


<a id="api-uo-setseason"></a>
### [UO.SetSeason](FR-UO-Topic-sound-visual-environment#uo-setseason)

[Sound & Visual Environment](FR-UO-Topic-sound-visual-environment)

Modifie localement la saison affichée.


<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](FR-UO-Topic-client-ui#uo-setshowz)

[Client UI](FR-UO-Topic-client-ui)

Modifie le runtime du drapeau local showZ.


<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](FR-UO-Topic-client-ui#uo-setsilentmode)

[Client UI](FR-UO-Topic-client-ui)

Modifie le runtime du drapeau local SilentMode.


<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](FR-UO-Topic-character-Part-4#uo-setstatlockstate)

[Personnage](FR-UO-Topic-character)

Demande un changement de mode caractéristique.


<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](FR-UO-Topic-character-Part-4#uo-setstatstate)

[Personnage](FR-UO-Topic-character)

Demande un changement de mode caractéristique.


<a id="api-uo-shardname"></a>
### [UO.ShardName](FR-UO-Topic-client-connection#uo-shardname)

[Client et connexion](FR-UO-Topic-client-connection)

Lit le nom du fragment.


<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](FR-UO-Topic-conversion-compatibility#uo-shutdownwindows)

[Conversion et compatibilité](FR-UO-Topic-conversion-compatibility)

Rejette toujours une tentative d’arrêt de Windows à partir d’un script.


<a id="api-uo-snap"></a>
### [UO.Snap](FR-UO-Topic-client-ui#uo-snap)

[Client UI](FR-UO-Topic-client-ui)

Enregistre un instantané de la fenêtre graphique du client.


<a id="api-uo-snoop"></a>
### [UO.Snoop](FR-UO-Topic-skills#uo-snoop)

[Compétences](FR-UO-Topic-skills)

Utilise un conteneur/objet, demandant généralement qu'il soit ouvert.


<a id="api-uo-sound"></a>
### [UO.Sound](FR-UO-Topic-sound-visual-environment#uo-sound)

[Sound & Visual Environment](FR-UO-Topic-sound-visual-environment)

Lit le son sur ID à partir des ressources client.


<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](FR-UO-Topic-skills#uo-stealthcnt)

[Compétences](FR-UO-Topic-skills)

Lit le compteur de décalage de furtivité local du personnage.


<a id="api-uo-stealthinfo"></a>
### [UO.ClientInfo](FR-UO-Topic-diagnostics-introspection#uo-clientinfo)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

Lit de brèves informations sur le client en cours d’exécution.


<a id="api-uo-Convert.ToString"></a>
### UO.Str

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](FR-UO-Topic-sound-visual-environment#uo-ticksanim)

[Sound & Visual Environment](FR-UO-Topic-sound-visual-environment)

Lit la marque enregistrée TicksAnim.


<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](FR-UO-Topic-items-Part-2#uo-ticksuse)

[Objets](FR-UO-Topic-items)

Lit la marque enregistrée TicksUse.


<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](FR-UO-Topic-character-Part-4#uo-togglefly)

[Personnage](FR-UO-Topic-character)

Demande de changer le vol de votre propre Gargouille : du sol au vol, du vol au sol. Il s'agit d'une action et UO.Flying() vérifie uniquement le statut. La commande sera utile avant un itinéraire qui nécessite un certain mode.


<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](FR-UO-Topic-character-Part-5#uo-unsetarm)

[Personnage](FR-UO-Topic-character)

Supprime une entrée pour un ensemble d'armes nommé sans désarmer le personnage.


<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](FR-UO-Topic-containers#uo-unsetcatchbag)

[Conteneurs](FR-UO-Topic-containers)

Efface le conteneur de réception pour Grab.


<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](FR-UO-Topic-items-Part-2#uo-usefromground)

[Objets](FR-UO-Topic-items)

Recherche un objet du graphic donné sur le terrain/dans le monde et appelle immédiatement son application. Généralement utilisé pour les objets à proximité, comme l'ouverture d'un sac à dos. Une fonctionnalité importante de ce runtime : la recherche est basée sur FindType et peut également trouver mobile avec le même body ; Il ne s’agit pas strictement d’une sélection d’éléments uniquement. Pour les éléments avec un rayon explicite et une sélection la plus proche, utilisez UseType(..., ground, ...).


<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](FR-UO-Topic-character-Part-5#uo-useotherpaperdollscroll)

[Personnage](FR-UO-Topic-character)

Utilise le serial spécifié via bridge.UseObject, ouvrant généralement la poupée de papier du personnage.


<a id="api-uo-useproxy"></a>
### [UO.UseProxy](FR-UO-Topic-proxy#uo-useproxy)

[Proxy](FR-UO-Topic-proxy)

Vérifie si cette session est configurée pour se connecter via un proxy.


<a id="api-uo-userec"></a>
### [UO.UseRec](FR-UO-Topic-record-playback#uo-userec)

[Enregistrement / Lecture](FR-UO-Topic-record-playback)

Répète la commande héritée enregistrée UO.


<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](FR-UO-Topic-character-Part-5#uo-useselfpaperdollscroll)

[Personnage](FR-UO-Topic-character)

Utilise le personnage actuel, ouvrant généralement une paperdoll.


<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](FR-UO-Topic-quests-virtues#uo-usevirtue)

[Quêtes et vertus](FR-UO-Topic-quests-virtues)

Demande l’application de la vertu.


<a id="api-uo-version"></a>
### [UO.Version](FR-UO-Topic-diagnostics-introspection#uo-version)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

Imprime le nom et la version d'exécution du produit.
<!-- EXECUTION-OWNERSHIP -->

## État d’exécution et paramètres de jeu

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

La case C# IDE graphique commande l’éditeur et non l’exécution du moteur. L’autorisation explicite du module d’une session dans Manager est un contrôle distinct.

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)
