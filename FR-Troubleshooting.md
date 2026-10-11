[Українська](Troubleshooting) · [Русский](RU-Troubleshooting) · [English](EN-Troubleshooting) · [Deutsch](DE-Troubleshooting) · [Français](FR-Troubleshooting) · [Italiano](IT-Troubleshooting) · [Español](ES-Troubleshooting) · [繁體中文](ZH-TW-Troubleshooting) · [日本語](JA-Troubleshooting) · [한국어](KO-Troubleshooting)

# Dépannage

## Le fichier ne s'exécutera pas

Enregistrez-le sous `.csx`, exécutez Validate et corrigez le diagnostic Roslyn. Le code s'étend de haut en bas ; la classe `Program` n'est pas nécessaire.

## Aucune indication

Utilisez C# Scripts IDE de la session complète connectée. Vérifiez que le fichier est reconnu comme un script C#. Les indices proviennent de Roslyn via le pont de session.

## N'attendez plus la fin de l'opération

Utilisez `WaitAsync` et transmettez `Cancellation` aux opérations asynchrones. Un appel tiers bloquant arbitrairement n’est pas nécessaire pour prendre en charge l’annulation.

## Le gestionnaire et le client autonome sont différents

Vérifiez les répertoires de profil, de session et d'installation sélectionnés. Ne mélangez pas les fichiers exécutables de différents assemblys. [Composition](FR-Installation)
