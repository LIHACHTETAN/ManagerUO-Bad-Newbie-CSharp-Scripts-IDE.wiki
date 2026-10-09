# UO.GetFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the bitmask Entity.Flags from a local known object.

## Exact syntax

```text
UO.GetFlags(id:Any) -> Integer
```

## Parameters

- `id` — Serial object or supported name self/backpack/lasttarget/saved object; numeric strings and 0x strings are allowed by runtime.

## Returns

Integer - original Entity.Flags. Unknown/missing Entity returns 0; it is a mask, not a logical result.

## Behavior

- GetObject resolves the link, then bridge.World.Get reads Entity.Flags on the game stream. A null value could mean an object with no flags or no model; Exists separates these cases. The command does not request a status update.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetFlags

Reads the bitmask Entity.Flags from a local known object. At this stage `GetFlags` are called. GetObject resolves the link, then bridge.World.Get reads Entity.Flags on the game stream. A null value could mean an object with no flags or no model; Exists separates these cases. The command does not request a status update.

```csharp
public int GetFlags(InjectionValue id) => bridge.GetFlags(GetObject(id));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetFlags`.

#### 2. GetFlags

The `GetFlags` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `Get` are called.

```csharp
public int GetFlags(int id) => Invoke(() => _world.Get((uint)id) is Entity entity ? (int)entity.Flags : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetFlags`.

Result of the external command: Integer - original Entity.Flags. Unknown/missing Entity returns 0; it is a mask, not a logical result.


## Examples

### Flags yourself

```vb
# Flags yourself
#
# Reads the bitmask Entity.Flags from a local known object.
#
# Integer - original Entity.Flags. Unknown/missing Entity returns 0; it is a mask, not a logical
# result.

SUB Main()
    # The mask of the current character is displayed.

    # The mask of the current character is displayed.
    VAR flags = UO.GetFlags('self')
    UO.Print(STR(flags))
END SUB
```

**Parameter and execution notes:**

- The mask of the current character is displayed.

### Known Target Flags

```vb
# Known Target Flags
#
# Reads the bitmask Entity.Flags from a local known object.
#
# Integer - original Entity.Flags. Unknown/missing Entity returns 0; it is a mask, not a logical
# result.

SUB Main()
    # The Exists check distinguishes the missing model.

    # The Exists check distinguishes the missing model.
    VAR id = UO.LastTarget()
    IF UO.Exists(id) THEN
        VAR flags = UO.GetFlags(id)
        UO.Print(STR(flags))
    END IF
END SUB
```

**Parameter and execution notes:**

- The Exists check distinguishes the missing model.

### Missing serial

```vb
# Missing serial
#
# Reads the bitmask Entity.Flags from a local known object.
#
# Integer - original Entity.Flags. Unknown/missing Entity returns 0; it is a mask, not a logical
# result.

SUB Main()
    # A null serial usually does not match Entity and returns 0.

    # A null serial usually does not match Entity and returns 0.
    VAR flags = UO.GetFlags(0)
    UO.Print(STR(flags))
END SUB
```

**Parameter and execution notes:**

- A null serial usually does not match Entity and returns 0.

---

[ru](API-UO-GetFlags) · [en](API-UO-GetFlags-en) · [uk](API-UO-GetFlags-uk) · [de](API-UO-GetFlags-de) · [fr](API-UO-GetFlags-fr) · [it](API-UO-GetFlags-it) · [es](API-UO-GetFlags-es) · [zh-tw](API-UO-GetFlags-zh-tw) · [ja](API-UO-GetFlags-ja) · [ko](API-UO-GetFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
