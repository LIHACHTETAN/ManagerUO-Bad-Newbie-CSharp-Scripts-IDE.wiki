[Українська](Installation) · [Русский](RU-Installation) · [English](EN-Installation) · [Deutsch](DE-Installation) · [Français](FR-Installation) · [Italiano](IT-Installation) · [Español](ES-Installation) · [繁體中文](ZH-TW-Installation) · [日本語](JA-Installation) · [한국어](KO-Installation)

# Установка

Целевая платформа — Windows x64. Распакуйте комплект целиком в отдельный каталог с правом записи. Игровые данные Ultima Online поставляются отдельно.

| Каталог | Назначение |
| --- | --- |
| `Manager` | Менеджер профилей и сессий |
| `Full_Client` | Полный клиент с C# Scripts IDE |
| `Client` | Игровой клиент с Bad Newbie |
| `Project_Manager` | Исходники менеджера и SessionHost |
| `Project_Full` | Исходники полной редакции |
| `Project_Client` | Исходники обычной редакции |

Переносимые программы используют установленный .NET 10 Desktop Runtime x64. Manager нужен Microsoft Edge WebView2 Runtime, а C# IDE также использует Node.js. Полный установщик Manager UO содержит отдельные установщики этих компонентов и Visual C++ Redistributable x64.

Запуск менеджера: `Manager/ClassicUO.Manager.exe`. Автономный запуск: `Full_Client/ClassicUO.exe` или `Client/ClassicUO.exe`.
