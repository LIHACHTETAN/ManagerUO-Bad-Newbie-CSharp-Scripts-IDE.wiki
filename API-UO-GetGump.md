# UO.GetGump

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Гампы и меню](Runtime-API-04-Gumps-and-Menus)

Reads or updates the current client UI/Gump state through the registered Yoko/ClassicUO UI route.

## Синтаксис

```text
UO.GetGump(identifier:String) -> Any
UO.GetGump(gumpId:Integer, identifier:String) -> Any
UO.GetGump(identifier:String, key:Integer) -> Any
UO.GetGump(gumpId:Integer, identifier:String, key:Integer) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `identifier` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `key` | Named runtime value (Integer); use the exact registered/saved name expected by GetGump. |
| `gumpId` | Numeric identifier (Integer). Use the ID domain documented by this command; 0 is a sentinel only when Behavior/Notes explicitly says so. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.GetGump('example')
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 3 аргументов

```vb
VAR arg1 = 0 # gumpId
VAR arg2 = 'example' # identifier
VAR arg3 = 3 # key
VAR result = UO.GetGump(arg1, arg2, arg3)
UO.Print(CStr(result))
```

### 3. Перегрузка: 2 аргументов

```vb
VAR result = UO.GetGump('example', 2)
UO.Print(CStr(result))
```

### 4. Явные аргументы и сохранение результата

```vb
VAR arg1 = 'example' # identifier
VAR result = UO.GetGump(arg1)
UO.Print(CStr(result))
```

### 5. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR arg1 = 'example' # identifier
    VAR result = UO.GetGump(arg1)
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO.GetGump`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
