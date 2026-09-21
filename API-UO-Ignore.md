# UO.Ignore

**ClassicUO / Basic IDE**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Search](UO-Topic-search)

Добавляет указанный объект в список игнорирования.

## Синтаксис

```text
UO.Ignore(id:Integer) -> Unit
UO.Ignore(id:String) -> Unit
UO.Ignore(ObjID:Any) -> Unit
UO.Ignore(id:Any, stateValue:Any) -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Basic; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `id` | Object/mobile serial or a supported Basic object reference such as self/backpack/lasttarget/saved object name; hexadecimal and decimal serials are accepted by Variant overloads. |
| `ObjID` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `stateValue` | Boolean-like value: TRUE/1 enables the option and FALSE/0 disables it unless Behavior documents another numeric mode. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

**Возвращает:** `Unit` — значения нет. Выполняйте вызов отдельной строкой; его нельзя использовать как проверку успеха. Эффект и ограничения зависят от команды.

## Примеры

Каждый блок — самостоятельный скрипт из мануала проекта. Параметры демонстрационного объекта/контейнера и условия действия необходимо сопоставить с вашей игровой ситуацией.

### Пример 1

```vb
SUB Main()
    UO.Ignore(self)
END SUB
```

### Пример 2

```vb
SUB Main()
    UO.Ignore(0, 0)
END SUB
```

### Пример 3

```vb
SUB Main()
    UO.Ignore(self)
END SUB
```

### Пример 4

```vb
SUB Main()
    VAR arg1 = self # id
    VAR arg2 = 2 # stateValue
    UO.Ignore(arg1, arg2)
END SUB
```

### Пример 5

```vb
SUB Main()
    IF UO.Connected THEN
        VAR arg1 = self # id
        UO.Ignore(arg1)
    END IF
END SUB
```

### Пример 6

```vb
SUB RunAction()
    VAR arg1 = self # id
    UO.Ignore(arg1)
END SUB

SUB Main()
    # Запуск процедуры выполняет действие:
    RunAction()
END SUB
```

<details>
<summary>Реализация и проверка контракта </summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterClientApiCompatibility>b__0`
- `InjectionScript.Runtime.InjectionApiUO.Ignore`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
bridge.Ignore(Arg(0)); return InjectionValue.Unit;
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
