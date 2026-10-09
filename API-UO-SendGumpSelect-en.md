# UO.SendGumpSelect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Sends ButtonID for the selected server gump.

## Exact syntax

```text
UO.SendGumpSelect(gumpIndex:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any, timeout:Any) -> Integer
UO.SendGumpSelect(triggerId:Integer) -> Integer
UO.SendGumpSelect(triggerId:String) -> Integer
```

## Parameters

- `triggerId` — Integer or numeric string - server ButtonID. 0 usually means close/failure, but the exact action is determined by the server. A visible ButtonID in the tree is not required.
- `gumpIndex` — Mandatory Integer is the index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; Please check GetGumpID/GetGumpSerial before proceeding. Used only in two-argument form (gumpIndex, triggerId).
- `serial` — In forms from 3/4 arguments - numeric 32-bit serial. 0 or -1 disables the serial filter; the remaining numbers, including negative ones with the most significant bit, are compared exactly.
- `gumpId` — In forms from 3/4 arguments - numeric 32-bit GumpID. 0 or -1 disables the GumpID filter. Hex strings are allowed; names AddObject are not allowed here.
- `timeout` — Optional fourth argument, Integer milliseconds to wait for a matching ID pair. By default, 0 is one immediate attempt; negative is limited to 0. Retest interval 20 ms.

## Returns

Integer - 1, if a live server gump is found and the response is called; 0 if the window is not found before the timeout expires. Does not return the selected ID and does not wait for the server to confirm the result.

## Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- One argument selects the gump previously selected by this script; if it is closed/not selected - the last element of the current list. Two arguments specify a strict index. Three/four - a pair of ID with filters.
- Selecting and calling a response occurs in one game thread request. The wait is canceled by stopping the procedure. Don't confuse a direct server response with a page change: the SwitchPage button requires NumGumpButton.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. SendGumpSelect

Sends ButtonID for the selected server gump.

Registered forms:
```text
UO.SendGumpSelect(triggerId:Integer) -> Integer
UO.SendGumpSelect(triggerId:String) -> Integer
UO.SendGumpSelect(gumpIndex:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any, timeout:Any) -> Integer
```

Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.

Tested fragment C#:
```csharp
public int SendGumpSelect(string triggerId) => SendGumpSelect(NumberConversions.ToInt(triggerId));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `SendGumpSelect`.

#### 2. SendGumpSelect

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

One argument selects the gump previously selected by this script; if it is closed/not selected - the last element of the current list. Two arguments specify a strict index. Three/four - a pair of ID with filters.

Tested fragment C#:
```csharp
public int SendGumpSelect(int triggerId) => bridge.SendGumpSelect(triggerId);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `SendGumpSelect`.

#### 3. SendGumpSelect

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Selecting and calling a response occurs in one game thread request. The wait is canceled by stopping the procedure. Don't confuse a direct server response with a page change: the SwitchPage button requires NumGumpButton.

Tested fragment C#:
```csharp
public int SendGumpSelect(InjectionValue gumpIndex, InjectionValue triggerId)
            => bridge.SendGumpSelect(NumberConversions.ToInt(gumpIndex), NumberConversions.ToInt(triggerId));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `SendGumpSelect`.

#### 4. SendGumpSelect

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Selecting and calling a response occurs in one game thread request. The wait is canceled by stopping the procedure. Don't confuse a direct server response with a page change: the SwitchPage button requires NumGumpButton.

Tested fragment C#:
```csharp
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId)
            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `SendGumpSelect`.

#### 5. SendGumpSelect

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Selecting and calling a response occurs in one game thread request. The wait is canceled by stopping the procedure. Don't confuse a direct server response with a page change: the SwitchPage button requires NumGumpButton.

Tested fragment C#:
```csharp
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout)
            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId),
                NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `SendGumpSelect`.

#### 6. SendGumpSelect

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Selecting and calling a response occurs in one game thread request. The wait is canceled by stopping the procedure. Don't confuse a direct server response with a page change: the SwitchPage button requires NumGumpButton.

Tested fragment C#:
```csharp
public int SendGumpSelect(int triggerId) => Invoke(() =>
        {
            Gump gump = _selectedServerGump != null && !_selectedServerGump.IsDisposed
                ? _selectedServerGump : ServerGumpsUnsafe().LastOrDefault();
            return SendGumpButtonUnsafe(gump, triggerId, "no active server gump");
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SendGumpSelect`.

#### 7. SendGumpSelect

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Selecting and calling a response occurs in one game thread request. The wait is canceled by stopping the procedure. Don't confuse a direct server response with a page change: the SwitchPage button requires NumGumpButton.

Tested fragment C#:
```csharp
public int SendGumpSelect(int gumpIndex, int triggerId) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(gumpIndex);
            return SendGumpButtonUnsafe(gump, triggerId, $"gump index {gumpIndex} was not found");
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SendGumpSelect`.

#### 8. SendGumpSelect

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Selecting and calling a response occurs in one game thread request. The wait is canceled by stopping the procedure. Don't confuse a direct server response with a page change: the SwitchPage button requires NumGumpButton.

Tested fragment C#:
```csharp
public int SendGumpSelect(int serial, int gumpId, int triggerId)
            => SendGumpSelect(serial, gumpId, triggerId, 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SendGumpSelect`.

#### 9. SendGumpSelect

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Selecting and calling a response occurs in one game thread request. The wait is canceled by stopping the procedure. Don't confuse a direct server response with a page change: the SwitchPage button requires NumGumpButton.

Tested fragment C#:
```csharp
public int SendGumpSelect(int serial, int gumpId, int triggerId, int timeoutMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, timeoutMs));
            do
            {
                int sent = Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().LastOrDefault(item =>
                    (serial is 0 or -1 || item.LocalSerial == unchecked((uint)serial))
                    && (gumpId is 0 or -1 || item.ServerSerial == unchecked((uint)gumpId))), triggerId, string.Empty));
                if (sent != 0)
                    return sent;
                if (DateTime.UtcNow >= deadline)
                    break;
                Wait(20);
            }
            while (true);

            Error($"UO.SendGumpSelect: gump serial=0x{serial:X8}, id=0x{gumpId:X8} was not found");
            return 0;
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SendGumpSelect`.

Integer - 1, if a live server gump is found and the response is called; 0 if the window is not found before the timeout expires. Does not return the selected ID and does not wait for the server to confirm the result.


## Examples

### Reply to selected window

```vb
# Reply to selected window
#
# Sends ButtonID for the selected server gump.
#
# Integer - 1, if a live server gump is found and the response is called; 0 if window not found
# before the wait expires. Does not return the selected ID and does not wait for the server to confirm the result.

SUB Main()
    # SelectGump selects type/serial 0x12345678 or reports absence; 100 - ButtonID.
    # If there is no longer a selected window, the one-argument form uses the last available window. For
    # For strict identity, use the form with two ID.

    UO.SelectGump(0x12345678)
    VAR sent = UO.SendGumpSelect(100)
    UO.Print(STR(sent))
END SUB
```

**Parameter and execution notes:**

- SelectGump selects type/serial 0x12345678 or reports absence; 100 - ButtonID.
- If there is no longer a selected window, the one-argument form uses the last available window. For strict identity, use a form with two ID.

### Reply to first item in list

```vb
# Reply to first item in list
#
# Sends ButtonID for the selected server gump.
#
# Integer - 1, if a live server gump is found and the response is called; 0 if window not found
# before the wait expires. Does not return the selected ID and does not wait for the server to confirm the result.

SUB Main()
    # 0 - index, 100 - ButtonID. This is not serial=0 and not GumpID=100.

    VAR sent = UO.SendGumpSelect(0, 100)
    IF sent = 0 THEN
        UO.Print('No gump at index zero')
    END IF
END SUB
```

**Parameter and execution notes:**

- 0 - index, 100 - ButtonID. This is not serial=0 and not GumpID=100.

### Reply specifically to the window from the photo

```vb
# Reply specifically to the window from the photo
#
# Sends ButtonID for the selected server gump.
#
# Integer - 1, if a live server gump is found and the response is called; 0 if window not found
# before the wait expires. Does not return the selected ID and does not wait for the server to confirm the result.

SUB Main()
    # info[0] - serial, info[1] - GumpID, 100 - ButtonID. Changing the index will not redirect the response
    # to another type/owner.
    # Serial/GumpID with values 0/-1 are filters without restriction; identical pairs are not
    # distinguish between reopened instances.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR sent = UO.SendGumpSelect(info[0], info[1], 100)
    END IF
END SUB
```

**Parameter and execution notes:**

- info[0] - serial, info[1] - GumpID, 100 - ButtonID. Changing the index will not redirect the response to a different type/owner.
- Serial/GumpID with values 0/-1 are filters without restriction; identical pairs do not distinguish reopened instances.

### Expect specific type

```vb
# Expect specific type
#
# Sends ButtonID for the selected server gump.
#
# Integer - 1, if a live server gump is found and the response is called; 0 if window not found
# before the wait expires. Does not return the selected ID and does not wait for the server to confirm the result.

SUB Main()
    # 0 disables the serial filter; 0x87654321 — exact ID with the most significant bit; 100 - button; 2000 —
    # maximum wait in ms. Not used as an unconditional wildcard.

    VAR sent = UO.SendGumpSelect(0, 0x87654321, 100, 2000)
    UO.Print(STR(sent))
END SUB
```

**Parameter and execution notes:**

- 0 disables filter serial; 0x87654321 - exact ID with the most significant bit; 100 - button; 2000 — maximum wait in ms. Not used as unconditional wildcard.

---

[ru](API-UO-SendGumpSelect) · [en](API-UO-SendGumpSelect-en) · [uk](API-UO-SendGumpSelect-uk) · [de](API-UO-SendGumpSelect-de) · [fr](API-UO-SendGumpSelect-fr) · [it](API-UO-SendGumpSelect-it) · [es](API-UO-SendGumpSelect-es) · [zh-tw](API-UO-SendGumpSelect-zh-tw) · [ja](API-UO-SendGumpSelect-ja) · [ko](API-UO-SendGumpSelect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
