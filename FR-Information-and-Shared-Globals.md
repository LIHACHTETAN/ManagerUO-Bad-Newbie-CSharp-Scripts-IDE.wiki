[Українська](Information-and-Shared-Globals) · [Русский](RU-Information-and-Shared-Globals) · [English](EN-Information-and-Shared-Globals) · [Deutsch](DE-Information-and-Shared-Globals) · [Français](FR-Information-and-Shared-Globals) · [Italiano](IT-Information-and-Shared-Globals) · [Español](ES-Information-and-Shared-Globals) · [繁體中文](ZH-TW-Information-and-Shared-Globals) · [日本語](JA-Information-and-Shared-Globals) · [한국어](KO-Information-and-Shared-Globals)

# Info / Hide / Mount / Global

Le contexte décide de l’affichage : les commandes du chat graphique ouvrent un tableau avec champs, valeurs, Ctrl+C et défilement. Un script C# reçoit du texte sans fenêtre ni cible, même si le jeu est affiché. Seules les données connues du client sont accessibles.

Sans argument, Info et InfoTile activent une cible dans le chat graphique. Dans un script, Info() lit la dernière cible objet ou le joueur ; InfoTile() le terrain sous le joueur. serial, type et coordonnées précisent la sélection. Le troisième argument de InfoTile(x,y,map) est la carte.

Hide masque localement un objet chargé sans utiliser Hiding. Resend/Resync annule ce masquage et restaure l’état d’affichage précédent, même après plusieurs Hide. Les données et le drapeau serveur Hidden restent inchangés.

Mount et Dismount envoient une requête d’utilisation sans double-clic manuel ni attaque en mode combat. int est le serial actuel de l’objet sur la couche Mount, pas un succès. La réponse serveur est asynchrone : Mount peut encore retourner 0 et Dismount l’ancien serial. Vérifiez ensuite ObjAtLayer("Mount").

`UO.SetGlobal` et `UO.GetGlobal` partagent un espace de noms entre tous les scripts et profils d’une même installation portable, y compris les sessions en ligne Manager/Full Client/Client et l’IDE hors ligne. Les variables locales, champs et constantes C# restent dans leur propre portée et exécution ; ils ne deviennent pas automatiquement des clés partagées. Les valeurs stockées sont des chaînes ; une clé absente renvoie `"N/A"`. La casse compte ; les formes `region` utilisent la paire `region/name`. Le fichier commun `Manager/Game Manager/CSharp/globals.json` est relu sous verrou interprocessus et persiste après redémarrage. Les formes Shared désignent explicitement ce même stockage. La vue `Globals` actualise les valeurs partagées indépendamment du lancement des scripts, y compris dans l’IDE hors ligne.

Cet exemple complet `shared-status.csx` écrit une clé partagée et la relit. La variable `status` appartient à ce code C# ; la clé `manual.example.status` est accessible aux autres scripts et profils.

~~~csharp
string status = "ready";
UO.SetGlobal("manual.example.status", status);
UO.Print(UO.GetGlobal("manual.example.status"));
~~~

Configurez le préfixe dans C# Scripts IDE ; # est un exemple. Séparez les paramètres par des espaces, utilisez des guillemets pour un texte unique. id désigne serial, type désigne graphic. xy x y [z] choisit le premier objet chargé à cet endroit ; type seul choisit le premier résultat. Dans InfoTile(x,y,map), le troisième argument est la carte, pas Z.

InfoGump() lit la dernière fenêtre active du serveur ou du client. ID ou index sélectionne une fenêtre ; last, LastGump et Last Gump désignent la dernière. InfoGumps fournit la liste sans les inspecteurs. Seule une commande graphique ouvre le tableau.

- [UO.Info](FR-API-UO-Info)
- [UO.InfoTile](FR-API-UO-InfoTile)
- [UO.InfoGump](FR-API-UO-InfoGump)
- [UO.InfoGumps](FR-API-UO-InfoGumps)
- [UO.InfoColor](FR-API-UO-InfoColor)
- [UO.InfoFindList](FR-API-UO-InfoFindList)
- [UO.Hide](FR-API-UO-Hide)
- [UO.Mount](FR-API-UO-Mount)
- [UO.Dismount](FR-API-UO-Dismount)
- [UO.SetGlobal](FR-API-UO-SetGlobal)
- [UO.GetGlobal](FR-API-UO-GetGlobal)
- [UO.SetGlobalShared](FR-API-UO-SetGlobalShared)
- [UO.GetGlobalShared](FR-API-UO-GetGlobalShared)
