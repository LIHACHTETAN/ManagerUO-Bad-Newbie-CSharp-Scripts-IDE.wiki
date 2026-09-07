# UO.MoveXYZ

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Команды движения](Runtime-API-12-Movement-Commands)

Перемещает к трёхмерной точке x,y,z. accuracyXY — допуск по горизонтали (0–20), accuracyZ — по высоте (0–255), running — режим бега. Возвращает 1 только при достижении обоих допусков. В расширенных формах timeout задаётся в мс, maxSteps ограничивает число шагов; 0 означает отсутствие дополнительного ограничения. Опущенные avoidMobiles/openDoors наследуются из runtime.

## Синтаксис

```text
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any, maxSteps:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any, maxSteps:Any, avoidMobiles:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any, maxSteps:Any, avoidMobiles:Any, openDoors:Any) -> Integer
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `x` | Координата; для команд движения/тайлов — игровая карта, для mouse/window — пиксели экрана. |
| `y` | Координата; для команд движения/тайлов — игровая карта, для mouse/window — пиксели экрана. |
| `z` | Координата; для команд движения/тайлов — игровая карта, для mouse/window — пиксели экрана. |
| `accuracyXY` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `accuracyZ` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `running` | Логический флаг: 0 — выключено, 1 — включено. Значение при пропуске зависит от перегрузки. |
| `timeout` | Время в миллисекундах, если в описании команды не указана другая единица. Проверяйте отдельно значение 0. |
| `maxSteps` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `avoidMobiles` | Логический флаг: 0 — выключено, 1 — включено. Значение при пропуске зависит от перегрузки. |
| `openDoors` | Логический флаг: 0 — выключено, 1 — включено. Значение при пропуске зависит от перегрузки. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Точная трёхмерная цель

```vb
VAR ok = UO.MoveXYZ(UO.GetX() + 3, UO.GetY(), UO.GetZ(), 0, 0, 0)
UO.Print(CStr(ok))
```

### 2. Допуск по высоте и тайм-аут

```vb
VAR ok = UO.MoveXYZ(UO.GetX() + 3, UO.GetY(), UO.GetZ(), 1, 5, 1, 5000)
UO.Print(CStr(ok))
```

### 3. Явные ограничения пути

```vb
VAR ok = UO.MoveXYZ(UO.GetX() + 3, UO.GetY(), UO.GetZ(), 0, 5, 0, 5000, 20, 1, 1)
UO.Print(CStr(ok))
```

### 4. Расширенная перегрузка: 10 аргументов

```vb
VAR arg1 = UO.GetX() # x
VAR arg2 = UO.GetY() # y
VAR arg3 = UO.GetZ() # z
VAR arg4 = 4 # accuracyXY
VAR arg5 = 5 # accuracyZ
VAR arg6 = 1 # running
VAR arg7 = 1000 # timeout
VAR arg8 = 8 # maxSteps
VAR arg9 = 9 # avoidMobiles
VAR arg10 = 10 # openDoors
VAR result = UO.MoveXYZ(arg1, arg2, arg3, arg4, arg5, arg6, arg7, arg8, arg9, arg10)
UO.Print(CStr(result))
```

### 5. Перегрузка: 7 аргументов

```vb
VAR result = UO.MoveXYZ(UO.GetX(), UO.GetY(), UO.GetZ(), 4, 5, 1, 1000)
UO.Print(CStr(result))
```

### 6. Перегрузка: 8 аргументов

```vb
VAR result = UO.MoveXYZ(UO.GetX(), UO.GetY(), UO.GetZ(), 4, 5, 1, 1000, 8)
UO.Print(CStr(result))
```

### 7. Перегрузка: 9 аргументов

```vb
VAR result = UO.MoveXYZ(UO.GetX(), UO.GetY(), UO.GetZ(), 4, 5, 1, 1000, 8, 9)
UO.Print(CStr(result))
```

### 8. Условие по полученному числу

```vb
VAR arg1 = UO.GetX() # x
VAR arg2 = UO.GetY() # y
VAR arg3 = UO.GetZ() # z
VAR arg4 = 4 # accuracyXY
VAR arg5 = 5 # accuracyZ
VAR arg6 = 1 # running
VAR result = UO.MoveXYZ(arg1, arg2, arg3, arg4, arg5, arg6)
# Пример порога; выберите подходящий смыслу команды.
IF result > 0 THEN
    UO.Print(CStr(result))
END IF
```

### 9. Результат через собственную функцию

```vb
FUNCTION ReadResult()
    VAR arg1 = UO.GetX() # x
    VAR arg2 = UO.GetY() # y
    VAR arg3 = UO.GetZ() # z
    VAR arg4 = 4 # accuracyXY
    VAR arg5 = 5 # accuracyZ
    VAR arg6 = 1 # running
    VAR result = UO.MoveXYZ(arg1, arg2, arg3, arg4, arg5, arg6)
    RETURN result
END FUNCTION
VAR answer = ReadResult()
UO.Print(CStr(answer))
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO.<Register>b__37_29`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
return new InjectionValue(CompactMoveXYZ(arguments));
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
