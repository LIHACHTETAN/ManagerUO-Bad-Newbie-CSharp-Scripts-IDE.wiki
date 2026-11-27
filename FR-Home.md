[Українська](Home) · [Русский](RU-Home) · [English](EN-Home) · [Deutsch](DE-Home) · [Français](FR-Home) · [Italiano](IT-Home) · [Español](ES-Home) · [繁體中文](ZH-TW-Home) · [日本語](JA-Home) · [한국어](KO-Home)

# ClassicUO — Bad Newbie & C# Scripts IDE

[Sessions de jeu et reconnexion](FR-Sessions-and-Reconnect) · [Numéros d’erreur et dépannage](FR-Errors)


## Commencer

- [Installation et composition](FR-Installation)
- [Premier script C#](FR-CSharp-Quick-Start)
- [Éditeur et astuces](FR-CSharp-IDE)
- [C# langage et bibliothèque standard](FR-CSharp-Language-Manual)
- [AutoLoad et gestionnaire](FR-AutoLoad-and-Macros)
- [Jeu API par ordre alphabétique](FR-Runtime-API-Alphabetical-Index)
- [Exemples](FR-Examples-and-Recipes)

## Monde du client et du jeu

- [Bad Newbie](FR-Bad-Newbie-Features)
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
