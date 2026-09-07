# Str

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Постоянное состояние](Runtime-API-24-Persistent-State)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

## Синтаксис

```text
Str() -> Integer
str(value:Decimal) -> String
str(value:Integer) -> String
str(value:String) -> String
Str -> Integer (чтение без скобок)
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

Связанное полное имя: [UO.Str](API-UO-Str). Состав перегрузок этого короткого имени указан выше; префикс нельзя автоматически удалять у любой команды.

## Параметры

| Имя | Назначение |
| --- | --- |
| `value` | Значение для данной позиции; назначение и поддерживаемые варианты показаны в описании и примерах. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Допустимые значения

None; this command's registered overload takes no positional arguments.

## Пропущенные аргументы

No parameters; no argument defaults apply.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = Str()
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 1 аргументов

```vb
VAR arg1 = 1 # value
VAR result = Str(arg1)
UO.Print(CStr(result))
```

### 3. Условие по полученному числу

```vb
VAR result = Str()
# Пример порога; выберите подходящий смыслу команды.
IF result > 0 THEN
    UO.Print(CStr(result))
END IF
```

### 4. Результат через собственную функцию

```vb
FUNCTION ReadResult()
    VAR result = Str()
    RETURN result
END FUNCTION
VAR answer = ReadResult()
UO.Print(CStr(answer))
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass40_0.<RegisterCharacterGetterAliases>b__10`
- `InjectionScript.Runtime.InternalSubrutines.Str`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
return new InjectionValue(bridge.Strength);
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
