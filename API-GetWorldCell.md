# GetWorldCell

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Мир и клиент](Runtime-API-32-World-and-Client)

Возвращает массив записей земли, статики и загруженных мировых предметов на клетке x,y. Без map используется текущая карта. Каждая запись описывает тип слоя, serial, graphic, координаты, цвет и свойства tiledata; это массив записей, а не строковый serial.

## Синтаксис

```text
GetWorldCell(x:Any, y:Any) -> Any
GetWorldCell(x:Any, y:Any, map:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

Связанное полное имя: [UO.GetWorldCell](API-UO-GetWorldCell). Состав перегрузок этого короткого имени указан выше; префикс нельзя автоматически удалять у любой команды.

## Параметры

| Имя | Назначение |
| --- | --- |
| `x` | Координата; для команд движения/тайлов — игровая карта, для mouse/window — пиксели экрана. |
| `y` | Координата; для команд движения/тайлов — игровая карта, для mouse/window — пиксели экрана. |
| `map` | Facet/map index. Standard values are 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur where supported by the shard/client data. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = GetWorldCell(UO.GetX(), UO.GetY())
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 3 аргументов

```vb
VAR arg1 = UO.GetX() # x
VAR arg2 = UO.GetY() # y
VAR arg3 = 3 # map
VAR result = GetWorldCell(arg1, arg2, arg3)
UO.Print(CStr(result))
```

### 3. Явные аргументы и сохранение результата

```vb
VAR arg1 = UO.GetX() # x
VAR arg2 = UO.GetY() # y
VAR result = GetWorldCell(arg1, arg2)
UO.Print(CStr(result))
```

### 4. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR arg1 = UO.GetX() # x
    VAR arg2 = UO.GetY() # y
    VAR result = GetWorldCell(arg1, arg2)
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.NativeSubrutineDefinition.Call`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
