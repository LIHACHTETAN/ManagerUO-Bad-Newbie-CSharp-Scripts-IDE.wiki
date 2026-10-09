# UO.GetMenuItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the items of the already open old server menu.

## Exact syntax

```text
UO.GetMenuItems(Caption:Any) -> Any
```

## Parameters

- `Caption` — Substring of the old server menu title; search OrdinalIgnoreCase. An empty line matches any header.

## Returns

Array lines. Item name/description lines GetYokoItems. Missing a suitable menu results in an empty array.

## Behavior

- The last non-Disposed menu with a matching title substring is selected. The command does not open the menu, does not put hook and does not select the item. This is not a context menu and not a regular server gump.
- The order corresponds to the points of the model. The list is a snapshot; subsequent menu changes do not update the saved array.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Reads the items of the already open old server menu. At this stage `GetMenuItems` are called. The last non-Disposed menu with a matching title substring is selected. The command does not open the menu, does not put hook and does not select the item. This is not a context menu and not a regular server gump. The order corresponds to the points of the model. The list is a snapshot; subsequent menu changes do not update the saved array.

```csharp
case "getmenuitems": return StringArray(bridge.GetMenuItems(Text(0), false));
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

#### 4. GetMenuItems

The `GetMenuItems` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string[] GetMenuItems(string caption, bool extended) => Invoke(() =>
        {
            SessionMenu menu = _world.ServerMenus.Snapshot().LastOrDefault(value => !value.IsDisposed
                && value.YokoCaption.IndexOf(caption ?? string.Empty, StringComparison.OrdinalIgnoreCase) >= 0);
            return menu == null ? Array.Empty<string>() : extended ? menu.GetYokoItemsEx() : menu.GetYokoItems();
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetMenuItems`.

#### 5. GetYokoItems

The `GetYokoItems` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
internal string[] GetYokoItems() => Items.Select(i => i.Name).ToArray();
```

Project source: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; function `GetYokoItems`.

#### 6. GetYokoItems

The `GetYokoItems` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
internal string[] GetYokoItems() => IsDisposed ? Array.Empty<string>() : _data.Items.Select(item =>
        $"0x{item.Index:X4}|0x{item.Cliloc:X8}|{Client.UO.FileManager.Clilocs.GetString(item.Cliloc)}|0x{item.Flags:X4}|0x{item.Hue:X4}").ToArray();
```

Project source: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; function `GetYokoItems`.

Result of the external command: Array lines. Item name/description lines GetYokoItems. Missing a suitable menu results in an empty array.


## Examples

### Display all items

```vb
# Display all items
#
# Reads the items of the already open old server menu.
#
# Array lines. Item name/description lines GetYokoItems. Missing a suitable menu results in an
# empty array.

SUB Main()
    # An empty array is loop safe.

    # An empty array is loop safe.
    VAR items = UO.GetMenuItems('')
    FOR i = 0 TO GetArrayLength(items)-1
        UO.Print(items[i])
    NEXT
END SUB
```

**Parameter and execution notes:**

- An empty array is loop safe.

### First point

```vb
# First point
#
# Reads the items of the already open old server menu.
#
# Array lines. Item name/description lines GetYokoItems. Missing a suitable menu results in an
# empty array.

SUB Main()
    # Index 0 is read only after checking the size.

    # Index 0 is read only after checking the size.
    VAR items = UO.GetMenuItems('')
    IF GetArrayLength(items) > 0 THEN
        UO.Print(items[0])
    END IF
END SUB
```

**Parameter and execution notes:**

- Index 0 is read only after checking the size.

### Save snapshot before closing

```vb
# Save snapshot before closing
#
# Reads the items of the already open old server menu.
#
# Array lines. Item name/description lines GetYokoItems. Missing a suitable menu results in an
# empty array.

SUB Main()
    # The array remains available after canceling the server menu.

    # The array remains available after canceling the server menu.
    VAR items = UO.GetMenuItems('')
    UO.CloseMenu()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Parameter and execution notes:**

- The array remains available after canceling the server menu.

---

[ru](API-UO-GetMenuItems) · [en](API-UO-GetMenuItems-en) · [uk](API-UO-GetMenuItems-uk) · [de](API-UO-GetMenuItems-de) · [fr](API-UO-GetMenuItems-fr) · [it](API-UO-GetMenuItems-it) · [es](API-UO-GetMenuItems-es) · [zh-tw](API-UO-GetMenuItems-zh-tw) · [ja](API-UO-GetMenuItems-ja) · [ko](API-UO-GetMenuItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
