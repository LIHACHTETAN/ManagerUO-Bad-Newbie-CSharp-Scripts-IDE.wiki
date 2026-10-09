# UO.DropDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads or changes the GrabDelay runtime delay used by item transfers.

## Exact syntax

```text
UO.DropDelay() -> Any
UO.DropDelay(value:Any) -> Any
```

## Parameters

- `value` — Optional delay in milliseconds; bridge limits to 50..10000.

## Returns

Without argument Integer with current GrabDelay. The entry form returns Unit, although both forms' metadata contains Any.

## Behavior

- SetDropDelay and GetDropDelay use State.GrabDelay. The setting specifies the client delay of transfers, rather than confirmation of their completion by the server.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Reads or changes the GrabDelay runtime delay used by item transfers. At this stage, `SetDropDelay`, `GetDropDelay` are called. SetDropDelay and GetDropDelay use State.GrabDelay. The setting specifies the client delay of transfers, rather than confirmation of their completion by the server.

```csharp
case "dropdelay":
                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }
                    return new InjectionValue(bridge.GetDropDelay());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. SetDropDelay

The `SetDropDelay` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. The status of `GrabDelay` is read or changed.

```csharp
public void SetDropDelay(int value) => State.GrabDelay = Math.Clamp(value, 50, 10_000);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SetDropDelay`.

#### 3. GetDropDelay

The `GetDropDelay` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. The status of `GrabDelay` is read or changed.

```csharp
public int GetDropDelay() => State.GrabDelay;
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetDropDelay`.

Result of external command: Without argument Integer with current GrabDelay. The entry form returns Unit, although both forms' metadata contains Any.


## Examples

### Read delay

```vb
# Read delay
#
# Reads or changes the GrabDelay runtime delay used by item transfers.
#
# Without argument Integer with current GrabDelay. The entry form returns Unit, although both
# forms' metadata contains Any.

SUB Main()
    # Read returns milliseconds.

    # Read returns milliseconds.
    VAR ms = UO.DropDelay()
    UO.Print(STR(ms))
END SUB
```

**Parameter and execution notes:**

- Read returns milliseconds.

### Set delay

```vb
# Set delay
#
# Reads or changes the GrabDelay runtime delay used by item transfers.
#
# Without argument Integer with current GrabDelay. The entry form returns Unit, although both
# forms' metadata contains Any.

SUB Main()
    # The entry sets 250 ms.

    # The entry sets 250 ms.
    UO.DropDelay(250)
END SUB
```

**Parameter and execution notes:**

- The entry sets 250 ms.

### Bottom Border

```vb
# Bottom Border
#
# Reads or changes the GrabDelay runtime delay used by item transfers.
#
# Without argument Integer with current GrabDelay. The entry form returns Unit, although both
# forms' metadata contains Any.

SUB Main()
    # Zero is limited to 50 ms, after which the previous value is restored.

    # Zero is limited to 50 ms, after which the previous value is restored.
    VAR previous = UO.DropDelay()
    UO.DropDelay(0)
    UO.Print(STR(UO.DropDelay()))
    UO.DropDelay(previous)
END SUB
```

**Parameter and execution notes:**

- Zero is limited to 50 ms, after which the previous value is restored.

---

[ru](API-UO-DropDelay) · [en](API-UO-DropDelay-en) · [uk](API-UO-DropDelay-uk) · [de](API-UO-DropDelay-de) · [fr](API-UO-DropDelay-fr) · [it](API-UO-DropDelay-it) · [es](API-UO-DropDelay-es) · [zh-tw](API-UO-DropDelay-zh-tw) · [ja](API-UO-DropDelay-ja) · [ko](API-UO-DropDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
