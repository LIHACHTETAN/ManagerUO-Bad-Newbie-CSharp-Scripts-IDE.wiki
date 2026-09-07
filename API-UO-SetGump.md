# UO.SetGump

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Гампы и меню](Runtime-API-04-Gumps-and-Menus)

Reads or updates the current client UI/Gump state through the registered Yoko/ClassicUO UI route.

## Синтаксис

```text
UO.SetGump(identifier:Any, key:Any, stateValue:Any) -> Unit
UO.SetGump(gumpId:Any, identifier:Any, key:Any, stateValue:Any) -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `identifier` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `key` | Named runtime value (String); use the exact registered/saved name expected by SetGump. |
| `stateValue` | Boolean-like value: TRUE/1 enables the option and FALSE/0 disables it unless Behavior documents another numeric mode. |
| `gumpId` | Numeric identifier (Variant). Use the ID domain documented by this command; 0 is a sentinel only when Behavior/Notes explicitly says so. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
UO.SetGump(1, 2, 3)
```

### 2. Расширенная перегрузка: 4 аргументов

```vb
VAR arg1 = 0 # gumpId
VAR arg2 = 2 # identifier
VAR arg3 = 3 # key
VAR arg4 = 4 # stateValue
UO.SetGump(arg1, arg2, arg3, arg4)
```

### 3. Условный вызов из игрового скрипта

```vb
IF UO.Connected THEN
    VAR arg1 = 1 # identifier
    VAR arg2 = 2 # key
    VAR arg3 = 3 # stateValue
    UO.SetGump(arg1, arg2, arg3)
END IF
```

### 4. Повторное использование через процедуру

```vb
SUB RunAction()
    VAR arg1 = 1 # identifier
    VAR arg2 = 2 # key
    VAR arg3 = 3 # stateValue
    UO.SetGump(arg1, arg2, arg3)
END SUB
# Запуск процедуры выполняет действие:
RunAction()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO.SetGump`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
