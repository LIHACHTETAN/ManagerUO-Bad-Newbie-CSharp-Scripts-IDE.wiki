# Архитектура проекта

## Основные компоненты

```text
ClassicUO Client
├─ Game / UI / Network / Renderer
├─ Bad Newbie settings and managers
├─ Yoko Runtime bridge
├─ Theia Host
└─ Profile and resource system

Yoko stack
├─ InjectionScript Runtime
├─ Yoko language services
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
| `external\InjectionScript` | Yoko Runtime и language services |
| `external\YokoTheia` | приложение Theia и Yoko extension |
| `tests\ClassicUO.UnitTests` | тесты клиента |
| `verification` | отчёты проверок выпуска |

## Маршрут команды Yoko

```text
Script source
  → parser / validator
  → registered Runtime command
  → Yoko-to-ClassicUO bridge
  → bounded game-thread operation
  → ClassicUO manager / world / network
  → result returned to script
```

API Manual строится из того же реестра команд, который использует Runtime. Это исключает отдельный неподтверждённый список API.

## Две редакции

Full-редакция включает весь Yoko stack. Bad Newbie Only собирается отдельно и не должна сохранять скрытые зависимости от IDE/Runtime.

