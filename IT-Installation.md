[Українська](Installation) · [Русский](RU-Installation) · [English](EN-Installation) · [Deutsch](DE-Installation) · [Français](FR-Installation) · [Italiano](IT-Installation) · [Español](ES-Installation) · [繁體中文](ZH-TW-Installation) · [日本語](JA-Installation) · [한국어](KO-Installation)

# Installazione

[ManagerUO V70.0.2 Rev 14](IT-Rev14-Guide)

Piattaforma di destinazione: Windows x64. Decomprimere l'intero pacchetto in una directory scrivibile separata. I dati di gioco di Ultima Online vengono forniti separatamente.

| Catalogo | Destinazione |
| --- | --- |
| `ManagerUO` | Cartella della versione installata o portatile con Manager, Full Client e l’IDE per script C# |
| `Project_Manager` | Fonti del manager e SessionHost |
| `Project_Full` | Fonti dell'edizione completa |

I programmi portatili usano .NET 10 Desktop Runtime x64 installato. Manager richiede Microsoft Edge WebView2 Runtime e l’IDE C# usa anche Node.js. Il programma di installazione completo include i componenti separati e Visual C++ Redistributable x64.

Nella cartella `ManagerUO`, avvia `ClassicUO.Manager.exe` per gestire i profili. Manager individua automaticamente il Full Client incluso. Per giocare in modalità autonoma, avvia `ClassicUO.exe`.

`ClassicUO.SessionHost.exe`, `ClassicUO.SessionTools.exe`, `ClassicUO.CompilerHost.exe` e le relative librerie condivise si trovano accanto ai due eseguibili. L’editor `Theia` e il manuale `API Manual` si trovano in sottocartelle.
