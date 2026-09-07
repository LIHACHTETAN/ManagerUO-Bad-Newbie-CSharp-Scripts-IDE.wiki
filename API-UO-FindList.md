# UO.FindList

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Поиск предметов](Runtime-API-27-Item-Search)

Resolves the named list created in runtime state, then executes the same Search Core used by FindType/FindNotoriety. The list name is not treated as a numeric type string.

## Синтаксис

```text
UO.FindList(list:Any) -> String
UO.FindList(list:Any, container:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, includeIgnored:Any) -> String
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `list` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `container` | Container/object destination. Use backpack/ground/self/saved object name or a valid hexadecimal/decimal serial where that overload permits it. |
| `distance` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `notoriety` | Notoriety code: 0 unknown, 1 blue, 2 green, 3 attackable grey, 4 criminal grey, 5 orange enemy, 6 red murderer, 7 invulnerable yellow. |
| `nearest` | Boolean-like runtime value: TRUE/1 enables the option and FALSE/0 disables it unless the command documents another numeric mode. |
| `maxZ` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `includeIgnored` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Ограничения

The named list must exist in runtime state. Missing/empty lists produce the documented no-match result instead of inventing a type from the list name.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.FindList(1)
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 7 аргументов

```vb
VAR arg1 = 1 # list
VAR arg2 = backpack # container
VAR arg3 = 5 # distance
VAR arg4 = -1 # notoriety
VAR arg5 = 1 # nearest
VAR arg6 = 6 # maxZ
VAR arg7 = 7 # includeIgnored
VAR result = UO.FindList(arg1, arg2, arg3, arg4, arg5, arg6, arg7)
UO.Print(CStr(result))
```

### 3. Перегрузка: 2 аргументов

```vb
VAR result = UO.FindList(1, backpack)
UO.Print(CStr(result))
```

### 4. Перегрузка: 3 аргументов

```vb
VAR result = UO.FindList(1, backpack, 5)
UO.Print(CStr(result))
```

### 5. Перегрузка: 4 аргументов

```vb
VAR result = UO.FindList(1, backpack, 5, -1)
UO.Print(CStr(result))
```

### 6. Перегрузка: 5 аргументов

```vb
VAR result = UO.FindList(1, backpack, 5, -1, 1)
UO.Print(CStr(result))
```

### 7. Перегрузка: 6 аргументов

```vb
VAR result = UO.FindList(1, backpack, 5, -1, 1, 6)
UO.Print(CStr(result))
```

### 8. Обработка пустого текста

```vb
VAR arg1 = 1 # list
VAR result = UO.FindList(arg1)
IF len(result) > 0 THEN
    UO.Print(result)
ELSE
    UO.Print('Empty')
END IF
```

### 9. Поиск текста в результате

```vb
VAR arg1 = 1 # list
VAR result = UO.FindList(arg1)
IF contains(LCase(result), 'example') THEN
    UO.Print('Match')
END IF
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO.<Register>b__37_15`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
