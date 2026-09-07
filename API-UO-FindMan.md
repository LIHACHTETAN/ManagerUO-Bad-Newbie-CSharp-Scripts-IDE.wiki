# UO.FindMan

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Поиск предметов](Runtime-API-27-Item-Search)

Scans loaded mobiles only and applies notoriety, distance, nearest, Z/body/color/self and Ignore filters supported by the selected overload.

## Синтаксис

```text
UO.FindMan() -> Unit
UO.FindMan(notoriety:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any, color:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any, color:Any, includeSelf:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `notoriety` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `distance` | Distance/radius in tiles. Explicit distance overrides the shared FindDistance state for overloads that provide it. |
| `nearest` | Boolean ordering flag. TRUE selects/orders nearest matches first; FALSE preserves the runtime search order. |
| `maxZ` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `body` | Item/mobile/tile type (graphic/body ID). -1/0xFFFF may mean wildcard only for commands that document it. |
| `color` | Hue/color filter. -1 commonly means any hue where the overload supports wildcard filtering. |
| `includeSelf` | Boolean. TRUE allows the player mobile to be included; FALSE excludes self. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
UO.FindMan()
```

### 2. Расширенная перегрузка: 7 аргументов

```vb
VAR arg1 = -1 # notoriety
VAR arg2 = 5 # distance
VAR arg3 = 1 # nearest
VAR arg4 = 4 # maxZ
VAR arg5 = 0x0EED # body
VAR arg6 = -1 # color
VAR arg7 = 7 # includeSelf
VAR result = UO.FindMan(arg1, arg2, arg3, arg4, arg5, arg6, arg7)
UO.Print(CStr(result))
```

### 3. Перегрузка: 1 аргументов

```vb
VAR result = UO.FindMan(-1)
UO.Print(CStr(result))
```

### 4. Перегрузка: 2 аргументов

```vb
VAR result = UO.FindMan(-1, 5)
UO.Print(CStr(result))
```

### 5. Перегрузка: 3 аргументов

```vb
VAR result = UO.FindMan(-1, 5, 1)
UO.Print(CStr(result))
```

### 6. Перегрузка: 4 аргументов

```vb
VAR result = UO.FindMan(-1, 5, 1, 4)
UO.Print(CStr(result))
```

### 7. Перегрузка: 5 аргументов

```vb
VAR result = UO.FindMan(-1, 5, 1, 4, 0x0EED)
UO.Print(CStr(result))
```

### 8. Перегрузка: 6 аргументов

```vb
VAR result = UO.FindMan(-1, 5, 1, 4, 0x0EED, -1)
UO.Print(CStr(result))
```

### 9. Условный вызов из игрового скрипта

```vb
IF UO.Connected THEN
    UO.FindMan()
END IF
```

### 10. Повторное использование через процедуру

```vb
SUB RunAction()
    UO.FindMan()
END SUB
# Запуск процедуры выполняет действие:
RunAction()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass62_0.<RegisterLegacyManualAliases>b__1`
- `InjectionScript.Runtime.InjectionApiUO.<RegisterCompactSearchApi>b__341_3`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
{
                    int mobile = bridge.GetMobiles().FirstOrDefault();
                    if (mobile != 0) state.Objects.Set(arguments.Length > 0 ? Text(0) : "findman", mobile);
                    break;
                }
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
