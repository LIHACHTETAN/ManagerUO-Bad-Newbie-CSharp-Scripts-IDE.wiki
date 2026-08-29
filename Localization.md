# Локализация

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

Сборка содержит десять вариантов интерфейса.

| Код в меню | Язык |
| --- | --- |
| `EU` | English |
| `RU` | Русский |
| `UA` | Українська |
| `FR` | Français |
| `DE` | Deutsch |
| `IT` | Italiano |
| `ES` | Español |
| `ZH` | 繁體中文 |
| `JA` | 日本語 |
| `KO` | 한국어 |

## Что переключается

- встроенные ресурсы интерфейса ClassicUO;
- подписи страниц Bad Newbie;
- общие подписи Yoko IDE;
- пояснения API Manual и Inspector, если для строки есть перевод.

## Что не переводится

- имена команд и синтаксис Yoko;
- имена игроков и персонажей;
- server speech;
- тексты gump, присланные сервером;
- названия предметов, если сервер отправил их только на одном языке.

Выбор применяется сразу и сохраняется в настройках. Внутри кода используется culture-safe сопоставление, поэтому запуск не должен завершаться `CultureNotFoundException` даже в режиме invariant globalization.

Если отдельное пояснение осталось на английском, это означает отсутствующий перевод конкретной строки, а не изменение имени API-команды.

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
