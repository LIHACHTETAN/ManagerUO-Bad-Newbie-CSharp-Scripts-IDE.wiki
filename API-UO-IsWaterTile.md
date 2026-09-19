# UO.IsWaterTile

**ClassicUO / Basic IDE**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [World & Geometry](UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

## Синтаксис

```text
UO.IsWaterTile(x:Any, y:Any) -> Integer
```

Регистр имени не важен. `Any` — динамическое значение Basic; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `x` | Координата; для команд движения/тайлов — игровая карта, для mouse/window — пиксели экрана. |
| `y` | Координата; для команд движения/тайлов — игровая карта, для mouse/window — пиксели экрана. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — самостоятельный скрипт из мануала проекта. Параметры демонстрационного объекта/контейнера и условия действия необходимо сопоставить с вашей игровой ситуацией.

### Пример 1

```vb
SUB Main()
    VAR result = UO.IsWaterTile(0, 0)
END SUB
```

### Пример 2

```vb
SUB Main()
    VAR result = UO.IsWaterTile(UO.GetX(), UO.GetY())
    UO.Print(CStr(result))
END SUB
```

### Пример 3

```vb
SUB Main()
    VAR arg1 = UO.GetX() # x
    VAR arg2 = UO.GetY() # y
    VAR result = UO.IsWaterTile(arg1, arg2)
    # Пример порога; выберите подходящий смыслу команды.
    IF result > 0 THEN
        UO.Print(CStr(result))
    END IF
END SUB
```

### Пример 4

```vb
FUNCTION ReadResult()
    VAR arg1 = UO.GetX() # x
    VAR arg2 = UO.GetY() # y
    VAR result = UO.IsWaterTile(arg1, arg2)
    RETURN result
END FUNCTION

SUB Main()
    VAR answer = ReadResult()
    UO.Print(CStr(answer))
END SUB
```

<details>
<summary>Реализация и проверка контракта </summary>

- `InjectionScript.Runtime.InjectionApiUO.IsWaterTile`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
