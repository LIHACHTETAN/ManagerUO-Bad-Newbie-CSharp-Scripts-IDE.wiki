# Редакции и состав архива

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

Финальный пакет содержит две редакции проекта и два готовых клиента.

## Full: Bad Newbie + Yoko Injection

Папки:

- `project` — полный исходный код;
- `client` — готовая NativeAOT-сборка Windows x64.

Включает Bad Newbie, Yoko Runtime, Yoko IDE, API Manual, AutoLoad, макросы и отладчик.

## Bad Newbie Only

Папки:

- `project-without-yoko` — исходники без Yoko;
- `client-without-yoko` — готовый клиент без Yoko.

Эта редакция подходит, если нужны только изменения клиента и настройки Bad Newbie. В ней не должно быть страницы Yoko Injection, встроенной IDE, Yoko Runtime и Yoko-макросов.

## Дополнительные материалы

- `open-font-pack` — необязательные шрифты с открытыми лицензиями;
- `verification` — результаты сборки, тестов и проверки готового пакета;
- `README_START_HERE.txt` — краткая инструкция по архиву.

## Рабочие каталоги клиента

| Путь | Назначение |
| --- | --- |
| `Autoload` | AutoLoad-файлы верхнего уровня |
| `Autoload\Scripts` | обычные скрипты, в том числе новые файлы из IDE |
| `Fonts` | пользовательские `.ttf` и `.otf` |
| `settings` | настройки приложения и профилей |
| `Logs` | диагностические журналы, если включены |

Не публикуйте содержимое профилей и журналов без проверки: там могут находиться имена персонажей, адрес сервера или другие личные данные.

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
