[Українська](API-UO-FollowState) · [Русский](RU-API-UO-FollowState) · [English](EN-API-UO-FollowState) · [Deutsch](DE-API-UO-FollowState) · [Français](FR-API-UO-FollowState) · [Italiano](IT-API-UO-FollowState) · [Español](ES-API-UO-FollowState) · [繁體中文](ZH-TW-API-UO-FollowState) · [日本語](JA-API-UO-FollowState) · [한국어](KO-API-UO-FollowState)

# UO.FollowState

[Internal functions and their source](EN-Runtime-Movement-Internals#follow-state)

[UO API](EN-Runtime-API-Alphabetical-Index) · [UO.Follow](EN-UO-Topic-movement#uo-follow)

Returns the state of the Follow route owned by the current script run.

## C# signature

```csharp
int UO.FollowState();
```

## Parameters

This command takes no parameters.

## Return value

- `0` — The current script run has no active Follow route.
- `1` — Follow is active. The engine may still be planning the route or waiting for movement.
- `2` — The engine is routing around a hidden obstacle on the current Follow route.

Rebuilding a route after 2 seconds of readiness without queuing a step stays in state `1`. State `2` indicates recovery around a hidden obstacle.

The command only reads the state of the current script run. If it returns 0, check your position separately to confirm arrival.

## Standalone C# scripts

Save either of the first two examples as a separate `.csx` file and run it in the IDE.

### 1. Print the current state

```csharp
UO.Print("FollowState = " + UO.FollowState());
```

### 2. Start a route and read its state

Start Follow once for the destination. Use UO.FollowState() to observe the route, including a detour around a hidden obstacle.

```csharp
if (UO.Follow(1430, 1660, "all", 1, false) == 0)
{
    UO.Print("Follow request was rejected.");
    return;
}

int previous = 0;
for (int state = UO.FollowState(); state != 0; state = UO.FollowState())
{
    if (state == 2 && previous != 2)
        UO.Print("Hidden obstacle detour is active.");

    previous = state;
    UO.Wait(100);
}

UO.Print("Follow has ended. Check your position to confirm arrival.");
```

### 3. Stop following and read the state

Call UO.Follow(0) to stop following, then read the state with UO.FollowState().

```csharp
if (UO.FollowState() != 0)
    UO.Follow(0);
```

## Related commands

- [UO.Follow](EN-UO-Topic-movement#uo-follow)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Command implementation

Source excerpt `InjectionApiUO.cs`.

```csharp INTERNALIMPLEMENTATION
            metadata.Add(new NativeSubrutineDefinition("UO.FollowState", 0,
                _ => new InjectionValue(bridge is IApiFollowStateBridge follow ? follow.FollowState() : 0),
                Array.Empty<string>(),
                new[] { "BRIDGE CONTRACT -> IApiFollowStateBridge.FollowState",
                    "RESULT -> 0 if no owned follow is active, 1 while active, 2 during hidden obstacle recovery" },
                InjectionValueKind.Integer));
```

- **Calls or uses** · [`ClassicUOInjectionApiBridge.FollowState`](EN-Runtime-Movement-Internals#follow-bridge) → [`BadNewbieInjectionManager.GetFollowState`](EN-Runtime-Movement-Internals#follow-manager) → [`NativeFollowController.GetState`](EN-Runtime-Movement-Internals#follow-state)

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
