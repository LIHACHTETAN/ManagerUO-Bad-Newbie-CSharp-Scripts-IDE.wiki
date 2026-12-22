# UO.FollowAccuracyZ

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-followaccuracyz)

[Українська](API-UO-FollowAccuracyZ) · [English](EN-API-UO-FollowAccuracyZ) · [Русский](RU-API-UO-FollowAccuracyZ) · [Deutsch](DE-API-UO-FollowAccuracyZ) · [Français](FR-API-UO-FollowAccuracyZ) · [Italiano](IT-API-UO-FollowAccuracyZ) · [Español](ES-API-UO-FollowAccuracyZ) · [繁體中文](ZH-TW-API-UO-FollowAccuracyZ) · [日本語](JA-API-UO-FollowAccuracyZ) · [한국어](KO-API-UO-FollowAccuracyZ)

Reads or sets the maximum Z height difference for `Follow` by character or mobile ID.

```csharp
int UO.FollowAccuracyZ();
int UO.FollowAccuracyZ(int accuracyZ);
```

## Parameters

- `accuracyZ` — An integer from `0` to `255`. Use `0` to require the same height. The default is `16`.

## Return value

Call without arguments to read the tolerance. Call with an argument to set it and return the new value.

## Behavior

Later ID-based `Follow` routes in the same script execution use this tolerance. An active route keeps the value it started with. Coordinate-based `Follow` still uses an exact height for a numeric Z or any reachable height for `"all"`. The `distance` argument still controls X/Y tolerance.

To apply a new tolerance to the current target, set the value and call `UO.Follow(serial, distance, running)` once for the same ID. A value outside `0`–`255` raises a script error and leaves the previous tolerance in effect.

## Examples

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

To start `Follow` with a Z tolerance of 5, first select the character or mobile to follow.

```csharp
int serial = UO.LastTarget();
if (serial != 0)
{
    UO.FollowAccuracyZ(5);
    UO.Print($"Follow = {UO.Follow(serial, 1, true)}");
}
```

[UO.Follow](EN-API-UO-Follow) · [UO.FollowState](EN-API-UO-FollowState)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Command implementation

Source excerpt `InjectionApiUO.cs`.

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

- **Calls or uses** · `InjectionRuntimeState.FollowAccuracyZ` → `NativeFollowController.Start`

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
