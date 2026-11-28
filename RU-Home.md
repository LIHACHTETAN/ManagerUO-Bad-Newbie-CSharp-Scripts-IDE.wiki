[Українська](Home) · [Русский](RU-Home) · [English](EN-Home) · [Deutsch](DE-Home) · [Français](FR-Home) · [Italiano](IT-Home) · [Español](ES-Home) · [繁體中文](ZH-TW-Home) · [日本語](JA-Home) · [한국어](KO-Home)

# ClassicUO — BadNewbie & C# Scripts IDE

[V65.0.3 Rev9](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/releases/tag/v65.0.3-rev9) · Полный справочник API доступен в папке API Manual архивов Manager и Full Client.

[Игровой сеанс и переподключение](RU-Sessions-and-Reconnect) · [Номера ошибок и способы устранения](RU-Errors)
- [Manager — группы, профили, сервер и рабочие панели](RU-Manager-User-Guide)
- [Full Client — игровые окна, карта, автоматизация и C# IDE](RU-Full-Client-User-Guide)
- [Full Client — все вкладки Options](RU-Full-Client-Options)


## Начало работы

- [Установка и состав](RU-Installation)
- [Первый C#-скрипт](RU-CSharp-Quick-Start)
- [Редактор и подсказки](RU-CSharp-IDE)
- [Язык C# и стандартная библиотека](RU-CSharp-Language-Manual)
- [AutoLoad и менеджер](RU-AutoLoad-and-Macros)
- [Игровой API по алфавиту](RU-Runtime-API-Alphabetical-Index)
- [Примеры](RU-Examples-and-Recipes)

## Клиент и мир игры

- [BadNewbie](RU-Bad-Newbie-Features)
- [Профили и настройки](RU-Settings-and-Profiles)
- [Каталоги и справочники](RU-Reference-Catalogs)
- [Многоязычные игровые руководства](RU-Languages)

## Полный справочник конструкций

[Полный справочник конструкций C#](RU-CSharp-Complete-Reference) — ключевые слова, операторы и директивы с отдельными полными примерами.

- [EnhancedMap: сервер, участники и общая карта](RU-Settings-Enhanced-Map)

## Age of Power

- [Руководство по шарду](RU-Age-of-Power)


[Info / Hide / Mount / Global](RU-Information-and-Shared-Globals)

[Режимы команд и офлайн IDE](RU-Command-Modes-and-Offline-IDE)
<!-- EXECUTION-OWNERSHIP -->

## Состояние выполнения и игровые настройки

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Галочка C# IDE в GUI управляет редактором, а не выполнением движка. Явное разрешение модуля сессии в Manager — отдельное управление.

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings)

[Manager: окна, журналы и карта](RU-Manager-Workspace-and-Journals)

[Ошибки Manager, клиента и скриптов](RU-Errors)
Работа с сеансом Manager
