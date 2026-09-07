# UO.WaitMenu

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Гампы и меню](Runtime-API-04-Gumps-and-Menus)

Reads or updates the current client UI/Gump state through the registered Yoko/ClassicUO UI route.

## Синтаксис

```text
UO.WaitMenu(MenuCaption:Any, ElementCaption:Any) -> Any
UO.WaitMenu(prompt:String, choice:String) -> Unit
UO.WaitMenu(prompt1:String, choice1:String, prompt2:String, choice2:String) -> Unit
UO.WaitMenu(prompt1:String, choice1:String, prompt2:String, choice2:String, prompt3:String, choice3:String) -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `prompt` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `choice` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `MenuCaption` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `ElementCaption` | Named runtime value (runtime value); use the exact registered/saved name expected by WaitMenu. |
| `prompt1` | Text/String value (String); pass literal text as a quoted BASIC string. |
| `choice1` | Text/String value (String); pass literal text as a quoted BASIC string. |
| `prompt2` | Text/String value (String); pass literal text as a quoted BASIC string. |
| `choice2` | Text/String value (String); pass literal text as a quoted BASIC string. |
| `prompt3` | Text/String value (String); pass literal text as a quoted BASIC string. |
| `choice3` | Text/String value (String); pass literal text as a quoted BASIC string. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Допустимые значения

`MenuCaption` — Quoted BASIC string. Fixed keywords/enums, when present, are listed in Behavior/Notes.
- `ElementCaption` — Quoted BASIC string. Fixed keywords/enums, when present, are listed in Behavior/Notes.
- `prompt1` — Quoted BASIC string. Fixed keywords/enums, when present, are listed in Behavior/Notes.
- `choice1` — Quoted BASIC string. Fixed keywords/enums, when present, are listed in Behavior/Notes.
- `prompt2` — Quoted BASIC string. Fixed keywords/enums, when present, are listed in Behavior/Notes.
- `choice2` — Quoted BASIC string. Fixed keywords/enums, when present, are listed in Behavior/Notes.
- `prompt3` — Quoted BASIC string. Fixed keywords/enums, when present, are listed in Behavior/Notes.
- `choice3` — Quoted BASIC string. Fixed keywords/enums, when present, are listed in Behavior/Notes.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
UO.WaitMenu('example', 'example')
```

### 2. Расширенная перегрузка: 6 аргументов

```vb
VAR arg1 = 'example' # prompt1
VAR arg2 = 'example' # choice1
VAR arg3 = 'example' # prompt2
VAR arg4 = 'example' # choice2
VAR arg5 = 'example' # prompt3
VAR arg6 = 'example' # choice3
UO.WaitMenu(arg1, arg2, arg3, arg4, arg5, arg6)
```

### 3. Перегрузка: 4 аргументов

```vb
UO.WaitMenu('example', 'example', 'example', 'example')
```

### 4. Условный вызов из игрового скрипта

```vb
IF UO.Connected THEN
    VAR arg1 = 'example' # prompt
    VAR arg2 = 'example' # choice
    UO.WaitMenu(arg1, arg2)
END IF
```

### 5. Повторное использование через процедуру

```vb
SUB RunAction()
    VAR arg1 = 'example' # prompt
    VAR arg2 = 'example' # choice
    UO.WaitMenu(arg1, arg2)
END SUB
# Запуск процедуры выполняет действие:
RunAction()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`
- `InjectionScript.Runtime.InjectionApiUO.WaitMenu`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray()); return InjectionValue.Unit;
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
