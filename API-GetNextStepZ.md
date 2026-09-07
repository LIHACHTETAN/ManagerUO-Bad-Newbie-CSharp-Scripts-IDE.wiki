# GetNextStepZ

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Команды движения](Runtime-API-12-Movement-Commands)

Вычисляет ожидаемый уровень Z для следующего шага из ( CurrX , CurrY ) в направлении ( DestX , DestY ) в мире WorldNum , начиная с CurrZ .

## Синтаксис

```text
GetNextStepZ(CurrX:Any, CurrY:Any, DestX:Any, DestY:Any, WorldNum:Any, CurrZ:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

Связанное полное имя: [UO.GetNextStepZ](API-UO-GetNextStepZ). Состав перегрузок этого короткого имени указан выше; префикс нельзя автоматически удалять у любой команды.

## Параметры

| Имя | Назначение |
| --- | --- |
| `CurrX` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `CurrY` | World/client coordinate as Integer; Behavior identifies whether the coordinate is a world tile or client-space position. |
| `DestX` | World/client coordinate as Integer; Behavior identifies whether the coordinate is a world tile or client-space position. |
| `DestY` | World/client coordinate as Integer; Behavior identifies whether the coordinate is a world tile or client-space position. |
| `WorldNum` | Map/facet identifier. Tile/static APIs are limited to the currently loaded ClassicUO map unless stated otherwise. |
| `CurrZ` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = GetNextStepZ(1, 2, 3, 4, 5, 6)
UO.Print(CStr(result))
```

### 2. Явные аргументы и сохранение результата

```vb
VAR arg1 = 1 # CurrX
VAR arg2 = 2 # CurrY
VAR arg3 = 3 # DestX
VAR arg4 = 4 # DestY
VAR arg5 = 5 # WorldNum
VAR arg6 = 6 # CurrZ
VAR result = GetNextStepZ(arg1, arg2, arg3, arg4, arg5, arg6)
UO.Print(CStr(result))
```

### 3. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR arg1 = 1 # CurrX
    VAR arg2 = 2 # CurrY
    VAR arg3 = 3 # DestX
    VAR arg4 = 4 # DestY
    VAR arg5 = 5 # WorldNum
    VAR arg6 = 6 # CurrZ
    VAR result = GetNextStepZ(arg1, arg2, arg3, arg4, arg5, arg6)
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.NativeSubrutineDefinition.Call`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
{
                    int[] step = bridge.CheckWorldStep(Arg(0), Arg(1), Arg(5), Arg(2), Arg(3), Arg(4));
                    return new InjectionValue(step.Length > 1 ? step[1] : Arg(5));
                }
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
