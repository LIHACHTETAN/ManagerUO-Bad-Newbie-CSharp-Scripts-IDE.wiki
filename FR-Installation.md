[Українська](Installation) · [Русский](RU-Installation) · [English](EN-Installation) · [Deutsch](DE-Installation) · [Français](FR-Installation) · [Italiano](IT-Installation) · [Español](ES-Installation) · [繁體中文](ZH-TW-Installation) · [日本語](JA-Installation) · [한국어](KO-Installation)

# Installation

[ManagerUO V70.0.2 Rev 14](FR-Rev14-Guide)

Plateforme cible - Windows x64. Décompressez l'intégralité du package dans un répertoire accessible en écriture distinct. Les données du jeu Ultima Online sont fournies séparément.

| Catalogue | Destination |
| --- | --- |
| `ManagerUO` | Dossier de la version installée ou portable avec Manager, Full Client et l’IDE de scripts C# |
| `Project_Manager` | Sources du gestionnaire et SessionHost |
| `Project_Full` | Sources de l'édition complète |

Les programmes portables utilisent .NET 10 Desktop Runtime x64 installé. Manager nécessite Microsoft Edge WebView2 Runtime et l’IDE C# utilise également Node.js. Le programme d’installation complet comprend les installateurs de ces composants et de Visual C++ Redistributable x64.

Dans le dossier `ManagerUO`, lancez `ClassicUO.Manager.exe` pour gérer les profils. Manager détecte automatiquement le Full Client fourni. Pour jouer en mode autonome, lancez `ClassicUO.exe`.

`ClassicUO.SessionHost.exe`, `ClassicUO.SessionTools.exe`, `ClassicUO.CompilerHost.exe` et leurs bibliothèques partagées se trouvent à côté des deux lanceurs. L’éditeur `Theia` et le manuel `API Manual` sont dans des sous-dossiers.
