# UO.ClearIgnoreList

**ClassicUO / Basic IDE**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Search](UO-Topic-search)

Очищает указанный набор игнорирования для поиска.

## Синтаксис

```text
UO.ClearIgnoreList() -> Unit
UO.ClearIgnoreList(list:Any) -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Basic; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `list` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Допустимые значения

`list` — Quoted BASIC string. Fixed keywords/enums, when present, are listed in Behavior/Notes.

**Возвращает:** `Unit` — значения нет. Выполняйте вызов отдельной строкой; его нельзя использовать как проверку успеха. Эффект и ограничения зависят от команды.

## Примеры

Каждый блок — самостоятельный скрипт из мануала проекта. Параметры демонстрационного объекта/контейнера и условия действия необходимо сопоставить с вашей игровой ситуацией.

### Пример 1

```vb
SUB Main()
    VAR result = UO.ClearIgnoreList()
END SUB
```

### Пример 2

```vb
SUB Main()
    UO.ClearIgnoreList(0)
END SUB
```

### Пример 3

```vb
SUB Main()
    UO.ClearIgnoreList()
END SUB
```

### Пример 4

```vb
SUB Main()
    VAR arg1 = 1 # list
    UO.ClearIgnoreList(arg1)
END SUB
```

### Пример 5

```vb
SUB Main()
    IF UO.Connected THEN
        UO.ClearIgnoreList()
    END IF
END SUB
```

### Пример 6

```vb
SUB RunAction()
    UO.ClearIgnoreList()
END SUB

SUB Main()
    # Запуск процедуры выполняет действие:
    RunAction()
END SUB
```

<details>
<summary>Реализация и проверка контракта </summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass62_0.<RegisterLegacyManualAliases>b__1`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
if (arguments.Length == 0)
                    {
                        IgnoreReset();
                        foreach (string key in state.LegacyLists.Keys.Where(value => value.StartsWith(
                                     "Ignore:", StringComparison.OrdinalIgnoreCase)).ToArray())
                            state.LegacyLists.Remove(key);
                    }
                    else
                        state.LegacyLists.Remove("Ignore:" + Text(0));
                    break;
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
