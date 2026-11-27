[Українська](Installation) · [Русский](RU-Installation) · [English](EN-Installation) · [Deutsch](DE-Installation) · [Français](FR-Installation) · [Italiano](IT-Installation) · [Español](ES-Installation) · [繁體中文](ZH-TW-Installation) · [日本語](JA-Installation) · [한국어](KO-Installation)

# 安裝

目標平台 - Windows x64。將整個包解壓縮到一個單獨的可寫目錄中。 Ultima Online 遊戲數據單獨提供。

|目錄|目的地 |
| --- | --- |
| `Manager` |個人檔案與會話管理器 |
| `Full_Client` | C# Scripts IDE 完整客戶端 |
| `Client` |遊戲客戶端與 Bad Newbie |
| `Project_Manager` |經理來源與SessionHost |
| `Project_Full` |完整版來源|
| `Project_Client` |普通版來源|

可攜式程式使用已安裝的 .NET 10 Desktop Runtime x64。Manager 需要 Microsoft Edge WebView2 Runtime，而 C# IDE 也使用 Node.js。完整的 Manager UO 安裝程式內含這些元件和 Visual C++ Redistributable x64 的獨立安裝程式。

經理啟動：`Manager/ClassicUO.Manager.exe`。自主啟動：`Full_Client/ClassicUO.exe`或`Client/ClassicUO.exe`。
