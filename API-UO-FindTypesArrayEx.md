# UO.FindTypesArrayEx

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Yoko BASIC](Runtime-API-42-Yoko-BASIC)

Ищет объекты, соответствующие любой комбинации из массивов типов ObjTypes , цветов Colors и контейнеров Containers .

## Синтаксис

```text
UO.FindTypesArrayEx(ObjTypes:Any, Colors:Any, Containers:Any, InSub:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `ObjTypes` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `Colors` | Hue/color filter. -1 commonly means any hue where the overload supports wildcard filtering. |
| `Containers` | Container serial or a runtime container sentinel such as backpack/ground, according to the command contract. |
| `InSub` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Допустимые значения

`ObjTypes` — Runtime Array/list value with element type/shape described by Behavior.
- `Colors` — Runtime Array/list value with element type/shape described by Behavior.
- `Containers` — Runtime Array/list value with element type/shape described by Behavior.
- `InSub` — TRUE/FALSE or 1/0.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
DIM sampleArray(2)
sampleArray[0] = 1
sampleArray[1] = 2
VAR result = UO.FindTypesArrayEx(1, sampleArray, 3, 4)
UO.Print(CStr(result))
```

### 2. Явные аргументы и сохранение результата

```vb
DIM sampleArray(2)
sampleArray[0] = 1
sampleArray[1] = 2
VAR arg1 = 1 # ObjTypes
VAR arg2 = sampleArray # Colors
VAR arg3 = 3 # Containers
VAR arg4 = 4 # InSub
VAR result = UO.FindTypesArrayEx(arg1, arg2, arg3, arg4)
UO.Print(CStr(result))
```

### 3. Получение результата внутри процедуры

```vb
SUB ReadResult()
    DIM sampleArray(2)
    sampleArray[0] = 1
    sampleArray[1] = 2
    VAR arg1 = 1 # ObjTypes
    VAR arg2 = sampleArray # Colors
    VAR arg3 = 3 # Containers
    VAR arg4 = 4 # InSub
    VAR result = UO.FindTypesArrayEx(arg1, arg2, arg3, arg4)
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
return new InjectionValue(bridge.FindTypes(ArrayArg(0), ArrayArg(1), ArrayArg(2).Select(value => value == -1 ? 1 : value).ToArray(), Arg(3) != 0));
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
