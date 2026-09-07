# UO.InJournal

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Чтение журнала](Runtime-API-40-Journal-Reading)

Searches the current Injection journal from newest toward older retained lines, respecting the journal cursor set by the runtime. By default substring matching is **case-sensitive**. On success the runtime stores the matched journal line and the zero-based matched alternative ID for `GetFoundedText*`, `FoundedParamId` and `Line*` accessors.

## Синтаксис

```text
UO.InJournal(Str:Any) -> Any
UO.InJournal(pattern:String) -> Integer
UO.InJournal(pattern:String, maxLinesOrIgnoreCase:Integer) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any, caseSensitive:Any) -> Integer
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `pattern` | Значение для данной позиции; назначение и поддерживаемые варианты показаны в описании и примерах. |
| `Str` | Значение для данной позиции; назначение и поддерживаемые варианты показаны в описании и примерах. |
| `maxLinesOrIgnoreCase` | optional `Integer`. `-1` means unlimited **case-insensitive** search. A value `>= 0` limits the number of examined lines and keeps matching case-sensitive. |
| `serial` | Идентификатор объекта/контейнера или селектор, указанный в описании команды. 0 и -1 не являются универсальными заменителями serial. |
| `color` | Графика/цвет объекта: десятичное или 0x-число. Маску -1 используйте только в поисковых перегрузках, где она поддерживается. |
| `startTime` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `endTime` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `newestOnly` | Логический флаг: 0 — выключено, 1 — включено. Значение при пропуске зависит от перегрузки. |
| `caseSensitive` | Логический флаг: 0 — выключено, 1 — включено. Значение при пропуске зависит от перегрузки. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Ограничения

Do not subtract one unless passing the result to legacy indexed journal getters: `InJournal` returns line number + 1, while `Journal(index)` uses a zero-based index. `-1` in the optional second parameter is the historical switch for ignore-case mode, not a line-count limit.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.InJournal('example')
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 7 аргументов

```vb
VAR arg1 = 'example' # pattern
VAR arg2 = self # serial
VAR arg3 = -1 # color
VAR arg4 = 4 # startTime
VAR arg5 = 5 # endTime
VAR arg6 = 6 # newestOnly
VAR arg7 = 7 # caseSensitive
VAR result = UO.InJournal(arg1, arg2, arg3, arg4, arg5, arg6, arg7)
UO.Print(CStr(result))
```

### 3. Перегрузка: 2 аргументов

```vb
VAR result = UO.InJournal('example', 2)
UO.Print(CStr(result))
```

### 4. Перегрузка: 3 аргументов

```vb
VAR result = UO.InJournal('example', self, -1)
UO.Print(CStr(result))
```

### 5. Перегрузка: 4 аргументов

```vb
VAR result = UO.InJournal('example', self, -1, 4)
UO.Print(CStr(result))
```

### 6. Перегрузка: 5 аргументов

```vb
VAR result = UO.InJournal('example', self, -1, 4, 5)
UO.Print(CStr(result))
```

### 7. Перегрузка: 6 аргументов

```vb
VAR result = UO.InJournal('example', self, -1, 4, 5, 6)
UO.Print(CStr(result))
```

### 8. Условие по полученному числу

```vb
VAR arg1 = 'example' # pattern
VAR result = UO.InJournal(arg1)
# Пример порога; выберите подходящий смыслу команды.
IF result > 0 THEN
    UO.Print(CStr(result))
END IF
```

### 9. Результат через собственную функцию

```vb
FUNCTION ReadResult()
    VAR arg1 = 'example' # pattern
    VAR result = UO.InJournal(arg1)
    RETURN result
END FUNCTION
VAR answer = ReadResult()
UO.Print(CStr(answer))
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`
- `InjectionScript.Runtime.InjectionApiUO.<Register>b__37_23`
- `InjectionScript.Runtime.InjectionApiUO.InJournal`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
return new InjectionValue(InJournal(Text(0)));
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
