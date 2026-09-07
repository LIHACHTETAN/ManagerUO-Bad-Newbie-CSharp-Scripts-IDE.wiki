# UO.InJournalBetweenTimes

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Чтение журнала](Runtime-API-40-Journal-Reading)

Converts the absolute `Now()` timestamps to the current journal time window and searches only entries in that interval. The order of `startTime` and `endTime` is normalized by the bridge. On success the matched line and matched pipe-alternative index are stored for `GetFoundedText*`, `FoundedParamId` and `Line*`.

## Синтаксис

```text
UO.InJournalBetweenTimes(pattern:String, startTime:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any) -> Any
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any) -> Any
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer, limit:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any, maxLinesOrIgnoreCase:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `pattern` | Значение для данной позиции; назначение и поддерживаемые варианты показаны в описании и примерах. |
| `startTime` | `Integer`; inclusive Yoko `Now()` timestamp in **milliseconds**. |
| `text` | Значение для данной позиции; назначение и поддерживаемые варианты показаны в описании и примерах. |
| `endTime` | optional `Integer`; inclusive `Now()` timestamp in milliseconds. If omitted, the current `Now()` value is used. |
| `limit` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `maxLinesOrIgnoreCase` | optional `Integer`. `-1` selects unlimited case-insensitive search. A value `>= 0` limits examined lines and uses case-sensitive matching. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Ограничения

The time arguments are **timestamps**, not "milliseconds ago". Use global `Now()` (without `UO.`) to create them. `0` means no match on return; it is not a valid returned line identifier.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.InJournalBetweenTimes('example', 2)
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 4 аргументов

```vb
VAR arg1 = 'example' # pattern
VAR arg2 = 2 # startTime
VAR arg3 = 3 # endTime
VAR arg4 = 4 # limit
VAR result = UO.InJournalBetweenTimes(arg1, arg2, arg3, arg4)
UO.Print(CStr(result))
```

### 3. Перегрузка: 3 аргументов

```vb
VAR result = UO.InJournalBetweenTimes('example', 2, 3)
UO.Print(CStr(result))
```

### 4. Условие по полученному числу

```vb
VAR arg1 = 'example' # pattern
VAR arg2 = 2 # startTime
VAR result = UO.InJournalBetweenTimes(arg1, arg2)
# Пример порога; выберите подходящий смыслу команды.
IF result > 0 THEN
    UO.Print(CStr(result))
END IF
```

### 5. Результат через собственную функцию

```vb
FUNCTION ReadResult()
    VAR arg1 = 'example' # pattern
    VAR arg2 = 2 # startTime
    VAR result = UO.InJournalBetweenTimes(arg1, arg2)
    RETURN result
END FUNCTION
VAR answer = ReadResult()
UO.Print(CStr(answer))
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`
- `InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
if (arguments.Length > 3)
                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));
                    if (arguments.Length > 2)
                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));
                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
