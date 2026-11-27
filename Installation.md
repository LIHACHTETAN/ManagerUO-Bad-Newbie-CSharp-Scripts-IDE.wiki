[Українська](Installation) · [Русский](RU-Installation) · [English](EN-Installation) · [Deutsch](DE-Installation) · [Français](FR-Installation) · [Italiano](IT-Installation) · [Español](ES-Installation) · [繁體中文](ZH-TW-Installation) · [日本語](JA-Installation) · [한국어](KO-Installation)

# Встановлення

Цільова платформа – Windows x64. Розпакуйте комплект повністю в окремий каталог із правом запису. Ігрові дані Ultima Online постачаються окремо.

| Каталог | Призначення |
| --- | --- |
| `Manager` | Менеджер профілів та сесій |
| `Full_Client` | Повний клієнт з C# Scripts IDE |
| `Client` | Ігровий клієнт із Bad Newbie |
| `Project_Manager` | Вихідники менеджера та SessionHost |
| `Project_Full` | Вихідники повної редакції |
| `Project_Client` | Вихідники звичайної редакції |

Переносимі програми використовують установлене середовище .NET 10 Desktop Runtime x64. Для Manager потрібен Microsoft Edge WebView2 Runtime, а C# IDE також використовує Node.js. Повний інсталятор Manager UO містить окремі інсталятори цих компонентів і Visual C++ Redistributable x64.

Запуск менеджера: `Manager/ClassicUO.Manager.exe`. Автономний запуск: `Full_Client/ClassicUO.exe` або `Client/ClassicUO.exe`.
