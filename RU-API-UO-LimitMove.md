[Українська](API-UO-LimitMove) · [Русский](RU-API-UO-LimitMove) · [English](EN-API-UO-LimitMove) · [Deutsch](DE-API-UO-LimitMove) · [Français](FR-API-UO-LimitMove) · [Italiano](IT-API-UO-LimitMove) · [Español](ES-API-UO-LimitMove) · [繁體中文](ZH-TW-API-UO-LimitMove) · [日本語](JA-API-UO-LimitMove) · [한국어](KO-API-UO-LimitMove)

# UO.LimitMove

[Код точки входа](RU-Runtime-Entry-Points#entry-uo-limitmove)

```csharp
int UO.LimitMove();
int UO.LimitMove(object? distance);
```

UO.LimitMove() возвращает максимальное расстояние до цели в клетках; UO.LimitMove(distance) меняет его и возвращает новое значение. Начальное значение — 2000. Ноль снимает предел дальности; отрицательное значение вызывает ошибку и сохраняет прежнюю настройку.

Расстояние вычисляется как max(abs(targetX-startX), abs(targetY-startY)). Это расстояние до указанной цели, а не длина пути с обходом препятствий. Дополнительные явно заданные maxDistance, maxSteps и timeout продолжают действовать.

Предел применяется к MoveXY, MoveXYZ, Follow и GetPathArray/GetPathArray3D, а также к движению через карту Manager. Поиск читает карту независимо от графического окна; без активной игровой сессии персонаж не двигается. Снятый предел не разрешает проходить стены или переходить на другую карту.

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

## Примеры

```csharp
int previousLimit = UO.LimitMove();
UO.LimitMove(2000);
UO.Print(UO.LimitMove().ToString());
```


```csharp
int previousLimit = UO.LimitMove();
try
{
    UO.LimitMove(6000);
    var route = UO.GetPathArray(5000, 1500, true, 1);
    UO.Print(route.Length.ToString());
}
finally
{
    UO.LimitMove(previousLimit);
}
```

## Внутренние подпрограммы

`InjectionRuntimeState.LimitMove` → `InjectionApiUO.MoveToCanonical` / `BuildPortablePath` → `ClassicUOInjectionApiBridge.MoveTo` → `Pathfinder.WalkTo`. `NativeFollowController` / `WorldMapController` → `Pathfinder.WalkTo`.

Дальность задаёт UO.LimitMove: по умолчанию 2000, 0 — без предела. Скрытых границ 4096 шагов/узлов и 10000 узлов нет. Работа разбита на порции с возможностью Stop. GetPathArray учитывает числовой порог moveThroughNPC и настройку moveOpenDoor.


```csharp
int savedLimit = UO.LimitMove();
try
{
    int applied = ApplyLimit(6000);
    UO.Print(applied.ToString());
}
finally { UO.LimitMove(savedLimit); }

int ApplyLimit(int distance)
{
    if (distance < 0) throw new ArgumentOutOfRangeException(nameof(distance));
    return UO.LimitMove(distance);
}
```

```csharp
UO.Print(new MovementLimits(UO).Current().ToString());

class MovementLimits(ClassicUO.CSharp.CSharpGameApi api)
{
    public int Current() => api.LimitMove();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Реализация команды

Фрагмент исходного кода `InjectionApiUO.cs`.

```csharp INTERNALIMPLEMENTATION
            for (int arity = 0; arity <= 1; arity++)
            {
                int count = arity;
                metadata.Add(new NativeSubrutineDefinition("UO.LimitMove", count,
                    values =>
                    {
                        if (count != 0)
                        {
                            int limit = NumberConversions.ToInt(values[0]);
                            if (limit < 0) throw new NativeSubrutineException("UO.LimitMove requires a non-negative tile distance; 0 means unlimited.");
                            state.LimitMove = limit;
                        }
                        return new InjectionValue(state.LimitMove);
                    }, count == 0 ? Array.Empty<string>() : new[] { "distance" },
                    new[] { "STATE -> InjectionRuntimeState.LimitMove; default 2000; 0 disables the distance bound",
                        "RESULT -> current maximum Chebyshev distance to a movement/pathfinding destination" }, InjectionValueKind.Integer));
            }
```

- **Вызывает или использует** · `InjectionRuntimeState.LimitMove` → `InjectionApiUO.MoveToCanonical` → `NativeFollowController.Start` → `NativeFollowController.StartAt` → `Pathfinder.WalkTo`

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
