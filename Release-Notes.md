# Release Notes

<!-- LOCALIZED-NAVIGATION:START -->
**Навигация:**
- [Руководство](Manual-RU)
- [Установка](Installation)
- [Bad Newbie](Bad-Newbie-Features)
- [Yoko Runtime и IDE](Yoko-Injection-Runtime)
- [AutoLoad и макросы](AutoLoad-and-Macros)
- [API Manual](API-Manual-and-Inspector)
- [Полный Runtime API](Runtime-API-Manual)
- [Сборка и тестирование](Build-from-Source)
- [Устранение неполадок](Troubleshooting)
- [Языки](Languages)

**Age of Power:**
- [Обзор](Age-of-Power)
- [Команды сервера](Age-of-Power-Console-Commands)
- [Квесты](Age-of-Power-Quests)
- [Крафт](Age-of-Power-Crafting)
- [Ресурсы](Age-of-Power-Resources)
- [Каталог предметов](Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->

## Производительность Yoko

- изолированные рабочие контексты выполнения;
- подготовленный кэш исходного текста;
- кооперативная передача управления;
- ограниченная работа на игровом потоке;
- уменьшение кратковременного зависания клиента при запуске Yoko-макроса.

## Полная инициализация файла

Открытие и изменение документа запускает анализ всего текста. `SUB Main()`, процедуры, функции, параметры и Problems доступны без прокрутки до конца файла.

## Редакторы макросов

Редакторы Yoko Example и связанных действий используют читаемый тёмный фон, светлый текст, заметный caret и нормальное выделение.

## AutoLoad и макросы

- выбор AutoLoad-файла в Yoko Injection;
- сохранение выбора отдельно для персонажа;
- действие **Yoko Auto Load**;
- **Yoko Example** как полный `SUB Main()` в профиле макросов;
- новые скрипты IDE сохраняются в `Autoload\Scripts`.

## Состав сборки

- Full Project;
- Full Client;
- Bad Newbie Only Project;
- Bad Newbie Only Client;
- Open Font Pack;
- Verification reports.

Полные сведения о проверке: [Тестирование и проверка](Testing-and-Verification).

<!-- LOCALIZED-NAVIGATION:START -->
**Навигация:**
- [Руководство](Manual-RU)
- [Установка](Installation)
- [Bad Newbie](Bad-Newbie-Features)
- [Yoko Runtime и IDE](Yoko-Injection-Runtime)
- [AutoLoad и макросы](AutoLoad-and-Macros)
- [API Manual](API-Manual-and-Inspector)
- [Полный Runtime API](Runtime-API-Manual)
- [Сборка и тестирование](Build-from-Source)
- [Устранение неполадок](Troubleshooting)
- [Языки](Languages)

**Age of Power:**
- [Обзор](Age-of-Power)
- [Команды сервера](Age-of-Power-Console-Commands)
- [Квесты](Age-of-Power-Quests)
- [Крафт](Age-of-Power-Crafting)
- [Ресурсы](Age-of-Power-Resources)
- [Каталог предметов](Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->
