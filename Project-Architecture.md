# Архитектура проекта

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

## Навигация по разделу

| Тема | Подробнее |
| --- | --- |
| Client Architecture | [Каталоги исходников](Project-Architecture#каталоги-исходников) |
| BASIC Runtime Architecture | [Маршрут команды](Project-Architecture#маршрут-команды-basic) |
| Runtime Bridge | [Вызов через мост клиента](Project-Architecture#маршрут-команды-basic) |
| IDE Integration | [Окно IDE и runtime](Basic-IDE-Runtime) |
| Network Architecture | [Соединение и данные мира](UO-Topic-client-connection) |
| Authentication | [Параметры сервера](Installation) · [Ограничения Proxy API](UO-Topic-proxy) |
| Proxy Transport | [Фактические возможности и ограничения](UO-Topic-proxy) |
| Connection Flow | [Connect / Connected / Online](UO-Topic-client-connection) |
| Profiles | [Область настроек](Settings-and-Profiles) |
| Script Execution Flow | [Путь от скрипта к клиенту](Project-Architecture#маршрут-команды-basic) · [Управление экземплярами](UO-Topic-scripts-runtime) |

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

Full включает Bad Newbie и весь стек BASIC. Classic собирается отдельно с отключёнными функциями Bad Newbie и BASIC; проверяется отсутствие их инициализации и зависимостей в готовом клиенте.
