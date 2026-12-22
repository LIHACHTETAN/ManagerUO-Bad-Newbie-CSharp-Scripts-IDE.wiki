# UO.FollowAccuracyZ

[Код точки входа](RU-Runtime-Entry-Points#entry-uo-followaccuracyz)

[Українська](API-UO-FollowAccuracyZ) · [English](EN-API-UO-FollowAccuracyZ) · [Русский](RU-API-UO-FollowAccuracyZ) · [Deutsch](DE-API-UO-FollowAccuracyZ) · [Français](FR-API-UO-FollowAccuracyZ) · [Italiano](IT-API-UO-FollowAccuracyZ) · [Español](ES-API-UO-FollowAccuracyZ) · [繁體中文](ZH-TW-API-UO-FollowAccuracyZ) · [日本語](JA-API-UO-FollowAccuracyZ) · [한국어](KO-API-UO-FollowAccuracyZ)

Читает или задаёт максимальную разницу высот Z для `Follow` по ID персонажа или моба.

```csharp
int UO.FollowAccuracyZ();
int UO.FollowAccuracyZ(int accuracyZ);
```

## Параметры

- `accuracyZ` — Целое число от `0` до `255`. Значение `0` требует одинаковой высоты. Начальное значение — `16`.

## Возвращаемое значение

Вызов без аргументов читает допуск. Вызов с аргументом задаёт допуск и возвращает установленное значение.

## Поведение

Допуск используется при следующих запусках `Follow` по ID в том же выполнении скрипта. Уже запущенный маршрут сохраняет свой допуск. Для `Follow` по координатам числовая Z задаёт точную высоту, а `"all"` разрешает любую проходимую высоту. Аргумент `distance` по-прежнему задаёт допуск по X/Y.

Чтобы применить новый допуск к текущей цели, измените значение и один раз вызовите `UO.Follow(serial, distance, running)` для того же ID. Значение вне диапазона `0`–`255` приводит к ошибке скрипта. Прежний допуск сохраняется.

## Примеры

```csharp
// Read and temporarily set the maximum Z difference for Follow by ID.
int savedAccuracyZ = UO.FollowAccuracyZ();
try
{
    UO.Print($"FollowAccuracyZ = {UO.FollowAccuracyZ(5)}");
}
finally
{
    UO.FollowAccuracyZ(savedAccuracyZ);
}
```

Чтобы запустить `Follow` с допуском Z = 5, сначала выберите персонажа или моба, за которым нужно идти.

```csharp
int serial = UO.LastTarget();
if (serial != 0)
{
    UO.FollowAccuracyZ(5);
    UO.Print($"Follow = {UO.Follow(serial, 1, true)}");
}
```

[UO.Follow](RU-API-UO-Follow) · [UO.FollowState](RU-API-UO-FollowState)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Реализация команды

Фрагмент исходного кода `InjectionApiUO.cs`.

```csharp INTERNALIMPLEMENTATION
            metadata.Add(new NativeSubrutineDefinition("UO.FollowAccuracyZ", 0,
                _ => new InjectionValue(state.FollowAccuracyZ), Array.Empty<string>(),
                new[] { "STATE -> InjectionRuntimeState.FollowAccuracyZ; default 16" },
                InjectionValueKind.Integer));
            metadata.Add(new NativeSubrutineDefinition("UO.FollowAccuracyZ", 1,
                values =>
                {
                    if (values[0].Kind != InjectionValueKind.Integer || values[0].Integer is < 0 or > 255)
                        throw new NativeSubrutineException("UO.FollowAccuracyZ requires an integer from 0 to 255.");
                    state.FollowAccuracyZ = values[0].Integer;
                    return new InjectionValue(state.FollowAccuracyZ);
                }, new[] { "accuracyZ" },
                new[] { "STATE -> InjectionRuntimeState.FollowAccuracyZ; applies to the next Follow by target ID" },
                InjectionValueKind.Integer));
```

- **Вызывает или использует** · `InjectionRuntimeState.FollowAccuracyZ` → `NativeFollowController.Start`

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
