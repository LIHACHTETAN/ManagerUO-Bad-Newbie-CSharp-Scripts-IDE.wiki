# GetPathArray3D

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Yoko BASIC](Runtime-API-42-Yoko-BASIC)

Builds a 3D path and returns X/Y/Z points. AccuracyZ is part of the destination condition and Run influences step sequencing.

## Синтаксис

```text
GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any) -> Array
GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any) -> Array
GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any) -> Array
GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any) -> Array
GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any) -> Array
GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any, allowDoors:Any) -> Array
GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any, allowDoors:Any, allowDiagonal:Any) -> Array
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

Связанное полное имя: [UO.GetPathArray3D](API-UO-GetPathArray3D). Состав перегрузок этого короткого имени указан выше; префикс нельзя автоматически удалять у любой команды.

## Параметры

| Имя | Назначение |
| --- | --- |
| `startX` | Координата; для команд движения/тайлов — игровая карта, для mouse/window — пиксели экрана. |
| `startY` | Координата; для команд движения/тайлов — игровая карта, для mouse/window — пиксели экрана. |
| `startZ` | Координата; для команд движения/тайлов — игровая карта, для mouse/window — пиксели экрана. |
| `finishX` | Координата; для команд движения/тайлов — игровая карта, для mouse/window — пиксели экрана. |
| `finishY` | Координата; для команд движения/тайлов — игровая карта, для mouse/window — пиксели экрана. |
| `finishZ` | Координата; для команд движения/тайлов — игровая карта, для mouse/window — пиксели экрана. |
| `map` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `accuracyXY` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `accuracyZ` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `run` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `maxSteps` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `maxDistance` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `avoidMobiles` | Логический флаг: 0 — выключено, 1 — включено. Значение при пропуске зависит от перегрузки. |
| `avoidStatics` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `allowDoors` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `allowDiagonal` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Ограничения

An empty array is a valid no-path result. The path is based on the currently loaded map and client collision data.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = GetPathArray3D(1, 2, 3, 4, 5, 6, 7, 8, 9, 10)
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 16 аргументов

```vb
VAR arg1 = 1 # startX
VAR arg2 = 2 # startY
VAR arg3 = 3 # startZ
VAR arg4 = 4 # finishX
VAR arg5 = 5 # finishY
VAR arg6 = 6 # finishZ
VAR arg7 = 7 # map
VAR arg8 = 8 # accuracyXY
VAR arg9 = 9 # accuracyZ
VAR arg10 = 10 # run
VAR arg11 = 11 # maxSteps
VAR arg12 = 5 # maxDistance
VAR arg13 = 13 # avoidMobiles
VAR arg14 = 14 # avoidStatics
VAR arg15 = 15 # allowDoors
VAR arg16 = 16 # allowDiagonal
VAR result = GetPathArray3D(arg1, arg2, arg3, arg4, arg5, arg6, arg7, arg8, arg9, arg10, arg11, arg12, arg13, arg14, arg15, arg16)
UO.Print(CStr(result))
```

### 3. Перегрузка: 11 аргументов

```vb
VAR result = GetPathArray3D(1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11)
UO.Print(CStr(result))
```

### 4. Перегрузка: 12 аргументов

```vb
VAR result = GetPathArray3D(1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 5)
UO.Print(CStr(result))
```

### 5. Перегрузка: 13 аргументов

```vb
VAR result = GetPathArray3D(1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 5, 13)
UO.Print(CStr(result))
```

### 6. Перегрузка: 14 аргументов

```vb
VAR result = GetPathArray3D(1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 5, 13, 14)
UO.Print(CStr(result))
```

### 7. Перегрузка: 15 аргументов

```vb
VAR result = GetPathArray3D(1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 5, 13, 14, 15)
UO.Print(CStr(result))
```

### 8. Явные аргументы и сохранение результата

```vb
VAR arg1 = 1 # startX
VAR arg2 = 2 # startY
VAR arg3 = 3 # startZ
VAR arg4 = 4 # finishX
VAR arg5 = 5 # finishY
VAR arg6 = 6 # finishZ
VAR arg7 = 7 # map
VAR arg8 = 8 # accuracyXY
VAR arg9 = 9 # accuracyZ
VAR arg10 = 10 # run
VAR result = GetPathArray3D(arg1, arg2, arg3, arg4, arg5, arg6, arg7, arg8, arg9, arg10)
UO.Print(CStr(result))
```

### 9. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR arg1 = 1 # startX
    VAR arg2 = 2 # startY
    VAR arg3 = 3 # startZ
    VAR arg4 = 4 # finishX
    VAR arg5 = 5 # finishY
    VAR arg6 = 6 # finishZ
    VAR arg7 = 7 # map
    VAR arg8 = 8 # accuracyXY
    VAR arg9 = 9 # accuracyZ
    VAR arg10 = 10 # run
    VAR result = GetPathArray3D(arg1, arg2, arg3, arg4, arg5, arg6, arg7, arg8, arg9, arg10)
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.NativeSubrutineDefinition.Call`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
return CompactGetPathArray3D(arguments);
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
