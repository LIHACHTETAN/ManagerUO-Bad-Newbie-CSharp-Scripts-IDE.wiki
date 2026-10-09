# UO.IsWarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks mobile's fighting stance.

## Exact syntax

```text
UO.IsWarMode(ObjID:Any) -> Integer
```

## Parameters

- `id` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. The unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass on self.
- `ObjID` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. The unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass on self.
- `MobID` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. The unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass on self.

## Returns

Integer 1 - loaded mobile has the InWarMode attribute. Integer 0 - the attribute is missing, the object is not mobile, unknown or deleted. Doesn't tell you who the character is attacking or turn on combat mode. Reading the foreign mode is limited to the data received from the server.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.
- Doesn't tell you who the character is attacking or turn on combat mode. Reading the foreign mode is limited to the data received from the server.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Checks mobile's fighting stance.

Registered forms:
```text
UO.IsWarMode(ObjID:Any) -> Integer
```

The local client model is read; There are no requests to the server, no waiting or moving.

Tested fragment C#:
```csharp
case "iswarmode": return new InjectionValue(arguments.Length > 0 ? bridge.IsWarMode(Arg(0)) : WarMode());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. WarMode

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.

Tested fragment C#:
```csharp
public void WarMode(int mode) => bridge.WarMode(mode);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WarMode`.

#### 3. WarMode

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Doesn't tell you who the character is attacking or turn on combat mode. Reading the foreign mode is limited to the data received from the server.

Tested fragment C#:
```csharp
public int WarMode() => bridge.WarMode();
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WarMode`.

#### 4. IsWarMode

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Doesn't tell you who the character is attacking or turn on combat mode. Reading the foreign mode is limited to the data received from the server.

Tested fragment C#:
```csharp
public int IsWarMode(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.InWarMode == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `IsWarMode`.

#### 5. WarMode

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Doesn't tell you who the character is attacking or turn on combat mode. Reading the foreign mode is limited to the data received from the server.

Tested fragment C#:
```csharp
public void WarMode(int mode) => Invoke(() =>
        {
            if (_world.Player != null && _world.Player.InWarMode != (mode != 0))
            {
                GameActions.ToggleWarMode(_world.Player);
            }
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `WarMode`.

#### 6. WarMode

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Doesn't tell you who the character is attacking or turn on combat mode. Reading the foreign mode is limited to the data received from the server.

Tested fragment C#:
```csharp
public int WarMode() => Invoke(() => _world.Player?.InWarMode == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `WarMode`.

Integer 1 - loaded mobile has the InWarMode attribute. Integer 0 - the attribute is missing, the object is not mobile, unknown or deleted. Doesn't tell you who the character is attacking or turn on combat mode. Reading the foreign mode is limited to the data received from the server.


## Examples

### Check your own condition

```vb
# Check your own condition
#
# Checks mobile's fighting stance.
#
# Integer 1 - loaded mobile has the InWarMode attribute. Integer 0 - no sign,
# the object is not mobile, unknown or deleted. Doesn't tell who the character is attacking or
# turns on combat mode. Reading the foreign mode is limited to the data received from the server.

SUB Main()
    # The self argument clearly chooses its character. state - only 1/0.
    # Doesn't tell you who the character is attacking or turn on combat mode. Reading someone else's mode
    # limited by the data received from the server.

    VAR state = UO.IsWarMode('self')
    IF state THEN
        UO.Print('Combat stance is active')
    ELSE
        UO.Print('Combat stance is inactive')
    END IF
END SUB
```

**Parameter and execution notes:**

- The self argument clearly chooses its character. state - only 1/0.
- Doesn't tell you who the character is attacking or turn on combat mode. Reading the foreign mode is limited to the data received from the server.

### Check selected mobile

```vb
# Check selected mobile
#
# Checks mobile's fighting stance.
#
# Integer 1 - loaded mobile has the InWarMode attribute. Integer 0 - no sign,
# the object is not mobile, unknown or deleted. Doesn't tell who the character is attacking or
# turns on combat mode. Reading the foreign mode is limited to the data received from the server.

SUB Main()
    # IsNpc excludes item and unknown object. target saves one serial, not a live link
    # to the changing lasttarget.
    # The result refers to the field InWarMode. Data is updated only after receiving
    # corresponding state by the client.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsWarMode(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Parameter and execution notes:**

- IsNpc excludes item and unknown object. target stores one serial, rather than a live link to a changing lasttarget.
- The result refers to the field InWarMode. The data is updated only after the client receives the appropriate state.

### Compare the state before and after the pause

```vb
# Compare the state before and after the pause
#
# Checks mobile's fighting stance.
#
# Integer 1 - loaded mobile has the InWarMode attribute. Integer 0 - no sign,
# the object is not mobile, unknown or deleted. Doesn't tell who the character is attacking or
# turns on combat mode. Reading the foreign mode is limited to the data received from the server.

SUB Main()
    # WAIT(500) — pause in milliseconds. After it, it is separately checked that mobile still exists.
    # Two photographs are compared. Intermediate changes may be missed and it is not continuous
    # subscription to server events.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsWarMode(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsWarMode(target)
            IF before <> after THEN
                UO.Print('Flag changed: ' + STR(before) + ' -> ' + STR(after))
            END IF
        ELSE
            UO.Print('Mobile left the local world')
        END IF
    END IF
END SUB
```

**Parameter and execution notes:**

- WAIT(500) — pause in milliseconds. After it, it is separately checked that mobile still exists.
- Two photographs are compared. Intermediate changes may be missed, and this is not a continuous subscription to server events.

---

[ru](API-UO-IsWarMode) · [en](API-UO-IsWarMode-en) · [uk](API-UO-IsWarMode-uk) · [de](API-UO-IsWarMode-de) · [fr](API-UO-IsWarMode-fr) · [it](API-UO-IsWarMode-it) · [es](API-UO-IsWarMode-es) · [zh-tw](API-UO-IsWarMode-zh-tw) · [ja](API-UO-IsWarMode-ja) · [ko](API-UO-IsWarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
