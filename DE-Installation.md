[Українська](Installation) · [Русский](RU-Installation) · [English](EN-Installation) · [Deutsch](DE-Installation) · [Français](FR-Installation) · [Italiano](IT-Installation) · [Español](ES-Installation) · [繁體中文](ZH-TW-Installation) · [日本語](JA-Installation) · [한국어](KO-Installation)

# Installation

[ManagerUO V70.0.2 Rev 14](DE-Rev14-Guide)

Zielplattform – Windows x64. Entpacken Sie das gesamte Paket in ein separates beschreibbares Verzeichnis. Ultima Online-Spieldaten werden separat bereitgestellt.

| Katalog | Ziel |
| --- | --- |
| `ManagerUO` | Installierter oder portabler Programmordner mit Manager, Full Client und C# Scripts IDE |
| `Project_Manager` | Manager-Quellen und SessionHost |
| `Project_Full` | Quellen der Gesamtausgabe |

Die portablen Programme verwenden die installierte .NET 10 Desktop Runtime x64. Manager benötigt die Microsoft Edge WebView2 Runtime und die C#-IDE verwendet auch Node.js. Das vollständige Manager-UO-Setup enthält separate Installationsprogramme für diese Komponenten und Visual C++ Redistributable x64.

Starten Sie `ClassicUO.Manager.exe` im Ordner `ManagerUO`, um Profile zu verwalten. Manager findet den mitgelieferten Full Client automatisch. Für den eigenständigen Spielstart öffnen Sie `ClassicUO.exe`.

`ClassicUO.SessionHost.exe`, `ClassicUO.SessionTools.exe`, `ClassicUO.CompilerHost.exe` und ihre gemeinsamen Bibliotheken liegen neben beiden Startdateien. Der Editor `Theia` und das Handbuch `API Manual` befinden sich in Unterordnern.
