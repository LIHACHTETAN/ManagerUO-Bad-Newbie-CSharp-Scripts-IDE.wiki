[Українська](Installation) · [Русский](RU-Installation) · [English](EN-Installation) · [Deutsch](DE-Installation) · [Français](FR-Installation) · [Italiano](IT-Installation) · [Español](ES-Installation) · [繁體中文](ZH-TW-Installation) · [日本語](JA-Installation) · [한국어](KO-Installation)

# Installation

Target platform - Windows x64. Unpack the entire package into a separate writable directory. Ultima Online game data is supplied separately.

| Catalog | Destination |
| --- | --- |
| `Manager` | Profile and Session Manager |
| `Full_Client` | Full client with C# Scripts IDE |
| `Client` | Game client with Bad Newbie |
| `Project_Manager` | Manager sources and SessionHost |
| `Project_Full` | Sources of the full edition |
| `Project_Client` | Sources of the regular edition |

The portable programs use the installed .NET 10 Desktop Runtime x64. Manager requires Microsoft Edge WebView2 Runtime, and the C# IDE also uses Node.js. The full Manager UO setup includes separate installers for these components and the Visual C++ Redistributable x64.

Manager launch: `Manager/ClassicUO.Manager.exe`. Autonomous start: `Full_Client/ClassicUO.exe` or `Client/ClassicUO.exe`.
