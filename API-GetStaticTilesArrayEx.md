# GetStaticTilesArrayEx

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Yoko BASIC](Runtime-API-42-Yoko-BASIC)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

## Синтаксис

```text
GetStaticTilesArrayEx(Xmin:Any, Ymin:Any, Xmax:Any, Ymax:Any, WorldNum:Any, TileTypes:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

Связанное полное имя: [UO.GetStaticTilesArrayEx](API-UO-GetStaticTilesArrayEx). Состав перегрузок этого короткого имени указан выше; префикс нельзя автоматически удалять у любой команды.

## Параметры

| Имя | Назначение |
| --- | --- |
| `Xmin` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `Ymin` | World/client coordinate as Integer; Behavior identifies whether the coordinate is a world tile or client-space position. |
| `Xmax` | World/client coordinate as Integer; Behavior identifies whether the coordinate is a world tile or client-space position. |
| `Ymax` | World/client coordinate as Integer; Behavior identifies whether the coordinate is a world tile or client-space position. |
| `WorldNum` | Map/facet identifier. Tile/static APIs are limited to the currently loaded ClassicUO map unless stated otherwise. |
| `TileTypes` | Item/mobile/tile type (graphic/body ID). -1/0xFFFF may mean wildcard only for commands that document it. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = GetStaticTilesArrayEx(1, 2, 3, 4, 5, 6)
UO.Print(CStr(result))
```

### 2. Явные аргументы и сохранение результата

```vb
VAR arg1 = 1 # Xmin
VAR arg2 = 2 # Ymin
VAR arg3 = 3 # Xmax
VAR arg4 = 4 # Ymax
VAR arg5 = 5 # WorldNum
VAR arg6 = 6 # TileTypes
VAR result = GetStaticTilesArrayEx(arg1, arg2, arg3, arg4, arg5, arg6)
UO.Print(CStr(result))
```

### 3. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR arg1 = 1 # Xmin
    VAR arg2 = 2 # Ymin
    VAR arg3 = 3 # Xmax
    VAR arg4 = 4 # Ymax
    VAR arg5 = 5 # WorldNum
    VAR arg6 = 6 # TileTypes
    VAR result = GetStaticTilesArrayEx(arg1, arg2, arg3, arg4, arg5, arg6)
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.NativeSubrutineDefinition.Call`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true);
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
