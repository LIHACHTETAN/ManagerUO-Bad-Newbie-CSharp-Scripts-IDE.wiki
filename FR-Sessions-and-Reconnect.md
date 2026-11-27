[Українська](Sessions-and-Reconnect) · [Русский](RU-Sessions-and-Reconnect) · [English](EN-Sessions-and-Reconnect) · [Deutsch](DE-Sessions-and-Reconnect) · [Français](FR-Sessions-and-Reconnect) · [Italiano](IT-Sessions-and-Reconnect) · [Español](ES-Sessions-and-Reconnect) · [繁體中文](ZH-TW-Sessions-and-Reconnect) · [日本語](JA-Sessions-and-Reconnect) · [한국어](KO-Sessions-and-Reconnect)

# Sessions de jeu et reconnexion

Changements dans V65.0.3.

## Play hors ligne

Sélectionnez un profil où C# est activé et chargez le fichier dans sa liste de scripts. Cliquez sur **Play** à la ligne du fichier. Le code initial peut s’exécuter hors ligne. Pour les actions nécessitant un monde actif, connectez le profil ou appelez `UO.Connect()` dans le script. La connexion est asynchrone. Vérifiez `UO.Connected()` avant une action en jeu.

## Fenêtre de jeu

**Ouvrir le client de jeu** affiche l’état actuel du personnage dans un processus graphique distinct. La fermeture ou le blocage de la fenêtre laisse la connexion et les scripts dans la session. La réouverture utilise l’état actuel du monde sans conserver de journal de relecture. Certains dialogues du serveur peuvent devoir être rouverts.

## Perte de connexion

Si la reconnexion automatique est activée, le délai du profil s’applique. L’exécution du script est conservée. Un script qui a activé `UO.SetPauseScriptOnDisconnectStatus(1)` attend le retour de la connexion puis reprend. Une déconnexion manuelle du serveur laisse la session hors ligne et arrête les tentatives. **Terminer la session** arrête la session et les scripts.

## Choisir ou créer un personnage

Pour une entrée manuelle, sélectionnez le personnage dans Manager. Si le serveur autorise la création, **Créer un personnage** présente les choix proposés. Manager attend la confirmation du serveur.

## Numéros d’erreur

Recherchez le numéro affiché dans la référence des erreurs. L’identifiant de diagnostic désigne l’événement précis dans le rapport local.

## Emplacement des données

Le catalogue de profils, les réglages et les listes de scripts sont généralement conservés dans `Game Manager`, à côté du programme. Le client graphique utilise `Data/Client` et `Data/Profiles`. Sauvegardez vos propres fichiers de scripts séparément.

[Numéros d’erreur et dépannage](FR-Errors)
