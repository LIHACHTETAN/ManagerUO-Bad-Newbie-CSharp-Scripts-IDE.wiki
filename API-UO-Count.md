# UO.Count

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Предметы](Runtime-API-29-Items)

Ищет предметы с типом ObjType в рюкзаке персонажа (только верхний уровень, без подконтейнеров) и возвращает общее количество с учётом стеков ( FindFullQuantity ).

## Синтаксис

```text
UO.Count(type:Any) -> Integer
UO.Count(type:Any, color:Any) -> Integer
UO.Count(type:Any, color:Any, container:Any) -> Integer
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `type` | Graphic/body/tile ID. Use a decimal or 0x-prefixed hexadecimal value; wildcard -1/0xFFFF is valid only for overloads whose behavior documents wildcard matching. |
| `color` | Hue/color value. Use decimal or 0x-prefixed hexadecimal; -1 means any/default hue only where the command explicitly supports it. |
| `container` | Container/object destination. Use backpack/ground/self/saved object name or a valid hexadecimal/decimal serial where that overload permits it. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.Count(0x0EED)
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 3 аргументов

```vb
VAR arg1 = 0x0EED # type
VAR arg2 = -1 # color
VAR arg3 = backpack # container
VAR result = UO.Count(arg1, arg2, arg3)
UO.Print(CStr(result))
```

### 3. Перегрузка: 2 аргументов

```vb
VAR result = UO.Count(0x0EED, -1)
UO.Print(CStr(result))
```

### 4. Условие по полученному числу

```vb
VAR arg1 = 0x0EED # type
VAR result = UO.Count(arg1)
# Пример порога; выберите подходящий смыслу команды.
IF result > 0 THEN
    UO.Print(CStr(result))
END IF
```

### 5. Результат через собственную функцию

```vb
FUNCTION ReadResult()
    VAR arg1 = 0x0EED # type
    VAR result = UO.Count(arg1)
    RETURN result
END FUNCTION
VAR answer = ReadResult()
UO.Print(CStr(answer))
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO.Count`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
