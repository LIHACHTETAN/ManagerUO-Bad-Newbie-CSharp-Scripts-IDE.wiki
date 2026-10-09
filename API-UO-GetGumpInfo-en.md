# UO.GetGumpInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads one consistent snapshot of a server gump and its controls.

## Exact syntax

```text
UO.GetGumpInfo(GumpIndex:Any) -> Array
```

## Parameters

- `GumpIndex` — Required Integer: zero-based index, from 0 to GetGumpsCount()-1. It is not a serial or GumpID. Negative/out-of-range indices are invalid. Opening, closing or reordering windows can change the index.

## Returns

Array with exactly five fields: [0] Integer serial; [1] Integer GumpID; [2] Array<String> nonblank texts; [3] Array<String> ordinary button descriptions; [4] Array<String> all live controls, including nested controls. An invalid, closed or ignored gump returns []. High-bit IDs appear as negative Integers; use Hex to display their bits.

## Behavior

- The entire snapshot is copied in one game-thread request. Later edits or closing the window do not change saved arrays. Only active server gumps are included; local backpack, map and settings windows are excluded.
- This BASIC array is not the Pascal TGumpInfo record or the original layout packet. Descriptions contain control type, page, ID, X/Y and dimensions. Buttons add ButtonID, action, toPage and graphics; switches add checked and inactive/active graphics. Text may contain spaces and equals signs. Radio buttons are in [4], not [3].
- AddGumpIgnoreByID/BySerial suppress this getter in the current script; ClearGumpsIgnore resets that filter. GetGumpsCount is unchanged. Empty text/control arrays can belong to an existing gump. Use GetArrayLength, not Len, for arrays.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Returns a consistent snapshot of the identifiers and elements of a single server gump. At this stage, `GetGumpId`, `GetGumpSerial`, `GetGumpTextLines`, `GetGumpButtonsDescription`, `GetGumpFullLines` are called. The status of `IgnoredGumpIds`, `IgnoredGumpSerials` is read or changed. Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list. The entire snapshot is copied in one game thread request. Changing/closing the window after returning does not change the saved array. This is the BASIC API project format, not Pascal TGumpInfo: Pascal named fields are not supported. Elements are represented by strings describing the current controls, and not by the original markup package. The control description indicates the type, page, ID, X/Y, dimensions. The buttons additionally contain ButtonID, action, toPage and graphic; switches - ID, checked, inactive/active. Texts may contain spaces and =; The string cannot be unconditionally parsed by spaces. AddGumpIgnoreByID/AddGumpIgnoreBySerial hide the result of only this reading in the current script; The ClearGumpsIgnore removes these filters. GetGumpsCount does not decrease.

```csharp
case "getgumpinfo":
                {
                    int index = Arg(0);
                    GumpSnapshot snapshot;
                    if (bridge is IApiGumpAccess reader)
                        snapshot = reader.ReadGump(index);
                    else
                    {
                        int id = bridge.GetGumpId(index);
                        snapshot = id == 0 ? null : new GumpSnapshot(bridge.GetGumpSerial(index), id,
                            bridge.GetGumpTextLines(index), bridge.GetGumpButtonsDescription(index), bridge.GetGumpFullLines(index));
                    }
                    if (snapshot == null || state.IgnoredGumpIds.Contains(snapshot.Id)
                        || state.IgnoredGumpSerials.Contains(snapshot.Serial))
                        return new InjectionValue(Array.Empty<InjectionValue>());
                    return new InjectionValue(new[]
                    {
                        new InjectionValue(snapshot.Serial), new InjectionValue(snapshot.Id), StringArray(snapshot.Text),
                        StringArray(snapshot.Buttons), StringArray(snapshot.Controls)
                    });
                }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. StringArray

The `StringArray` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `StringArray`.

#### 3. StringArray

The `StringArray` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `StringArray`.

#### 4. GetGumpId

The `GetGumpId` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetGumpId(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.ServerSerial ?? 0));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetGumpId`.

#### 5. GetGumpSerial

The `GetGumpSerial` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetGumpSerial(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.LocalSerial ?? 0));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetGumpSerial`.

#### 6. GetGumpTextLines

The `GetGumpTextLines` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string[] GetGumpTextLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(GetControlText).Where(text => !string.IsNullOrWhiteSpace(text)).ToArray();
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetGumpTextLines`.

#### 7. GetGumpButtonsDescription

The `GetGumpButtonsDescription` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string[] GetGumpButtonsDescription(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump)
                .Where(IsButtonControl).Select(DescribeControl).ToArray();
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetGumpButtonsDescription`.

#### 8. GetGumpFullLines

The `GetGumpFullLines` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string[] GetGumpFullLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(DescribeControl).ToArray();
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetGumpFullLines`.

Result of the external command: Array - exactly five elements: [0] Integer serial; [1] Integer GumpID; [2] Array<String> non-empty texts; [3] Array<String> descriptions of regular buttons; [4] Array<String> descriptions of all living elements, including nested ones. An invalid/closed or ignored gump by this script produces an empty array []. ID with the most significant bit is represented by negative Integer. An empty text array in itself does not mean there is no window.


## Examples

### Read both IDs

```vb
# Read both IDs
#
# Reads one consistent snapshot of a server gump and its controls.
#
# Array with exactly five fields: [0] Integer serial; [1] Integer GumpID; [2] Array<String>
# nonblank texts; [3] Array<String> ordinary button descriptions; [4] Array<String> all live
# controls, including nested controls. An invalid, closed or ignored gump returns []. High-bit
# IDs appear as negative Integers; use Hex to display their bits.

SUB Main()
    # 0 selects the first server gump. Check GetArrayLength(info)=5 before indexing. info[0] is the
    # serial and info[1] is the GumpID from the same snapshot.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        UO.Print('Serial=' + Hex(info[0]))
        UO.Print('GumpID=' + Hex(info[1]))
    END IF
END SUB
```

**Parameter and execution notes:**

- 0 selects the first server gump. Check GetArrayLength(info)=5 before indexing. info[0] is the serial and info[1] is the GumpID from the same snapshot.

### List the actual ButtonIDs

```vb
# List the actual ButtonIDs
#
# Reads one consistent snapshot of a server gump and its controls.
#
# Array with exactly five fields: [0] Integer serial; [1] Integer GumpID; [2] Array<String>
# nonblank texts; [3] Array<String> ordinary button descriptions; [4] Array<String> all live
# controls, including nested controls. An invalid, closed or ignored gump returns []. High-bit
# IDs appear as negative Integers; use Hex to display their bits.

SUB Main()
    # info[3] contains button descriptions. i is a string-array index; the ButtonID field in each
    # description is the ID to use for a reply. Radio buttons belong to the full control list.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR buttons = info[3]
        VAR i = 0
        WHILE i < GetArrayLength(buttons)
            UO.Print(buttons[i])
            i = i + 1
        WEND
    END IF
END SUB
```

**Parameter and execution notes:**

- info[3] contains button descriptions. i is a string-array index; the ButtonID field in each description is the ID to use for a reply. Radio buttons belong to the full control list.

### Keep text before closing

```vb
# Keep text before closing
#
# Reads one consistent snapshot of a server gump and its controls.
#
# Array with exactly five fields: [0] Integer serial; [1] Integer GumpID; [2] Array<String>
# nonblank texts; [3] Array<String> ordinary button descriptions; [4] Array<String> all live
# controls, including nested controls. An invalid, closed or ignored gump returns []. High-bit
# IDs appear as negative Integers; use Hex to display their bits.

SUB Main()
    # info[2] is a text copy. CloseSimpleGump(0) closes locally only when NoClose is absent and
    # returns no value. Saved texts remain valid; test their array length before reading texts[0].

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR texts = info[2]
        UO.CloseSimpleGump(0)
        IF GetArrayLength(texts) > 0 THEN
            UO.Print(texts[0])
        END IF
    END IF
END SUB
```

**Parameter and execution notes:**

- info[2] is a text copy. CloseSimpleGump(0) closes locally only when NoClose is absent and returns no value. Saved texts remain valid; test their array length before reading texts[0].

---

[ru](API-UO-GetGumpInfo) · [en](API-UO-GetGumpInfo-en) · [uk](API-UO-GetGumpInfo-uk) · [de](API-UO-GetGumpInfo-de) · [fr](API-UO-GetGumpInfo-fr) · [it](API-UO-GetGumpInfo-it) · [es](API-UO-GetGumpInfo-es) · [zh-tw](API-UO-GetGumpInfo-zh-tw) · [ja](API-UO-GetGumpInfo-ja) · [ko](API-UO-GetGumpInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
