[Українська](UO-Topic-gameplay-settings) · [English](EN-UO-Topic-gameplay-settings) · [Русский](RU-UO-Topic-gameplay-settings) · [Deutsch](DE-UO-Topic-gameplay-settings) · [Français](FR-UO-Topic-gameplay-settings) · [Italiano](IT-UO-Topic-gameplay-settings) · [Español](ES-UO-Topic-gameplay-settings) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings) · [日本語](JA-UO-Topic-gameplay-settings) · [한국어](KO-UO-Topic-gameplay-settings)

# Состояние выполнения и игровые настройки — 1

[Home](RU-Home) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings)

[1](RU-UO-Topic-gameplay-settings) · [2](RU-UO-Topic-gameplay-settings-Part-2) · [3](RU-UO-Topic-gameplay-settings-Part-3)

- [UO.AutoCloseDoorDelayMs](RU-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) — задержка закрытия двери.
- [UO.AutoCloseDoors](RU-UO-Topic-gameplay-settings#uo-autoclosedoors) — закрытие дверей позади игрока.
- [UO.AutoNavigateAroundObstacles](RU-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) — обход препятствий в командах Step.
- [UO.ObstacleLookAhead](RU-UO-Topic-gameplay-settings#uo-obstaclelookahead) — проверка маршрута вперёд.
- [UO.ObstacleScanDistance](RU-UO-Topic-gameplay-settings#uo-obstaclescandistance) — боковой бюджет обхода.
- [UO.ViewRange](RU-UO-Topic-gameplay-settings#uo-viewrange) — запрошенная дальность видимости.
- [UO.IgnoreDistanceCheck](RU-UO-Topic-gameplay-settings#uo-ignoredistancecheck) — пропуск локальной проверки расстояния.
- [UO.IgnoreStaminaCheck](RU-UO-Topic-gameplay-settings#uo-ignorestaminacheck) — пропуск локального порога выносливости.
- [UO.PauseScriptsOnDisconnect](RU-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) — пауза после потери соединения.
- [UO.SingleProcedureExecution](RU-UO-Topic-gameplay-settings#uo-singleprocedureexecution) — допуск одной процедуры.
- [UO.SingleProcedurePerFile](RU-UO-Topic-gameplay-settings#uo-singleprocedureperfile) — последовательные процедуры одного файла.

---

<a name="uo-autoclosedoordelayms"></a>
## UO.AutoCloseDoorDelayMs

[Українська](UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [English](EN-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Русский](RU-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Français](FR-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Italiano](IT-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Español](ES-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [日本語](JA-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [한국어](KO-UO-Topic-gameplay-settings#uo-autoclosedoordelayms)

<a name="uo-autoclosedoordelayms-signatures"></a>
### C#-сигнатуры

```csharp
int UO.AutoCloseDoorDelayMs();
void UO.AutoCloseDoorDelayMs(int value);
```

<a name="uo-autoclosedoordelayms-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — задержка закрытия двери.

<a name="uo-autoclosedoordelayms-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `int` | задержка закрытия двери. миллисекунды. Значение ограничивается диапазоном 0…5000. |

Параметров нет. → getter.

<a name="uo-autoclosedoordelayms-returns"></a>
### Возвращаемое значение

`int` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `0`.

<a name="uo-autoclosedoordelayms-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-autoclosedoordelayms-behavior"></a>
### Реальное поведение

Контроллер запоминает пройденную дверь и настройки владельца. Закрывается только наблюдаемая открытая дверь из доступной позиции; Stop отменяет отложенные действия. Задержка не меняет серверные правила.

`InjectionRuntimeState.AutoCloseDoorDelayMs → PendingAutoCloseDoor owner → PlayerMobile.TryCloseTrackedDoor`.

<a name="uo-autoclosedoordelayms-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
int current = UO.AutoCloseDoorDelayMs();
UO.Print("AutoCloseDoorDelayMs: " + current);
```

```csharp
UO.AutoCloseDoorDelayMs(7000);
int applied = UO.AutoCloseDoorDelayMs();
UO.Print("Clamped delay: " + applied);
```

<a name="uo-autoclosedoordelayms-chat"></a>
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,AutoCloseDoorDelayMs
,AutoCloseDoorDelayMs 250
```

<a name="uo-autoclosedoordelayms-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings) · [UO.AutoCloseDoors](RU-UO-Topic-gameplay-settings#uo-autoclosedoors)

---

<a name="uo-autoclosedoors"></a>
## UO.AutoCloseDoors

[Українська](UO-Topic-gameplay-settings#uo-autoclosedoors) · [English](EN-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Русский](RU-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Français](FR-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Italiano](IT-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Español](ES-UO-Topic-gameplay-settings#uo-autoclosedoors) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-autoclosedoors) · [日本語](JA-UO-Topic-gameplay-settings#uo-autoclosedoors) · [한국어](KO-UO-Topic-gameplay-settings#uo-autoclosedoors)

<a name="uo-autoclosedoors-signatures"></a>
### C#-сигнатуры

```csharp
bool UO.AutoCloseDoors();
void UO.AutoCloseDoors(bool value);
```

<a name="uo-autoclosedoors-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — закрытие дверей позади игрока.

<a name="uo-autoclosedoors-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `bool` | `true` включает указанную политику; `false` отключает её. |

Параметров нет. → getter.

<a name="uo-autoclosedoors-returns"></a>
### Возвращаемое значение

`bool` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `false`.

<a name="uo-autoclosedoors-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-autoclosedoors-behavior"></a>
### Реальное поведение

Контроллер запоминает пройденную дверь и настройки владельца. Закрывается только наблюдаемая открытая дверь из доступной позиции; Stop отменяет отложенные действия. Задержка не меняет серверные правила.

`PlayerMobile.TrackDoorForAutoClose / UpdateTrackedDoorMovement / TryCloseTrackedDoor`.

<a name="uo-autoclosedoors-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
bool current = UO.AutoCloseDoors();
UO.Print("AutoCloseDoors: " + current);
```

```csharp
UO.AutoCloseDoors(true);
UO.AutoCloseDoorDelayMs(250);
UO.Print("Doors close behind this script after " + UO.AutoCloseDoorDelayMs() + " ms.");
```

<a name="uo-autoclosedoors-chat"></a>
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,AutoCloseDoors
,AutoCloseDoors true
```

<a name="uo-autoclosedoors-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings) · [UO.AutoCloseDoorDelayMs](RU-UO-Topic-gameplay-settings#uo-autoclosedoordelayms)

---

<a name="uo-autonavigatearoundobstacles"></a>
## UO.AutoNavigateAroundObstacles

[Українська](UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [English](EN-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Русский](RU-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Français](FR-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Italiano](IT-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Español](ES-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [日本語](JA-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [한국어](KO-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles)

<a name="uo-autonavigatearoundobstacles-signatures"></a>
### C#-сигнатуры

```csharp
bool UO.AutoNavigateAroundObstacles();
void UO.AutoNavigateAroundObstacles(bool value);
```

<a name="uo-autonavigatearoundobstacles-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — обход препятствий в командах Step.

<a name="uo-autonavigatearoundobstacles-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `bool` | `true` включает указанную политику; `false` отключает её. |

Параметров нет. → getter.

<a name="uo-autonavigatearoundobstacles-returns"></a>
### Возвращаемое значение

`bool` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `false`.

<a name="uo-autonavigatearoundobstacles-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-autonavigatearoundobstacles-behavior"></a>
### Реальное поведение

Команды Step используют локальные параметры ограниченного планировщика обхода. Поиск выполняется небольшими порциями; бюджет 0 отключает поиск обхода. Следующая клетка проверяется даже при look-ahead=0. Маршруты MoveTo имеют собственные явные параметры.

`ClassicUOInjectionApiBridge.SelectScriptStep → BackNewbieObstaclePlanner.BeginAhead / Advance`.

<a name="uo-autonavigatearoundobstacles-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
bool current = UO.AutoNavigateAroundObstacles();
UO.Print("AutoNavigateAroundObstacles: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleScanDistance(3);
UO.ObstacleLookAhead(4);
UO.Print("Step result: " + UO.Step(0, false));
```

<a name="uo-autonavigatearoundobstacles-chat"></a>
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,AutoNavigateAroundObstacles
,AutoNavigateAroundObstacles true
```

<a name="uo-autonavigatearoundobstacles-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings) · [UO.ObstacleScanDistance](RU-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [UO.ObstacleLookAhead](RU-UO-Topic-gameplay-settings#uo-obstaclelookahead)

---

<a name="uo-obstaclelookahead"></a>
## UO.ObstacleLookAhead

[Українська](UO-Topic-gameplay-settings#uo-obstaclelookahead) · [English](EN-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Русский](RU-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Français](FR-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Italiano](IT-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Español](ES-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [日本語](JA-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [한국어](KO-UO-Topic-gameplay-settings#uo-obstaclelookahead)

<a name="uo-obstaclelookahead-signatures"></a>
### C#-сигнатуры

```csharp
int UO.ObstacleLookAhead();
void UO.ObstacleLookAhead(int value);
```

<a name="uo-obstaclelookahead-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — проверка маршрута вперёд.

<a name="uo-obstaclelookahead-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `int` | проверка маршрута вперёд. клетки мира. Значение ограничивается диапазоном 0…5. |

Параметров нет. → getter.

<a name="uo-obstaclelookahead-returns"></a>
### Возвращаемое значение

`int` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `3`.

<a name="uo-obstaclelookahead-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-obstaclelookahead-behavior"></a>
### Реальное поведение

Команды Step используют локальные параметры ограниченного планировщика обхода. Поиск выполняется небольшими порциями; бюджет 0 отключает поиск обхода. Следующая клетка проверяется даже при look-ahead=0. Маршруты MoveTo имеют собственные явные параметры.

`InjectionRuntimeState.ObstacleLookAhead → BackNewbieNavigationRoute.IsClearAhead`.

<a name="uo-obstaclelookahead-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
int current = UO.ObstacleLookAhead();
UO.Print("ObstacleLookAhead: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleLookAhead(5);
UO.Print("Look-ahead: " + UO.ObstacleLookAhead());
UO.Print("Step result: " + UO.Step(2, false));
```

<a name="uo-obstaclelookahead-chat"></a>
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,ObstacleLookAhead
,ObstacleLookAhead 5
```

<a name="uo-obstaclelookahead-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings) · [UO.AutoNavigateAroundObstacles](RU-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [UO.ObstacleScanDistance](RU-UO-Topic-gameplay-settings#uo-obstaclescandistance)

---

<a name="uo-obstaclescandistance"></a>
## UO.ObstacleScanDistance

[Українська](UO-Topic-gameplay-settings#uo-obstaclescandistance) · [English](EN-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Русский](RU-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Français](FR-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Italiano](IT-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Español](ES-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [日本語](JA-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [한국어](KO-UO-Topic-gameplay-settings#uo-obstaclescandistance)

<a name="uo-obstaclescandistance-signatures"></a>
### C#-сигнатуры

```csharp
int UO.ObstacleScanDistance();
void UO.ObstacleScanDistance(int value);
```

<a name="uo-obstaclescandistance-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — боковой бюджет обхода.

<a name="uo-obstaclescandistance-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `int` | боковой бюджет обхода. клетки мира. Значение ограничивается диапазоном 0…5. |

Параметров нет. → getter.

<a name="uo-obstaclescandistance-returns"></a>
### Возвращаемое значение

`int` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `2`.

<a name="uo-obstaclescandistance-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-obstaclescandistance-behavior"></a>
### Реальное поведение

Команды Step используют локальные параметры ограниченного планировщика обхода. Поиск выполняется небольшими порциями; бюджет 0 отключает поиск обхода. Следующая клетка проверяется даже при look-ahead=0. Маршруты MoveTo имеют собственные явные параметры.

`InjectionRuntimeState.ObstacleScanDistance → bounded Step detour planner`.

<a name="uo-obstaclescandistance-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
int current = UO.ObstacleScanDistance();
UO.Print("ObstacleScanDistance: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleScanDistance(0);
UO.Print("No detour search: " + UO.ObstacleScanDistance());
UO.ObstacleScanDistance(3);
UO.Print("Lateral budget: " + UO.ObstacleScanDistance());
```

<a name="uo-obstaclescandistance-chat"></a>
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,ObstacleScanDistance
,ObstacleScanDistance 3
```

<a name="uo-obstaclescandistance-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings) · [UO.AutoNavigateAroundObstacles](RU-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [UO.ObstacleLookAhead](RU-UO-Topic-gameplay-settings#uo-obstaclelookahead)

---

<a name="uo-viewrange"></a>
## UO.ViewRange

[Українська](UO-Topic-gameplay-settings#uo-viewrange) · [English](EN-UO-Topic-gameplay-settings#uo-viewrange) · [Русский](RU-UO-Topic-gameplay-settings#uo-viewrange) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-viewrange) · [Français](FR-UO-Topic-gameplay-settings#uo-viewrange) · [Italiano](IT-UO-Topic-gameplay-settings#uo-viewrange) · [Español](ES-UO-Topic-gameplay-settings#uo-viewrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-viewrange) · [日本語](JA-UO-Topic-gameplay-settings#uo-viewrange) · [한국어](KO-UO-Topic-gameplay-settings#uo-viewrange)

<a name="uo-viewrange-signatures"></a>
### C#-сигнатуры

```csharp
int UO.ViewRange();
void UO.ViewRange(int value);
```

<a name="uo-viewrange-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — запрошенная дальность видимости.

<a name="uo-viewrange-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `int` | запрошенная дальность видимости. клетки мира. Значение ограничивается диапазоном 5…24. |

Параметров нет. → getter.

<a name="uo-viewrange-returns"></a>
### Возвращаемое значение

`int` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `18`.

<a name="uo-viewrange-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-viewrange-behavior"></a>
### Реальное поведение

Клиент отправляет запрос дальности `0xC8`: максимум дальности GUI, активных скриптов и явно заданной дальности чата. Завершение владельца освобождает запрос. Ответ сервера ограничивает сохранение объектов, не переписывая значения GUI/скрипта. `FindDistance` задаётся отдельно.

`BadNewbieGameplayContexts.RefreshSessionViewRange → Send_ClientViewRange (0xC8) → World.EffectiveObjectViewRange`.

В Rev 13 персонажи, наземные предметы и здания плавно затухают на границе обзора с учётом промежуточной позиции камеры. `World.AttachEquipment` хранит экипировку до появления владельца. `WorldViewFade.Opacity` задаёт прозрачность при отрисовке. Скрипты сразу получают обработанные данные мира и используют свой `FindDistance`.

<a name="uo-viewrange-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
int current = UO.ViewRange();
UO.Print("ViewRange: " + current);
```

```csharp
UO.FindDistance(7);
UO.ViewRange(22);
UO.Print("Visibility: " + UO.ViewRange());
UO.Print("Find distance is separate: " + UO.FindDistance());
UO.Wait(2500);
```

<a name="uo-viewrange-chat"></a>
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,ViewRange
,ViewRange 22
```

<a name="uo-viewrange-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings)

---

<a name="uo-ignoredistancecheck"></a>
## UO.IgnoreDistanceCheck

[Українська](UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [English](EN-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Русский](RU-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Français](FR-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Italiano](IT-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Español](ES-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [日本語](JA-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [한국어](KO-UO-Topic-gameplay-settings#uo-ignoredistancecheck)

<a name="uo-ignoredistancecheck-signatures"></a>
### C#-сигнатуры

```csharp
bool UO.IgnoreDistanceCheck();
void UO.IgnoreDistanceCheck(bool value);
```

<a name="uo-ignoredistancecheck-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — пропуск локальной проверки расстояния.

<a name="uo-ignoredistancecheck-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `bool` | `true` включает указанную политику; `false` отключает её. |

Параметров нет. → getter.

<a name="uo-ignoredistancecheck-returns"></a>
### Возвращаемое значение

`bool` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `false`.

<a name="uo-ignoredistancecheck-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-ignoredistancecheck-behavior"></a>
### Реальное поведение

Флаг пропускает соответствующие локальные проверки расстояния для поднятия/перетаскивания и Follow. Неизвестные объекты не загружаются; отдельная настройка `DropCheckCoord` и проверки сервера остаются активны.

`InjectionRuntimeState.IgnoreDistanceCheck → GameActions.PickUp / NativeFollowController`.

<a name="uo-ignoredistancecheck-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
bool current = UO.IgnoreDistanceCheck();
UO.Print("IgnoreDistanceCheck: " + current);
```

```csharp
bool previous = UO.IgnoreDistanceCheck();
UO.IgnoreDistanceCheck(true);
UO.Print("Local distance override: " + UO.IgnoreDistanceCheck());
UO.IgnoreDistanceCheck(previous);
```

<a name="uo-ignoredistancecheck-chat"></a>
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,IgnoreDistanceCheck
,IgnoreDistanceCheck true
```

<a name="uo-ignoredistancecheck-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings)

---

<a name="uo-ignorestaminacheck"></a>
## UO.IgnoreStaminaCheck

[Українська](UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [English](EN-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Русский](RU-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Français](FR-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Italiano](IT-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Español](ES-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [日本語](JA-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [한국어](KO-UO-Topic-gameplay-settings#uo-ignorestaminacheck)

<a name="uo-ignorestaminacheck-signatures"></a>
### C#-сигнатуры

```csharp
bool UO.IgnoreStaminaCheck();
void UO.IgnoreStaminaCheck(bool value);
```

<a name="uo-ignorestaminacheck-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — пропуск локального порога выносливости.

<a name="uo-ignorestaminacheck-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `bool` | `true` включает указанную политику; `false` отключает её. |

Параметров нет. → getter.

<a name="uo-ignorestaminacheck-returns"></a>
### Возвращаемое значение

`bool` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `true`.

<a name="uo-ignorestaminacheck-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-ignorestaminacheck-behavior"></a>
### Реальное поведение

Для данного выполнения true задаёт `moveCheckStamina=0`, false — 1. Проход через персонажей задаётся отдельным порогом `moveThroughNPC`; его явное значение не подменяется GUI IgnoreStamina. Сервер может отклонить движение.

`InjectionRuntimeState.MoveCheckStamina → ScriptGameActionContext → PlayerMobile.Walk / Pathfinder`.

<a name="uo-ignorestaminacheck-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
bool current = UO.IgnoreStaminaCheck();
UO.Print("IgnoreStaminaCheck: " + current);
```

```csharp
UO.IgnoreStaminaCheck(true);
UO.moveThroughNPC(1000);
UO.Print("Ignore stamina: " + UO.IgnoreStaminaCheck());
UO.Print("NPC threshold: " + UO.moveThroughNPC());
```

<a name="uo-ignorestaminacheck-chat"></a>
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,IgnoreStaminaCheck
,IgnoreStaminaCheck false
```

<a name="uo-ignorestaminacheck-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings)

---

<a name="uo-pausescriptsondisconnect"></a>
## UO.PauseScriptsOnDisconnect

[Українська](UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [English](EN-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [Русский](RU-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [Français](FR-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [Italiano](IT-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [Español](ES-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [日本語](JA-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [한국어](KO-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect)

<a name="uo-pausescriptsondisconnect-signatures"></a>
### C#-сигнатуры

```csharp
bool UO.PauseScriptsOnDisconnect();
void UO.PauseScriptsOnDisconnect(bool value);
```

<a name="uo-pausescriptsondisconnect-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — пауза после потери соединения.

<a name="uo-pausescriptsondisconnect-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `bool` | `true` включает указанную политику; `false` отключает её. |

Параметров нет. → getter.

<a name="uo-pausescriptsondisconnect-returns"></a>
### Возвращаемое значение

`bool` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `false`.

<a name="uo-pausescriptsondisconnect-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-pausescriptsondisconnect-behavior"></a>
### Реальное поведение

При потере соединения контрольные точки приостанавливают это выполнение только при true. Изначальное false позволяет независимые команды подключения. Владелец явного Disconnect может дойти до следующего Connect.

`BadNewbieRunningScript.ExecutionState → ApplyDisconnectPauseState → cooperative checkpoints`.

<a name="uo-pausescriptsondisconnect-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
bool current = UO.PauseScriptsOnDisconnect();
UO.Print("PauseScriptsOnDisconnect: " + current);
```

```csharp
UO.PauseScriptsOnDisconnect(false);
UO.Print("This run may issue connection commands while offline.");
UO.Print("Pause policy: " + UO.PauseScriptsOnDisconnect());
```

<a name="uo-pausescriptsondisconnect-chat"></a>
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,PauseScriptsOnDisconnect
,PauseScriptsOnDisconnect false
```

<a name="uo-pausescriptsondisconnect-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings)

---

<a name="uo-singleprocedureexecution"></a>
## UO.SingleProcedureExecution

[Українська](UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [English](EN-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Русский](RU-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Français](FR-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Italiano](IT-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Español](ES-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [日本語](JA-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [한국어](KO-UO-Topic-gameplay-settings#uo-singleprocedureexecution)

<a name="uo-singleprocedureexecution-signatures"></a>
### C#-сигнатуры

```csharp
bool UO.SingleProcedureExecution();
void UO.SingleProcedureExecution(bool value);
```

<a name="uo-singleprocedureexecution-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — допуск одной процедуры.

<a name="uo-singleprocedureexecution-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `bool` | `true` включает указанную политику; `false` отключает её. |

Параметров нет. → getter.

<a name="uo-singleprocedureexecution-returns"></a>
### Возвращаемое значение

`bool` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `false`.

<a name="uo-singleprocedureexecution-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

Эти параметры API относятся к контексту выполнения скрипта. У трёх флажков интерфейса отдельные [правила запуска AutoLoad](RU-AutoLoad-and-Macros#autoload-launch-rules).

<a name="uo-singleprocedureexecution-behavior"></a>
### Реальное поведение

Менеджер проверяет допуск новых запросов процедур. true отклоняет допуск, пока другая процедура работает, приостановлена или останавливается; уже работающие выполнения не завершаются.

`ProcedureLaunchRequest.ExecutionState → RejectOverlappingProcedure / TryAddRunning`.

<a name="uo-singleprocedureexecution-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
bool current = UO.SingleProcedureExecution();
UO.Print("SingleProcedureExecution: " + current);
```

```csharp
UO.SingleProcedureExecution(true);
int Square(int value) => value * value;
UO.Print("Ordinary C# call: " + Square(7));
UO.Print("Launch policy: " + UO.SingleProcedureExecution());
```

<a name="uo-singleprocedureexecution-chat"></a>
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,SingleProcedureExecution
,SingleProcedureExecution true
```

<a name="uo-singleprocedureexecution-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings)

---

<a name="uo-singleprocedureperfile"></a>
## UO.SingleProcedurePerFile

[Українська](UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [English](EN-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Русский](RU-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Français](FR-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Italiano](IT-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Español](ES-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [日本語](JA-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [한국어](KO-UO-Topic-gameplay-settings#uo-singleprocedureperfile)

<a name="uo-singleprocedureperfile-signatures"></a>
### C#-сигнатуры

```csharp
bool UO.SingleProcedurePerFile();
void UO.SingleProcedurePerFile(bool value);
```

<a name="uo-singleprocedureperfile-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — последовательные процедуры одного файла.

<a name="uo-singleprocedureperfile-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `bool` | `true` включает указанную политику; `false` отключает её. |

Параметров нет. → getter.

<a name="uo-singleprocedureperfile-returns"></a>
### Возвращаемое значение

`bool` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `false`.

<a name="uo-singleprocedureperfile-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

Эти параметры API относятся к контексту выполнения скрипта. У трёх флажков интерфейса отдельные [правила запуска AutoLoad](RU-AutoLoad-and-Macros#autoload-launch-rules).

<a name="uo-singleprocedureperfile-behavior"></a>
### Реальное поведение

Управляемые процедуры одного файла используют отменяемую очередь допуска. Ожидание не блокирует игровой поток. Обычные прямые вызовы C#-методов сохраняют обычную семантику.

`ClassicUOInjectionApiBridge.AcquireProcedureAsync → CSharpProcedureGate`.

<a name="uo-singleprocedureperfile-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
bool current = UO.SingleProcedurePerFile();
UO.Print("SingleProcedurePerFile: " + current);
```

```csharp
UO.SingleProcedurePerFile(true);
bool serialWorkers = UO.SingleProcedurePerFile();
UO.Print("Managed file procedures are serial: " + serialWorkers);
```

<a name="uo-singleprocedureperfile-chat"></a>
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,SingleProcedurePerFile
,SingleProcedurePerFile true
```

<a name="uo-singleprocedureperfile-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings)
