# UO.FindType

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Поиск предметов](Runtime-API-27-Item-Search)

Runs the shared Search Core against the requested type/color/container and optional distance/notoriety/nearest filters. Ignore, FindDistance and FindVertical are respected when the overload does not replace them explicitly.

## Синтаксис

```text
UO.FindType(type:Any) -> String
UO.FindType(type:Any, color:Any) -> String
UO.FindType(type:Any, color:Any, container:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, range:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, recursive:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any, nameMask:Any) -> String
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `type` | Графика/цвет объекта: десятичное или 0x-число. Маску -1 используйте только в поисковых перегрузках, где она поддерживается. |
| `color` | Hue/color filter. -1 commonly means any hue where the overload supports wildcard filtering. |
| `container` | Container serial or a runtime container sentinel such as backpack/ground, according to the command contract. |
| `range` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `distance` | Distance/radius in tiles. Explicit distance overrides the shared FindDistance state for overloads that provide it. |
| `recursive` | Логический флаг: 0 — выключено, 1 — включено. Значение при пропуске зависит от перегрузки. |
| `notoriety` | Actual ClassicUO Mobile.Notoriety value or supported mask/string form; it is not inferred from hue/name/body. |
| `nearest` | Boolean ordering flag. TRUE selects/orders nearest matches first; FALSE preserves the runtime search order. |
| `maxZ` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `mobileOnly` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `itemOnly` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `includeIgnored` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `includeSelf` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `aliveOnly` | Логический флаг: 0 — выключено, 1 — включено. Значение при пропуске зависит от перегрузки. |
| `visibleOnly` | Логический флаг: 0 — выключено, 1 — включено. Значение при пропуске зависит от перегрузки. |
| `nameMask` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Ограничения

Overloads are positional. Explicit distance/notoriety/nearest parameters must be supplied in order. Ignore remains active unless an API explicitly exposes includeIgnored.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.FindType(0x0EED)
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 14 аргументов

```vb
VAR arg1 = 0x0EED # type
VAR arg2 = -1 # color
VAR arg3 = backpack # container
VAR arg4 = 5 # distance
VAR arg5 = -1 # notoriety
VAR arg6 = 1 # nearest
VAR arg7 = 7 # maxZ
VAR arg8 = 8 # mobileOnly
VAR arg9 = 9 # itemOnly
VAR arg10 = 10 # includeIgnored
VAR arg11 = 11 # includeSelf
VAR arg12 = 12 # aliveOnly
VAR arg13 = 13 # visibleOnly
VAR arg14 = 14 # nameMask
VAR result = UO.FindType(arg1, arg2, arg3, arg4, arg5, arg6, arg7, arg8, arg9, arg10, arg11, arg12, arg13, arg14)
UO.Print(CStr(result))
```

### 3. Перегрузка: 2 аргументов

```vb
VAR result = UO.FindType(0x0EED, -1)
UO.Print(CStr(result))
```

### 4. Перегрузка: 3 аргументов

```vb
VAR result = UO.FindType(0x0EED, -1, backpack)
UO.Print(CStr(result))
```

### 5. Перегрузка: 4 аргументов

```vb
VAR result = UO.FindType(0x0EED, -1, backpack, 4)
UO.Print(CStr(result))
```

### 6. Перегрузка: 5 аргументов

```vb
VAR result = UO.FindType(0x0EED, -1, backpack, 5, 1)
UO.Print(CStr(result))
```

### 7. Перегрузка: 6 аргументов

```vb
VAR result = UO.FindType(0x0EED, -1, backpack, 5, -1, 1)
UO.Print(CStr(result))
```

### 8. Перегрузка: 7 аргументов

```vb
VAR result = UO.FindType(0x0EED, -1, backpack, 5, -1, 1, 7)
UO.Print(CStr(result))
```

### 9. Перегрузка: 8 аргументов

```vb
VAR result = UO.FindType(0x0EED, -1, backpack, 5, -1, 1, 7, 8)
UO.Print(CStr(result))
```

### 10. Перегрузка: 9 аргументов

```vb
VAR result = UO.FindType(0x0EED, -1, backpack, 5, -1, 1, 7, 8, 9)
UO.Print(CStr(result))
```

### 11. Перегрузка: 10 аргументов

```vb
VAR result = UO.FindType(0x0EED, -1, backpack, 5, -1, 1, 7, 8, 9, 10)
UO.Print(CStr(result))
```

### 12. Перегрузка: 11 аргументов

```vb
VAR result = UO.FindType(0x0EED, -1, backpack, 5, -1, 1, 7, 8, 9, 10, 11)
UO.Print(CStr(result))
```

### 13. Перегрузка: 12 аргументов

```vb
VAR result = UO.FindType(0x0EED, -1, backpack, 5, -1, 1, 7, 8, 9, 10, 11, 12)
UO.Print(CStr(result))
```

### 14. Перегрузка: 13 аргументов

```vb
VAR result = UO.FindType(0x0EED, -1, backpack, 5, -1, 1, 7, 8, 9, 10, 11, 12, 13)
UO.Print(CStr(result))
```

### 15. Обработка пустого текста

```vb
VAR arg1 = 0x0EED # type
VAR result = UO.FindType(arg1)
IF len(result) > 0 THEN
    UO.Print(result)
ELSE
    UO.Print('Empty')
END IF
```

### 16. Поиск текста в результате

```vb
VAR arg1 = 0x0EED # type
VAR result = UO.FindType(arg1)
IF contains(LCase(result), 'example') THEN
    UO.Print('Match')
END IF
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO.<Register>b__37_10`
- `InjectionScript.Runtime.InjectionApiUO.<Register>b__37_11`
- `InjectionScript.Runtime.InjectionApiUO.<Register>b__37_17`
- `InjectionScript.Runtime.InjectionApiUO.FindType`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
