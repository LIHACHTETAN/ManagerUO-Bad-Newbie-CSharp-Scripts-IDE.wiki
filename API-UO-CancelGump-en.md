# UO.CancelGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Closes the selected server gump through a compatible resolver CloseSimpleGump.

## Exact syntax

```text
UO.CancelGump() -> Unit
UO.CancelGump(gumpId:Any) -> Unit
```

## Parameters

- `gumpId` — Optional Integer/numeric value. The resolver first looks for a matched server/local serial, then the index of the server gump. Without an argument, -1 is passed and the last gump is selected.

## Returns

Unit - There is no return value.

## Behavior

- An argument named gumpId does not guarantee to search only ID. CloseGumpUnsafe for server gump sends button 0, then deletes local window. If gump is not found, there is no action. This is not CancelMenu, nor is it clearing the pending WaitGump.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteLegacyManualAlias

Closes the selected server gump through a compatible CloseSimpleGump resolver. At this stage `CloseSimpleGump` are called. An argument named gumpId does not guarantee to search only ID. CloseGumpUnsafe for server gump sends button 0, then deletes local window. If gump is not found, there is no action. This is not CancelMenu, nor is it clearing the pending WaitGump.

```csharp
case "cancelgump": bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1); break;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. CloseSimpleGump

The `CloseSimpleGump` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void CloseSimpleGump(int index) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(index);
            CloseGumpUnsafe(gump);
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `CloseSimpleGump`.

#### 3. ResolveGumpUnsafe

The `ResolveGumpUnsafe` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
private Gump ResolveGumpUnsafe(int gumpId)
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            if (gumpId == -1)
            {
                return _selectedServerGump != null && !_selectedServerGump.IsDisposed ? _selectedServerGump : gumps.LastOrDefault();
            }
            return gumps.FirstOrDefault(g => g.LocalSerial == (uint)gumpId || g.ServerSerial == (uint)gumpId)
                ?? (gumpId >= 0 && gumpId < gumps.Count ? gumps[gumpId] : null);
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ResolveGumpUnsafe`.

#### 4. CloseGumpUnsafe

The `CloseGumpUnsafe` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
private void CloseGumpUnsafe(Gump gump)
        {
            if (gump?.CanCloseWithRightClick == true)
            {
                gump.Dispose();
                if (ReferenceEquals(_selectedServerGump, gump))
                    _selectedServerGump = null;
            }
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `CloseGumpUnsafe`.

Result of the external command: Unit - no return value.


## Examples

### Close last gump

```vb
# Close last gump
#
# Closes the selected server gump through a compatible resolver CloseSimpleGump.
#
# Unit - There is no return value.

SUB Main()
    # The form without an argument selects the last available server gump.

    # The form without an argument selects the last available server gump.
    UO.CancelGump()
END SUB
```

**Parameter and execution notes:**

- The form without an argument selects the last available server gump.

### Close gump by known ID

```vb
# Close gump by known ID
#
# Closes the selected server gump through a compatible resolver CloseSimpleGump.
#
# Unit - There is no return value.

SUB Main()
    # The actual ID of the first gump is used; the list may change between calls.

    # The actual ID of the first gump is used; the list may change between calls.
    VAR id = UO.GetGumpID(0)
    IF id <> 0 THEN
        UO.CancelGump(id)
    END IF
END SUB
```

**Parameter and execution notes:**

- The actual ID of the first gump is used; the list may change between calls.

### Explicit last index

```vb
# Explicit last index
#
# Closes the selected server gump through a compatible resolver CloseSimpleGump.
#
# Unit - There is no return value.

SUB Main()
    # The value -1 explicitly selects the last gump in the resolver.

    # The value -1 explicitly selects the last gump in the resolver.
    UO.CancelGump(-1)
END SUB
```

**Parameter and execution notes:**

- The value -1 explicitly selects the last gump in the resolver.

---

[ru](API-UO-CancelGump) · [en](API-UO-CancelGump-en) · [uk](API-UO-CancelGump-uk) · [de](API-UO-CancelGump-de) · [fr](API-UO-CancelGump-fr) · [it](API-UO-CancelGump-it) · [es](API-UO-CancelGump-es) · [zh-tw](API-UO-CancelGump-zh-tw) · [ja](API-UO-CancelGump-ja) · [ko](API-UO-CancelGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
