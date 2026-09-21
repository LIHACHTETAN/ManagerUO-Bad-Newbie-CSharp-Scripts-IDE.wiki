# UO.AddToSystemJournalEx

**ClassicUO / Basic IDE**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

## Синтаксис

```text
UO.AddToSystemJournalEx(Text:Any, TextColor:Any, BGColor:Any, FontSize:Any, FontName:Any) -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Basic; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `Text` | Значение для данной позиции; назначение и поддерживаемые варианты показаны в описании и примерах. |
| `TextColor` | Hue/color filter. -1 commonly means any hue where the overload supports wildcard filtering. |
| `BGColor` | Hue/color filter. -1 commonly means any hue where the overload supports wildcard filtering. |
| `FontSize` | Font identifier/name. Exact support depends on the client UI route documented for the command. |
| `FontName` | Named runtime value (String); use the exact registered/saved name expected by AddToSystemJournalEx. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

**Возвращает:** `Unit` — значения нет. Выполняйте вызов отдельной строкой; его нельзя использовать как проверку успеха. Эффект и ограничения зависят от команды.

## Примеры

Каждый блок — самостоятельный скрипт из мануала проекта. Параметры демонстрационного объекта/контейнера и условия действия необходимо сопоставить с вашей игровой ситуацией.

### Пример 1

```vb
SUB Main()
    UO.AddToSystemJournalEx('example text', -1, -1, 0, 'example')
END SUB
```

### Пример 2

```vb
SUB Main()
    UO.AddToSystemJournalEx('example', 2, 3, 4, 5)
END SUB
```

### Пример 3

```vb
SUB Main()
    VAR arg1 = 'example' # Text
    VAR arg2 = 2 # TextColor
    VAR arg3 = 3 # BGColor
    VAR arg4 = 4 # FontSize
    VAR arg5 = 5 # FontName
    UO.AddToSystemJournalEx(arg1, arg2, arg3, arg4, arg5)
END SUB
```

### Пример 4

```vb
SUB ReadResult()
    VAR arg1 = 'example' # Text
    VAR arg2 = 2 # TextColor
    VAR arg3 = 3 # BGColor
    VAR arg4 = 4 # FontSize
    VAR arg5 = 5 # FontName
    UO.AddToSystemJournalEx(arg1, arg2, arg3, arg4, arg5)
END SUB

SUB Main()
    ReadResult()
END SUB
```

<details>
<summary>Реализация и проверка контракта </summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterClientApiCompatibility>b__0`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
bridge.PrintFormattedJournal(Text(0), Arg(1), Arg(2), Arg(3), Text(4)); return InjectionValue.Unit;
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
