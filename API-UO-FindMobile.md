# UO.FindMobile

**ClassicUO / Basic IDE**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Search](UO-Topic-search)

Searches loaded ClassicUO mobiles with progressively narrower state/range/vertical/direction/kind filters. The zero-argument form is equivalent to all filters set to 'all'. Returns the selected mobile serial or 0 when no mobile matches.

## Синтаксис

```text
UO.FindMobile() -> Integer
UO.FindMobile(stateFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any, directionOrKind:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any, directionFilter:Any, kindFilter:Any) -> Integer
```

Регистр имени не важен. `Any` — динамическое значение Basic; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `stateFilter` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `rangeFilter` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `verticalFilter` | Vertical filter: 'all', 'above', 'below', or a numeric Z/tolerance value accepted by the runtime parser. |
| `directionOrKind` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `directionFilter` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `kindFilter` | Mobile kind filter: 'all', 'human', 'npc', or 'mob'/'monster' according to the loaded ClassicUO mobile classification. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Допустимые значения

`stateFilter` — Mobile life-state filter: 'all', 'alive', or 'dead'.
- `rangeFilter` — Range filter: 'all', 'near', 'medium', 'far', or a non-negative numeric tile radius.
- `verticalFilter` — Vertical filter: 'all', 'above', 'below', or a numeric Z/tolerance value accepted by the runtime parser.
- `directionOrKind` — Direction filter: 'all', 'north', 'northeast', 'east', 'southeast', 'south', 'southwest', 'west', 'northwest', or numeric direction 0..7. In the 4-argument form the slot can alternatively hold a kind filter.
- `directionFilter` — Direction filter: 'all', 'north', 'northeast', 'east', 'southeast', 'south', 'southwest', 'west', 'northwest', or numeric direction 0..7. In the 4-argument form the slot can alternatively hold a kind filter.
- `kindFilter` — Mobile kind filter: 'all', 'human', 'npc', or 'mob'/'monster' according to the loaded ClassicUO mobile classification.

## Пропущенные аргументы

The zero-argument form uses state/range/vertical/direction/kind='all'. Shorter overloads leave omitted trailing filters at 'all'.

## Примеры

Каждый блок — самостоятельный скрипт из мануала проекта. Параметры демонстрационного объекта/контейнера и условия действия необходимо сопоставить с вашей игровой ситуацией.

### Пример 1

```vb
SUB Main()
    VAR anyMobile = UO.FindMobile()
END SUB
```

### Пример 2

```vb
SUB Main()
    VAR enemy = UO.FindMobile('alive', 18, 'all', 'east', 'human')
END SUB
```

### Пример 3

```vb
SUB Main()
    VAR result = UO.FindMobile()
    UO.Print(CStr(result))
END SUB
```

### Пример 4

```vb
SUB Main()
    VAR arg1 = 1 # stateFilter
    VAR arg2 = 2 # rangeFilter
    VAR arg3 = 3 # verticalFilter
    VAR arg4 = 4 # directionFilter
    VAR arg5 = 5 # kindFilter
    VAR result = UO.FindMobile(arg1, arg2, arg3, arg4, arg5)
    UO.Print(CStr(result))
END SUB
```

### Пример 5

```vb
SUB Main()
    VAR result = UO.FindMobile(1)
    UO.Print(CStr(result))
END SUB
```

### Пример 6

```vb
SUB Main()
    VAR result = UO.FindMobile(1, 2)
    UO.Print(CStr(result))
END SUB
```

### Пример 7

```vb
SUB Main()
    VAR result = UO.FindMobile(1, 2, 3)
    UO.Print(CStr(result))
END SUB
```

### Пример 8

```vb
SUB Main()
    VAR result = UO.FindMobile(1, 2, 3, 4)
    UO.Print(CStr(result))
END SUB
```

### Пример 9

```vb
SUB Main()
    VAR result = UO.FindMobile()
    # Пример порога; выберите подходящий смыслу команды.
    IF result > 0 THEN
        UO.Print(CStr(result))
    END IF
END SUB
```

### Пример 10

```vb
FUNCTION ReadResult()
    VAR result = UO.FindMobile()
    RETURN result
END FUNCTION

SUB Main()
    VAR answer = ReadResult()
    UO.Print(CStr(answer))
END SUB
```

<details>
<summary>Реализация и проверка контракта </summary>

- `InjectionScript.Runtime.InjectionApiUO.<Register>b__37_8`
- `InjectionScript.Runtime.InjectionApiUO.<Register>b__37_9`
- `InjectionScript.Runtime.InjectionApiUO.FindMobile`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
