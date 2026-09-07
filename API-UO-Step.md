# UO.Step

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Команды движения](Runtime-API-12-Movement-Commands)

Queues the movement request and waits for the ACK/DENY associated with that exact sequence, returning the runtime movement result code.

## Синтаксис

```text
UO.Step(Direction:Any, Running:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `Direction` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `Running` | Boolean movement flag. TRUE requests running steps where the client/server allow it. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Допустимые значения

`Direction` — 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW; string aliases only where Behavior lists them.
- `Running` — TRUE/FALSE or 1/0.

## Ограничения

Server ACK/DENY and client walker state determine the final result code; another worker's ACK cannot satisfy the exact-sequence wait.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.Step(1, 1)
UO.Print(CStr(result))
```

### 2. Явные аргументы и сохранение результата

```vb
VAR arg1 = 1 # Direction
VAR arg2 = 1 # Running
VAR result = UO.Step(arg1, arg2)
UO.Print(CStr(result))
```

### 3. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR arg1 = 1 # Direction
    VAR arg2 = 1 # Running
    VAR result = UO.Step(arg1, arg2)
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)
                        return new InjectionValue(0);
                    if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)
                        return new InjectionValue(0);
                    if (state.MoveOpenDoor != 0)
                        bridge.OpenDoor();
                    return new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0));
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
