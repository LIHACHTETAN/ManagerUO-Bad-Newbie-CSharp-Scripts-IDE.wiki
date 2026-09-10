# Архитектура проекта

<!-- LOCALIZED-NAVIGATION:START -->
**Навигация:**
- [Руководство](Manual-RU)
- [Установка](Installation)
- [Bad Newbie](Bad-Newbie-Features)
- [Basic Runtime и IDE](Basic-IDE-Runtime)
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

## Основные компоненты

```text
ClassicUO Client
├─ Game / UI / Network / Renderer
├─ Bad Newbie settings and managers
├─ Basic Runtime bridge
├─ Theia Host
└─ Profile and resource system

Basic stack
├─ InjectionScript Runtime
├─ Basic language services
├─ Eclipse Theia IDE
├─ API Inspector
└─ Runtime-generated API Manual
```

## Каталоги исходников

| Каталог | Назначение |
| --- | --- |
| `src\ClassicUO.Client` | основной клиент и интерфейс |
| `src\ClassicUO.Renderer` | рендеринг |
| `src\ClassicUO.IO` | ввод-вывод и игровые данные |
| `src\ClassicUO.Assets` | ресурсы |
| `src\ClassicUO.TheiaHost` | запуск и интеграция окна Theia |
| `external\InjectionScript` | Basic Runtime и language services |
| `external\YokoTheia` | приложение Theia и Basic extension |
| `tests\ClassicUO.UnitTests` | тесты клиента |
| `verification` | отчёты проверок выпуска |

## Маршрут команды Basic

```text
Script source
  → parser / validator
  → registered Runtime command
  → Basic-to-ClassicUO bridge
  → bounded game-thread operation
  → ClassicUO manager / world / network
  → result returned to script
```

API Manual строится из того же реестра команд, который использует Runtime. Отдельный вручную поддерживаемый список API не используется.

## Две редакции

Full-редакция включает весь Basic stack. Bad Newbie Only собирается отдельно и не должна сохранять скрытые зависимости от IDE/Runtime.

<!-- LOCALIZED-NAVIGATION:START -->
**Навигация:**
- [Руководство](Manual-RU)
- [Установка](Installation)
- [Bad Newbie](Bad-Newbie-Features)
- [Basic Runtime и IDE](Basic-IDE-Runtime)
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
