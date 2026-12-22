[Українська](Installation) · [Русский](RU-Installation) · [English](EN-Installation) · [Deutsch](DE-Installation) · [Français](FR-Installation) · [Italiano](IT-Installation) · [Español](ES-Installation) · [繁體中文](ZH-TW-Installation) · [日本語](JA-Installation) · [한국어](KO-Installation)

# Встановлення

[ManagerUO V70.0.2 Rev 14](Rev14-Guide)

Цільова платформа – Windows x64. Розпакуйте комплект повністю в окремий каталог із правом запису. Ігрові дані Ultima Online постачаються окремо.

| Каталог | Призначення |
| --- | --- |
| `ManagerUO` | Папка встановленої або переносимої версії з Manager, Full Client і редактором C# Scripts IDE |
| `Project_Manager` | Вихідники менеджера та SessionHost |
| `Project_Full` | Вихідники повної редакції |

Переносимі програми використовують установлене середовище .NET 10 Desktop Runtime x64. Для Manager потрібен Microsoft Edge WebView2 Runtime, а C# IDE також використовує Node.js. Повний інсталятор Manager UO містить окремі інсталятори цих компонентів і Visual C++ Redistributable x64.

У папці `ManagerUO` запустіть `ClassicUO.Manager.exe` для керування профілями. Manager автоматично знаходить Full Client із комплекту. Для автономної гри запустіть `ClassicUO.exe`.

`ClassicUO.SessionHost.exe`, `ClassicUO.SessionTools.exe` і `ClassicUO.CompilerHost.exe` та їхні спільні бібліотеки розташовані поруч з обома програмами. Редактор `Theia` і довідник `API Manual` містяться в підпапках.
