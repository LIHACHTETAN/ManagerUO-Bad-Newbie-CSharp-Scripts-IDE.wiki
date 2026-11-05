[Українська](UO-Topic-gameplay-settings) · [English](EN-UO-Topic-gameplay-settings) · [Русский](RU-UO-Topic-gameplay-settings) · [Deutsch](DE-UO-Topic-gameplay-settings) · [Français](FR-UO-Topic-gameplay-settings) · [Italiano](IT-UO-Topic-gameplay-settings) · [Español](ES-UO-Topic-gameplay-settings) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings) · [日本語](JA-UO-Topic-gameplay-settings) · [한국어](KO-UO-Topic-gameplay-settings)

# Execution state and gameplay settings — 1

[Home](EN-Home) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Execution state and gameplay settings](EN-Script-Gameplay-Settings)

[1](EN-UO-Topic-gameplay-settings) · [2](EN-UO-Topic-gameplay-settings-Part-2) · [3](EN-UO-Topic-gameplay-settings-Part-3)

- [UO.AutoCloseDoorDelayMs](#uoautoclosedoordelayms) — door-close delay.
- [UO.AutoCloseDoors](#uoautoclosedoors) — closing doors behind the player.
- [UO.AutoNavigateAroundObstacles](#uoautonavigatearoundobstacles) — obstacle avoidance for Step commands.
- [UO.ObstacleLookAhead](#uoobstaclelookahead) — route look-ahead.
- [UO.ObstacleScanDistance](#uoobstaclescandistance) — lateral detour budget.
- [UO.ViewRange](#uoviewrange) — requested visibility range.
- [UO.IgnoreDistanceCheck](#uoignoredistancecheck) — skipping the local distance check.
- [UO.IgnoreStaminaCheck](#uoignorestaminacheck) — skipping the local stamina threshold.
- [UO.YokoPauseScriptsOnDisconnect](#uoyokopausescriptsondisconnect) — pause after connection loss.
- [UO.YokoSingleProcedureExecution](#uoyokosingleprocedureexecution) — single-procedure admission.
- [UO.YokoSingleProcedurePerFile](#uoyokosingleprocedureperfile) — serial procedures from one file.

---

<a name="uo-autoclosedoordelayms"></a>
## UO.AutoCloseDoorDelayMs

[Українська](UO-Topic-gameplay-settings#uoautoclosedoordelayms) · [English](EN-UO-Topic-gameplay-settings#uoautoclosedoordelayms) · [Русский](RU-UO-Topic-gameplay-settings#uoautoclosedoordelayms) · [Deutsch](DE-UO-Topic-gameplay-settings#uoautoclosedoordelayms) · [Français](FR-UO-Topic-gameplay-settings#uoautoclosedoordelayms) · [Italiano](IT-UO-Topic-gameplay-settings#uoautoclosedoordelayms) · [Español](ES-UO-Topic-gameplay-settings#uoautoclosedoordelayms) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoautoclosedoordelayms) · [日本語](JA-UO-Topic-gameplay-settings#uoautoclosedoordelayms) · [한국어](KO-UO-Topic-gameplay-settings#uoautoclosedoordelayms)

<a name="uo-autoclosedoordelayms-signatures"></a>
### C# signatures

```csharp
int UO.AutoCloseDoorDelayMs();
void UO.AutoCloseDoorDelayMs(int value);
```

<a name="uo-autoclosedoordelayms-purpose"></a>
### Purpose

Read without arguments; change with one argument — door-close delay.

<a name="uo-autoclosedoordelayms-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `int` | door-close delay. milliseconds. The value is clamped to 0…5000. |

No parameters. → getter.

<a name="uo-autoclosedoordelayms-returns"></a>
### Return value

`int` — The current value; reading does not start an action. The setter returns void.

Default: `0`.

<a name="uo-autoclosedoordelayms-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="uo-autoclosedoordelayms-behavior"></a>
### Actual behavior

The controller records a traversed door and its owner’s settings. Closing targets only an observed open door from a reachable position; Stop cancels pending actions. The delay does not change server rules.

`InjectionRuntimeState.AutoCloseDoorDelayMs → PendingAutoCloseDoor owner → PlayerMobile.TryCloseTrackedDoor`.

<a name="uo-autoclosedoordelayms-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
int current = UO.AutoCloseDoorDelayMs();
UO.Print("AutoCloseDoorDelayMs: " + current);
```

```csharp
UO.AutoCloseDoorDelayMs(7000);
int applied = UO.AutoCloseDoorDelayMs();
UO.Print("Clamped delay: " + applied);
```

<a name="uo-autoclosedoordelayms-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoCloseDoorDelayMs
,AutoCloseDoorDelayMs 250
```

<a name="uo-autoclosedoordelayms-related"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.AutoCloseDoors](EN-UO-Topic-gameplay-settings#uoautoclosedoors)

---

<a name="uo-autoclosedoors"></a>
## UO.AutoCloseDoors

[Українська](UO-Topic-gameplay-settings#uoautoclosedoors) · [English](EN-UO-Topic-gameplay-settings#uoautoclosedoors) · [Русский](RU-UO-Topic-gameplay-settings#uoautoclosedoors) · [Deutsch](DE-UO-Topic-gameplay-settings#uoautoclosedoors) · [Français](FR-UO-Topic-gameplay-settings#uoautoclosedoors) · [Italiano](IT-UO-Topic-gameplay-settings#uoautoclosedoors) · [Español](ES-UO-Topic-gameplay-settings#uoautoclosedoors) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoautoclosedoors) · [日本語](JA-UO-Topic-gameplay-settings#uoautoclosedoors) · [한국어](KO-UO-Topic-gameplay-settings#uoautoclosedoors)

<a name="uo-autoclosedoors-signatures"></a>
### C# signatures

```csharp
bool UO.AutoCloseDoors();
void UO.AutoCloseDoors(bool value);
```

<a name="uo-autoclosedoors-purpose"></a>
### Purpose

Read without arguments; change with one argument — closing doors behind the player.

<a name="uo-autoclosedoors-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `bool` | `true` enables the named policy; `false` disables it. |

No parameters. → getter.

<a name="uo-autoclosedoors-returns"></a>
### Return value

`bool` — The current value; reading does not start an action. The setter returns void.

Default: `false`.

<a name="uo-autoclosedoors-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="uo-autoclosedoors-behavior"></a>
### Actual behavior

The controller records a traversed door and its owner’s settings. Closing targets only an observed open door from a reachable position; Stop cancels pending actions. The delay does not change server rules.

`PlayerMobile.TrackDoorForAutoClose / UpdateTrackedDoorMovement / TryCloseTrackedDoor`.

<a name="uo-autoclosedoors-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
bool current = UO.AutoCloseDoors();
UO.Print("AutoCloseDoors: " + current);
```

```csharp
UO.AutoCloseDoors(true);
UO.AutoCloseDoorDelayMs(250);
UO.Print("Doors close behind this script after " + UO.AutoCloseDoorDelayMs() + " ms.");
```

<a name="uo-autoclosedoors-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoCloseDoors
,AutoCloseDoors true
```

<a name="uo-autoclosedoors-related"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.AutoCloseDoorDelayMs](EN-UO-Topic-gameplay-settings#uoautoclosedoordelayms)

---

<a name="uo-autonavigatearoundobstacles"></a>
## UO.AutoNavigateAroundObstacles

[Українська](UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) · [English](EN-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) · [Русский](RU-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) · [Deutsch](DE-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) · [Français](FR-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) · [Italiano](IT-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) · [Español](ES-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) · [日本語](JA-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) · [한국어](KO-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles)

<a name="uo-autonavigatearoundobstacles-signatures"></a>
### C# signatures

```csharp
bool UO.AutoNavigateAroundObstacles();
void UO.AutoNavigateAroundObstacles(bool value);
```

<a name="uo-autonavigatearoundobstacles-purpose"></a>
### Purpose

Read without arguments; change with one argument — obstacle avoidance for Step commands.

<a name="uo-autonavigatearoundobstacles-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `bool` | `true` enables the named policy; `false` disables it. |

No parameters. → getter.

<a name="uo-autonavigatearoundobstacles-returns"></a>
### Return value

`bool` — The current value; reading does not start an action. The setter returns void.

Default: `false`.

<a name="uo-autonavigatearoundobstacles-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="uo-autonavigatearoundobstacles-behavior"></a>
### Actual behavior

Step commands use the local settings of the bounded obstacle planner. Searches run in small slices; budget 0 disables detour search. The next tile is checked even with look-ahead=0. Existing MoveTo routes have their own explicit parameters.

`ClassicUOInjectionApiBridge.SelectScriptStep → BackNewbieObstaclePlanner.BeginAhead / Advance`.

<a name="uo-autonavigatearoundobstacles-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
bool current = UO.AutoNavigateAroundObstacles();
UO.Print("AutoNavigateAroundObstacles: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleScanDistance(3);
UO.ObstacleLookAhead(4);
UO.Print("Step result: " + UO.Step(0, false));
```

<a name="uo-autonavigatearoundobstacles-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoNavigateAroundObstacles
,AutoNavigateAroundObstacles true
```

<a name="uo-autonavigatearoundobstacles-related"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.ObstacleScanDistance](EN-UO-Topic-gameplay-settings#uoobstaclescandistance) · [UO.ObstacleLookAhead](EN-UO-Topic-gameplay-settings#uoobstaclelookahead)

---

<a name="uo-obstaclelookahead"></a>
## UO.ObstacleLookAhead

[Українська](UO-Topic-gameplay-settings#uoobstaclelookahead) · [English](EN-UO-Topic-gameplay-settings#uoobstaclelookahead) · [Русский](RU-UO-Topic-gameplay-settings#uoobstaclelookahead) · [Deutsch](DE-UO-Topic-gameplay-settings#uoobstaclelookahead) · [Français](FR-UO-Topic-gameplay-settings#uoobstaclelookahead) · [Italiano](IT-UO-Topic-gameplay-settings#uoobstaclelookahead) · [Español](ES-UO-Topic-gameplay-settings#uoobstaclelookahead) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoobstaclelookahead) · [日本語](JA-UO-Topic-gameplay-settings#uoobstaclelookahead) · [한국어](KO-UO-Topic-gameplay-settings#uoobstaclelookahead)

<a name="uo-obstaclelookahead-signatures"></a>
### C# signatures

```csharp
int UO.ObstacleLookAhead();
void UO.ObstacleLookAhead(int value);
```

<a name="uo-obstaclelookahead-purpose"></a>
### Purpose

Read without arguments; change with one argument — route look-ahead.

<a name="uo-obstaclelookahead-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `int` | route look-ahead. world tiles. The value is clamped to 0…5. |

No parameters. → getter.

<a name="uo-obstaclelookahead-returns"></a>
### Return value

`int` — The current value; reading does not start an action. The setter returns void.

Default: `3`.

<a name="uo-obstaclelookahead-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="uo-obstaclelookahead-behavior"></a>
### Actual behavior

Step commands use the local settings of the bounded obstacle planner. Searches run in small slices; budget 0 disables detour search. The next tile is checked even with look-ahead=0. Existing MoveTo routes have their own explicit parameters.

`InjectionRuntimeState.ObstacleLookAhead → BackNewbieNavigationRoute.IsClearAhead`.

<a name="uo-obstaclelookahead-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
int current = UO.ObstacleLookAhead();
UO.Print("ObstacleLookAhead: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleLookAhead(5);
UO.Print("Look-ahead: " + UO.ObstacleLookAhead());
UO.Print("Step result: " + UO.Step(2, false));
```

<a name="uo-obstaclelookahead-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,ObstacleLookAhead
,ObstacleLookAhead 5
```

<a name="uo-obstaclelookahead-related"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.AutoNavigateAroundObstacles](EN-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) · [UO.ObstacleScanDistance](EN-UO-Topic-gameplay-settings#uoobstaclescandistance)

---

<a name="uo-obstaclescandistance"></a>
## UO.ObstacleScanDistance

[Українська](UO-Topic-gameplay-settings#uoobstaclescandistance) · [English](EN-UO-Topic-gameplay-settings#uoobstaclescandistance) · [Русский](RU-UO-Topic-gameplay-settings#uoobstaclescandistance) · [Deutsch](DE-UO-Topic-gameplay-settings#uoobstaclescandistance) · [Français](FR-UO-Topic-gameplay-settings#uoobstaclescandistance) · [Italiano](IT-UO-Topic-gameplay-settings#uoobstaclescandistance) · [Español](ES-UO-Topic-gameplay-settings#uoobstaclescandistance) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoobstaclescandistance) · [日本語](JA-UO-Topic-gameplay-settings#uoobstaclescandistance) · [한국어](KO-UO-Topic-gameplay-settings#uoobstaclescandistance)

<a name="uo-obstaclescandistance-signatures"></a>
### C# signatures

```csharp
int UO.ObstacleScanDistance();
void UO.ObstacleScanDistance(int value);
```

<a name="uo-obstaclescandistance-purpose"></a>
### Purpose

Read without arguments; change with one argument — lateral detour budget.

<a name="uo-obstaclescandistance-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `int` | lateral detour budget. world tiles. The value is clamped to 0…5. |

No parameters. → getter.

<a name="uo-obstaclescandistance-returns"></a>
### Return value

`int` — The current value; reading does not start an action. The setter returns void.

Default: `2`.

<a name="uo-obstaclescandistance-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="uo-obstaclescandistance-behavior"></a>
### Actual behavior

Step commands use the local settings of the bounded obstacle planner. Searches run in small slices; budget 0 disables detour search. The next tile is checked even with look-ahead=0. Existing MoveTo routes have their own explicit parameters.

`InjectionRuntimeState.ObstacleScanDistance → bounded Step detour planner`.

<a name="uo-obstaclescandistance-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
int current = UO.ObstacleScanDistance();
UO.Print("ObstacleScanDistance: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleScanDistance(0);
UO.Print("No detour search: " + UO.ObstacleScanDistance());
UO.ObstacleScanDistance(3);
UO.Print("Lateral budget: " + UO.ObstacleScanDistance());
```

<a name="uo-obstaclescandistance-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,ObstacleScanDistance
,ObstacleScanDistance 3
```

<a name="uo-obstaclescandistance-related"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.AutoNavigateAroundObstacles](EN-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) · [UO.ObstacleLookAhead](EN-UO-Topic-gameplay-settings#uoobstaclelookahead)

---

<a name="uo-viewrange"></a>
## UO.ViewRange

[Українська](UO-Topic-gameplay-settings#uoviewrange) · [English](EN-UO-Topic-gameplay-settings#uoviewrange) · [Русский](RU-UO-Topic-gameplay-settings#uoviewrange) · [Deutsch](DE-UO-Topic-gameplay-settings#uoviewrange) · [Français](FR-UO-Topic-gameplay-settings#uoviewrange) · [Italiano](IT-UO-Topic-gameplay-settings#uoviewrange) · [Español](ES-UO-Topic-gameplay-settings#uoviewrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoviewrange) · [日本語](JA-UO-Topic-gameplay-settings#uoviewrange) · [한국어](KO-UO-Topic-gameplay-settings#uoviewrange)

<a name="uo-viewrange-signatures"></a>
### C# signatures

```csharp
int UO.ViewRange();
void UO.ViewRange(int value);
```

<a name="uo-viewrange-purpose"></a>
### Purpose

Read without arguments; change with one argument — requested visibility range.

<a name="uo-viewrange-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `int` | requested visibility range. world tiles. The value is clamped to 5…24. |

No parameters. → getter.

<a name="uo-viewrange-returns"></a>
### Return value

`int` — The current value; reading does not start an action. The setter returns void.

Default: `18`.

<a name="uo-viewrange-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="uo-viewrange-behavior"></a>
### Actual behavior

The client sends a `0xC8` range request: the maximum of GUI range, active script ranges and explicitly configured chat range. Finishing an owner releases its request. The server ACK caps retained objects without rewriting GUI/script requests. `FindDistance` is separate.

`YokoGameplayContexts.RefreshSessionViewRange → Send_ClientViewRange (0xC8) → World.EffectiveObjectViewRange`.

<a name="uo-viewrange-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
int current = UO.ViewRange();
UO.Print("ViewRange: " + current);
```

```csharp
UO.FindDistance(7);
UO.ViewRange(22);
UO.Print("Visibility: " + UO.ViewRange());
UO.Print("Find distance is separate: " + UO.FindDistance());
UO.Wait(2500);
```

<a name="uo-viewrange-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,ViewRange
,ViewRange 22
```

<a name="uo-viewrange-related"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings)

---

<a name="uo-ignoredistancecheck"></a>
## UO.IgnoreDistanceCheck

[Українська](UO-Topic-gameplay-settings#uoignoredistancecheck) · [English](EN-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Русский](RU-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Français](FR-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Italiano](IT-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Español](ES-UO-Topic-gameplay-settings#uoignoredistancecheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoignoredistancecheck) · [日本語](JA-UO-Topic-gameplay-settings#uoignoredistancecheck) · [한국어](KO-UO-Topic-gameplay-settings#uoignoredistancecheck)

<a name="uo-ignoredistancecheck-signatures"></a>
### C# signatures

```csharp
bool UO.IgnoreDistanceCheck();
void UO.IgnoreDistanceCheck(bool value);
```

<a name="uo-ignoredistancecheck-purpose"></a>
### Purpose

Read without arguments; change with one argument — skipping the local distance check.

<a name="uo-ignoredistancecheck-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `bool` | `true` enables the named policy; `false` disables it. |

No parameters. → getter.

<a name="uo-ignoredistancecheck-returns"></a>
### Return value

`bool` — The current value; reading does not start an action. The setter returns void.

Default: `false`.

<a name="uo-ignoredistancecheck-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="uo-ignoredistancecheck-behavior"></a>
### Actual behavior

The flag skips the corresponding local pickup/drag and Follow distance checks. It does not load unknown objects; the separate `DropCheckCoord` setting and server checks remain active.

`InjectionRuntimeState.IgnoreDistanceCheck → GameActions.PickUp / NativeFollowController`.

<a name="uo-ignoredistancecheck-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
bool current = UO.IgnoreDistanceCheck();
UO.Print("IgnoreDistanceCheck: " + current);
```

```csharp
bool previous = UO.IgnoreDistanceCheck();
UO.IgnoreDistanceCheck(true);
UO.Print("Local distance override: " + UO.IgnoreDistanceCheck());
UO.IgnoreDistanceCheck(previous);
```

<a name="uo-ignoredistancecheck-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,IgnoreDistanceCheck
,IgnoreDistanceCheck true
```

<a name="uo-ignoredistancecheck-related"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings)

---

<a name="uo-ignorestaminacheck"></a>
## UO.IgnoreStaminaCheck

[Українська](UO-Topic-gameplay-settings#uoignorestaminacheck) · [English](EN-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Русский](RU-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Français](FR-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Italiano](IT-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Español](ES-UO-Topic-gameplay-settings#uoignorestaminacheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoignorestaminacheck) · [日本語](JA-UO-Topic-gameplay-settings#uoignorestaminacheck) · [한국어](KO-UO-Topic-gameplay-settings#uoignorestaminacheck)

<a name="uo-ignorestaminacheck-signatures"></a>
### C# signatures

```csharp
bool UO.IgnoreStaminaCheck();
void UO.IgnoreStaminaCheck(bool value);
```

<a name="uo-ignorestaminacheck-purpose"></a>
### Purpose

Read without arguments; change with one argument — skipping the local stamina threshold.

<a name="uo-ignorestaminacheck-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `bool` | `true` enables the named policy; `false` disables it. |

No parameters. → getter.

<a name="uo-ignorestaminacheck-returns"></a>
### Return value

`bool` — The current value; reading does not start an action. The setter returns void.

Default: `true`.

<a name="uo-ignorestaminacheck-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="uo-ignorestaminacheck-behavior"></a>
### Actual behavior

For this run, true sets `moveCheckStamina=0`, false sets 1. Character passage uses the separate `moveThroughNPC` threshold; its explicit value is not replaced by GUI IgnoreStamina. The server can reject movement.

`InjectionRuntimeState.MoveCheckStamina → ScriptGameActionContext → PlayerMobile.Walk / Pathfinder`.

<a name="uo-ignorestaminacheck-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
bool current = UO.IgnoreStaminaCheck();
UO.Print("IgnoreStaminaCheck: " + current);
```

```csharp
UO.IgnoreStaminaCheck(true);
UO.moveThroughNPC(1000);
UO.Print("Ignore stamina: " + UO.IgnoreStaminaCheck());
UO.Print("NPC threshold: " + UO.moveThroughNPC());
```

<a name="uo-ignorestaminacheck-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,IgnoreStaminaCheck
,IgnoreStaminaCheck false
```

<a name="uo-ignorestaminacheck-related"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings)

---

<a name="uo-yokopausescriptsondisconnect"></a>
## UO.YokoPauseScriptsOnDisconnect

[Українська](UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [English](EN-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Русский](RU-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Deutsch](DE-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Français](FR-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Italiano](IT-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Español](ES-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [日本語](JA-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [한국어](KO-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect)

<a name="uo-yokopausescriptsondisconnect-signatures"></a>
### C# signatures

```csharp
bool UO.YokoPauseScriptsOnDisconnect();
void UO.YokoPauseScriptsOnDisconnect(bool value);
```

<a name="uo-yokopausescriptsondisconnect-purpose"></a>
### Purpose

Read without arguments; change with one argument — pause after connection loss.

<a name="uo-yokopausescriptsondisconnect-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `bool` | `true` enables the named policy; `false` disables it. |

No parameters. → getter.

<a name="uo-yokopausescriptsondisconnect-returns"></a>
### Return value

`bool` — The current value; reading does not start an action. The setter returns void.

Default: `false`.

<a name="uo-yokopausescriptsondisconnect-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="uo-yokopausescriptsondisconnect-behavior"></a>
### Actual behavior

After connection loss, checkpoints pause this run only when true. The default false allows independent connection commands. The owner of an explicit Disconnect can reach its following Connect.

`YokoRunningScript.ExecutionState → ApplyDisconnectPauseState → cooperative checkpoints`.

<a name="uo-yokopausescriptsondisconnect-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
bool current = UO.YokoPauseScriptsOnDisconnect();
UO.Print("YokoPauseScriptsOnDisconnect: " + current);
```

```csharp
UO.YokoPauseScriptsOnDisconnect(false);
UO.Print("This run may issue connection commands while offline.");
UO.Print("Pause policy: " + UO.YokoPauseScriptsOnDisconnect());
```

<a name="uo-yokopausescriptsondisconnect-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,YokoPauseScriptsOnDisconnect
,YokoPauseScriptsOnDisconnect false
```

<a name="uo-yokopausescriptsondisconnect-related"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings)

---

<a name="uo-yokosingleprocedureexecution"></a>
## UO.YokoSingleProcedureExecution

[Українська](UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [English](EN-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Русский](RU-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Deutsch](DE-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Français](FR-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Italiano](IT-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Español](ES-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [日本語](JA-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [한국어](KO-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution)

<a name="uo-yokosingleprocedureexecution-signatures"></a>
### C# signatures

```csharp
bool UO.YokoSingleProcedureExecution();
void UO.YokoSingleProcedureExecution(bool value);
```

<a name="uo-yokosingleprocedureexecution-purpose"></a>
### Purpose

Read without arguments; change with one argument — single-procedure admission.

<a name="uo-yokosingleprocedureexecution-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `bool` | `true` enables the named policy; `false` disables it. |

No parameters. → getter.

<a name="uo-yokosingleprocedureexecution-returns"></a>
### Return value

`bool` — The current value; reading does not start an action. The setter returns void.

Default: `false`.

<a name="uo-yokosingleprocedureexecution-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="uo-yokosingleprocedureexecution-behavior"></a>
### Actual behavior

The manager checks admission of new procedure requests. true rejects admission while another procedure is running, paused or stopping; it does not terminate existing runs.

`ProcedureLaunchRequest.ExecutionState → RejectOverlappingProcedure / TryAddRunning`.

<a name="uo-yokosingleprocedureexecution-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
bool current = UO.YokoSingleProcedureExecution();
UO.Print("YokoSingleProcedureExecution: " + current);
```

```csharp
UO.YokoSingleProcedureExecution(true);
int Square(int value) => value * value;
UO.Print("Ordinary C# call: " + Square(7));
UO.Print("Launch policy: " + UO.YokoSingleProcedureExecution());
```

<a name="uo-yokosingleprocedureexecution-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,YokoSingleProcedureExecution
,YokoSingleProcedureExecution true
```

<a name="uo-yokosingleprocedureexecution-related"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings)

---

<a name="uo-yokosingleprocedureperfile"></a>
## UO.YokoSingleProcedurePerFile

[Українська](UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [English](EN-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Русский](RU-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Deutsch](DE-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Français](FR-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Italiano](IT-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Español](ES-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [日本語](JA-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [한국어](KO-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile)

<a name="uo-yokosingleprocedureperfile-signatures"></a>
### C# signatures

```csharp
bool UO.YokoSingleProcedurePerFile();
void UO.YokoSingleProcedurePerFile(bool value);
```

<a name="uo-yokosingleprocedureperfile-purpose"></a>
### Purpose

Read without arguments; change with one argument — serial procedures from one file.

<a name="uo-yokosingleprocedureperfile-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `bool` | `true` enables the named policy; `false` disables it. |

No parameters. → getter.

<a name="uo-yokosingleprocedureperfile-returns"></a>
### Return value

`bool` — The current value; reading does not start an action. The setter returns void.

Default: `false`.

<a name="uo-yokosingleprocedureperfile-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="uo-yokosingleprocedureperfile-behavior"></a>
### Actual behavior

Managed procedures from one file use a cancellable admission queue. Waiting does not block the game thread. Ordinary direct C# method calls keep their normal semantics.

`ClassicUOInjectionApiBridge.AcquireProcedureAsync → CSharpProcedureGate`.

<a name="uo-yokosingleprocedureperfile-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
bool current = UO.YokoSingleProcedurePerFile();
UO.Print("YokoSingleProcedurePerFile: " + current);
```

```csharp
UO.YokoSingleProcedurePerFile(true);
bool serialWorkers = UO.YokoSingleProcedurePerFile();
UO.Print("Managed file procedures are serial: " + serialWorkers);
```

<a name="uo-yokosingleprocedureperfile-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,YokoSingleProcedurePerFile
,YokoSingleProcedurePerFile true
```

<a name="uo-yokosingleprocedureperfile-related"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings)
