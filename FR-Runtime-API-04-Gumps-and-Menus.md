[Українська](Runtime-API-04-Gumps-and-Menus) · [Русский](RU-Runtime-API-04-Gumps-and-Menus) · [English](EN-Runtime-API-04-Gumps-and-Menus) · [Deutsch](DE-Runtime-API-04-Gumps-and-Menus) · [Français](FR-Runtime-API-04-Gumps-and-Menus) · [Italiano](IT-Runtime-API-04-Gumps-and-Menus) · [Español](ES-Runtime-API-04-Gumps-and-Menus) · [繁體中文](ZH-TW-Runtime-API-04-Gumps-and-Menus) · [日本語](JA-Runtime-API-04-Gumps-and-Menus) · [한국어](KO-Runtime-API-04-Gumps-and-Menus)

# Runtime API - Gumps et menus

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-automenu"></a>
### [UO.AutoMenu](FR-UO-Topic-menus-context-menus#uoautomenu)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Enregistre un hook de menu persistant : lorsqu'un menu du serveur avec une légende appropriée apparaît, le client sélectionne l'élément approprié. L'appel n'ouvre pas le menu et ne l'attend pas de manière synchrone.


<a id="api-uo-cancelallmenuhooks"></a>
### [UO.CancelAllMenuHooks](FR-UO-Topic-menus-context-menus#uocancelallmenuhooks)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Supprime tous les hooks automatiques enregistrés des anciens menus du serveur client.


<a id="api-uo-cancelgump"></a>
### [UO.CancelGump](FR-UO-Topic-gumps#uocancelgump)

[Fenêtres Gump](FR-UO-Topic-gumps)

Ferme le serveur Gump sélectionné via un résolveur compatible CloseSimpleGump.


<a id="api-uo-cancelmenu"></a>
### [UO.CancelMenu](FR-UO-Topic-menus-context-menus#uocancelmenu)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Supprime tous les hooks automatiques enregistrés des anciens menus du serveur client.


<a id="api-uo-closeclientgump"></a>
### [UO.CloseClientGump](FR-UO-Topic-gumps#uocloseclientgump)

[Fenêtres Gump](FR-UO-Topic-gumps)

Supprime les gumps du serveur local dont le ServerSerial correspond au ID transmis.


<a id="api-uo-closemenu"></a>
### [UO.CloseMenu](FR-UO-Topic-menus-context-menus#uoclosemenu)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Annule tous les anciens menus actifs du serveur via CancelForYoko.


<a id="api-uo-closesimplegump"></a>
### [UO.CloseSimpleGump](FR-UO-Topic-client-ui#uoclosesimplegump)

[Client UI](FR-UO-Topic-client-ui)

Ferme localement un serveur Gump qui peut être fermé par un index strict.


<a id="api-uo-getgump"></a>
### [UO.GetGump](FR-UO-Topic-gumps#uogetgump)

[Fenêtres Gump](FR-UO-Topic-gumps)

Lit un champ du serveur Gump sélectionné. Vous permet de définir explicitement le sélecteur de fenêtre.


<a id="api-uo-getgumpbuttonsdescription"></a>
### [UO.GetGumpButtonsDescription](FR-UO-Topic-gumps#uogetgumpbuttonsdescription)

[Fenêtres Gump](FR-UO-Topic-gumps)

Renvoie les descriptions des boutons Gump du serveur standard.


<a id="api-uo-getgumpcount"></a>
### [UO.GetGumpCount](FR-UO-Topic-gumps#uogetgumpcount)

[Fenêtres Gump](FR-UO-Topic-gumps)

Version courte GetGumpsCount : nombre de gumps de serveur actifs.


<a id="api-uo-getgumpfulllines"></a>
### [UO.GetGumpFullLines](FR-UO-Topic-gumps#uogetgumpfulllines)

[Fenêtres Gump](FR-UO-Topic-gumps)

Renvoie les descriptions de tous les éléments vivants, y compris les gumps de serveur imbriqués.


<a id="api-uo-getgumpid"></a>
### [UO.GetGumpID](FR-UO-Topic-gumps#uogetgumpid)

[Fenêtres Gump](FR-UO-Topic-gumps)

Lit l'ID de type de fenêtre GumpID à partir de l'index Gump du serveur.


<a id="api-uo-getgumpinfo"></a>
### [UO.GetGumpInfo](FR-UO-Topic-gumps#uogetgumpinfo-1)

[Fenêtres Gump](FR-UO-Topic-gumps)

Renvoie un instantané cohérent des identifiants et des éléments d'un seul serveur Gump.


<a id="api-uo-getgumpscount"></a>
### [UO.GetGumpsCount](FR-UO-Topic-gumps#uogetgumpscount)

[Fenêtres Gump](FR-UO-Topic-gumps)

Renvoie le nombre de Gumps de serveur actifs.


<a id="api-uo-getgumpserial"></a>
### [UO.GetGumpSerial](FR-UO-Topic-gumps#uogetgumpserial)

[Fenêtres Gump](FR-UO-Topic-gumps)

Lit le propriétaire de l'instance/de la fenêtre serial par index Gump du serveur.


<a id="api-uo-getgumpshortlines"></a>
### [UO.GetGumpShortLines](FR-UO-Topic-gumps#uogetgumpshortlines)

[Fenêtres Gump](FR-UO-Topic-gumps)

Renvoie les descriptions des éléments de texte et des boutons du serveur Gump.


<a id="api-uo-getlastmenuitems"></a>
### [UO.GetLastMenuItems](FR-UO-Topic-menus-context-menus#uogetlastmenuitems)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Lit les éléments de l'ancien menu du serveur déjà ouvert.


<a id="api-uo-getmenuitems"></a>
### [UO.GetMenuItems](FR-UO-Topic-menus-context-menus#uogetmenuitems)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Lit les éléments de l'ancien menu du serveur déjà ouvert.


<a id="api-uo-getmenuitemsex"></a>
### [UO.GetMenuItemsEx](FR-UO-Topic-menus-context-menus#uogetmenuitemsex)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Lit les éléments de l'ancien menu du serveur déjà ouvert.


<a id="api-uo-gumpautocheckbox"></a>
### [UO.GumpAutoCheckBox](FR-UO-Topic-gumps#uogumpautocheckbox)

[Fenêtres Gump](FR-UO-Topic-gumps)

Définit la valeur de l'élément une fois dans le premier Gump de serveur approprié ; si l'élément n'existe pas encore, enregistre l'attente.


<a id="api-uo-gumpautoradiobutton"></a>
### [UO.GumpAutoRadiobutton](FR-UO-Topic-gumps#uogumpautoradiobutton)

[Fenêtres Gump](FR-UO-Topic-gumps)

Définit la valeur de l'élément une fois dans le premier Gump de serveur approprié ; si l'élément n'existe pas encore, enregistre l'attente.


<a id="api-uo-gumpexists"></a>
### [UO.GumpExists](FR-UO-Topic-gumps#uogumpexists)

[Fenêtres Gump](FR-UO-Topic-gumps)

Vérifie la présence d'un serveur Gump à l'aide d'un sélecteur ou de la paire exacte serial/GumpID.


<a id="api-uo-gumpobject"></a>
### [UO.GumpObject](FR-UO-Topic-gumps#uogumpobject)

[Fenêtres Gump](FR-UO-Topic-gumps)

Sélectionne un serveur Gump existant pour les appels ultérieurs.


<a id="api-uo-infogump"></a>
### [UO.InfoGump](FR-UO-Topic-diagnostics-introspection#uoinfogump-1)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

Ouvre un inspecteur détaillé de la fenêtre du serveur : GumpID, Serial, position, dimensions, pages, boutons et ButtonID, texte, champs de saisie et boutons radio. Sans argument, le Gump de serveur précédemment sélectionné ou le dernier serveur actif est sélectionné. L'argument est résolu par GumpID/serial, puis par index de liste. Seul -1 signifie la fenêtre sélectionnée/dernière ; les autres int négatifs conservent le bit 32 ID, tel que 0x87654321. La fenêtre inspectée devient sélectionnée pour SendGumpSelect(buttonId). S'il n'y a pas de fenêtre appropriée, le client le signale ; la commande ne renvoie rien.

<a id="api-uo-infogumps"></a>
### [UO.InfoGumps](FR-UO-Topic-diagnostics-introspection#uoinfogumps)

[Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection)

Sans argument, ouvre une liste des fenêtres de serveur actives, leurs index, GumpID, serial et leurs tailles. Les fenêtres intérieures des clients ne sont pas incluses dans cette liste. Le formulaire InfoGumps(gump) ouvre l'inspecteur détaillé de la fenêtre spécifiée, comme InfoGump(gump). La liste reflète l'état au moment de l'ouverture.

<a id="api-uo-isgump"></a>
### [UO.IsGump](FR-UO-Topic-gumps#uoisgump)

[Fenêtres Gump](FR-UO-Topic-gumps)

Vérifie s'il existe au moins un serveur Gump actif.


<a id="api-uo-isgumpcanbeclosed"></a>
### [UO.IsGumpCanBeClosed](FR-UO-Topic-gumps#uoisgumpcanbeclosed)

[Fenêtres Gump](FR-UO-Topic-gumps)

Vérifie si la fermeture locale par clic droit du serveur Gump est autorisée.


<a id="api-uo-lastgump"></a>
### [UO.LastGump](FR-UO-Topic-gumps#uolastgump)

[Fenêtres Gump](FR-UO-Topic-gumps)

Lit un champ du serveur Gump sélectionné. Utilise la fenêtre sélectionnée par ce script ou le dernier élément de la liste courante.


<a id="api-uo-menuhookpresent"></a>
### [UO.MenuHookPresent](FR-UO-Topic-menus-context-menus#uomenuhookpresent)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Lit la présence de hooks de menu enregistrés.


<a id="api-uo-menupresent"></a>
### [UO.MenuPresent](FR-UO-Topic-menus-context-menus#uomenupresent)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

MenuPresent appelle directement WaitingMenu.


<a id="api-uo-numgumpbutton"></a>
### [UO.NumGumpButton](FR-UO-Topic-gumps#uonumgumpbutton)

[Fenêtres Gump](FR-UO-Topic-gumps)

Active un bouton Gump de serveur existant en fonction de l'index de fenêtre strict et de l'ID de bouton exact.


<a id="api-uo-numgumpcheckbox"></a>
### [UO.NumGumpCheckBox](FR-UO-Topic-gumps#uonumgumpcheckbox)

[Fenêtres Gump](FR-UO-Topic-gumps)

Définit l'état de l'indicateur dans le serveur Gump par index.


<a id="api-uo-numgumpradiobutton"></a>
### [UO.NumGumpRadiobutton](FR-UO-Topic-gumps#uonumgumpradiobutton)

[Fenêtres Gump](FR-UO-Topic-gumps)

Définit l'état d'un bouton radio dans un serveur Gump par index.


<a id="api-uo-reqvirtuesgump"></a>
### [UO.ReqVirtuesGump](FR-UO-Topic-quests-virtues#uoreqvirtuesgump)

[Quêtes et vertus](FR-UO-Topic-quests-virtues)

Demande la fenêtre des vertus d'un personnage.


<a id="api-uo-selectgump"></a>
### [UO.SelectGump](FR-UO-Topic-gumps#uoselectgump)

[Fenêtres Gump](FR-UO-Topic-gumps)

Sélectionne un serveur Gump existant pour les appels ultérieurs.


<a id="api-uo-sendgumpselect"></a>
### [UO.SendGumpSelect](FR-UO-Topic-gumps#uosendgumpselect)

[Fenêtres Gump](FR-UO-Topic-gumps)

Envoie le ButtonID pour le serveur sélectionné.


<a id="api-uo-setgump"></a>
### [UO.SetGump](FR-UO-Topic-gumps#uosetgump)

[Fenêtres Gump](FR-UO-Topic-gumps)

Modifie le champ d'un serveur Gump existant.


<a id="api-uo-waitgump"></a>
### [UO.WaitGump](FR-UO-Topic-gumps#uowaitgump-1)

[Fenêtres Gump](FR-UO-Topic-gumps)

Enregistre une séquence de réponses uniques aux boutons. Le script continue de s'exécuter immédiatement ; l'absence de fenêtre n'entraîne pas de délai de 30-seconde.


<a id="api-uo-waitgumpcheck"></a>
### [UO.WaitGumpCheck](FR-UO-Topic-gumps#uowaitgumpcheck)

[Fenêtres Gump](FR-UO-Topic-gumps)

Modifie jusqu'à trois champs de case à cocher du Gump actuel.


<a id="api-uo-waitgumpentry"></a>
### [UO.WaitGumpEntry](FR-UO-Topic-gumps#uowaitgumpentry)

[Fenêtres Gump](FR-UO-Topic-gumps)

Modifie jusqu'à trois champs de saisie de texte du Gump actuel.


<a id="api-uo-waitingformenu"></a>
### [UO.WaitingForMenu](FR-UO-Topic-menus-context-menus#uowaitingformenu)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Le nombre requis d'apparitions du menu du serveur est limité.


<a id="api-uo-waitingmenu"></a>
### [UO.WaitingMenu](FR-UO-Topic-menus-context-menus#uowaitingmenu)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Lit _world.ServerMenus.Snapshot().Length != 0.


<a id="api-uo-waitmenu"></a>
### [UO.WaitMenu](FR-UO-Topic-menus-context-menus#uowaitmenu-1)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Enregistre jusqu'à trois crochets de menu uniques.
