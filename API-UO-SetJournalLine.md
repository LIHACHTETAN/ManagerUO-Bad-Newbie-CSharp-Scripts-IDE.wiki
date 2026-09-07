# UO.SetJournalLine

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Чтение журнала](Runtime-API-40-Journal-Reading)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

## Синтаксис

```text
UO.SetJournalLine(index:Integer) -> Unit
UO.SetJournalLine(StringIndex:Any, Text:Any) -> Any
UO.SetJournalLine(index:Integer, text:String) -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `index` | Integer control/count/index value (Integer); exact zero/sentinel meaning is documented by this command. |
| `text` | Значение для данной позиции; назначение и поддерживаемые варианты показаны в описании и примерах. |
| `StringIndex` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `Text` | Text/String value (String); pass literal text as a quoted BASIC string. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
UO.SetJournalLine(0)
```

### 2. Расширенная перегрузка: 2 аргументов

```vb
VAR arg1 = 0 # index
VAR arg2 = 'example' # text
UO.SetJournalLine(arg1, arg2)
```

### 3. Условный вызов из игрового скрипта

```vb
IF UO.Connected THEN
    VAR arg1 = 0 # index
    UO.SetJournalLine(arg1)
END IF
```

### 4. Повторное использование через процедуру

```vb
SUB RunAction()
    VAR arg1 = 0 # index
    UO.SetJournalLine(arg1)
END SUB
# Запуск процедуры выполняет действие:
RunAction()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`
- `InjectionScript.Runtime.InjectionApiUO.SetJournalLine`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
if (arguments.Length > 1) bridge.SetJournalLine(Arg(0), Text(1));
                    else bridge.SetJournalLine(Arg(0));
                    return InjectionValue.Unit;
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
