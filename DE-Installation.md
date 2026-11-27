[Українська](Installation) · [Русский](RU-Installation) · [English](EN-Installation) · [Deutsch](DE-Installation) · [Français](FR-Installation) · [Italiano](IT-Installation) · [Español](ES-Installation) · [繁體中文](ZH-TW-Installation) · [日本語](JA-Installation) · [한국어](KO-Installation)

# Installation

Zielplattform – Windows x64. Entpacken Sie das gesamte Paket in ein separates beschreibbares Verzeichnis. Ultima Online-Spieldaten werden separat bereitgestellt.

| Katalog | Ziel |
| --- | --- |
| `Manager` | Profil- und Sitzungsmanager |
| `Full_Client` | Vollständiger Client mit C# Scripts IDE |
| `Client` | Spielclient mit Bad Newbie |
| `Project_Manager` | Manager-Quellen und SessionHost |
| `Project_Full` | Quellen der Gesamtausgabe |
| `Project_Client` | Quellen der regulären Ausgabe |

Die portablen Programme verwenden die installierte .NET 10 Desktop Runtime x64. Manager benötigt die Microsoft Edge WebView2 Runtime und die C#-IDE verwendet auch Node.js. Das vollständige Manager-UO-Setup enthält separate Installationsprogramme für diese Komponenten und Visual C++ Redistributable x64.

Manager-Start: `Manager/ClassicUO.Manager.exe`. Autonomer Start: `Full_Client/ClassicUO.exe` oder `Client/ClassicUO.exe`.
