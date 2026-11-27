[Українська](Installation) · [Русский](RU-Installation) · [English](EN-Installation) · [Deutsch](DE-Installation) · [Français](FR-Installation) · [Italiano](IT-Installation) · [Español](ES-Installation) · [繁體中文](ZH-TW-Installation) · [日本語](JA-Installation) · [한국어](KO-Installation)

# Installation

Plateforme cible - Windows x64. Décompressez l'intégralité du package dans un répertoire accessible en écriture distinct. Les données du jeu Ultima Online sont fournies séparément.

| Catalogue | Destination |
| --- | --- |
| `Manager` | Gestionnaire de profils et de sessions |
| `Full_Client` | Client complet avec C# Scripts IDE |
| `Client` | Client de jeu avec Bad Newbie |
| `Project_Manager` | Sources du gestionnaire et SessionHost |
| `Project_Full` | Sources de l'édition complète |
| `Project_Client` | Sources de l'édition régulière |

Les programmes portables utilisent .NET 10 Desktop Runtime x64 installé. Manager nécessite Microsoft Edge WebView2 Runtime et l’IDE C# utilise également Node.js. Le programme d’installation complet comprend les installateurs de ces composants et de Visual C++ Redistributable x64.

Lancement du gestionnaire : `Manager/ClassicUO.Manager.exe`. Démarrage autonome : `Full_Client/ClassicUO.exe` ou `Client/ClassicUO.exe`.
