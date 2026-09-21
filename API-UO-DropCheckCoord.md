# UO.DropCheckCoord

**ClassicUO / Basic IDE**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Items](UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

## Синтаксис

```text
UO.DropCheckCoord() -> Any
UO.DropCheckCoord(value:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Basic; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `value` | Значение для данной позиции; назначение и поддерживаемые варианты показаны в описании и примерах. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Допустимые значения

`value` — TRUE/FALSE or 1/0.

## Примеры

Каждый блок — самостоятельный скрипт из мануала проекта. Параметры демонстрационного объекта/контейнера и условия действия необходимо сопоставить с вашей игровой ситуацией.

### Пример 1

```vb
SUB Main()
    VAR result = UO.DropCheckCoord()
END SUB
```

### Пример 2

```vb
SUB Main()
    UO.DropCheckCoord(TRUE)
END SUB
```

### Пример 3

```vb
SUB Main()
    VAR result = UO.DropCheckCoord()
    UO.Print(CStr(result))
END SUB
```

### Пример 4

```vb
SUB Main()
    VAR arg1 = 1 # value
    VAR result = UO.DropCheckCoord(arg1)
    UO.Print(CStr(result))
END SUB
```

### Пример 5

```vb
SUB Main()
    VAR result = UO.DropCheckCoord()
    UO.Print(CStr(result))
END SUB
```

### Пример 6

```vb
SUB ReadResult()
    VAR result = UO.DropCheckCoord()
    UO.Print(CStr(result))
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
if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;
                    return new InjectionValue(state.DropCheckCoord);
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
