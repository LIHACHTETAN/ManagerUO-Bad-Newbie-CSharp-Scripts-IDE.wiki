# UO.EmptyContainer

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Контейнеры](Runtime-API-13-Containers)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

## Синтаксис

```text
UO.EmptyContainer(source:Any) -> Integer
UO.EmptyContainer(source:Any, destination:Any) -> Integer
UO.EmptyContainer(source:Any, destination:Any, delay:Any) -> Integer
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `source` | Container/object destination. Use backpack/ground/self/saved object name or a valid hexadecimal/decimal serial where that overload permits it. |
| `destination` | Container/object destination. Use backpack/ground/self/saved object name or a valid hexadecimal/decimal serial where that overload permits it. |
| `delay` | Время в миллисекундах, если в описании команды не указана другая единица. Проверяйте отдельно значение 0. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Пропущенные аргументы

Legacy EmptyContainer(source[, destination[, delay]]) defaults destination to backpack and delay to 600 ms when omitted.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.EmptyContainer(1)
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 3 аргументов

```vb
VAR arg1 = 1 # source
VAR arg2 = 2 # destination
VAR arg3 = 100 # delay
VAR result = UO.EmptyContainer(arg1, arg2, arg3)
UO.Print(CStr(result))
```

### 3. Перегрузка: 2 аргументов

```vb
VAR result = UO.EmptyContainer(1, 2)
UO.Print(CStr(result))
```

### 4. Условие по полученному числу

```vb
VAR arg1 = 1 # source
VAR result = UO.EmptyContainer(arg1)
# Пример порога; выберите подходящий смыслу команды.
IF result > 0 THEN
    UO.Print(CStr(result))
END IF
```

### 5. Результат через собственную функцию

```vb
FUNCTION ReadResult()
    VAR arg1 = 1 # source
    VAR result = UO.EmptyContainer(arg1)
    RETURN result
END FUNCTION
VAR answer = ReadResult()
UO.Print(CStr(answer))
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass62_0.<RegisterLegacyManualAliases>b__1`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
return new InjectionValue(bridge.EmptyContainer(Arg(0), Arg(1), Arg(2)));
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
