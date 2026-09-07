# UO.moveBetweenTwoCorners

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Команды движения](Runtime-API-12-Movement-Commands)

The getter returns the current flag; the setter stores TRUE/FALSE. The Pathfinder applies it separately from moveThroughCorner when both orthogonal side cells of a diagonal are blocked.

## Синтаксис

```text
UO.moveBetweenTwoCorners() -> Any
UO.moveBetweenTwoCorners(value:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `value` | Значение для данной позиции; назначение и поддерживаемые варианты показаны в описании и примерах. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Допустимые значения

`value` — FALSE/0 or TRUE/1.

## Пропущенные аргументы

Getter arity 0 returns current state; setter arity 1 changes it. Default is FALSE/0.

## Ограничения

This is intentionally more permissive than moveThroughCorner and can be rejected by shard-specific movement rules. A server DenyWalk invalidates the planned route and triggers replanning.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.moveBetweenTwoCorners()
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 1 аргументов

```vb
VAR arg1 = 1 # value
VAR result = UO.moveBetweenTwoCorners(arg1)
UO.Print(CStr(result))
```

### 3. Явные аргументы и сохранение результата

```vb
VAR result = UO.moveBetweenTwoCorners()
UO.Print(CStr(result))
```

### 4. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR result = UO.moveBetweenTwoCorners()
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
if (arguments.Length > 0) state.MoveBetweenTwoCorners = Arg(0) != 0 ? 1 : 0;
                    return new InjectionValue(state.MoveBetweenTwoCorners);
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
