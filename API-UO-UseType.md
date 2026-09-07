# UO.UseType

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Использование предметов](Runtime-API-02-Item-Use)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

## Синтаксис

```text
UO.UseType(type:Integer) -> Integer
UO.UseType(type:String) -> Integer
UO.UseType(ObjType:Any, Color:Any) -> Any
UO.UseType(type:Integer, color:Integer) -> Integer
UO.UseType(type:Integer, color:String) -> Integer
UO.UseType(type:String, color:Integer) -> Integer
UO.UseType(type:String, color:String) -> Integer
UO.UseType(type:Any, color:Any, container:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any, nearest:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any, nearest:Any, maxZ:Any) -> Integer
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `type` | Graphic/body/tile ID. Use a decimal or 0x-prefixed hexadecimal value; wildcard -1/0xFFFF is valid only for overloads whose behavior documents wildcard matching. |
| `color` | Графика/цвет объекта: десятичное или 0x-число. Маску -1 используйте только в поисковых перегрузках, где она поддерживается. |
| `ObjType` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `Color` | Hue/color filter. -1 commonly means any hue where the overload supports wildcard filtering. |
| `container` | Идентификатор объекта/контейнера или селектор, указанный в описании команды. 0 и -1 не являются универсальными заменителями serial. |
| `distance` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `nearest` | Логический флаг: 0 — выключено, 1 — включено. Значение при пропуске зависит от перегрузки. |
| `maxZ` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Допустимые значения

`ObjType` — Decimal or 0x-prefixed graphic/body/tile ID; -1/0xFFFF is wildcard only where Behavior explicitly allows it.
- `Color` — Decimal or 0x-prefixed hue; -1 is any/default only where Behavior explicitly allows it.
- `type` — Decimal or 0x-prefixed graphic/body/tile ID; -1/0xFFFF is wildcard only where Behavior explicitly allows it.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.UseType(0x0EED)
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 6 аргументов

```vb
VAR arg1 = 0x0EED # type
VAR arg2 = -1 # color
VAR arg3 = backpack # container
VAR arg4 = 5 # distance
VAR arg5 = 1 # nearest
VAR arg6 = 6 # maxZ
VAR result = UO.UseType(arg1, arg2, arg3, arg4, arg5, arg6)
UO.Print(CStr(result))
```

### 3. Перегрузка: 2 аргументов

```vb
VAR result = UO.UseType(0x0EED, -1)
UO.Print(CStr(result))
```

### 4. Перегрузка: 3 аргументов

```vb
VAR result = UO.UseType(0x0EED, -1, backpack)
UO.Print(CStr(result))
```

### 5. Перегрузка: 4 аргументов

```vb
VAR result = UO.UseType(0x0EED, -1, backpack, 5)
UO.Print(CStr(result))
```

### 6. Перегрузка: 5 аргументов

```vb
VAR result = UO.UseType(0x0EED, -1, backpack, 5, 1)
UO.Print(CStr(result))
```

### 7. Условие по полученному числу

```vb
VAR arg1 = 0x0EED # type
VAR result = UO.UseType(arg1)
# Пример порога; выберите подходящий смыслу команды.
IF result > 0 THEN
    UO.Print(CStr(result))
END IF
```

### 8. Результат через собственную функцию

```vb
FUNCTION ReadResult()
    VAR arg1 = 0x0EED # type
    VAR result = UO.UseType(arg1)
    RETURN result
END FUNCTION
VAR answer = ReadResult()
UO.Print(CStr(answer))
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`
- `InjectionScript.Runtime.InjectionApiUO.<Register>b__37_18`
- `InjectionScript.Runtime.InjectionApiUO.UseType`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
return new InjectionValue(bridge.UseType(Arg(0), arguments.Length > 1 ? Arg(1) : -1));
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
