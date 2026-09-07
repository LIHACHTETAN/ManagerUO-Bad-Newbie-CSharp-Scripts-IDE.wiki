# GetPathArray

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Yoko BASIC](Runtime-API-42-Yoko-BASIC)

Builds a path using the ClassicUO pathfinder and returns the resulting point array; optimization flags affect the registered path strategy.

## Синтаксис

```text
GetPathArray(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

Связанное полное имя: [UO.GetPathArray](API-UO-GetPathArray). Состав перегрузок этого короткого имени указан выше; префикс нельзя автоматически удалять у любой команды.

## Параметры

| Имя | Назначение |
| --- | --- |
| `Xdst` | Координата; для команд движения/тайлов — игровая карта, для mouse/window — пиксели экрана. |
| `Ydst` | Координата; для команд движения/тайлов — игровая карта, для mouse/window — пиксели экрана. |
| `Optimized` | Boolean path/movement optimization flag; changes the runtime path strategy/heuristic where supported. |
| `Accuracy` | Allowed XY destination tolerance in tiles. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = GetPathArray(UO.GetX(), UO.GetY(), 1, 4)
UO.Print(CStr(result))
```

### 2. Явные аргументы и сохранение результата

```vb
VAR arg1 = UO.GetX() # Xdst
VAR arg2 = UO.GetY() # Ydst
VAR arg3 = 1 # Optimized
VAR arg4 = 4 # Accuracy
VAR result = GetPathArray(arg1, arg2, arg3, arg4)
UO.Print(CStr(result))
```

### 3. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR arg1 = UO.GetX() # Xdst
    VAR arg2 = UO.GetY() # Ydst
    VAR arg3 = 1 # Optimized
    VAR arg4 = 4 # Accuracy
    VAR result = GetPathArray(arg1, arg2, arg3, arg4)
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.NativeSubrutineDefinition.Call`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
return BuildPortablePath(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self),
                        Arg(0), Arg(1), bridge.GetZ(bridge.Self), bridge.WorldNumber, Arg(3), 255, Arg(2) != 0, false);
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
