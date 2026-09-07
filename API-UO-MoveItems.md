# UO.MoveItems

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Команды движения](Runtime-API-12-Movement-Commands)

Перемещает все предметы с указанным типом и цветом из контейнера-источника в контейнер-получатель.

## Синтаксис

```text
UO.MoveItems(Container:Any, ItemsType:Any, ItemsColor:Any, MoveIntoID:Any, X:Any, Y:Any, Z:Any, DelayMS:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `Container` | Идентификатор объекта/контейнера или селектор, указанный в описании команды. 0 и -1 не являются универсальными заменителями serial. |
| `ItemsType` | Object/mobile/item serial. Use 0 only when the command explicitly documents 0 as a sentinel. |
| `ItemsColor` | Object/mobile/item serial. Use 0 only when the command explicitly documents 0 as a sentinel. |
| `MoveIntoID` | Container/object destination. Use backpack/ground/self/saved object name or a valid hexadecimal/decimal serial where that overload permits it. |
| `X` | World/tile X coordinate. |
| `Y` | World/tile Y coordinate. |
| `Z` | World/tile Z coordinate. |
| `DelayMS` | Delay/timeout in milliseconds; use a non-negative integer (for example 3000 = 3 seconds). |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.MoveItems(backpack, 2, 3, 4, UO.GetX(), UO.GetY(), UO.GetZ(), 100)
UO.Print(CStr(result))
```

### 2. Явные аргументы и сохранение результата

```vb
VAR arg1 = backpack # Container
VAR arg2 = 2 # ItemsType
VAR arg3 = 3 # ItemsColor
VAR arg4 = 4 # MoveIntoID
VAR arg5 = UO.GetX() # X
VAR arg6 = UO.GetY() # Y
VAR arg7 = UO.GetZ() # Z
VAR arg8 = 100 # DelayMS
VAR result = UO.MoveItems(arg1, arg2, arg3, arg4, arg5, arg6, arg7, arg8)
UO.Print(CStr(result))
```

### 3. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR arg1 = backpack # Container
    VAR arg2 = 2 # ItemsType
    VAR arg3 = 3 # ItemsColor
    VAR arg4 = 4 # MoveIntoID
    VAR arg5 = UO.GetX() # X
    VAR arg6 = UO.GetY() # Y
    VAR arg7 = UO.GetZ() # Z
    VAR arg8 = 100 # DelayMS
    VAR result = UO.MoveItems(arg1, arg2, arg3, arg4, arg5, arg6, arg7, arg8)
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
return new InjectionValue(bridge.MoveItems(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7)));
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
