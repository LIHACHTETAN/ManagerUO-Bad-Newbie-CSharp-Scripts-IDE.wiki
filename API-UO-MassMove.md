# UO.MassMove

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Команды движения](Runtime-API-12-Movement-Commands)

Позволяет продублировать перемещение одного эталонного предмета со многими того же типа.

## Синтаксис

```text
UO.MassMove(source:Any, destination:Any) -> Unit
UO.MassMove(source:Any, destination:Any, delay:Any) -> Unit
UO.MassMove(type:Any, color:Any, source:Any, destination:Any, x:Any, y:Any, z:Any, delay:Any) -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `source` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `destination` | Container/object destination. Use backpack/ground/self/saved object name or a valid hexadecimal/decimal serial where that overload permits it. |
| `delay` | Delay/timeout in milliseconds; use a non-negative integer (for example 3000 = 3 seconds). |
| `type` | Item/mobile/tile type (graphic/body ID). -1/0xFFFF may mean wildcard only for commands that document it. |
| `color` | Hue/color filter. -1 commonly means any hue where the overload supports wildcard filtering. |
| `x` | World/tile X coordinate. |
| `y` | World/tile Y coordinate. |
| `z` | World/tile Z coordinate. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
UO.MassMove(1, 2)
```

### 2. Расширенная перегрузка: 8 аргументов

```vb
VAR arg1 = 0x0EED # type
VAR arg2 = -1 # color
VAR arg3 = 3 # source
VAR arg4 = 4 # destination
VAR arg5 = UO.GetX() # x
VAR arg6 = UO.GetY() # y
VAR arg7 = UO.GetZ() # z
VAR arg8 = 100 # delay
UO.MassMove(arg1, arg2, arg3, arg4, arg5, arg6, arg7, arg8)
```

### 3. Перегрузка: 3 аргументов

```vb
UO.MassMove(1, 2, 100)
```

### 4. Условный вызов из игрового скрипта

```vb
IF UO.Connected THEN
    VAR arg1 = 1 # source
    VAR arg2 = 2 # destination
    UO.MassMove(arg1, arg2)
END IF
```

### 5. Повторное использование через процедуру

```vb
SUB RunAction()
    VAR arg1 = 1 # source
    VAR arg2 = 2 # destination
    UO.MassMove(arg1, arg2)
END SUB
# Запуск процедуры выполняет действие:
RunAction()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass62_0.<RegisterLegacyManualAliases>b__1`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
if (arguments.Length >= 8) bridge.MoveItems(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7));
                    else if (arguments.Length >= 2) bridge.EmptyContainer(Arg(0), Arg(1), Arg(2, 600));
                    break;
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
