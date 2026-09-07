# UO.SetEvent

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Постоянное состояние](Runtime-API-24-Persistent-State)

Registers or removes a legacy Yoko event handler. Registration captures the current state and does **not** execute the handler immediately. Supported live events are `SeeNewPlayer`, `Death`, `ChangeHitPoints`, `ChangeMana`, and `ChangeStamina`; they are evaluated while the script yields through `UO.Wait`. `repeat=FALSE/0` is one-shot and is automatically disabled after the first matching transition; `repeat=TRUE/1` remains armed. For historical compatibility, a non-numeric third argument such as `'exec OnChange'` is treated as the handler name and enables repeating mode.

## Синтаксис

```text
UO.SetEvent(name:Any, stateValue:Any) -> Unit
UO.SetEvent(name:Any, stateValue:Any, repeatOrHandler:Any) -> Unit
UO.SetEvent(nameValue:Any, stateValue:Any, repeatValue:Any, subNameValue:Any) -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `name` | Значение для данной позиции; назначение и поддерживаемые варианты показаны в описании и примерах. |
| `stateValue` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `repeatOrHandler` | Third-argument compatibility union: repeat flag or handler SUB string. |
| `nameValue` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `repeatValue` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `subNameValue` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Допустимые значения

`eventName` — Legacy Yoko event name: SeeNewPlayer, Death, ChangeHitPoints, ChangeMana, or ChangeStamina (case-insensitive; optional leading ev is normalized).
- `enabled` — TRUE/FALSE or 1/0.
- `repeatOrHandler` — TRUE/FALSE or 1/0 repeat flag; alternatively a SUB name or historical `exec <SUB>` / `_exec <SUB>` handler string.
- `repeat` — FALSE/0 = one-shot; TRUE/1 = remain armed after each matching event.
- `handler` — Loaded Yoko SUB name, or historical `exec <SUB>` / `_exec <SUB>` form.

## Пропущенные аргументы

Two arguments register/enable state tracking with repeat enabled but no handler. In the 3-argument form a non-numeric third value is the handler with repeat enabled; numeric/Boolean third value is the repeat flag. The 4-argument form explicitly supplies repeat and handler. enabled=FALSE unregisters the event.

## Ограничения

`enabled=FALSE/0` unregisters the event. Handler strings may be a SUB name or the historical `exec <SUB>` / `_exec <SUB>` form. The handler runs only if that SUB exists. `SeeNewPlayer` fires when a newly loaded non-self mobile appears relative to the registration/previous poll snapshot. Change events fire only on value transitions; `Death` fires on the alive-to-dead transition. Event dispatch is guarded against recursive re-entry while a handler is executing.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
UO.SetEvent('example', 2)
```

### 2. Расширенная перегрузка: 4 аргументов

```vb
VAR arg1 = 1 # nameValue
VAR arg2 = 2 # stateValue
VAR arg3 = 3 # repeatValue
VAR arg4 = 4 # subNameValue
UO.SetEvent(arg1, arg2, arg3, arg4)
```

### 3. Перегрузка: 3 аргументов

```vb
UO.SetEvent('example', 2, 3)
```

### 4. Условный вызов из игрового скрипта

```vb
IF UO.Connected THEN
    VAR arg1 = 'example' # name
    VAR arg2 = 2 # stateValue
    UO.SetEvent(arg1, arg2)
END IF
```

### 5. Повторное использование через процедуру

```vb
SUB RunAction()
    VAR arg1 = 'example' # name
    VAR arg2 = 2 # stateValue
    UO.SetEvent(arg1, arg2)
END SUB
# Запуск процедуры выполняет действие:
RunAction()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO.SetEvent`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
