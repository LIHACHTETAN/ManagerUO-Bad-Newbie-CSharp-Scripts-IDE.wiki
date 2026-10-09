# UO.InfoGumps

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Without an argument, opens a list of active server gumps; with an argument - a detailed inspector of the selected gump.

## Exact syntax

```text
UO.InfoGumps() -> Unit
UO.InfoGumps(gump:Any) -> Unit
```

## Parameters

- `gump` — Optional window selector. Integer or numeric string: first searches for an exact match of GumpID/serial, then the index with 0. -1 is the gump selected by this script, and if it is not there, it is the last one in the current list. Other negative Integer retain 32-bit ID. This is a selector, as opposed to the strict GumpIndex in NumGump*.

## Returns

Unit - returns nothing. The result cannot be interpreted as confirmation of the server or Boolean.

## Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- The inspector shows serial/GumpID, position, dimensions, pages, buttons and their ButtonID, switches, input fields and control tree. Text can be selected and copied.
- InfoGump without arguments uses the selected/last window. InfoGumps without arguments shows the index table and ID of all windows. The argument for both commands opens a detailed inspector of one window.
- Opening the detailed inspector makes the gump being examined selected for SendGumpSelect(buttonId). If there is no window, a message is displayed; this does not return Boolean.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. InfoGumps

Without an argument, opens a list of active server gumps; with an argument - a detailed inspector of the selected gump.

Registered forms:
```text
UO.InfoGumps() -> Unit
UO.InfoGumps(gump:Any) -> Unit
```

Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.

Tested fragment C#:
```csharp
public void InfoGumps()
        {
            bridge.ShowGumpListInspector();
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `InfoGumps`.

#### 2. InfoGumps

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The inspector shows serial/GumpID, position, dimensions, pages, buttons and their ButtonID, switches, input fields and control tree. Text can be selected and copied.

Tested fragment C#:
```csharp
public void InfoGumps(InjectionValue gump)
        {
            InfoGump(gump);
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `InfoGumps`.

#### 3. ShowGumpListInspector

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

InfoGump without arguments uses the selected/last window. InfoGumps without arguments shows the index table and ID of all windows. The argument for both commands opens a detailed inspector of one window.

Tested fragment C#:
```csharp
public int ShowGumpListInspector() => Invoke(() =>
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            var document = new StringBuilder();
            document.AppendLine("_____ Active Server Gumps _____");
            document.AppendLine($"Count={gumps.Count}");
            document.AppendLine();

            for (int index = 0; index < gumps.Count; index++)
            {
                Gump gump = gumps[index];
                document.AppendLine($"[{index}] GumpID=0x{gump.ServerSerial:X8} Serial=0x{gump.LocalSerial:X8} "
                    + $"X={gump.X} Y={gump.Y} Size={gump.Width}x{gump.Height} Page={gump.ActivePage} "
                    + $"Controls={Descendants(gump).Count()}");
            }

            // InfoGumps is likewise an explicit UI command and must open from
            // scripts/AutoLoad as well as chat/macro interactive runtimes.
            _infoGumpOpener(_world, "Basic Active Gumps", document.ToString());
            return gumps.Count;
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ShowGumpListInspector`.

Unit - returns nothing. The result cannot be interpreted as confirmation of the server or Boolean.


## Examples

### Open inspector

```vb
# Open inspector
#
# Without an argument, opens a list of active server gumps; with argument - detailed inspector
# selected gump.
#
# Unit - returns nothing. The result cannot be interpreted as confirmation from the server or
# Boolean.

SUB Main()
    # No arguments: InfoGump shows the selected/last window, InfoGumps shows the list of windows.

    UO.InfoGumps()
END SUB
```

**Parameter and execution notes:**

- No arguments: InfoGump shows the selected/last window, InfoGumps shows the list of windows.

### Research specific ID

```vb
# Research specific ID
#
# Without an argument, opens a list of active server gumps; with argument - detailed inspector
# selected gump.
#
# Unit - returns nothing. The result cannot be interpreted as confirmation from the server or
# Boolean.

SUB Main()
    # 0x87654321 is an example of ID with the most significant bit. It is compared exactly and not replaced by the last one
    # window.

    UO.InfoGumps(0x87654321)
END SUB
```

**Parameter and execution notes:**

- 0x87654321 is an example of ID with the most significant bit. It is compared exactly and not replaced by the last window.

### View list, then specific window

```vb
# View list, then specific window
#
# Without an argument, opens a list of active server gumps; with argument - detailed inspector
# selected gump.
#
# Unit - returns nothing. The result cannot be interpreted as confirmation from the server or
# Boolean.

SUB Main()
    # The first call shows the list. Then GumpID of the first window is read and a detailed
    # inspector; if ID is the same, the first match will be selected.

    UO.InfoGumps()
    IF UO.GetGumpsCount() > 0 THEN
        VAR id = UO.GetGumpID(0)
        UO.InfoGump(id)
    END IF
END SUB
```

**Parameter and execution notes:**

- The first call shows the list. Then GumpID of the first window is read and the detailed inspector opens; if ID is the same, the first match will be selected.

---

[ru](API-UO-InfoGumps) · [en](API-UO-InfoGumps-en) · [uk](API-UO-InfoGumps-uk) · [de](API-UO-InfoGumps-de) · [fr](API-UO-InfoGumps-fr) · [it](API-UO-InfoGumps-it) · [es](API-UO-InfoGumps-es) · [zh-tw](API-UO-InfoGumps-zh-tw) · [ja](API-UO-InfoGumps-ja) · [ko](API-UO-InfoGumps-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
