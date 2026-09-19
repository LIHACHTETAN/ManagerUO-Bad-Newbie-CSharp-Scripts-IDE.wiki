# UO.WaitGumpEntry

**ClassicUO / Basic IDE**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

## Синтаксис

```text
UO.WaitGumpEntry(index:Any, text:Any) -> Unit
UO.WaitGumpEntry(index:Any, text:Any, index2:Any, text2:Any) -> Unit
UO.WaitGumpEntry(index:Any, text:Any, index2:Any, text2:Any, index3:Any, text3:Any) -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Basic; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `index` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `text` | Text/String value (String); pass literal text as a quoted BASIC string. |
| `index2` | Integer control/count/index value (Integer); exact zero/sentinel meaning is documented by this command. |
| `text2` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `index3` | Integer control/count/index value (Integer); exact zero/sentinel meaning is documented by this command. |
| `text3` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

**Возвращает:** `Unit` — значения нет. Выполняйте вызов отдельной строкой; его нельзя использовать как проверку успеха. Эффект и ограничения зависят от команды.

## Примеры

Каждый блок — самостоятельный скрипт из мануала проекта. Параметры демонстрационного объекта/контейнера и условия действия необходимо сопоставить с вашей игровой ситуацией.

### Пример 1

```vb
SUB Main()
    VAR result = UO.WaitGumpEntry(0, 0)
END SUB
```

### Пример 2

```vb
SUB Main()
    UO.WaitGumpEntry(0, 'example text', 0, 'example text', 0, 'example text')
END SUB
```

### Пример 3

```vb
SUB Main()
    UO.WaitGumpEntry(0, 'example')
END SUB
```

### Пример 4

```vb
SUB Main()
    VAR arg1 = 0 # index
    VAR arg2 = 'example' # text
    VAR arg3 = 0 # index2
    VAR arg4 = 4 # text2
    VAR arg5 = 0 # index3
    VAR arg6 = 6 # text3
    UO.WaitGumpEntry(arg1, arg2, arg3, arg4, arg5, arg6)
END SUB
```

### Пример 5

```vb
SUB Main()
    UO.WaitGumpEntry(0, 'example', 0, 4)
END SUB
```

### Пример 6

```vb
SUB Main()
    IF UO.Connected THEN
        VAR arg1 = 0 # index
        VAR arg2 = 'example' # text
        UO.WaitGumpEntry(arg1, arg2)
    END IF
END SUB
```

### Пример 7

```vb
SUB RunAction()
    VAR arg1 = 0 # index
    VAR arg2 = 'example' # text
    UO.WaitGumpEntry(arg1, arg2)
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
for (int index = 0; index + 1 < arguments.Length; index += 2)
                        bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1));
                    break;
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
