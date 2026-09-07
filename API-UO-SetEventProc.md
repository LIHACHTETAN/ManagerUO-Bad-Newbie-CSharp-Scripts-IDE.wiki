# UO.SetEventProc

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Постоянное состояние](Runtime-API-24-Persistent-State)

Registers a repeating handler through the same live-state event engine as `UO.SetEvent`. `Procname=''` unregisters the event. Registration does not execute the handler immediately; the handler is evaluated on subsequent `UO.Wait` yields when the documented event transition occurs.

## Синтаксис

```text
UO.SetEventProc(Eventname:Any, Procname:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `Eventname` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `Procname` | Loaded Yoko SUB name to execute; an empty string unregisters the handler. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Допустимые значения

`Eventname` — Current v50 Yoko compatibility events: SeeNewPlayer, Death, ChangeHitPoints, ChangeMana, ChangeStamina; optional leading ev; other historical TPacketEvent names are rejected.
- `Procname` — Loaded zero-argument Yoko SUB name; empty string unregisters the handler.

## Пропущенные аргументы

Both parameters are required. Procname='' unregisters the handler; a non-empty Procname registers a repeating handler for a supported current Yoko event.

## Ограничения

This v50 Yoko compatibility route does **not** claim the complete historical Stealth `TPacketEvent` callback surface. The current supported event names are `SeeNewPlayer`, `Death`, `ChangeHitPoints`, `ChangeMana`, and `ChangeStamina` (case-insensitive; optional leading `ev` is accepted). Unsupported names are rejected with a system message instead of being silently registered. The handler must be a loaded zero-argument Yoko SUB.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.SetEventProc(1, 2)
UO.Print(CStr(result))
```

### 2. Явные аргументы и сохранение результата

```vb
VAR arg1 = 1 # Eventname
VAR arg2 = 2 # Procname
VAR result = UO.SetEventProc(arg1, arg2)
UO.Print(CStr(result))
```

### 3. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR arg1 = 1 # Eventname
    VAR arg2 = 2 # Procname
    VAR result = UO.SetEventProc(arg1, arg2)
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
{
                    if (string.IsNullOrWhiteSpace(Text(1)))
                        SetEvent(arguments[0], InjectionValue.False);
                    else
                        SetEvent(arguments[0], InjectionValue.True, InjectionValue.True, arguments[1]);
                    return InjectionValue.Unit;
                }
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
