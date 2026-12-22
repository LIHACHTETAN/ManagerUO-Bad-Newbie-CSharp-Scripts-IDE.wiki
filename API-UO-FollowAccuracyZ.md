# UO.FollowAccuracyZ

[Код точки входу](Runtime-Entry-Points#entry-uo-followaccuracyz)

[Українська](API-UO-FollowAccuracyZ) · [English](EN-API-UO-FollowAccuracyZ) · [Русский](RU-API-UO-FollowAccuracyZ) · [Deutsch](DE-API-UO-FollowAccuracyZ) · [Français](FR-API-UO-FollowAccuracyZ) · [Italiano](IT-API-UO-FollowAccuracyZ) · [Español](ES-API-UO-FollowAccuracyZ) · [繁體中文](ZH-TW-API-UO-FollowAccuracyZ) · [日本語](JA-API-UO-FollowAccuracyZ) · [한국어](KO-API-UO-FollowAccuracyZ)

Читає або задає максимальну різницю висоти Z для `Follow` за ID персонажа чи моба.

```csharp
int UO.FollowAccuracyZ();
int UO.FollowAccuracyZ(int accuracyZ);
```

## Параметри

- `accuracyZ` — Ціле число від `0` до `255`. Значення `0` вимагає однакової висоти. Початкове значення — `16`.

## Повернене значення

Без аргументів команда читає допуск. Виклик з аргументом задає допуск і повертає встановлене значення.

## Поведінка

Допуск використовується під час наступних запусків `Follow` за ID у цьому виконанні скрипту. Маршрут, який уже запущено, зберігає свій допуск. Для `Follow` за координатами числова Z означає точну висоту, а `"all"` дозволяє будь-яку прохідну висоту. Параметр `distance` і далі визначає допуск по X/Y.

Щоб застосувати новий допуск до поточної цілі, після зміни викличте `UO.Follow(serial, distance, running)` один раз для того самого ID. Значення поза діапазоном `0`–`255` спричиняє помилку скрипту. Попередній допуск зберігається.

## Приклади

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

Щоб запустити `Follow` із допуском Z = 5, спочатку виберіть персонажа чи моба, за яким потрібно йти.

```csharp
int serial = UO.LastTarget();
if (serial != 0)
{
    UO.FollowAccuracyZ(5);
    UO.Print($"Follow = {UO.Follow(serial, 1, true)}");
}
```

[UO.Follow](API-UO-Follow) · [UO.FollowState](API-UO-FollowState)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Реалізація команди

Фрагмент вихідного коду `InjectionApiUO.cs`.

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

- **Викликає або використовує** · `InjectionRuntimeState.FollowAccuracyZ` → `NativeFollowController.Start`

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
