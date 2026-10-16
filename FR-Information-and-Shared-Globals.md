[Українська](Information-and-Shared-Globals) · [Русский](RU-Information-and-Shared-Globals) · [English](EN-Information-and-Shared-Globals) · [Deutsch](DE-Information-and-Shared-Globals) · [Français](FR-Information-and-Shared-Globals) · [Italiano](IT-Information-and-Shared-Globals) · [Español](ES-Information-and-Shared-Globals) · [繁體中文](ZH-TW-Information-and-Shared-Globals) · [日本語](JA-Information-and-Shared-Globals) · [한국어](KO-Information-and-Shared-Globals)

# Info / Hide / Mount / Global

Les requêtes Info retournent les données au script et ouvrent aussi, si la fenêtre de jeu est attachée, un tableau avec champs et valeurs séparés, séparateurs, sélection, Ctrl+C et défilement. Sans rendu graphique, aucun contrôle n’est créé. Seules les données connues du client sont disponibles.

Info inspecte un objet ou personnage ; InfoTile le terrain et les statiques ; InfoGump une fenêtre serveur ; InfoGumps toutes les fenêtres serveur actives. Sans argument, Info et InfoTile proposent une cible graphique. Sans fenêtre, indiquez serial ou coordonnées ; le texte sans argument est une invitation à cibler.

Hide masque localement un objet chargé, sans utiliser la compétence Hiding. Le joueur ne peut pas être masqué. Sans paramètre, une cible apparaît ; serial agit directement ; type et coordonnées choisissent un objet correspondant.

Mount et Dismount envoient une requête d’utilisation sans double-clic manuel ni attaque en mode combat. int est le serial actuel de l’objet sur la couche Mount, pas un succès. La réponse serveur est asynchrone : Mount peut encore retourner 0 et Dismount l’ancien serial. Vérifiez ensuite ObjAtLayer("Mount").

SetGlobal et GetGlobal partagent les valeurs entre tous les scripts, profils et processus Full Client/Client. Les valeurs sont des chaînes ; une clé absente donne "N/A". La casse compte ; les formes region utilisent region/name. Manager/Game Manager/CSharp/globals.json persiste et se relit sous verrou interprocessus. Les formes Shared utilisent le même stockage.

Configurez le préfixe dans C# Scripts IDE ; # est un exemple. Séparez les paramètres par des espaces, utilisez des guillemets pour un texte unique. id désigne serial, type désigne graphic. xy x y [z] choisit le premier objet chargé à cet endroit ; type seul choisit le premier résultat. Dans InfoTile(x,y,map), le troisième argument est la carte, pas Z.

InfoGump() et InfoGump last / Info Gump Last Gump lisent la dernière fenêtre serveur active. Un ID sélectionne une fenêtre précise. L’inspecteur ne remplace pas le dernier gump serveur. InfoGumps retourne la liste et l’affiche si le rendu est attaché.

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
