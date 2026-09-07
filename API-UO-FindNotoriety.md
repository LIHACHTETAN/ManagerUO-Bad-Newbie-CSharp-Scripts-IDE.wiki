# UO.FindNotoriety

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Поиск предметов](Runtime-API-27-Item-Search)

Scans loaded World.Mobiles using the real Mobile.Notoriety field, body/type, distance/Z and Ignore rules. The registered result uses first-match semantics unless nearest ordering is requested.

## Синтаксис

```text
UO.FindNotoriety(type:Any, notoriety:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any, color:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any, color:Any, container:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `type` | Графика/цвет объекта: десятичное или 0x-число. Маску -1 используйте только в поисковых перегрузках, где она поддерживается. |
| `notoriety` | Actual ClassicUO Mobile.Notoriety value or supported mask/string form; it is not inferred from hue/name/body. |
| `distance` | Distance/radius in tiles. Explicit distance overrides the shared FindDistance state for overloads that provide it. |
| `nearest` | Boolean ordering flag. TRUE selects/orders nearest matches first; FALSE preserves the runtime search order. |
| `maxZ` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `color` | Hue/color filter. -1 commonly means any hue where the overload supports wildcard filtering. |
| `container` | Container serial or a runtime container sentinel such as backpack/ground, according to the command contract. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Ограничения

Uses real notoriety values; do not treat hue, body or name as substitutes. 0 means no matching mobile.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.FindNotoriety(0x0EED, -1)
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 7 аргументов

```vb
VAR arg1 = 0x0EED # type
VAR arg2 = -1 # notoriety
VAR arg3 = 5 # distance
VAR arg4 = 1 # nearest
VAR arg5 = 5 # maxZ
VAR arg6 = -1 # color
VAR arg7 = backpack # container
VAR result = UO.FindNotoriety(arg1, arg2, arg3, arg4, arg5, arg6, arg7)
UO.Print(CStr(result))
```

### 3. Перегрузка: 3 аргументов

```vb
VAR result = UO.FindNotoriety(0x0EED, -1, 5)
UO.Print(CStr(result))
```

### 4. Перегрузка: 4 аргументов

```vb
VAR result = UO.FindNotoriety(0x0EED, -1, 5, 1)
UO.Print(CStr(result))
```

### 5. Перегрузка: 5 аргументов

```vb
VAR result = UO.FindNotoriety(0x0EED, -1, 5, 1, 5)
UO.Print(CStr(result))
```

### 6. Перегрузка: 6 аргументов

```vb
VAR result = UO.FindNotoriety(0x0EED, -1, 5, 1, 5, -1)
UO.Print(CStr(result))
```

### 7. Явные аргументы и сохранение результата

```vb
VAR arg1 = 0x0EED # type
VAR arg2 = -1 # notoriety
VAR result = UO.FindNotoriety(arg1, arg2)
UO.Print(CStr(result))
```

### 8. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR arg1 = 0x0EED # type
    VAR arg2 = -1 # notoriety
    VAR result = UO.FindNotoriety(arg1, arg2)
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO.<RegisterCompactSearchApi>b__341_0`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
return new InjectionValue(bridge.FindNotoriety(Arg(0), Arg(1)));
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
