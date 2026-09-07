# UO.IsWorldCellPassable

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Мир и клиент](Runtime-API-32-World-and-Client)

Evaluates passability against the currently loaded world/map data and uses the destination Z input in the passability result/fallback semantics.

## Синтаксис

```text
UO.IsWorldCellPassable(CurrX:Any, CurrY:Any, CurrZ:Any, DestX:Any, DestY:Any, DestZ:Any, WorldNum:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `CurrX` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `CurrY` | World/client coordinate as Integer; Behavior identifies whether the coordinate is a world tile or client-space position. |
| `CurrZ` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `DestX` | World/client coordinate as Integer; Behavior identifies whether the coordinate is a world tile or client-space position. |
| `DestY` | World/client coordinate as Integer; Behavior identifies whether the coordinate is a world tile or client-space position. |
| `DestZ` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `WorldNum` | Map/facet identifier. Tile/static APIs are limited to the currently loaded ClassicUO map unless stated otherwise. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Ограничения

Only the currently loaded map/facet is authoritative. DestZ participates in the result and is not a dummy parameter.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.IsWorldCellPassable(1, 2, 3, 4, 5, 6, 7)
UO.Print(CStr(result))
```

### 2. Явные аргументы и сохранение результата

```vb
VAR arg1 = 1 # CurrX
VAR arg2 = 2 # CurrY
VAR arg3 = 3 # CurrZ
VAR arg4 = 4 # DestX
VAR arg5 = 5 # DestY
VAR arg6 = 6 # DestZ
VAR arg7 = 7 # WorldNum
VAR result = UO.IsWorldCellPassable(arg1, arg2, arg3, arg4, arg5, arg6, arg7)
UO.Print(CStr(result))
```

### 3. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR arg1 = 1 # CurrX
    VAR arg2 = 2 # CurrY
    VAR arg3 = 3 # CurrZ
    VAR arg4 = 4 # DestX
    VAR arg5 = 5 # DestY
    VAR arg6 = 6 # DestZ
    VAR arg7 = 7 # WorldNum
    VAR result = UO.IsWorldCellPassable(arg1, arg2, arg3, arg4, arg5, arg6, arg7)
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
                    int destinationZFallback = Arg(5);
                    int[] step = bridge.CheckWorldStep(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(6));
                    int passable = step.Length > 0 ? step[0] : 0;
                    int destinationZ = step.Length > 1 ? step[1] : destinationZFallback;
                    return new InjectionValue(new[] { new InjectionValue(passable), new InjectionValue(destinationZ) });
                }
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
