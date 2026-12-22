[Українська](Installation) · [Русский](RU-Installation) · [English](EN-Installation) · [Deutsch](DE-Installation) · [Français](FR-Installation) · [Italiano](IT-Installation) · [Español](ES-Installation) · [繁體中文](ZH-TW-Installation) · [日本語](JA-Installation) · [한국어](KO-Installation)

# 安裝

[ManagerUO V70.0.2 Rev 14](ZH-TW-Rev14-Guide)

目標平台 - Windows x64。將整個包解壓縮到一個單獨的可寫目錄中。 Ultima Online 遊戲數據單獨提供。

|目錄|目的地 |
| --- | --- |
| `ManagerUO` | 包含 Manager、Full Client 與 C# Scripts IDE 的安裝版或可攜版資料夾 |
| `Project_Manager` |經理來源與SessionHost |
| `Project_Full` |完整版來源|

可攜式程式使用已安裝的 .NET 10 Desktop Runtime x64。Manager 需要 Microsoft Edge WebView2 Runtime，而 C# IDE 也使用 Node.js。完整的 Manager UO 安裝程式內含這些元件和 Visual C++ Redistributable x64 的獨立安裝程式。

在 `ManagerUO` 資料夾內執行 `ClassicUO.Manager.exe` 來管理設定檔。Manager 會自動找到隨附的 Full Client。若要獨立遊玩，請執行 `ClassicUO.exe`。

`ClassicUO.SessionHost.exe`、`ClassicUO.SessionTools.exe`、`ClassicUO.CompilerHost.exe` 及其共用程式庫與兩個啟動程式位於同一個資料夾。`Theia` 編輯器和 `API Manual` 位於子資料夾。
