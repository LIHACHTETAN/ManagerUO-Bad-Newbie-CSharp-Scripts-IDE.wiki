[Українська](Session-Workflow) · [Русский](RU-Session-Workflow) · [English](EN-Session-Workflow) · [Deutsch](DE-Session-Workflow) · [Français](FR-Session-Workflow) · [Italiano](IT-Session-Workflow) · [Español](ES-Session-Workflow) · [繁體中文](ZH-TW-Session-Workflow) · [日本語](JA-Session-Workflow) · [한국어](KO-Session-Workflow)

# Travailler avec une session Manager

V70.0.2 Rev 11

Vous pouvez lancer le script sélectionné dans Manager avant de vous connecter. Les actions dans le monde du jeu nécessitent une connexion. `UO.Connect()` lance une connexion asynchrone avec les paramètres enregistrés du profil. Vérifiez `UO.Connected()` avant d’agir.

La fenêtre du jeu dispose de son propre processus. Si elle est fermée ou ne répond plus, la connexion et les scripts restent dans la session. La nouvelle fenêtre reçoit l’état actuel du monde et des conteneurs. Il peut être nécessaire de rouvrir les dialogues du serveur.

En cas de coupure, `UO.SetPauseScriptOnDisconnectStatus(1)` suspend l’exécution à un point prévu et permet de la reprendre après la reconnexion. Terminer la session dans Manager arrête aussi ses scripts.

Le catalogue de profils, les réglages et les listes de scripts sont généralement conservés dans `Game Manager`, à côté du programme. Le client graphique utilise `Data/Client` et `Data/Profiles`. Sauvegardez vos propres fichiers de scripts séparément.

<!-- MANAGER-WORKFLOW-REV10 -->

## Instances de ManagerUO et durée de vie des sessions

Chaque instance ouverte de ManagerUO dispose de son propre SessionHost pour les profils qu’elle lance. Les instances qui utilisent le même dossier de données partagent le catalogue de profils et les paramètres enregistrés. Les connexions, les mondes de jeu et les scripts en cours appartiennent à l’instance qui les a lancés. La fermeture de la fenêtre de jeu laisse la session active. L’arrêt d’un profil termine sa session et ses scripts.

## Connexion d’un groupe et reconnexion

La connexion du groupe entier inclut les profils masqués par le filtre. ManagerUO ignore les profils actifs, connecte les autres et affiche un bilan du groupe. En cas d’échec pour un profil, les autres demandes continuent.

Activez la reconnexion automatique pour chaque profil concerné. Réglez un délai de 1 à 3600 secondes. Le serveur peut imposer une attente plus longue. Une interruption ou une erreur de connexion temporaire peut déclencher une nouvelle tentative. Corrigez les erreurs de compte ou de protocole avant de vous reconnecter. La commande de déconnexion annule une tentative en attente.

La connexion et la mise en pause du script sont gérées séparément. `UO.SetPauseScriptOnDisconnectStatus(1)` met l’exécution en pause à un point de contrôle jusqu’au rétablissement de la connexion. Si cette pause est désactivée, le traitement hors ligne peut continuer. Vérifiez `UO.Connected()` avant toute action dans le monde du jeu.

[Paramètres et profils](FR-Settings-and-Profiles) · [Dépannage de l’IDE](FR-Troubleshooting)

[Errors](FR-Errors) · [API](FR-Runtime-API-Manual)
