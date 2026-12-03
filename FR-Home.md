[Українська](Home) · [English](EN-Home) · [Русский](RU-Home) · [Deutsch](DE-Home) · [Français](FR-Home) · [Italiano](IT-Home) · [Español](ES-Home) · [繁體中文](ZH-TW-Home) · [日本語](JA-Home) · [한국어](KO-Home)

# ClassicUO — BadNewbie & C# Scripts IDE

[V65.0.3 Rev9](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/releases/tag/v65.0.3-rev9) · La référence complète se trouve dans le dossier API Manual des archives Manager et Full Client.

[Sessions de jeu et reconnexion](FR-Sessions-and-Reconnect) · [Numéros d’erreur et dépannage](FR-Errors)

## Manager UO

Manager UO gère les profils et les sessions de jeu. Le profil indique le serveur, le personnage et l’exécutable de Full Client. Manager permet de connecter les profils, de consulter la carte et le journal, de lancer ou d’arrêter les scripts et d’ouvrir la fenêtre de jeu du profil sélectionné.

[Profils et paramètres](FR-Settings-and-Profiles) · [Espace de travail, carte et journal](FR-Manager-Workspace-and-Journals) · [AutoLoad et macros](FR-AutoLoad-and-Macros)

## Full Client

Full Client est le client graphique Ultima Online basé sur ClassicUO avec BadNewbie. Il comprend les fenêtres de jeu, la carte, les options, les raccourcis et l’automatisation. Lorsque Manager l’ouvre, fermer la fenêtre graphique conserve la session et les scripts en cours. Full Client peut aussi fonctionner seul.

[BadNewbie et interface de jeu](FR-Bad-Newbie-Features) · [Installation et démarrage](FR-Installation)

## C# Scripts IDE

C# Scripts IDE permet de créer, modifier, vérifier et exécuter des scripts C#. L’éditeur est accessible depuis Manager et Full Client. AutoLoad se configure pour le profil sélectionné.

[Utiliser C# Scripts IDE](FR-CSharp-IDE)

## Commencer

- [Installation et composition](FR-Installation)
- [Premier script C#](FR-CSharp-Quick-Start)
- [Éditeur et astuces](FR-CSharp-IDE)
- [C# langage et bibliothèque standard](FR-CSharp-Language-Manual)
- [AutoLoad et gestionnaire](FR-AutoLoad-and-Macros)
<!-- UO-HOME-NAV -->
- [Commandes UO par tâche](FR-UO-API-by-Topic) — Déplacements, ciblage, journal et autres tâches.
- [Commandes UO de A à Z](FR-Runtime-API-Alphabetical-Index) — Retrouver une commande par son nom exact.
- [Exemples](FR-Examples-and-Recipes)

## Monde du client et du jeu

- [BadNewbie](FR-Bad-Newbie-Features)
- [Profils et paramètres](FR-Settings-and-Profiles)
- [Catalogues et répertoires](FR-Reference-Catalogs)
- [Guides de jeu multilingues](FR-Languages)

## Ouvrage de référence complet des designs

[Référence complète des constructions C#](FR-CSharp-Complete-Reference) - mots-clés, opérateurs et directives avec des exemples complets séparés.

- [EnhancedMap : serveur, participants et carte partagée](FR-Settings-Enhanced-Map)

## Age of Power

- [Guide du serveur](FR-Age-of-Power)


[Info / Hide / Mount / Global](FR-Information-and-Shared-Globals)

[Modes de commande et IDE hors ligne](FR-Command-Modes-and-Offline-IDE)
<!-- EXECUTION-OWNERSHIP -->

## État d’exécution et paramètres de jeu

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

La case C# IDE graphique commande l’éditeur et non l’exécution du moteur. L’autorisation explicite du module d’une session dans Manager est un contrôle distinct.

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)

[Manager : fenêtres, journaux et carte](FR-Manager-Workspace-and-Journals)

[Erreurs de Manager, du client et des scripts](FR-Errors)
Travailler avec une session Manager
