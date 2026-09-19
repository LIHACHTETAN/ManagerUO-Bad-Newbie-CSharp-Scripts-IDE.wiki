# UO.Resend

**ClassicUO / Basic IDE**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Client & Connection](UO-Topic-client-connection)

Обновляет как минимум точные координаты персонажа, а на многих шардах так же окружающие предметы.

## Синтаксис

```text
UO.Resend() -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Basic; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Допустимые значения

None; this command's registered overload takes no positional arguments.

## Пропущенные аргументы

No parameters; no argument defaults apply.

**Возвращает:** `Unit` — значения нет. Выполняйте вызов отдельной строкой; его нельзя использовать как проверку успеха. Эффект и ограничения зависят от команды.

## Примеры

Каждый блок — самостоятельный скрипт из мануала проекта. Параметры демонстрационного объекта/контейнера и условия действия необходимо сопоставить с вашей игровой ситуацией.

### Пример 1

```vb
SUB Main()
    VAR result = UO.Resend()
END SUB
```

### Пример 2

```vb
SUB Main()
    UO.Resend()
END SUB
```

### Пример 3

```vb
SUB Main()
    UO.Resend()
END SUB
```

### Пример 4

```vb
SUB Main()
    IF UO.Connected THEN
        UO.Resend()
    END IF
END SUB
```

### Пример 5

```vb
SUB RunAction()
    UO.Resend()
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
bridge.Resync(); break;
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
