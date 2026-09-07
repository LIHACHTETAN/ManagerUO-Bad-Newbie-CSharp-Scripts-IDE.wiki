# UO.NewMoveXY

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Поиск маршрута](Runtime-API-25-Pathfinding)

Использует тот же поиск A*, что MoveXY, и возвращает 1 только при достижении точки с заданным допуском. Необязательный StepCallback — строка с именем процедуры/функции либо 0; вызывается после фактического изменения координат, возврат 0 останавливает движение. Дополнительные параметры: timeout в мс, maxSteps, maxDistance (0 — без дополнительного ограничения), AccuracyZ (по умолчанию 255), avoidMobiles и openDoors (если опущены, действуют настройки runtime), stopOnStuck (по умолчанию 0). Допуск XY ограничивается 0–20, Z — 0–255.

## Синтаксис

```text
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any, avoidMobiles:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any, avoidMobiles:Any, openDoors:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any, avoidMobiles:Any, openDoors:Any, stopOnStuck:Any) -> Integer
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `Xdst` | Координата; для команд движения/тайлов — игровая карта, для mouse/window — пиксели экрана. |
| `Ydst` | Координата; для команд движения/тайлов — игровая карта, для mouse/window — пиксели экрана. |
| `Optimized` | Boolean path/movement optimization flag; changes the runtime path strategy/heuristic where supported. |
| `Accuracy` | Allowed XY destination tolerance in tiles. |
| `Running` | Boolean movement flag. TRUE requests running steps where the client/server allow it. |
| `StepCallback` | Optional callback invoked after an actual XYZ movement change; returning FALSE stops the movement operation. |
| `timeout` | Время в миллисекундах, если в описании команды не указана другая единица. Проверяйте отдельно значение 0. |
| `maxSteps` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `maxDistance` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `AccuracyZ` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `avoidMobiles` | Логический флаг: 0 — выключено, 1 — включено. Значение при пропуске зависит от перегрузки. |
| `openDoors` | Логический флаг: 0 — выключено, 1 — включено. Значение при пропуске зависит от перегрузки. |
| `stopOnStuck` | Логический флаг: 0 — выключено, 1 — включено. Значение при пропуске зависит от перегрузки. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Обычная ходьба

```vb
VAR ok = UO.NewMoveXY(UO.GetX() + 3, UO.GetY(), 1, 0, 0)
UO.Print(CStr(ok))
```

### 2. Ограничить время и число шагов

```vb
# callback=0, timeout=5000 мс, maxSteps=20.
VAR ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), 1, 1, 1, 0, 5000, 20)
UO.Print(CStr(ok))
```

### 3. Явно включить двери и обход персонажей

```vb
# maxDistance=20, AccuracyZ=255, avoidMobiles=1, openDoors=1, stopOnStuck=1.
VAR ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), 1, 0, 1, 0, 5000, 30, 20, 255, 1, 1, 1)
UO.Print(CStr(ok))
```

### 4. Расширенная перегрузка: 13 аргументов

```vb
VAR arg1 = UO.GetX() # Xdst
VAR arg2 = UO.GetY() # Ydst
VAR arg3 = 1 # Optimized
VAR arg4 = 4 # Accuracy
VAR arg5 = 1 # Running
VAR arg6 = 0 # StepCallback
VAR arg7 = 1000 # timeout
VAR arg8 = 8 # maxSteps
VAR arg9 = 5 # maxDistance
VAR arg10 = 10 # AccuracyZ
VAR arg11 = 11 # avoidMobiles
VAR arg12 = 12 # openDoors
VAR arg13 = 13 # stopOnStuck
VAR result = UO.NewMoveXY(arg1, arg2, arg3, arg4, arg5, arg6, arg7, arg8, arg9, arg10, arg11, arg12, arg13)
UO.Print(CStr(result))
```

### 5. Перегрузка: 6 аргументов

```vb
VAR result = UO.NewMoveXY(UO.GetX(), UO.GetY(), 1, 4, 1, 0)
UO.Print(CStr(result))
```

### 6. Перегрузка: 7 аргументов

```vb
VAR result = UO.NewMoveXY(UO.GetX(), UO.GetY(), 1, 4, 1, 0, 1000)
UO.Print(CStr(result))
```

### 7. Перегрузка: 8 аргументов

```vb
VAR result = UO.NewMoveXY(UO.GetX(), UO.GetY(), 1, 4, 1, 0, 1000, 8)
UO.Print(CStr(result))
```

### 8. Перегрузка: 9 аргументов

```vb
VAR result = UO.NewMoveXY(UO.GetX(), UO.GetY(), 1, 4, 1, 0, 1000, 8, 5)
UO.Print(CStr(result))
```

### 9. Перегрузка: 10 аргументов

```vb
VAR result = UO.NewMoveXY(UO.GetX(), UO.GetY(), 1, 4, 1, 0, 1000, 8, 5, 10)
UO.Print(CStr(result))
```

### 10. Перегрузка: 11 аргументов

```vb
VAR result = UO.NewMoveXY(UO.GetX(), UO.GetY(), 1, 4, 1, 0, 1000, 8, 5, 10, 11)
UO.Print(CStr(result))
```

### 11. Перегрузка: 12 аргументов

```vb
VAR result = UO.NewMoveXY(UO.GetX(), UO.GetY(), 1, 4, 1, 0, 1000, 8, 5, 10, 11, 12)
UO.Print(CStr(result))
```

### 12. Условие по полученному числу

```vb
VAR arg1 = UO.GetX() # Xdst
VAR arg2 = UO.GetY() # Ydst
VAR arg3 = 1 # Optimized
VAR arg4 = 4 # Accuracy
VAR arg5 = 1 # Running
VAR result = UO.NewMoveXY(arg1, arg2, arg3, arg4, arg5)
# Пример порога; выберите подходящий смыслу команды.
IF result > 0 THEN
    UO.Print(CStr(result))
END IF
```

### 13. Результат через собственную функцию

```vb
FUNCTION ReadResult()
    VAR arg1 = UO.GetX() # Xdst
    VAR arg2 = UO.GetY() # Ydst
    VAR arg3 = 1 # Optimized
    VAR arg4 = 4 # Accuracy
    VAR arg5 = 1 # Running
    VAR result = UO.NewMoveXY(arg1, arg2, arg3, arg4, arg5)
    RETURN result
END FUNCTION
VAR answer = ReadResult()
UO.Print(CStr(answer))
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO.<Register>b__37_28`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
return new InjectionValue(CompactNewMoveXY(arguments));
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
