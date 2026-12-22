[Українська](Installation) · [Русский](RU-Installation) · [English](EN-Installation) · [Deutsch](DE-Installation) · [Français](FR-Installation) · [Italiano](IT-Installation) · [Español](ES-Installation) · [繁體中文](ZH-TW-Installation) · [日本語](JA-Installation) · [한국어](KO-Installation)

# Installation

[ManagerUO V70.0.2 Rev 14](EN-Rev14-Guide)

Target platform - Windows x64. Unpack the entire package into a separate writable directory. Ultima Online game data is supplied separately.

| Catalog | Destination |
| --- | --- |
| `ManagerUO` | Installed or portable application folder with Manager, Full Client, and the C# Scripts IDE |
| `Project_Manager` | Manager sources and SessionHost |
| `Project_Full` | Sources of the full edition |

The portable programs use the installed .NET 10 Desktop Runtime x64. Manager requires Microsoft Edge WebView2 Runtime, and the C# IDE also uses Node.js. The full Manager UO setup includes separate installers for these components and the Visual C++ Redistributable x64.

In the `ManagerUO` folder, run `ClassicUO.Manager.exe` to manage profiles. Manager automatically finds the bundled Full Client. Run `ClassicUO.exe` for standalone play.

`ClassicUO.SessionHost.exe`, `ClassicUO.SessionTools.exe`, `ClassicUO.CompilerHost.exe`, and their shared libraries are beside both launchers. The `Theia` editor and `API Manual` are in subfolders.
