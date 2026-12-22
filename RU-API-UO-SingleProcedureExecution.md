<a name="uo-singleprocedureexecution"></a>
# UO.SingleProcedureExecution

[Код точки входа](RU-Runtime-Entry-Points#entry-uo-singleprocedureexecution)

[Українська](UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [English](EN-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Русский](RU-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Français](FR-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Italiano](IT-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Español](ES-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [日本語](JA-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [한국어](KO-UO-Topic-gameplay-settings#uo-singleprocedureexecution)

<a name="uo-singleprocedureexecution-signatures"></a>
## C#-сигнатуры

```csharp
bool UO.SingleProcedureExecution();
void UO.SingleProcedureExecution(bool value);
```

<a name="uo-singleprocedureexecution-purpose"></a>
## Назначение

Без параметров читает; один параметр изменяет — допуск одной процедуры.

<a name="uo-singleprocedureexecution-parameters"></a>
## Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `bool` | `true` включает указанную политику; `false` отключает её. |

Параметров нет. → getter.

<a name="uo-singleprocedureexecution-returns"></a>
## Возвращаемое значение

`bool` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `false`.

<a name="uo-singleprocedureexecution-ownership"></a>
## Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

Эти параметры API относятся к контексту выполнения скрипта. У трёх флажков интерфейса отдельные [правила запуска AutoLoad](RU-AutoLoad-and-Macros#autoload-launch-rules).

<a name="uo-singleprocedureexecution-behavior"></a>
## Реальное поведение

Менеджер проверяет допуск новых запросов процедур. true отклоняет допуск, пока другая процедура работает, приостановлена или останавливается; уже работающие выполнения не завершаются.

`ProcedureLaunchRequest.ExecutionState → RejectOverlappingProcedure / TryAddRunning`.

<a name="uo-singleprocedureexecution-examples"></a>
## Самостоятельные примеры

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
## Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,SingleProcedureExecution
,SingleProcedureExecution true
```

<a name="uo-singleprocedureexecution-related"></a>
## Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings)
