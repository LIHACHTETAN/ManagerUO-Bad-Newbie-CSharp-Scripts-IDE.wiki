# UO.Print

**ClassicUO / Basic IDE**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Client UI](UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

## Синтаксис

```text
UO.Print(msg:Any) -> Unit
UO.Print(msg:Any, color:Any) -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Basic; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `msg` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `color` | Hue/color value. Use decimal or 0x-prefixed hexadecimal; -1 means any/default hue only where the command explicitly supports it. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Допустимые значения

`msg` — Quoted BASIC string. Fixed keywords/enums, when present, are listed in Behavior/Notes.
- `color` — Decimal or 0x-prefixed hue; -1 is any/default only where Behavior explicitly allows it.

**Возвращает:** `Unit` — значения нет. Выполняйте вызов отдельной строкой; его нельзя использовать как проверку успеха. Эффект и ограничения зависят от команды.

## Примеры

Каждый блок — самостоятельный скрипт из мануала проекта. Параметры демонстрационного объекта/контейнера и условия действия необходимо сопоставить с вашей игровой ситуацией.

### Пример 1

```vb
SUB Main()
    UO.Print(0)
END SUB
```

### Пример 2

```vb
SUB Main()
    UO.Print(0, 0)
END SUB
```

### Пример 3

```vb
SUB Main()
    UO.Print(1)
END SUB
```

### Пример 4

```vb
SUB Main()
    VAR arg1 = 1 # msg
    VAR arg2 = -1 # color
    UO.Print(arg1, arg2)
END SUB
```

### Пример 5

```vb
SUB Main()
    IF UO.Connected THEN
        VAR arg1 = 1 # msg
        UO.Print(arg1)
    END IF
END SUB
```

### Пример 6

```vb
SUB RunAction()
    VAR arg1 = 1 # msg
    UO.Print(arg1)
END SUB

SUB Main()
    # Запуск процедуры выполняет действие:
    RunAction()
END SUB
```

<details>
<summary>Реализация и проверка контракта </summary>

- `InjectionScript.Runtime.InjectionApiUO.Print`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
