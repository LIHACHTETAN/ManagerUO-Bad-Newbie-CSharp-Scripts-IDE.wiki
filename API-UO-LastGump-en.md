# UO.LastGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads one field of the selected server gump. Uses the window selected by this script or the last element of the current list.

## Exact syntax

```text
UO.LastGump(identifier:String) -> Any
UO.LastGump(identifier:String, key:Integer) -> Any
```

## Parameters

- `identifier` — String is case insensitive. All supported values ​​and result types are listed in the Returns section. Unknown name returns an empty string.
- `key` — Optional Integer, default -1. Index with 0 for button/text/object/command; This is not ID control. A negative index and going out of bounds gives 0 for button or an empty string for text fields. The rest of the identifier do not use the key.

## Returns

The type of result depends on identifier. Integer: buttonlen — number of regular buttons; button - ButtonID according to the index key; textlen — number of available text elements; injid - current window index; replyed - 0 (response history is not stored); inclient — 1 for a found live window, 0 if absent; objectcount — number of live controls, including nested ones. String: serial and gumpid - hex-strings 0xXXXXXXXX; text — element text at index key; object — control type name; command - description of the control (type, page, ID, coordinates, dimensions and supported fields). If there is no window, numeric identifier gives 0, string - an empty string. injid=0 is also a valid first index: 0 by itself does not prove the absence of a window. This is not Array and not Pascal TGumpInfo.

## Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- SelectGump/InfoGump specifies the selected window only in the current runtime. If the selected window is closed, the last item in the current list is used, which is not necessarily the most recent item in time.
- textlen/text refer to the available text controls, not the original string pool of the server package. object/command refer to the entire tree of live controls. Indexes from different lists cannot be mixed.
- Each call reads the current state separately. For matched serial, GumpID and lists, use GetGumpInfo.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. LastGump

Reads one field of the selected server gump. Uses the window selected by this script or the last element of the current list.

Registered forms:
```text
UO.LastGump(identifier:String) -> Any
UO.LastGump(identifier:String, key:Integer) -> Any
```

Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.

Tested fragment C#:
```csharp
public InjectionValue LastGump(string identifier) => LastGump(identifier, -1);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `LastGump`.

#### 2. LastGump

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

SelectGump/InfoGump sets the selected window only in the current runtime. If the selected window is closed, the last item in the current list is used, which is not necessarily the most recent item in time.

Tested fragment C#:
```csharp
public InjectionValue LastGump(string identifier, int key) => ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `LastGump`.

#### 3. GetGumpValue

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

textlen/text refer to the available text controls, not the original string pool of the server package. object/command refer to the entire tree of live controls. Indexes from different lists cannot be mixed.

Tested fragment C#:
```csharp
public string GetGumpValue(int gumpId, string identifier, int key) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(gumpId);
            if (gump == null)
            {
                return string.Empty;
            }

            List<Control> controls = Descendants(gump).ToList();
            List<Control> buttons = controls.Where(IsButtonControl).ToList();
            List<string> texts = controls.Select(GetControlText).Where(text => text != null).ToList();
            switch ((identifier ?? string.Empty).ToLowerInvariant())
            {
                case "serial": return $"0x{gump.LocalSerial:X8}";
                case "gumpid": return $"0x{gump.ServerSerial:X8}";
                case "injid": return ServerGumpsUnsafe().IndexOf(gump).ToString(CultureInfo.InvariantCulture);
                case "replyed": return "0";
                case "inclient": return gump.IsDisposed ? "0" : "1";
                case "buttonlen": return buttons.Count.ToString(CultureInfo.InvariantCulture);
                case "button": return key >= 0 && key < buttons.Count ? ControlButtonId(buttons[key]).ToString(CultureInfo.InvariantCulture) : "0";
                case "textlen": return texts.Count.ToString(CultureInfo.InvariantCulture);
                case "text": return key >= 0 && key < texts.Count ? texts[key] : string.Empty;
                case "objectcount": return controls.Count.ToString(CultureInfo.InvariantCulture);
                case "object": return key >= 0 && key < controls.Count ? ControlTypeName(controls[key]) : string.Empty;
                case "command": return key >= 0 && key < controls.Count ? DescribeControl(controls[key]) : string.Empty;
                default: return string.Empty;
            }
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetGumpValue`.

The type of result depends on identifier. Integer: buttonlen — number of regular buttons; button - ButtonID according to the index key; textlen — number of available text elements; injid - current window index; replyed - 0 (response history is not stored); inclient — 1 for a found live window, 0 if absent; objectcount — number of live controls, including nested ones. String: serial and gumpid - hex-strings 0xXXXXXXXX; text — element text at index key; object — control type name; command - description of the control (type, page, ID, coordinates, dimensions and supported fields). If there is no window, numeric identifier gives 0, string - an empty string. injid=0 is also a valid first index: 0 by itself does not prove the absence of a window. This is not Array and not Pascal TGumpInfo.


## Examples

### Read ID of the selected window

```vb
# Read ID of the selected window
#
# Reads one field of the selected server gump. Uses the window selected by this script or
# the last element of the current list.
#
# The type of result depends on identifier. Integer: buttonlen — number of regular buttons; button —
# ButtonID by index key; textlen — number of available text elements; injid - current index
# windows; replyed - 0 (response history is not stored); inclient - 1 for found live window, 0
# in the absence; objectcount — number of live controls, including nested ones. String: serial and
# gumpid - hex-strings 0xXXXXXXXX; text — element text at index key; object - type name
# control; command - description of the control (type, page, ID, coordinates, dimensions and supported
# fields). If there is no window, numeric identifier gives 0, string - an empty string. injid=0
# is also a valid first index: 0 by itself does not prove the absence of a window. This is not
# Array and not Pascal TGumpInfo.

SUB Main()
    # gumpid and serial return rows already formatted in hex; additional Hex is not needed. Empty
    # lines mean there is no window when reading.

    VAR id = UO.LastGump('gumpid')
    VAR serial = UO.LastGump('serial')
    UO.Print(id + ' / ' + serial)
END SUB
```

**Parameter and execution notes:**

- gumpid and serial return rows already formatted in hex; additional Hex is not needed. Empty lines mean there is no window when reading.

### List ButtonID

```vb
# List ButtonID
#
# Reads one field of the selected server gump. Uses the window selected by this script or
# the last element of the current list.
#
# The type of result depends on identifier. Integer: buttonlen — number of regular buttons; button —
# ButtonID by index key; textlen — number of available text elements; injid - current index
# windows; replyed - 0 (response history is not stored); inclient - 1 for found live window, 0
# in the absence; objectcount — number of live controls, including nested ones. String: serial and
# gumpid - hex-strings 0xXXXXXXXX; text — element text at index key; object - type name
# control; command - description of the control (type, page, ID, coordinates, dimensions and supported
# fields). If there is no window, numeric identifier gives 0, string - an empty string. injid=0
# is also a valid first index: 0 by itself does not prove the absence of a window. This is not
# Array and not Pascal TGumpInfo.

SUB Main()
    # buttonlen — number of buttons; i is the index of the row from 0 to count-1. button - ID for the answer, not
    # graphics and not an index. When changing windows, re-read the list.

    VAR count = UO.LastGump('buttonlen')
    VAR i = 0
    WHILE i < count
        VAR button = UO.LastGump('button',i)
        UO.Print(STR(button))
        i = i + 1
    WEND
END SUB
```

**Parameter and execution notes:**

- buttonlen — number of buttons; i is the index of the row from 0 to count-1. button - ID for the answer, not graphics or index. When changing windows, re-read the list.

### Read text after selection

```vb
# Read text after selection
#
# Reads one field of the selected server gump. Uses the window selected by this script or
# the last element of the current list.
#
# The type of result depends on identifier. Integer: buttonlen — number of regular buttons; button —
# ButtonID by index key; textlen — number of available text elements; injid - current index
# windows; replyed - 0 (response history is not stored); inclient - 1 for found live window, 0
# in the absence; objectcount — number of live controls, including nested ones. String: serial and
# gumpid - hex-strings 0xXXXXXXXX; text — element text at index key; object - type name
# control; command - description of the control (type, page, ID, coordinates, dimensions and supported
# fields). If there is no window, numeric identifier gives 0, string - an empty string. injid=0
# is also a valid first index: 0 by itself does not prove the absence of a window. This is not
# Array and not Pascal TGumpInfo.

SUB Main()
    # 0x12345678 - example GumpID/serial, replace ID with the desired shape. text with key=0 reads first
    # accessible text control; this is a different list than button.
    # SelectGump reports the absence of the specified window, but does not block subsequent reading: when
    # If necessary, check the returned gumpid separately.

    UO.SelectGump(0x12345678)
    IF UO.LastGump('inclient') THEN
        VAR count = UO.LastGump('textlen')
        IF count > 0 THEN
            UO.Print(UO.LastGump('text',0))
        END IF
    END IF
END SUB
```

**Parameter and execution notes:**

- 0x12345678 - example GumpID/serial, replace ID with the desired shape. text with key=0 reads the first available text control; this is a different list than button.
- SelectGump reports the absence of the specified window, but does not block subsequent reading: if necessary, check the returned gumpid separately.

---

[ru](API-UO-LastGump) · [en](API-UO-LastGump-en) · [uk](API-UO-LastGump-uk) · [de](API-UO-LastGump-de) · [fr](API-UO-LastGump-fr) · [it](API-UO-LastGump-it) · [es](API-UO-LastGump-es) · [zh-tw](API-UO-LastGump-zh-tw) · [ja](API-UO-LastGump-ja) · [ko](API-UO-LastGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
