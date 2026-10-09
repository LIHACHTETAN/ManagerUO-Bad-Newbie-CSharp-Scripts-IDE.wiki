# UO.InfoGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Opens a detailed text inspector of the server gump.

## Exact syntax

```text
UO.InfoGump() -> Unit
UO.InfoGump(gump:Any) -> Unit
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

#### 1. InfoGump

Opens a detailed text inspector of the server gump.

Registered forms:
```text
UO.InfoGump() -> Unit
UO.InfoGump(gump:Any) -> Unit
```

Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.

Tested fragment C#:
```csharp
public void InfoGump()
        {
            // Action command: no active server gump is a normal no-op/error-report case,
            // not a runtime exception. The ClassicUO bridge reports the condition.
            bridge.ShowGumpInspector(-1);
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `InfoGump`.

#### 2. InfoGump

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The inspector shows serial/GumpID, position, dimensions, pages, buttons and their ButtonID, switches, input fields and control tree. Text can be selected and copied.

Tested fragment C#:
```csharp
public void InfoGump(InjectionValue gump)
        {
            bridge.ShowGumpInspector(NumberConversions.ToInt(gump));
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `InfoGump`.

#### 3. ShowGumpInspector

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

InfoGump without arguments uses the selected/last window. InfoGumps without arguments shows the index table and ID of all windows. The argument for both commands opens a detailed inspector of one window.

Tested fragment C#:
```csharp
public int ShowGumpInspector(int gumpId) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(gumpId);
            if (gump == null)
            {
                Error($"UO.InfoGump: gump {gumpId} was not found");
                return 0;
            }

            _selectedServerGump = gump;
            List<Gump> gumps = ServerGumpsUnsafe();
            int index = gumps.IndexOf(gump);
            List<Control> controls = Descendants(gump).ToList();
            var document = new StringBuilder();
            document.AppendLine("_____ Basic InfoGump _____");
            document.AppendLine($"Index={index}");
            document.AppendLine($"Serial=0x{gump.LocalSerial:X8}");
            document.AppendLine($"GumpID=0x{gump.ServerSerial:X8}");
            document.AppendLine($"X={gump.X} Y={gump.Y} Width={gump.Width} Height={gump.Height}");
            document.AppendLine($"ActivePage={gump.ActivePage}");
            document.AppendLine($"CanClose={gump.CanCloseWithRightClick}");
            document.AppendLine($"Controls={controls.Count}");
            document.AppendLine();
            document.AppendLine("Buttons:");
            foreach (Control button in controls.Where(IsButtonControl))
                document.AppendLine(DescribeControl(button));
            document.AppendLine();
            document.AppendLine("Checks / Radios:");
            foreach (Control checkbox in controls.Where(c => c is Checkbox || c is SessionGumpControl { Kind: "checkbox" or "radio" }))
                document.AppendLine(DescribeControl(checkbox));
            document.AppendLine();
            document.AppendLine("Text / Entries / HTML:");
            foreach (Control control in controls.Where(control => GetControlText(control) != null))
                document.AppendLine(DescribeControl(control));
            document.AppendLine();
            document.AppendLine("All controls:");
            for (int controlIndex = 0; controlIndex < controls.Count; controlIndex++)
                document.AppendLine($"{controlIndex}] {DescribeControl(controls[controlIndex])}");

            // InfoGump is an explicit request to open the inspector. Do not gate it
            // behind the generic interactiveCommands flag used by target-style helpers.
            _infoGumpOpener(_world, $"Basic Gump Inspector [{index}]", document.ToString());
            return 1;
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ShowGumpInspector`.

Unit - returns nothing. The result cannot be interpreted as confirmation of the server or Boolean.


## Examples

### Open inspector

```vb
# Open inspector
#
# Opens a detailed text inspector of the server gump.
#
# Unit - returns nothing. The result cannot be interpreted as confirmation from the server or
# Boolean.

SUB Main()
    # No arguments: InfoGump shows the selected/last window, InfoGumps shows the list of windows.

    UO.InfoGump()
END SUB
```

**Parameter and execution notes:**

- No arguments: InfoGump shows the selected/last window, InfoGumps shows the list of windows.

### Research specific ID

```vb
# Research specific ID
#
# Opens a detailed text inspector of the server gump.
#
# Unit - returns nothing. The result cannot be interpreted as confirmation from the server or
# Boolean.

SUB Main()
    # 0x87654321 is an example of ID with the most significant bit. It is compared exactly and not replaced by the last one
    # window.

    UO.InfoGump(0x87654321)
END SUB
```

**Parameter and execution notes:**

- 0x87654321 is an example of ID with the most significant bit. It is compared exactly and not replaced by the last window.

### View list, then specific window

```vb
# View list, then specific window
#
# Opens a detailed text inspector of the server gump.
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

[ru](API-UO-InfoGump) · [en](API-UO-InfoGump-en) · [uk](API-UO-InfoGump-uk) · [de](API-UO-InfoGump-de) · [fr](API-UO-InfoGump-fr) · [it](API-UO-InfoGump-it) · [es](API-UO-InfoGump-es) · [zh-tw](API-UO-InfoGump-zh-tw) · [ja](API-UO-InfoGump-ja) · [ko](API-UO-InfoGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
