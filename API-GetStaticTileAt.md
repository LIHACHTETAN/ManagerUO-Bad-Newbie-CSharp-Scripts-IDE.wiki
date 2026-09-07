# GetStaticTileAt

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Тайлы и статика](Runtime-API-34-Tiles-and-Statics)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

## Синтаксис

```text
GetStaticTileAt(x:Any, y:Any, index:Any) -> Any
GetStaticTileAt(x:Any, y:Any, map:Any, index:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

Связанное полное имя: [UO.GetStaticTileAt](API-UO-GetStaticTileAt). Состав перегрузок этого короткого имени указан выше; префикс нельзя автоматически удалять у любой команды.

## Параметры

| Имя | Назначение |
| --- | --- |
| `x` | Координата; для команд движения/тайлов — игровая карта, для mouse/window — пиксели экрана. |
| `y` | Координата; для команд движения/тайлов — игровая карта, для mouse/window — пиксели экрана. |
| `index` | Integer control/count/index value (Integer); exact zero/sentinel meaning is documented by this command. |
| `map` | Facet/map index. Standard values are 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur where supported by the shard/client data. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = GetStaticTileAt(UO.GetX(), UO.GetY(), 0)
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 4 аргументов

```vb
VAR arg1 = UO.GetX() # x
VAR arg2 = UO.GetY() # y
VAR arg3 = 3 # map
VAR arg4 = 0 # index
VAR result = GetStaticTileAt(arg1, arg2, arg3, arg4)
UO.Print(CStr(result))
```

### 3. Явные аргументы и сохранение результата

```vb
VAR arg1 = UO.GetX() # x
VAR arg2 = UO.GetY() # y
VAR arg3 = 0 # index
VAR result = GetStaticTileAt(arg1, arg2, arg3)
UO.Print(CStr(result))
```

### 4. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR arg1 = UO.GetX() # x
    VAR arg2 = UO.GetY() # y
    VAR arg3 = 0 # index
    VAR result = GetStaticTileAt(arg1, arg2, arg3)
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.NativeSubrutineDefinition.Call`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
