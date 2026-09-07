# UO.WaitingForMenu

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Гампы и меню](Runtime-API-04-Gumps-and-Menus)

Waits for a server menu and returns 1 only when the requested occurrence/name is satisfied. menuCount selects the ordinal distinct menu appearance; menuName is matched case-sensitively. blockMenu=TRUE sends the menu cancel/right-click response and closes the matched menu. skillOrSerial optionally uses a skill or object before the wait starts.

## Синтаксис

```text
UO.WaitingForMenu(delay:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any, blockMenu:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any, blockMenu:Any, menuName:Any) -> Integer
UO.WaitingForMenu(delayValue:Any, menuCountValue:Any, blockMenuValue:Any, menuNameValue:Any, skillOrSerial:Any) -> Integer
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `delay` | Время в миллисекундах, если в описании команды не указана другая единица. Проверяйте отдельно значение 0. |
| `menuCount` | Ordinal menu occurrence to accept. Values <= 1 select the first matching occurrence; larger values wait for that many distinct menu appearances. |
| `blockMenu` | Menu blocking flag: FALSE/0 lets the server menu remain visible; TRUE/1 sends the server cancel/right-click response and closes the matched menu locally. |
| `menuName` | Exact case-sensitive server menu caption. Empty string accepts any menu caption. |
| `delayValue` | Время в миллисекундах, если в описании команды не указана другая единица. Проверяйте отдельно значение 0. |
| `menuCountValue` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `blockMenuValue` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `menuNameValue` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `skillOrSerial` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Допустимые значения

`maxDelay` — Maximum wait in milliseconds. 0 performs an immediate check; negative values are normalized by the runtime to a non-negative wait.
- `menuCount` — Ordinal menu occurrence to accept. Values <= 1 select the first matching occurrence; larger values wait for that many distinct menu appearances.
- `blockMenu` — Menu blocking flag: FALSE/0 lets the server menu remain visible; TRUE/1 sends the server cancel/right-click response and closes the matched menu locally.
- `menuName` — Exact case-sensitive server menu caption. Empty string accepts any menu caption.
- `skillOrSerial` — Optional trigger before waiting: skill name String, object serial/reference, or 0/empty to perform no trigger.

## Пропущенные аргументы

Omitted trailing parameters use: menuCount=1 effective first occurrence, blockMenu=FALSE, menuName='' (any caption), skillOrSerial=0 (no trigger).

## Ограничения

A timeout or unmatched menu returns 0. Empty menuName accepts any caption. The menu identity is tracked so one unchanged open menu is not counted repeatedly. Blocking is a real server-menu cancel action, not only a local visual hide.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.WaitingForMenu(100)
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 5 аргументов

```vb
VAR arg1 = 100 # delayValue
VAR arg2 = 2 # menuCountValue
VAR arg3 = 3 # blockMenuValue
VAR arg4 = 4 # menuNameValue
VAR arg5 = 'Hiding' # skillOrSerial
VAR result = UO.WaitingForMenu(arg1, arg2, arg3, arg4, arg5)
UO.Print(CStr(result))
```

### 3. Перегрузка: 2 аргументов

```vb
VAR result = UO.WaitingForMenu(100, 2)
UO.Print(CStr(result))
```

### 4. Перегрузка: 3 аргументов

```vb
VAR result = UO.WaitingForMenu(100, 2, 3)
UO.Print(CStr(result))
```

### 5. Перегрузка: 4 аргументов

```vb
VAR result = UO.WaitingForMenu(100, 2, 3, 4)
UO.Print(CStr(result))
```

### 6. Условие по полученному числу

```vb
VAR arg1 = 100 # delay
VAR result = UO.WaitingForMenu(arg1)
# Пример порога; выберите подходящий смыслу команды.
IF result > 0 THEN
    UO.Print(CStr(result))
END IF
```

### 7. Результат через собственную функцию

```vb
FUNCTION ReadResult()
    VAR arg1 = 100 # delay
    VAR result = UO.WaitingForMenu(arg1)
    RETURN result
END FUNCTION
VAR answer = ReadResult()
UO.Print(CStr(answer))
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
