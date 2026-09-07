# UO.FindMobile

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Поиск персонажей](Runtime-API-26-Mobile-Search)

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

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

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

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.FindMobile()
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 5 аргументов

```vb
VAR arg1 = 1 # stateFilter
VAR arg2 = 2 # rangeFilter
VAR arg3 = 3 # verticalFilter
VAR arg4 = 4 # directionFilter
VAR arg5 = 5 # kindFilter
VAR result = UO.FindMobile(arg1, arg2, arg3, arg4, arg5)
UO.Print(CStr(result))
```

### 3. Перегрузка: 1 аргументов

```vb
VAR result = UO.FindMobile(1)
UO.Print(CStr(result))
```

### 4. Перегрузка: 2 аргументов

```vb
VAR result = UO.FindMobile(1, 2)
UO.Print(CStr(result))
```

### 5. Перегрузка: 3 аргументов

```vb
VAR result = UO.FindMobile(1, 2, 3)
UO.Print(CStr(result))
```

### 6. Перегрузка: 4 аргументов

```vb
VAR result = UO.FindMobile(1, 2, 3, 4)
UO.Print(CStr(result))
```

### 7. Условие по полученному числу

```vb
VAR result = UO.FindMobile()
# Пример порога; выберите подходящий смыслу команды.
IF result > 0 THEN
    UO.Print(CStr(result))
END IF
```

### 8. Результат через собственную функцию

```vb
FUNCTION ReadResult()
    VAR result = UO.FindMobile()
    RETURN result
END FUNCTION
VAR answer = ReadResult()
UO.Print(CStr(answer))
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO.<Register>b__37_8`
- `InjectionScript.Runtime.InjectionApiUO.<Register>b__37_9`
- `InjectionScript.Runtime.InjectionApiUO.FindMobile`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
