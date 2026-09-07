# UO.MoveXY

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Команды движения](Runtime-API-12-Movement-Commands)

Перемещает персонажа к Xdst,Ydst с текущей высотой и допуском Accuracy. Возвращает 1 только при достижении конечного допуска, иначе 0. Optimized включает проверку четырёх следующих клеток маршрута; без него проверяется ближайшая. Используется заранее рассчитанный A* с перепланированием при изменении препятствий. Accuracy ограничивается 0–20 клетками, Running преобразуется к логическому значению. Это отдельный механизм от ползунков ручного обхода мышью.

## Синтаксис

```text
UO.MoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any) -> Any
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

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Дойти до точки с точным допуском

```vb
# Пример цели на 3 клетки восточнее.
VAR ok = UO.MoveXY(UO.GetX() + 3, UO.GetY(), 1, 0, 0)
UO.Print(CStr(ok))
```

### 2. Бежать с допуском 1 клетка

```vb
VAR ok = UO.MoveXY(UO.GetX() + 5, UO.GetY(), 1, 1, 1)
UO.Print(CStr(ok))
```

### 3. Обработать недостижимую цель

```vb
VAR ok = UO.MoveXY(UO.GetX() + 3, UO.GetY(), 0, 0, 0)
IF ok = 0 THEN
    UO.Print('Destination was not reached')
END IF
```

### 4. Явные аргументы и сохранение результата

```vb
VAR arg1 = UO.GetX() # Xdst
VAR arg2 = UO.GetY() # Ydst
VAR arg3 = 1 # Optimized
VAR arg4 = 4 # Accuracy
VAR arg5 = 1 # Running
VAR result = UO.MoveXY(arg1, arg2, arg3, arg4, arg5)
UO.Print(CStr(result))
```

### 5. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR arg1 = UO.GetX() # Xdst
    VAR arg2 = UO.GetY() # Ydst
    VAR arg3 = 1 # Optimized
    VAR arg4 = 4 # Accuracy
    VAR arg5 = 1 # Running
    VAR result = UO.MoveXY(arg1, arg2, arg3, arg4, arg5)
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
return new InjectionValue(MoveTo(Arg(0), Arg(1), bridge.GetZ(bridge.Self), Arg(3), Arg(4) != 0, 255, Arg(2) != 0));
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
