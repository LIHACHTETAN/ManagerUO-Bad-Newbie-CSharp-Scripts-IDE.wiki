[Українська](Troubleshooting) · [Русский](RU-Troubleshooting) · [English](EN-Troubleshooting) · [Deutsch](DE-Troubleshooting) · [Français](FR-Troubleshooting) · [Italiano](IT-Troubleshooting) · [Español](ES-Troubleshooting) · [繁體中文](ZH-TW-Troubleshooting) · [日本語](JA-Troubleshooting) · [한국어](KO-Troubleshooting)

# Dépannage

[Sessions de jeu et reconnexion](FR-Session-Workflow) · [Numéros d’erreur et dépannage](FR-Errors)

## Le fichier ne s'exécutera pas

Enregistrez-le sous `.csx`, exécutez Validate et corrigez le diagnostic Roslyn. Le code s'étend de haut en bas ; la classe `Program` n'est pas nécessaire.

## Aucune indication

Ouvrez le fichier comme script C# dans C# Scripts IDE. Roslyn fournit les suggestions et la validation même dans l’éditeur hors ligne de Manager.

## N'attendez plus la fin de l'opération

Utilisez `WaitAsync` et transmettez `Cancellation` aux opérations asynchrones. Un appel tiers bloquant arbitrairement n’est pas nécessaire pour prendre en charge l’annulation.

## Le gestionnaire et le client autonome sont différents

Vérifiez les répertoires de profil, de session et d'installation sélectionnés. Ne mélangez pas les fichiers exécutables de différents assemblys. [Composition](FR-Installation)

<!-- MANAGER-WORKFLOW-REV10 -->

## Des personnages ou des fichiers manquent dans l’IDE C#

1. Ouvrez l’IDE depuis l’instance ManagerUO voulue et sélectionnez le profil. Vérifiez l’autorisation du module C# pour la session. La case d’affichage de l’éditeur gère son interface.
2. Vérifiez le dossier Autoload dans le profil. ManagerUO conserve la liste des fichiers chargés par profil dans `Game Manager/ScriptWorkspaces`. Consultez la liste des exécutions pour les scripts actifs et leur état.
3. Vérifiez si le personnage est connecté. L’éditeur hors ligne permet de modifier et de compiler le code. Les actions dans le monde du jeu exigent une session active.

[Paramètres des profils](FR-Settings-and-Profiles) · [Sessions ManagerUO](FR-Session-Workflow)
