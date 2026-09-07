# UO.TargetToTile

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Прицел и цели](Runtime-API-30-Targeting)

Ставит ответ type,x,y,z в очередь серверного target через WaitTargetTile. Название TargetToTile не означает обязательного немедленного ответа: если прицела ещё нет, ответ остаётся подготовленным.

## Синтаксис

```text
UO.TargetToTile(Tile:Any, X:Any, Y:Any, Z:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `Tile` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `X` | World/tile X coordinate. |
| `Y` | World/tile Y coordinate. |
| `Z` | World/tile Z coordinate. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.TargetToTile(1, UO.GetX(), UO.GetY(), UO.GetZ())
UO.Print(CStr(result))
```

### 2. Явные аргументы и сохранение результата

```vb
VAR arg1 = 1 # Tile
VAR arg2 = UO.GetX() # X
VAR arg3 = UO.GetY() # Y
VAR arg4 = UO.GetZ() # Z
VAR result = UO.TargetToTile(arg1, arg2, arg3, arg4)
UO.Print(CStr(result))
```

### 3. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR arg1 = 1 # Tile
    VAR arg2 = UO.GetX() # X
    VAR arg3 = UO.GetY() # Y
    VAR arg4 = UO.GetZ() # Z
    VAR result = UO.TargetToTile(arg1, arg2, arg3, arg4)
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
WaitTargetTile(arguments[0], arguments[1], arguments[2], arguments[3]); return InjectionValue.Unit;
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
