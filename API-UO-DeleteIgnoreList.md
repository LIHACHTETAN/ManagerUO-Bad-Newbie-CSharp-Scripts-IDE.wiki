# UO.DeleteIgnoreList

**ClassicUO / Basic IDE**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Search](UO-Topic-search)

Удаляет указанные свойства из указанного набора игнорирования для поиска.

## Синтаксис

```text
UO.DeleteIgnoreList(list:Any) -> Unit
UO.DeleteIgnoreList(list:Any, type:Any) -> Unit
UO.DeleteIgnoreList(list:Any, type:Any, color:Any) -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Basic; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `list` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `type` | Item/mobile/tile type (graphic/body ID). -1/0xFFFF may mean wildcard only for commands that document it. |
| `color` | Hue/color filter. -1 commonly means any hue where the overload supports wildcard filtering. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Допустимые значения

`list` — Quoted BASIC string. Fixed keywords/enums, when present, are listed in Behavior/Notes.
- `type` — Decimal or 0x-prefixed graphic/body/tile ID; -1/0xFFFF is wildcard only where Behavior explicitly allows it.
- `color` — Decimal or 0x-prefixed hue; -1 is any/default only where Behavior explicitly allows it.

**Возвращает:** `Unit` — значения нет. Выполняйте вызов отдельной строкой; его нельзя использовать как проверку успеха. Эффект и ограничения зависят от команды.

## Примеры

Каждый блок — самостоятельный скрипт из мануала проекта. Параметры демонстрационного объекта/контейнера и условия действия необходимо сопоставить с вашей игровой ситуацией.

### Пример 1

```vb
SUB Main()
    VAR result = UO.DeleteIgnoreList(0)
END SUB
```

### Пример 2

```vb
SUB Main()
    UO.DeleteIgnoreList(0, 0x0190, -1)
END SUB
```

### Пример 3

```vb
SUB Main()
    UO.DeleteIgnoreList(1)
END SUB
```

### Пример 4

```vb
SUB Main()
    VAR arg1 = 1 # list
    VAR arg2 = 0x0EED # type
    VAR arg3 = -1 # color
    UO.DeleteIgnoreList(arg1, arg2, arg3)
END SUB
```

### Пример 5

```vb
SUB Main()
    UO.DeleteIgnoreList(1, 0x0EED)
END SUB
```

### Пример 6

```vb
SUB Main()
    IF UO.Connected THEN
        VAR arg1 = 1 # list
        UO.DeleteIgnoreList(arg1)
    END IF
END SUB
```

### Пример 7

```vb
SUB RunAction()
    VAR arg1 = 1 # list
    UO.DeleteIgnoreList(arg1)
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
if (arguments.Length == 1) state.LegacyLists.Remove("Ignore:" + Text(0));
                    else LegacyList("Ignore:" + Text(0)).RemoveAll(value => LegacyListEntryMatches(
                        value, arguments.Skip(1).ToArray(), valueStartsWithListName: false));
                    break;
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
