# UO.Drop

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Перемещение предметов](Runtime-API-22-Item-Movement)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

## Синтаксис

```text
UO.Drop(object:Any) -> Integer
UO.Drop(object:Any, count:Any) -> Integer
UO.Drop(object:Any, count:Any, destination:Any) -> Integer
UO.Drop(ObjID:Any, Count:Any, X:Any, Y:Any, Z:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `object` | Object/mobile/item serial or a supported Yoko object reference such as self/backpack/lasttarget/saved object name; hexadecimal and decimal serials are accepted by Variant/ObjectRef overloads. |
| `count` | Integer control/count/index value (Integer); exact zero/sentinel meaning is documented by Behavior/Notes. |
| `destination` | Container/object destination. Use backpack/ground/self/saved object name or a valid hexadecimal/decimal serial where that overload permits it. |
| `ObjID` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `Count` | Quantity/count. 0 may mean all/default only where explicitly supported. |
| `X` | World/tile X coordinate. |
| `Y` | World/tile Y coordinate. |
| `Z` | World/tile Z coordinate. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Пропущенные аргументы

Legacy Drop(object[, count[, destination]]) defaults count to the full/command default amount and destination to ground when omitted; the 5-argument compatibility form requires explicit ground coordinates.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.Drop(self)
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 5 аргументов

```vb
VAR arg1 = 1 # ObjID
VAR arg2 = 2 # Count
VAR arg3 = UO.GetX() # X
VAR arg4 = UO.GetY() # Y
VAR arg5 = UO.GetZ() # Z
VAR result = UO.Drop(arg1, arg2, arg3, arg4, arg5)
UO.Print(CStr(result))
```

### 3. Перегрузка: 2 аргументов

```vb
VAR result = UO.Drop(self, 2)
UO.Print(CStr(result))
```

### 4. Перегрузка: 3 аргументов

```vb
VAR result = UO.Drop(self, 2, 3)
UO.Print(CStr(result))
```

### 5. Условие по полученному числу

```vb
VAR arg1 = self # object
VAR result = UO.Drop(arg1)
# Пример порога; выберите подходящий смыслу команды.
IF result > 0 THEN
    UO.Print(CStr(result))
END IF
```

### 6. Результат через собственную функцию

```vb
FUNCTION ReadResult()
    VAR arg1 = self # object
    VAR result = UO.Drop(arg1)
    RETURN result
END FUNCTION
VAR answer = ReadResult()
UO.Print(CStr(answer))
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`
- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass62_0.<RegisterLegacyManualAliases>b__1`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
return new InjectionValue(MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4)) ? 1 : 0);
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
