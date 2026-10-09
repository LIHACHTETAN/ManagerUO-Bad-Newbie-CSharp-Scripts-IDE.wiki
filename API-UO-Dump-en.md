# UO.Dump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Prints a diagnostic snapshot of an object known to the client.

## Exact syntax

```text
UO.Dump() -> Unit
UO.Dump(object:Any) -> Unit
```

## Parameters

- `object` — Optional serial/link. Without an argument, bridge.LastTarget is used.

## Returns

Unit - There is no return value.

## Behavior

- The message contains serial as 0xXXXXXXXX, name, graphic/type, hue and X/Y/Z. The fields are read from the local model; a missing object gives an empty name and null fields. The command does not request fresh server properties.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteLegacyManualAlias

Prints a diagnostic snapshot of an object known to the client. At this stage, `GetName`, `GetGraphics`, `GetColor`, `GetX`, `GetY`, `GetZ` are called. The message contains serial as 0xXXXXXXXX, name, graphic/type, hue and X/Y/Z. The fields are read from the local model; a missing object gives an empty name and null fields. The command does not request fresh server properties.

```csharp
case "dump":
                {
                    int id = Arg(0, bridge.LastTarget);
                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");
                    break;
                }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. GetName

The `GetName` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `Get` are called.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetName`.

#### 3. GetGraphics

The `GetGraphics` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetGraphics`.

#### 4. GetColor

The `GetColor` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetColor`.

#### 5. GetX

The `GetX` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetX`.

#### 6. GetY

The `GetY` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetY`.

#### 7. GetZ

The `GetZ` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetZ`.

Result of the external command: Unit - no return value.


## Examples

### Snapshot of the last target

```vb
# Snapshot of the last target
#
# Prints a diagnostic snapshot of an object known to the client.
#
# Unit - There is no return value.

SUB Main()
    # A missing argument means LastTarget.

    # A missing argument means LastTarget.
    UO.Dump()
END SUB
```

**Parameter and execution notes:**

- A missing argument means LastTarget.

### Self shot

```vb
# Self shot
#
# Prints a diagnostic snapshot of an object known to the client.
#
# Unit - There is no return value.

SUB Main()
    # All fields are specific to your own character.

    # All fields are specific to your own character.
    UO.Dump('self')
END SUB
```

**Parameter and execution notes:**

- All fields are specific to your own character.

### Snapshot of the verified object

```vb
# Snapshot of the verified object
#
# Prints a diagnostic snapshot of an object known to the client.
#
# Unit - There is no return value.

SUB Main()
    # The Exists check separates a missing model from an object with zero fields.

    # The Exists check separates a missing model from an object with zero fields.
    VAR id = UO.LastTarget()
    IF UO.Exists(id) THEN
        UO.Dump(id)
    END IF
END SUB
```

**Parameter and execution notes:**

- The Exists check separates a missing model from an object with zero fields.

---

[ru](API-UO-Dump) · [en](API-UO-Dump-en) · [uk](API-UO-Dump-uk) · [de](API-UO-Dump-de) · [fr](API-UO-Dump-fr) · [it](API-UO-Dump-it) · [es](API-UO-Dump-es) · [zh-tw](API-UO-Dump-zh-tw) · [ja](API-UO-Dump-ja) · [ko](API-UO-Dump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
