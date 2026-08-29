# Yoko Injection Runtime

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

Yoko Runtime выполняет скрипты в синтаксисе Yoko BASIC и связывает команды `UO.*` с игровыми механизмами ClassicUO.

## Точка входа

Обычный запускаемый файл должен содержать:

```vb
SUB Main()
    UO.Print('Hello from Yoko')
END SUB
```

При запуске файла Runtime сначала индексирует весь документ, регистрирует объявленные `SUB` и `FUNCTION`, а затем запускает `SUB Main()`. Положение `Main` в начале или в конце файла и текущая прокрутка редактора значения не имеют.

## Инициализация файла

При открытии или изменении скрипта анализируется весь текст:

- процедуры и функции;
- параметры;
- локальные и глобальные объявления;
- вызовы API;
- диагностические ошибки;
- Outline и переходы по символам.

Запуск не зависит от того, прокручивал ли пользователь документ до конца.

## Параллельные скрипты

Несколько скриптов могут выполняться одновременно. Каждый запуск имеет собственное состояние:

- running — выполняется;
- paused — приостановлен;
- stopped — остановлен;
- debugging — выполняется под управлением отладчика.

Выбор одного скрипта в Explorer не должен изменять состояние другого.

## Оптимизация Runtime

- подготовленный кэш исходного текста;
- изолированные рабочие контексты скриптов;
- кооперативная передача управления в длительных циклах;
- ограниченная порция работы, передаваемая игровому потоку;
- асинхронный запуск макросов и Yoko Example.

Эти механизмы уменьшают зависание окна клиента во время выполнения команды. Однако бесконечный цикл без `Wait` или другой точки уступки всё равно является ошибкой скрипта.

## Важные правила

- не выполняйте длительное ожидание активным циклом;
- добавляйте `UO.Wait(...)` в повторяющиеся циклы;
- проверяйте результат поиска до использования serial;
- используйте API Manual для фактических сигнатур текущей версии;
- не считайте пользовательские `SUB` частью Runtime API.

См. [быстрый старт](Scripting-Quick-Start), [IDE](Yoko-IDE) и [API Manual](API-Manual-and-Inspector).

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
