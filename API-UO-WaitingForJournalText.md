# UO.WaitingForJournalText

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Чтение журнала](Runtime-API-40-Journal-Reading)

Scans retained journal entries whose `JournalTimer(index)` timestamp is at or after `startTime`, newest first, and waits up to `maxDelay` for a match. Pipe-separated alternatives are checked in order. A successful match stores both the journal line index and the zero-based alternative ID used by `GetFoundedText*`/`FoundedParamId`.

## Синтаксис

```text
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer, skillNameOrObjectId:Any) -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `startTime` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `maxDelay` | `Integer`; maximum wait in milliseconds. Negative values are treated as `0`; `0` performs one immediate scan. |
| `text` | `String`; one search string or multiple alternatives separated with `\|`. |
| `equals` | optional `Integer` boolean: `0` = substring search (**default**), `1` = exact whole-line match. |
| `ignoreCase` | optional `Integer` boolean: `0` = case-sensitive (**default**), `1` = case-insensitive. |
| `skillNameOrObjectId` | optional skill name (`String`) or object serial/alias (`Integer`/object reference). When supplied, the runtime invokes that skill or uses that object **once before waiting**. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Ограничения

The first two optional booleans default to the historical Yoko values `equals=0` and `ignoreCase=0`. `startTime` is not ignored and must use the global `Now()` millisecond clock. A zero-delay call does not sleep; it only scans once.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
UO.WaitingForJournalText(1, 100, 'example')
```

### 2. Расширенная перегрузка: 6 аргументов

```vb
VAR arg1 = 1 # startTime
VAR arg2 = 100 # maxDelay
VAR arg3 = 'example' # text
VAR arg4 = 4 # equals
VAR arg5 = 5 # ignoreCase
VAR arg6 = 'Hiding' # skillNameOrObjectId
UO.WaitingForJournalText(arg1, arg2, arg3, arg4, arg5, arg6)
```

### 3. Перегрузка: 4 аргументов

```vb
UO.WaitingForJournalText(1, 100, 'example', 4)
```

### 4. Перегрузка: 5 аргументов

```vb
UO.WaitingForJournalText(1, 100, 'example', 4, 5)
```

### 5. Условный вызов из игрового скрипта

```vb
IF UO.Connected THEN
    VAR arg1 = 1 # startTime
    VAR arg2 = 100 # maxDelay
    VAR arg3 = 'example' # text
    UO.WaitingForJournalText(arg1, arg2, arg3)
END IF
```

### 6. Повторное использование через процедуру

```vb
SUB RunAction()
    VAR arg1 = 1 # startTime
    VAR arg2 = 100 # maxDelay
    VAR arg3 = 'example' # text
    UO.WaitingForJournalText(arg1, arg2, arg3)
END SUB
# Запуск процедуры выполняет действие:
RunAction()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
