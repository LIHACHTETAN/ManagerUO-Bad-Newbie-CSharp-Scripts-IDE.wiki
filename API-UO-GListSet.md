# UO.GListSet

**ClassicUO / Basic IDE**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Profiles & Configuration](UO-Topic-profiles-configuration)

Добавляет пару имя/значение в локальный GList или заменяет значение уже существующего имени. Сравнение имён регистронезависимое.

## Синтаксис

```text
UO.GListSet(nameValue:Any, value:Any) -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Basic; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `nameValue` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `value` | Значение для данной позиции; назначение и поддерживаемые варианты показаны в описании и примерах. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

**Возвращает:** `Unit` — значения нет. Выполняйте вызов отдельной строкой; его нельзя использовать как проверку успеха. Эффект и ограничения зависят от команды.

## Примеры

Каждый блок — самостоятельный скрипт из мануала проекта. Параметры демонстрационного объекта/контейнера и условия действия необходимо сопоставить с вашей игровой ситуацией.

### Пример 1

```vb
SUB Main()
    UO.GListSet('count', 5)
    UO.Print(CStr(UO.GListGet('count')))
END SUB
```

### Пример 2

```vb
SUB Main()
    UO.GListSet('count', 5)
    UO.GListSet('COUNT', 8)
    UO.Print(CStr(UO.GListGet('count')))
END SUB
```

### Пример 3

```vb
SUB Main()
    UO.GListSet('route_name', 'home')
    UO.Print(CStr(UO.GListGet('route_name')))
END SUB
```

### Пример 4

```vb
SUB Main()
    IF UO.Connected THEN
        VAR arg1 = 1 # nameValue
        VAR arg2 = 2 # value
        UO.GListSet(arg1, arg2)
    END IF
END SUB
```

### Пример 5

```vb
SUB RunAction()
    VAR arg1 = 1 # nameValue
    VAR arg2 = 2 # value
    UO.GListSet(arg1, arg2)
END SUB

SUB Main()
    # Запуск процедуры выполняет действие:
    RunAction()
END SUB
```

<details>
<summary>Реализация и проверка контракта </summary>

- `InjectionScript.Runtime.InjectionApiUO.GListSet`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
