[Українська](Runtime-API-24-Persistent-State) · [Русский](RU-Runtime-API-24-Persistent-State) · [English](EN-Runtime-API-24-Persistent-State) · [Deutsch](DE-Runtime-API-24-Persistent-State) · [Français](FR-Runtime-API-24-Persistent-State) · [Italiano](IT-Runtime-API-24-Persistent-State) · [Español](ES-Runtime-API-24-Persistent-State) · [繁體中文](ZH-TW-Runtime-API-24-Persistent-State) · [日本語](JA-Runtime-API-24-Persistent-State) · [한국어](KO-Runtime-API-24-Persistent-State)

# Runtime API — État persistant

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-adddir"></a>
### [UO.AddDir](FR-UO-Topic-movement#uo-adddir)

[Mouvement](FR-UO-Topic-movement)

Ajoute les valeurs transmises à la liste de compatibilité du même nom pour le runtime actuel. Les éléments sont sérialisés via |; Il s'agit d'une modification de la liste locale et non d'une action de jeu indépendante.

<a id="api-uo-addfigure"></a>
### [UO.AddFigure](FR-UO-Topic-client-ui#uo-addfigure)

[Client UI](FR-UO-Topic-client-ui)

Creates a persistent client-side overlay entry used by the actual ClassicUO `WorldMapGump`. The map renders line, ellipse, rectangle, direction-arrow and text figure kinds. World-coordinate figures follow the current map transform/zoom; screen-coordinate figures are relative to the map gump. The returned ID is used by `UpdateFigure` and `RemoveFigure`.

<a id="api-uo-addgate"></a>
### [UO.AddGate](FR-UO-Topic-magic#uo-addgate)

[Magie](FR-UO-Topic-magic)

La commande est utilisée pour ajouter des frais de porte au runbook Object standard.

<a id="api-uo-alarm"></a>
### [UO.Alarm](FR-UO-Topic-sound-visual-environment#uo-alarm)

[Sound & Visual Environment](FR-UO-Topic-sound-visual-environment)

Imprime le mot Alarm dans le syslog local ClassicUO. À utiliser comme note sur l'occurrence d'une condition dans le script.

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](FR-UO-Topic-movement#uo-alwaysrun)

[Mouvement](FR-UO-Topic-movement)

Modifie l'état de la case à cocher dans les options du client Always Run (si le client prend en charge cette option).

<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](FR-UO-Topic-diagnostics-introspection#uo-apinameexists)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

Renvoie 1 si le nom de commande spécifié est enregistré au moment de l'exécution, 0 sinon. Pour vérifier le nombre d'arguments, utilisez ApiSignatureExists, pour les valeurs sans appel, utilisez ApiParameterExists.

<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](FR-UO-Topic-diagnostics-introspection#uo-apiparameterexists)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

Vérifie une valeur d'exécution enregistrée ou un objet nommé. Renvoie 1 ou 0. Un nom vide donne 0 ; les options avec UO sont cochées. et sans préfixe.

<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](FR-UO-Topic-diagnostics-introspection#uo-apisignatureexists)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

Renvoie 1 s'il existe un enregistrement du nom spécifié avec le nombre d'arguments donné. Il s'agit d'une vérification de nom et d'arité, et non d'une confirmation des types de valeur ou de la disponibilité des objets de jeu.

<a id="api-uo-arm"></a>
### [UO.Arm](FR-UO-Topic-character#uo-arm)

[Personnage](FR-UO-Topic-character)

Supprime toutes les armes, puis s'arme avec l'ensemble my_name, préalablement mémorisé par la commande SetArm.

<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](FR-UO-Topic-shops-vendors#uo-autobuy)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Installe un hook automatique pour les achats auprès des fournisseurs.

<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](FR-UO-Topic-shops-vendors#uo-autobuyex)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Version étendue de AutoBuy avec filtrage supplémentaire par prix et nom d'article.

<a id="api-uo-autosell"></a>
### [UO.AutoSell](FR-UO-Topic-shops-vendors#uo-autosell)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Configure un hook automatique pour vendre aux fournisseurs.

<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](FR-UO-Topic-combat#uo-bandageself)

[Combat](FR-UO-Topic-combat)

Tente d'utiliser des bandages sur le personnage actuel.

<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](FR-UO-Topic-books#uo-booksetheader)

[Livres](FR-UO-Topic-books)

Finds the currently open `ModernBookGump`, verifies that it is editable, updates the visible title/author controls and sends `Send_BookHeaderChanged` (or the old-protocol header packet when required by the client version).

<a id="api-uo-bow"></a>
### [UO.Bow](FR-UO-Topic-speech-chat#uo-bow)

[Discours et discussion](FR-UO-Topic-speech-chat)

Effectue le geste « s'incliner » - le personnage s'incline.

<a id="api-uo-boxhack"></a>
### [UO.BoxHack](FR-UO-Topic-conversion-compatibility#uo-boxhack)

[Conversion et compatibilité](FR-UO-Topic-conversion-compatibility)

Commande obsolète pour réparer un autre client natif. Dans ClassicUO, il imprime uniquement un message indiquant qu'un tel correctif n'est pas requis. N'altère pas le mouvement, la parole ou les contenants.

<a id="api-uo-buy"></a>
### [UO.Buy](FR-UO-Topic-shops-vendors#uo-buy)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Au nom du vendeur name ajoute le mot-clé d'achat du fichier injection.ini (généralement acheter) et prononce cette phrase, après quoi il achète des choses selon la liste du menu d'achat, que le vendeur affichera.

<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](FR-UO-Topic-mobiles#uo-canchangename)

[Personnages et créatures](FR-UO-Topic-mobiles)

Renvoie un pointeur vers la possibilité de modifier le nom du caractère spécifié.

<a id="api-uo-checklag"></a>
### [UO.CheckLag](FR-UO-Topic-client-connection#uo-checklag)

[Client et connexion](FR-UO-Topic-client-connection)

Sends a tokenized 0x73 ping packet and waits for the matching server echo up to timeoutMS. It does not substitute IsOnline() for a network round trip.

<a id="api-uo-checklos"></a>
### [UO.CheckLOS](FR-UO-Topic-world-geometry#uo-checklos)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Un résultat positif nécessite d’atteindre un point final. Le dépassement de la limite de traversée et les coordonnées invalides ne sont pas considérés comme un succès.

<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](FR-UO-Topic-client-ui#uo-circletrans)

[Client UI](FR-UO-Topic-client-ui)

Modifie l'état de la case à cocher dans les options du client Transparency Circle.

<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](FR-UO-Topic-client-ui#uo-clearfigures)

[Client UI](FR-UO-Topic-client-ui)

Clears every client-side map figure created through the C# `AddFigure` API. Normal World Map marker files/user markers are not affected.

<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](FR-UO-Topic-client-ui#uo-clearinfowindow)

[Client UI](FR-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-closeuo"></a>
### [UO.CloseUO](FR-UO-Topic-client-connection#uo-closeuo)

[Client et connexion](FR-UO-Topic-client-connection)

Fermez la fenêtre du client Ultima Online.

<a id="api-uo-concolor"></a>
### [UO.ConColor](FR-UO-Topic-client-ui#uo-concolor)

[Client UI](FR-UO-Topic-client-ui)

Change la couleur du texte qu'Injection écrit dans la console.

<a id="api-uo-connect"></a>
### [UO.Connect](FR-UO-Topic-client-connection#uo-connect)

[Client et connexion](FR-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](FR-UO-Topic-menus-context-menus#uo-consoleentryreply)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](FR-UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](FR-UO-Topic-world-geometry#uo-convertintegertoflags)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-disarm"></a>
### [UO.Disarm](FR-UO-Topic-character#uo-disarm)

[Personnage](FR-UO-Topic-character)

Enlève les objets des deux mains (droite et gauche) dans le sac à dos du personnage.

<a id="api-uo-disconnect"></a>
### [UO.Disconnect](FR-UO-Topic-client-connection#uo-disconnect)

[Client et connexion](FR-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-dismount"></a>
### [UO.Dismount](FR-UO-Topic-character#uo-dismount)

[Personnage](FR-UO-Topic-character)

Descendez de cheval et mettez une « selle » dans votre sac à dos - un objet associé au cheval, voyez-vous.

<a id="api-uo-dist"></a>
### [UO.Dist](FR-UO-Topic-world-geometry#uo-dist)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Renvoie la distance en tuiles entre deux points (X1, Y1) et (X2, Y2).

<a id="api-uo-drag"></a>
### [UO.Drag](FR-UO-Topic-items#uo-drag)

[Objets](FR-UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dump"></a>
### [UO.Dump](FR-UO-Topic-diagnostics-introspection#uo-dump)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

Écrit toutes les choses connues dans le monde dans un fichier journal, indiquant les principaux paramètres.

<a id="api-uo-dye"></a>
### [UO.Dye](FR-UO-Topic-items#uo-dye)

[Objets](FR-UO-Topic-items)

Ancienne commande conservée pour des raisons de compatibilité.

<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](FR-UO-Topic-speech-chat#uo-emoteaction)

[Discours et discussion](FR-UO-Topic-speech-chat)

Passe le nom de chaîne de l'animation/action à GameActions.EmoteAction. Il s'agit d'une action de personnage, et non d'une impression de texte normal dans un journal.

<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](FR-UO-Topic-conversion-compatibility#uo-euo2id)

[Conversion et compatibilité](FR-UO-Topic-conversion-compatibility)

Décode l'entrée de lettre EasyUO en un identifiant numérique. Les deux commandes utilisent DecodeEasyUoId ; le résultat est int, pas une chaîne hexadécimale.

<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](FR-UO-Topic-conversion-compatibility#uo-euo2inj)

[Conversion et compatibilité](FR-UO-Topic-conversion-compatibility)

Convertit la notation littérale serial EasyUO (base 26, A=0) en chaîne hexadécimale Injection. Les lettres ne sont pas sensibles à la casse ; les caractères autres que des lettres sont ignorés. La fonction inverse est Inj2EUO.

<a id="api-uo-exists"></a>
### [UO.Exists](FR-UO-Topic-items#uo-exists)

[Objets](FR-UO-Topic-items)

Vérifie si serial est présent dans le monde client chargé : 1 - objet trouvé, 0 - non. La surcharge de chaîne résout d'abord le nom de l'objet. L'absence du monde client ne prouve pas la suppression sur le serveur.

<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](FR-UO-Topic-diagnostics-introspection#uo-extendedinfo)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

Renvoie des informations étendues sur un caractère sous forme d'entrée TExtendedInfo.

<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](FR-UO-Topic-client-ui#uo-fillinfowindow)

[Client UI](FR-UO-Topic-client-ui)

Writes to the Info Window through the client text-information route. It does not merely emit a normal in-game/system chat message.

<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](FR-UO-Topic-client-ui#uo-fillnewwindow)

[Client UI](FR-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](FR-UO-Topic-speech-chat#uo-filterspeech)

[Discours et discussion](FR-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](FR-UO-Topic-sound-visual-environment#uo-filterweather)

[Sound & Visual Environment](FR-UO-Topic-sound-visual-environment)

Active/désactive l'autorisation de modifier la météo.

<a id="api-uo-fixtalk"></a>
### [UO.FixTalk](FR-UO-Topic-speech-chat#uo-fixtalk)

[Discours et discussion](FR-UO-Topic-speech-chat)

Commande obsolète pour réparer un autre client natif. Dans ClassicUO, il imprime uniquement un message indiquant qu'un tel correctif n'est pas requis. N'altère pas le mouvement, la parole ou les contenants.

<a id="api-uo-flying"></a>
### [UO.Flying](FR-UO-Topic-character#uo-flying)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-fontcolor"></a>
### [UO.FontColor](FR-UO-Topic-client-ui#uo-fontcolor)

[Client UI](FR-UO-Topic-client-ui)

Définit la couleur de la parole de votre personnage.

<a id="api-uo-forget"></a>
### [UO.Forget](FR-UO-Topic-items#uo-forget)

[Objets](FR-UO-Topic-items)

Supprime un objet de la mémoire d'injection.

<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](FR-UO-Topic-journal#uo-foundedparamid)

[Journal](FR-UO-Topic-journal)

Compatibility alias for the pattern-selection state used by journal searches. For `'first|second|third'`, matching `second` sets `FoundedParamId()` to `1`. It no longer exposes the internal ClassicUO journal text/message type.

<a id="api-uo-frozen"></a>
### [UO.Frozen](FR-UO-Topic-character#uo-frozen)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-funrunning"></a>
### [UO.FunRunning](FR-UO-Topic-scripts-runtime#uo-funrunning)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Renvoie 1 si la procédure a été trouvée par le manager C# et est en cours d'exécution, sinon 0. L'argument est le nom de la procédure.

<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](FR-UO-Topic-client-connection#uo-gameserveripstring)

[Client et connexion](FR-UO-Topic-client-connection)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getaltname"></a>
### [UO.GetAltName](FR-UO-Topic-items#uo-getaltname)

[Objets](FR-UO-Topic-items)

Renvoie le "nom alternatif" de l'objet avec ObjID.

<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](FR-UO-Topic-shops-vendors#uo-getautobuydelay)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Renvoie le délai (en millisecondes) appliqué après chaque opération d'achat automatique via AutoBuy ou AutoBuyEx .

<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](FR-UO-Topic-shops-vendors#uo-getautoselldelay)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Renvoie le délai (en millisecondes) appliqué après chaque opération de vente automatique via AutoSell .

<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](FR-UO-Topic-buffs-effects#uo-getbuffbarinfo)

[Buffs et effets](FR-UO-Topic-buffs-effects)

Renvoie une liste des buffs et débuffs actifs du personnage.

<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](FR-UO-Topic-localization#uo-getcliloc)

[Localisation](FR-UO-Topic-localization)

Renvoie le texte de l'info-bulle d'un objet avec ObjID sous forme de chaîne prête à l'emploi.

<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](FR-UO-Topic-localization#uo-getclilocbyid)

[Localisation](FR-UO-Topic-localization)

Renvoie une chaîne cliloc localisée au ClilocID spécifié.

<a id="api-uo-getcolor"></a>
### [UO.GetColor](FR-UO-Topic-items#uo-getcolor)

[Objets](FR-UO-Topic-items)

Renvoie la couleur (hue) de l'objet avec ObjID .

<a id="api-uo-getcontent"></a>
### [UO.GetContent](FR-UO-Topic-containers#uo-getcontent)

[Conteneurs](FR-UO-Topic-containers)

Renvoie le contenu du conteneur avec ID sous forme de tableau d'entrées TContentItemData.

<a id="api-uo-getdex"></a>
### [UO.GetDex](FR-UO-Topic-character#uo-getdex)

[Personnage](FR-UO-Topic-character)

Reads Dexterity from `PlayerMobile`. `UO.GetDex()` is equivalent to reading the active player's value. `UO.GetDex(self)` reads the same value.

<a id="api-uo-getdir"></a>
### [UO.GetDir](FR-UO-Topic-movement#uo-getdir)

[Mouvement](FR-UO-Topic-movement)

Renvoie un paramètre objet (personnage du joueur par défaut) - direction, de 0 à 7

<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](FR-UO-Topic-profiles-configuration#uo-geteasyuo)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Renvoie la valeur de la variable globale EasyUO par son numéro d'index.

<a id="api-uo-getflags"></a>
### [UO.GetFlags](FR-UO-Topic-items#uo-getflags)

[Objets](FR-UO-Topic-items)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getflying"></a>
### [UO.GetFlying](FR-UO-Topic-character-Part-2#uo-getflying)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](FR-UO-Topic-character-Part-2#uo-getfrozen)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](FR-UO-Topic-items#uo-getgraphic)

[Objets](FR-UO-Topic-items)

Renvoie un paramètre d'objet (personnage du joueur par défaut) - type d'objet

<a id="api-uo-getinfo"></a>
### [UO.GetInfo](FR-UO-Topic-diagnostics-introspection#uo-getinfo)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

Dans l'implémentation actuelle, il prend la chaîne exacte « caractère » et renvoie le nom de son caractère. Pour toute autre valeur, renvoie la chaîne "UNKNOWN". Il ne s'agit pas d'une commande de fenêtre Info, ni d'une requête de propriété arbitraire à usage général.

<a id="api-uo-getint"></a>
### [UO.GetInt](FR-UO-Topic-character-Part-2#uo-getint)

[Personnage](FR-UO-Topic-character)

Reads Intelligence from `PlayerMobile`. `UO.GetInt()` is equivalent to reading the active player's value. `UO.GetInt(self)` reads the same value.

<a id="api-uo-getlocked"></a>
### [UO.GetLocked](FR-UO-Topic-items#uo-getlocked)

[Objets](FR-UO-Topic-items)

Lit le drapeau de paralysie du personnage chargé : 1 - IsParalyzed est défini, sinon 0. Ne vérifie pas les serrures du coffre ou des portes.

<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](FR-UO-Topic-world-geometry#uo-getmapcell)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getmobile"></a>
### [UO.GetMobile](FR-UO-Topic-mobiles#uo-getmobile)

[Personnages et créatures](FR-UO-Topic-mobiles)

Renvoie des données détaillées sur le mobile à partir de ID sous la forme d'un enregistrement TMobileData.

<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](FR-UO-Topic-mobiles#uo-getmobiles)

[Personnages et créatures](FR-UO-Topic-mobiles)

Énumère uniquement les World.Mobiles chargés ; Les objets Item ordinaires sont exclus. Les filtres facultatifs et l’ordre le plus proche sont appliqués par le Search Core partagé.

<a id="api-uo-getname"></a>
### [UO.GetName](FR-UO-Topic-items#uo-getname)

[Objets](FR-UO-Topic-items)

Renvoie le nom de l'objet avec ObjID .

<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](FR-UO-Topic-character-Part-2#uo-getparalisa)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](FR-UO-Topic-character-Part-2#uo-getparalysed)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](FR-UO-Topic-character-Part-2#uo-getparalyzed)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-getparent"></a>
### [UO.GetParent](FR-UO-Topic-containers#uo-getparent)

[Conteneurs](FR-UO-Topic-containers)

Renvoie ID du conteneur parent de l'objet avec ObjID .

<a id="api-uo-getprice"></a>
### [UO.GetPrice](FR-UO-Topic-shops-vendors#uo-getprice)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Renvoie le prix d'un objet avec ObjID .

<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](FR-UO-Topic-items#uo-getquantity)

[Objets](FR-UO-Topic-items)

Renvoie la taille de la pile (nombre) de l'objet avec ObjID .

<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](FR-UO-Topic-quests-virtues#uo-getquestarrow)

[Quêtes et vertus](FR-UO-Topic-quests-virtues)

Returns the quest-arrow state directly as [exists, x, y]. This is the C# adaptation of the historical Pascal var/out point.

<a id="api-uo-getresist"></a>
### [UO.GetResist](FR-UO-Topic-character-Part-2#uo-getresist)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getrun"></a>
### [UO.GetRun](FR-UO-Topic-movement#uo-getrun)

[Mouvement](FR-UO-Topic-movement)

Renvoie un paramètre de l'objet (par défaut - le personnage du joueur) - s'il est en cours d'exécution.

<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](FR-UO-Topic-character-Part-3#uo-getstatlockstate)

[Personnage](FR-UO-Topic-character)

Renvoie l'état de verrouillage de la caractéristique spécifiée.

<a id="api-uo-getstr"></a>
### [UO.GetStr](FR-UO-Topic-character-Part-3#uo-getstr)

[Personnage](FR-UO-Topic-character)

Reads Strength from `PlayerMobile`. `UO.GetStr()` is equivalent to reading the active player's value. `UO.GetStr(self)` reads the same value.

<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](FR-UO-Topic-world-geometry#uo-getsurfacez)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Renvoie la hauteur moyenne de la surface (Z) des tuiles de paysage à un point de carte spécifié.

<a id="api-uo-gettitle"></a>
### [UO.GetTitle](FR-UO-Topic-character-Part-3#uo-gettitle)

[Personnage](FR-UO-Topic-character)

Renvoie le titre (suffixe) d'un objet ou d'un mobile avec l'ObjID spécifié.

<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](FR-UO-Topic-items#uo-gettooltip)

[Objets](FR-UO-Topic-items)

Reads the current Object Property List. If the OPL is not cached yet, C# requests it from the shard and waits up to approximately **200 ms**, polling without blocking the ClassicUO UI thread. If data arrives, the object name and property text are combined into one string.

<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](FR-UO-Topic-items#uo-gettooltiprec)

[Objets](FR-UO-Topic-items)

If structured OPL data is not cached, requests it and waits up to approximately **120 ms** without blocking the UI thread.

<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](FR-UO-Topic-localization#uo-getusercodepage)

[Localisation](FR-UO-Topic-localization)

Renvoie l'encodage CodePage Encoding.Default du runtime .NET actuel. Il ne s'agit pas d'un changement de langue client ou d'une promesse d'encodage Windows ANSI ; moderne .NET renvoie généralement UTF-8 (65001).

<a id="api-uo-getword"></a>
### [UO.GetWord](FR-UO-Topic-files-json-data#uo-getword)

[Fichiers / JSON / Données](FR-UO-Topic-files-json-data)

Divise une chaîne en mots et renvoie le mot avec l'index FROM ZERO. Sans délimiteur, des espaces sont utilisés, les parties vides sont supprimées. Un index inaccessible renvoie une chaîne vide.

<a id="api-uo-ground"></a>
### [UO.Ground](FR-UO-Topic-containers#uo-ground)

[Conteneurs](FR-UO-Topic-containers)

Renvoie une valeur spéciale indiquant le sol comme cible ou destination dans les méthodes de gestion des objets et de recherche.

<a id="api-uo-help"></a>
### [UO.Help](FR-UO-Topic-diagnostics-introspection#uo-help)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

Imprime un indice sur l'utilisation de UO.* et le chemin d'accès au Manuel dans les paramètres C#. Il s’agit d’une astuce rapide et non d’une aide à télécharger depuis Internet.

<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](FR-UO-Topic-client-ui#uo-helprequest)

[Client UI](FR-UO-Topic-client-ui)

Envoie une demande au serveur pour afficher une fenêtre d'aide (similaire à l'appui sur le bouton « Help » dans le client du jeu).

<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](FR-UO-Topic-conversion-compatibility#uo-hex2int)

[Conversion et compatibilité](FR-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](FR-UO-Topic-http#uo-http_body)

[HTTP](FR-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](FR-UO-Topic-http#uo-http_get)

[HTTP](FR-UO-Topic-http)

Performs an HTTP GET. The one-argument form returns/uses the registered text semantics; the LStream overload writes raw response bytes to a supported C# MemoryStream/File target.

<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](FR-UO-Topic-http#uo-http_header)

[HTTP](FR-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](FR-UO-Topic-http#uo-http_post)

[HTTP](FR-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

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

Convertit 32-bit serial en notation littérale de base 26 (A=0). Serial=0 donne "A". La fonction inverse est EUO2Inj.

<a id="api-uo-inparty"></a>
### [UO.InParty](FR-UO-Topic-party#uo-inparty)

[Groupe](FR-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-int"></a>
### [UO.Int](FR-UO-Topic-character-Part-3#uo-int)

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](FR-UO-Topic-conversion-compatibility#uo-int2hex)

[Conversion et compatibilité](FR-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](FR-UO-Topic-party#uo-invitetoparty)

[Groupe](FR-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-isfemale"></a>
### [UO.IsFemale](FR-UO-Topic-character-Part-3#uo-isfemale)

[Personnage](FR-UO-Topic-character)

true si le personnage ou la créature sélectionné a le drapeau de genre féminin défini ; sinon false.

<a id="api-uo-isflying"></a>
### [UO.IsFlying](FR-UO-Topic-character-Part-3#uo-isflying)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](FR-UO-Topic-character-Part-3#uo-isfrozen)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-ishouse"></a>
### [UO.IsHouse](FR-UO-Topic-multis-houses#uo-ishouse)

[Multis & Maisons](FR-UO-Topic-multis-houses)

Renvoie true si l'objet spécifié est un multi-objet (maison, navire ou autre structure multi-tuiles), false sinon.

<a id="api-uo-ismovable"></a>
### [UO.IsMovable](FR-UO-Topic-items#uo-ismovable)

[Objets](FR-UO-Topic-items)

Renvoie true si l'objet spécifié est mobile, sinon false .

<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](FR-UO-Topic-character-Part-3#uo-isparalysed)

[Personnage](FR-UO-Topic-character)

Lit la valeur enregistrée de l'état actuel du personnage/client ou du runtime. Le type est précisé dans la signature ; pour écrire, utilisez la méthode Set appropriée si elle est enregistrée.

<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](FR-UO-Topic-character-Part-3#uo-isparalyzed)

[Personnage](FR-UO-Topic-character)

true, si le personnage ou la créature sélectionné est paralysé (gelé) ; sinon false.

<a id="api-uo-isrunning"></a>
### [UO.IsRunning](FR-UO-Topic-movement#uo-isrunning)

[Mouvement](FR-UO-Topic-movement)

true si le personnage ou la créature sélectionné est actuellement en cours d'exécution ; sinon false.

<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](FR-UO-Topic-character-Part-3#uo-isyellowhits)

[Personnage](FR-UO-Topic-character)

Renvoie true si le mobile spécifié a une barre de santé jaune (indiquant une invulnérabilité ou un statut spécial), sinon false .

<a id="api-uo-keypress"></a>
### [UO.KeyPress](FR-UO-Topic-mouse-keyboard#uo-keypress)

[Souris et clavier](FR-UO-Topic-mouse-keyboard)

Émule une frappe à l'aide du code de clé virtuelle Windows. Le nombre et le délai facultatifs précisent le nombre de répétitions et le délai après chaque pression : par défaut 1 et 105 ms. Press est un alias de KeyPress. L'entrée est reçue par la fenêtre active du système d'exploitation ; La commande elle-même n'active pas le client.

<a id="api-uo-launch"></a>
### [UO.Launch](FR-UO-Topic-scripts-runtime#uo-launch)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Exécute le nom de fichier du programme externe avec le paramètre settings

<a id="api-uo-light"></a>
### [UO.Light](FR-UO-Topic-sound-visual-environment#uo-light)

[Sound & Visual Environment](FR-UO-Topic-sound-visual-environment)

Change l'éclairage dans le jeu.

<a id="api-uo-lineid"></a>
### [UO.LineID](FR-UO-Topic-journal#uo-lineid)

[Journal](FR-UO-Topic-journal)

Renvoie le numéro de série (ID) du haut-parleur de la dernière entrée de journal trouvée.

<a id="api-uo-lineindex"></a>
### [UO.LineIndex](FR-UO-Topic-journal#uo-lineindex)

[Journal](FR-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-linename"></a>
### [UO.LineName](FR-UO-Topic-journal#uo-linename)

[Journal](FR-UO-Topic-journal)

Renvoie le nom du locuteur de la dernière entrée de journal trouvée.

<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](FR-UO-Topic-world-geometry-Part-2#uo-losoptions)

[Monde et géométrie](FR-UO-Topic-world-geometry)

`LOSOptions` is no longer a state-only setting. `UO.CheckLOS(...)` consumes the current value on every check. The C# implementation evaluates the currently loaded ClassicUO map, land, static, multi and world-item tile data. Walls and impassable tiles block LOS; RunUO mode also respects `NoShoot`; POL can opt into `NoShoot` and window-through behavior with the flags above.

<a id="api-uo-mfgi"></a>
### [UO.MFGI](FR-UO-Topic-search-Part-2#uo-mfgi)

[Rechercher](FR-UO-Topic-search)

Affiche la liste actuelle des serial trouvés via | au format 0xXXXXXXX. Ne démarre pas une nouvelle recherche.

<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](FR-UO-Topic-mobiles#uo-mobilecanberenamed)

[Personnages et créatures](FR-UO-Topic-mobiles)

Renvoie true si le mobile spécifié peut être renommé (par exemple, animal de compagnie ou suiveur), sinon false .

<a id="api-uo-morph"></a>
### [UO.Morph](FR-UO-Topic-client-ui#uo-morph)

[Client UI](FR-UO-Topic-client-ui)

Modifie le corps de votre personnage selon le type spécifié.

<a id="api-uo-msg"></a>
### [UO.Msg](FR-UO-Topic-speech-chat#uo-msg)

[Discours et discussion](FR-UO-Topic-speech-chat)

Produit du texte sur le serveur.

<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](FR-UO-Topic-movement-Part-2#uo-opendoor)

[Mouvement](FR-UO-Topic-movement)

Envoie une demande au serveur pour ouvrir la porte au personnage.

<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](FR-UO-Topic-character-Part-4#uo-paralyzed)

[Personnage](FR-UO-Topic-character)

Renvoie true si son propre personnage est actuellement paralysé (gelé), false sinon.

<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](FR-UO-Topic-party#uo-partyacceptinvite)

[Groupe](FR-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](FR-UO-Topic-party#uo-partycanlootme)

[Groupe](FR-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](FR-UO-Topic-party#uo-partydeclineinvite)

[Groupe](FR-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](FR-UO-Topic-party#uo-partyleave)

[Groupe](FR-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-picking"></a>
### [UO.Picking](FR-UO-Topic-items-Part-2#uo-picking)

[Objets](FR-UO-Topic-items)

Renvoie 1 si le curseur du client tient un élément sélectionné, 0 sinon. Il s'agit de l'état de l'opération de transfert et non de l'état de la cible.

<a id="api-uo-playwav"></a>
### [UO.PlayWav](FR-UO-Topic-sound-visual-environment#uo-playwav)

[Sound & Visual Environment](FR-UO-Topic-sound-visual-environment)

Lit le fichier WAV de manière asynchrone.

<a id="api-uo-predictedx"></a>
### [UO.PredictedX](FR-UO-Topic-movement-Part-2#uo-predictedx)

[Mouvement](FR-UO-Topic-movement)

Renvoie la coordonnée X prédite d'un personnage en fonction de la trajectoire de mouvement actuelle.

<a id="api-uo-predictedy"></a>
### [UO.PredictedY](FR-UO-Topic-movement-Part-2#uo-predictedy)

[Mouvement](FR-UO-Topic-movement)

Renvoie la coordonnée Y prédite d'un personnage en fonction de la trajectoire de mouvement actuelle.

<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](FR-UO-Topic-movement-Part-2#uo-predictedz)

[Mouvement](FR-UO-Topic-movement)

Renvoie la coordonnée Z prévue (hauteur) d'un personnage en fonction de la trajectoire de mouvement actuelle.

<a id="api-uo-press"></a>
### [UO.Press](FR-UO-Topic-mouse-keyboard#uo-press)

[Souris et clavier](FR-UO-Topic-mouse-keyboard)

Émule une frappe à l'aide du code de clé virtuelle Windows. Le nombre et le délai facultatifs précisent le nombre de répétitions et le délai après chaque pression : par défaut 1 et 105 ms. Press est un alias de KeyPress. L'entrée est reçue par la fenêtre active du système d'exploitation ; La commande elle-même n'active pas le client.

<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](FR-UO-Topic-proxy#uo-proxyip)

[Proxy](FR-UO-Topic-proxy)

Reports proxy state only. It deliberately does **not** return the game-server IP as a fake proxy address.

<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](FR-UO-Topic-proxy#uo-proxyport)

[Proxy](FR-UO-Topic-proxy)

Reports proxy state only and does not mirror the game-server port.

<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](FR-UO-Topic-quests-virtues#uo-questrequest)

[Quêtes et vertus](FR-UO-Topic-quests-virtues)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-random"></a>
### [UO.Random](FR-UO-Topic-files-json-data#uo-random)

[Fichiers / JSON / Données](FR-UO-Topic-files-json-data)

Renvoie un entier aléatoire dans la plage 0..maxnumber

<a id="api-uo-rename"></a>
### [UO.Rename](FR-UO-Topic-mobiles#uo-rename)

[Personnages et créatures](FR-UO-Topic-mobiles)

Envoie une demande pour renommer le personnage mobile en newName. Le serveur décide si le changement de nom est autorisé. La commande ne renvoie rien.

<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](FR-UO-Topic-mobiles#uo-renamemobile)

[Personnages et créatures](FR-UO-Topic-mobiles)

Envoie une demande au serveur pour renommer le mobile spécifié.

<a id="api-uo-requeststats"></a>
### [UO.RequestStats](FR-UO-Topic-character-Part-4#uo-requeststats)

[Personnage](FR-UO-Topic-character)

Envoie un paquet de demande d'état au serveur pour le mobile spécifié.

<a id="api-uo-resend"></a>
### [UO.Resend](FR-UO-Topic-client-connection#uo-resend)

[Client et connexion](FR-UO-Topic-client-connection)

Met à jour au moins les coordonnées exactes du personnage, et sur de nombreux fragments également les objets environnants.

<a id="api-uo-salute"></a>
### [UO.Salute](FR-UO-Topic-speech-chat#uo-salute)

[Discours et discussion](FR-UO-Topic-speech-chat)

Effectue une animation de feu d'artifice (émotion) pour le personnage.

<a id="api-uo-scanint"></a>
### [UO.ScanInt](FR-UO-Topic-conversion-compatibility#uo-scanint)

[Conversion et compatibilité](FR-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-set"></a>
### [UO.Set](FR-UO-Topic-profiles-configuration#uo-set)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Dans cette implémentation, seuls trois paramètres nommés sont modifiés : finddistance (distance de recherche), grabdelay (délai de transport en ms), equipfordress (mode d'équipement à Dress). Les noms sont comparés sans tenir compte de la casse. Les surcharges numériques et de chaînes utilisent le même chemin ; la chaîne prend en charge 0x/0X, le nombre invalide devient 0. Un nom inconnu ne modifie pas les paramètres et ne provoque pas d'erreur. Il ne s'agit pas d'un paramètre universel de toutes les valeurs d'exécution 310.

<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](FR-UO-Topic-character-Part-4#uo-setarextparams)

[Personnage](FR-UO-Topic-character)

The values are no longer stored as inert runtime-only strings. C# passes them into the actual ClassicUO reconnect selection pipeline:

<a id="api-uo-setarm"></a>
### [UO.SetArm](FR-UO-Topic-character-Part-4#uo-setarm)

[Personnage](FR-UO-Topic-character)

Mémorise l'arme équipée sur le personnage sous le nom du set Name.

<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](FR-UO-Topic-shops-vendors#uo-setautobuydelay)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Définit le délai (en millisecondes) entre les achats automatiques déclenchés par AutoBuy / AutoBuyEx .

<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](FR-UO-Topic-shops-vendors#uo-setautoselldelay)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Définit le délai (en millisecondes) entre les ventes automatiques déclenchées par AutoSell .

<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](FR-UO-Topic-search-Part-2#uo-setbadlocation)

[Rechercher](FR-UO-Topic-search)

Marque une tuile de carte comme infranchissable pour le système de recherche de chemin.

<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](FR-UO-Topic-containers#uo-setcatchbag)

[Conteneurs](FR-UO-Topic-containers)

Désigne un conteneur comme « sac de capture » - tous les objets reçus par le personnage (butin, échange, etc.) sont automatiquement déplacés vers ce conteneur.

<a id="api-uo-setdefault"></a>
### [UO.SetDefault](FR-UO-Topic-profiles-configuration#uo-setdefault)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

La commande est utilisée pour définir la rune par défaut dans le runbook standard.

<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](FR-UO-Topic-profiles-configuration#uo-seteasyuo)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Écrit la valeur dans le registre général EasyUO (Windows uniquement).

<a id="api-uo-setevent"></a>
### [UO.SetEvent](FR-UO-Topic-scripts-runtime#uo-setevent)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Registers or removes a legacy C# event handler. Registration captures the current state and does **not** execute the handler immediately. Supported live events are `SeeNewPlayer`, `Death`, `ChangeHitPoints`, `ChangeMana`, and `ChangeStamina`; they are evaluated while the script yields through `UO.Wait`. `repeat=false/0` is one-shot and is automatically disabled after the first matching transition; `repeat=true/1` remains armed. For historical compatibility, a non-numeric third argument such as `'exec OnChange'` is treated as the handler name and enables repeating mode.

<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](FR-UO-Topic-scripts-runtime#uo-seteventproc)

[Scripts et exécution](FR-UO-Topic-scripts-runtime)

Registers a repeating handler through the same live-state event engine as `UO.SetEvent`. `Procname=''` unregisters the event. Registration does not execute the handler immediately; the handler is evaluated on subsequent `UO.Wait` yields when the documented event transition occurs.

<a id="api-uo-setrec"></a>
### [UO.SetRec](FR-UO-Topic-record-playback#uo-setrec)

[Enregistrement / Lecture](FR-UO-Topic-record-playback)

`UO.SetRec()` is the one-shot recorder. It clears the previous recording, arms capture, then lets the next compatible legacy `UO.*` command execute normally while storing the command name together with its typed arguments. The recorder disarms immediately after that one capture; `UO.UseRec()` replays the saved action.

<a id="api-uo-setseason"></a>
### [UO.SetSeason](FR-UO-Topic-sound-visual-environment#uo-setseason)

[Sound & Visual Environment](FR-UO-Topic-sound-visual-environment)

Définit la saison selon season_num : 0 - par défaut (actuel) 1 - printemps 2 - été 3 - automne 4 - hiver 5 - désolation (sécheresse)

<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](FR-UO-Topic-client-ui#uo-setshowz)

[Client UI](FR-UO-Topic-client-ui)

Enregistre le drapeau local showZ (0/1). Ce drapeau n'est pas lié au rendu : la commande elle-même n'inclut pas l'affichage de la hauteur. Il ne doit pas être décrit comme un interrupteur actif UI.

<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](FR-UO-Topic-client-ui#uo-setsilentmode)

[Client UI](FR-UO-Topic-client-ui)

Controls automatic diagnostic output to the Info Window. When silent mode is disabled (`false`), Gump description/query helpers may both return their data and mirror the lines into the Info Window. When silent mode is enabled (`true`), those helpers return data without automatic Info Window output.

<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](FR-UO-Topic-character-Part-4#uo-setstatlockstate)

[Personnage](FR-UO-Topic-character)

Envoie une requête au serveur pour modifier l'état de verrouillage des caractéristiques d'un personnage.

<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](FR-UO-Topic-character-Part-4#uo-setstatstate)

[Personnage](FR-UO-Topic-character)

Alias ​​​​pour SetStatLockState .

<a id="api-uo-shardname"></a>
### [UO.ShardName](FR-UO-Topic-client-connection#uo-shardname)

[Client et connexion](FR-UO-Topic-client-connection)

Renvoie le nom du fragment auquel le personnage est actuellement connecté (ou a été connecté pour la dernière fois).

<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](FR-UO-Topic-conversion-compatibility#uo-shutdownwindows)

[Conversion et compatibilité](FR-UO-Topic-conversion-compatibility)

Un nom compatible enregistré dont l'exécution est explicitement interdite dans ClassicUO : lance NativeSubrutineException. Windows ne s'arrêtera pas. Ne pas utiliser comme commande d'arrêt du système fonctionnel.

<a id="api-uo-snap"></a>
### [UO.Snap](FR-UO-Topic-client-ui#uo-snap)

[Client UI](FR-UO-Topic-client-ui)

Enregistre un instantané du client via TakeScreenshot. Sans arguments, le nom standard, quality=100 et includeUi=1 sont sélectionnés. la qualité est limitée à 1–100 ; includeUi détermine si l'interface est activée. Renvoie le résultat d'une opération de sauvegarde client.

<a id="api-uo-snoop"></a>
### [UO.Snoop](FR-UO-Topic-skills#uo-snoop)

[Compétences](FR-UO-Topic-skills)

Ouvre un conteneur vide, similaire à Object, ou affiché par le réticule si les paramètres ne sont pas spécifiés.

<a id="api-uo-sound"></a>
### [UO.Sound](FR-UO-Topic-sound-visual-environment#uo-sound)

[Sound & Visual Environment](FR-UO-Topic-sound-visual-environment)

Joue le son du jeu en fonction du numéro snd.

<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](FR-UO-Topic-skills#uo-stealthcnt)

[Compétences](FR-UO-Topic-skills)

Renvoie le nombre de pas effectués par le personnage en mode furtif.

<a id="api-uo-stealthinfo"></a>
### [UO.ClientInfo](FR-UO-Topic-diagnostics-introspection#uo-clientinfo)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

Returns information about the actual product version and embedded ClassicUO / BadNewbie / C# IDE runtime as `[productName, productVersion, clientPath]`. The version is sourced from the current C# IDE product version instead of the old hard-coded compatibility value `1.0`.

<a id="api-uo-Convert.ToString"></a>
### UO.Str

[Personnage](FR-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](FR-UO-Topic-sound-visual-environment#uo-ticksanim)

[Sound & Visual Environment](FR-UO-Topic-sound-visual-environment)

Renvoie l’étiquette Timer stockée en dixièmes de seconde. Dans cette implémentation, il est mis à jour notamment lorsque la vérification Move() réussit. Il ne s'agit pas d'un compteur d'images d'animation distinct.

<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](FR-UO-Topic-items-Part-2#uo-ticksuse)

[Objets](FR-UO-Topic-items)

Renvoie l'étiquette stockée UO.Timer pour appliquer l'objet. L'unité est le dixième de seconde.

<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](FR-UO-Topic-character-Part-4#uo-togglefly)

[Personnage](FR-UO-Topic-character)

Change le mode de vol du personnage Gargouille.

<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](FR-UO-Topic-character-Part-5#uo-unsetarm)

[Personnage](FR-UO-Topic-character)

Supprime l'ensemble d'armes stocké Name de la mémoire.

<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](FR-UO-Topic-containers#uo-unsetcatchbag)

[Conteneurs](FR-UO-Topic-containers)

Réinitialise le "sac de capture" actuel.

<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](FR-UO-Topic-items-Part-2#uo-usefromground)

[Objets](FR-UO-Topic-items)

Recherche un objet du type et de la couleur spécifiés sur le sol, puis double-clique dessus.

<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](FR-UO-Topic-character-Part-5#uo-useotherpaperdollscroll)

[Personnage](FR-UO-Topic-character)

Ouvre le parchemin d'état du personnage (Statut du personnage, depuis la fenêtre Paperdoll) pour le mobile spécifié.

<a id="api-uo-useproxy"></a>
### [UO.UseProxy](FR-UO-Topic-proxy#uo-useproxy)

[Proxy](FR-UO-Topic-proxy)

Compatibility query for proxy mode. The current ClassicUO/C# embedded runtime does not expose a separate proxy transport, so this returns `0` rather than pretending the normal game connection is a proxy.

<a id="api-uo-userec"></a>
### [UO.UseRec](FR-UO-Topic-record-playback#uo-userec)

[Enregistrement / Lecture](FR-UO-Topic-record-playback)

Replays the command and typed arguments stored by the `UO.SetRec()` recorder through the same legacy compatibility dispatcher. Replay does not consume the recording, so the same action can be executed repeatedly. If no valid recording exists, `UO.UseRec()` performs no action and reports the missing recording in a connected client.

<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](FR-UO-Topic-character-Part-5#uo-useselfpaperdollscroll)

[Personnage](FR-UO-Topic-character)

Ouvre le curseur d'état du personnage (à partir de la fenêtre Paperdoll) pour le personnage actuel.

<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](FR-UO-Topic-quests-virtues#uo-usevirtue)

[Quêtes et vertus](FR-UO-Topic-quests-virtues)

Active la vertu spécifiée.

<a id="api-uo-version"></a>
### [UO.Version](FR-UO-Topic-diagnostics-introspection#uo-version)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

Prints the real C# product version from the active ClassicUO / BadNewbie / C# IDE client. The value is sourced from the live product-version bridge and is not a hard-coded compatibility placeholder.
