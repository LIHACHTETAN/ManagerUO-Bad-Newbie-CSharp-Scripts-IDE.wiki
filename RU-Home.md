[Українська](Home) · [English](EN-Home) · [Русский](RU-Home) · [Deutsch](DE-Home) · [Français](FR-Home) · [Italiano](IT-Home) · [Español](ES-Home) · [繁體中文](ZH-TW-Home) · [日本語](JA-Home) · [한국어](KO-Home)

# ClassicUO — BadNewbie & C# Scripts IDE

[V65.0.3 Rev9](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/releases/tag/v65.0.3-rev9) · Полный справочник API доступен в папке API Manual архивов Manager и Full Client.

[Игровой сеанс и переподключение](RU-Sessions-and-Reconnect) · [Номера ошибок и способы устранения](RU-Errors)

## Manager UO

Manager UO управляет игровыми профилями и сеансами. В профиле задаются сервер, персонаж и путь к Full Client. Из Manager можно подключать профили, смотреть карту и журнал, запускать и останавливать скрипты и открывать игровое окно выбранного профиля.

[Профили и настройки](RU-Settings-and-Profiles) · [Рабочие панели, карта и журнал](RU-Manager-Workspace-and-Journals) · [AutoLoad и макросы](RU-AutoLoad-and-Macros)

## Full Client

Full Client — графический клиент Ultima Online на базе ClassicUO с BadNewbie. В нём доступны игровые окна, карта, Options, горячие клавиши и автоматизация. При запуске из Manager закрытие графического окна сохраняет сеанс и текущие скрипты. Full Client также можно запускать отдельно.

[BadNewbie и игровой интерфейс](RU-Bad-Newbie-Features) · [Установка и запуск](RU-Installation)

## C# Scripts IDE

В C# Scripts IDE можно создавать, редактировать, проверять и запускать C#‑скрипты. IDE доступна из Manager и Full Client. AutoLoad настраивается для выбранного профиля.

[Работа с C# Scripts IDE](RU-CSharp-IDE)

## Начало работы

- [Установка и состав](RU-Installation)
- [Первый C#-скрипт](RU-CSharp-Quick-Start)
- [Редактор и подсказки](RU-CSharp-IDE)
- [Язык C# и стандартная библиотека](RU-CSharp-Language-Manual)
- [AutoLoad и менеджер](RU-AutoLoad-and-Macros)
<!-- UO-HOME-NAV -->
- [Команды UO по задачам](RU-UO-API-by-Topic) — Движение, выбор цели, журнал и другие действия.
- [Команды UO по алфавиту](RU-Runtime-API-Alphabetical-Index) — Поиск по точному названию команды.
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
