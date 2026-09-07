# GetWorldItems

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Мир и клиент](Runtime-API-32-World-and-Client)

Enumerates world/container Item objects and applies type/hue/distance/container/Z plus optional nearest ordering.

## Синтаксис

```text
GetWorldItems() -> Any
GetWorldItems(type:Any) -> Any
GetWorldItems(type:Any, color:Any) -> Any
GetWorldItems(type:Any, color:Any, distance:Any) -> Any
GetWorldItems(type:Any, color:Any, distance:Any, container:Any) -> Any
GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any) -> Any
GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any, maxZ:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

Связанное полное имя: [UO.GetWorldItems](API-UO-GetWorldItems). Состав перегрузок этого короткого имени указан выше; префикс нельзя автоматически удалять у любой команды.

## Параметры

| Имя | Назначение |
| --- | --- |
| `type` | Графика/цвет объекта: десятичное или 0x-число. Маску -1 используйте только в поисковых перегрузках, где она поддерживается. |
| `color` | Hue/color filter. -1 commonly means any hue where the overload supports wildcard filtering. |
| `distance` | Distance/radius in tiles. Explicit distance overrides the shared FindDistance state for overloads that provide it. |
| `container` | Container serial or a runtime container sentinel such as backpack/ground, according to the command contract. |
| `nearest` | Boolean ordering flag. TRUE selects/orders nearest matches first; FALSE preserves the runtime search order. |
| `maxZ` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Ограничения

Only loaded/current world and container items are available. Nearest ordering is based on the player position when enabled.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = GetWorldItems()
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 6 аргументов

```vb
VAR arg1 = 0x0EED # type
VAR arg2 = -1 # color
VAR arg3 = 5 # distance
VAR arg4 = backpack # container
VAR arg5 = 1 # nearest
VAR arg6 = 6 # maxZ
VAR result = GetWorldItems(arg1, arg2, arg3, arg4, arg5, arg6)
UO.Print(CStr(result))
```

### 3. Перегрузка: 1 аргументов

```vb
VAR result = GetWorldItems(0x0EED)
UO.Print(CStr(result))
```

### 4. Перегрузка: 2 аргументов

```vb
VAR result = GetWorldItems(0x0EED, -1)
UO.Print(CStr(result))
```

### 5. Перегрузка: 3 аргументов

```vb
VAR result = GetWorldItems(0x0EED, -1, 5)
UO.Print(CStr(result))
```

### 6. Перегрузка: 4 аргументов

```vb
VAR result = GetWorldItems(0x0EED, -1, 5, backpack)
UO.Print(CStr(result))
```

### 7. Перегрузка: 5 аргументов

```vb
VAR result = GetWorldItems(0x0EED, -1, 5, backpack, 1)
UO.Print(CStr(result))
```

### 8. Явные аргументы и сохранение результата

```vb
VAR result = GetWorldItems()
UO.Print(CStr(result))
```

### 9. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR result = GetWorldItems()
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.NativeSubrutineDefinition.Call`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
return new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray());
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
