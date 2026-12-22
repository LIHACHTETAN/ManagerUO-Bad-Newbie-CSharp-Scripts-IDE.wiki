[Українська](Installation) · [Русский](RU-Installation) · [English](EN-Installation) · [Deutsch](DE-Installation) · [Français](FR-Installation) · [Italiano](IT-Installation) · [Español](ES-Installation) · [繁體中文](ZH-TW-Installation) · [日本語](JA-Installation) · [한국어](KO-Installation)

# Установка

[ManagerUO V70.0.2 Rev 14](RU-Rev14-Guide)

Целевая платформа — Windows x64. Распакуйте комплект целиком в отдельный каталог с правом записи. Игровые данные Ultima Online поставляются отдельно.

| Каталог | Назначение |
| --- | --- |
| `ManagerUO` | Папка установленной или переносимой версии с Manager, Full Client и C# Scripts IDE |
| `Project_Manager` | Исходники менеджера и SessionHost |
| `Project_Full` | Исходники полной редакции |

Переносимые программы используют установленный .NET 10 Desktop Runtime x64. Manager нужен Microsoft Edge WebView2 Runtime, а C# IDE также использует Node.js. Полный установщик Manager UO содержит отдельные установщики этих компонентов и Visual C++ Redistributable x64.

В папке `ManagerUO` запустите `ClassicUO.Manager.exe` для управления профилями. Manager автоматически находит Full Client из комплекта. Для автономной игры запустите `ClassicUO.exe`.

`ClassicUO.SessionHost.exe`, `ClassicUO.SessionTools.exe`, `ClassicUO.CompilerHost.exe` и их общие библиотеки находятся рядом с обоими запускаемыми файлами. Редактор `Theia` и справочник `API Manual` находятся в подпапках.
