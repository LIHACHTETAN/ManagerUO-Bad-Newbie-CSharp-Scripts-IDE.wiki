# UO.LoadHotkeys

**ClassicUO / Basic IDE**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Profiles & Configuration](UO-Topic-profiles-configuration)

Reloads the macro/hotkey definitions for the **current profile** from `macros.xml`. Because profile storage is server-scoped, the file is read from the active server-name profile folder for the current character.

## Синтаксис

```text
UO.LoadHotkeys() -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Basic; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Допустимые значения

None; this command's registered overload takes no positional arguments.

## Пропущенные аргументы

No parameters; no argument defaults apply.

## Ограничения

This command no longer calls `SaveConfig()` and does not overwrite the current profile as a substitute for loading hotkeys. If `macros.xml` is missing, ClassicUO's MacroManager creates its default macro file according to its normal load behavior.

**Возвращает:** `Unit` — значения нет. Выполняйте вызов отдельной строкой; его нельзя использовать как проверку успеха. Эффект и ограничения зависят от команды.

## Примеры

Каждый блок — самостоятельный скрипт из мануала проекта. Параметры демонстрационного объекта/контейнера и условия действия необходимо сопоставить с вашей игровой ситуацией.

### Пример 1

```vb
SUB Main()
    UO.LoadHotkeys()
END SUB
```

### Пример 2

```vb
SUB Main()
    UO.LoadHotkeys()
END SUB
```

### Пример 3

```vb
SUB Main()
    IF UO.Connected THEN
        UO.LoadHotkeys()
    END IF
END SUB
```

### Пример 4

```vb
SUB RunAction()
    UO.LoadHotkeys()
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
bridge.LoadHotkeys(); break;
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
