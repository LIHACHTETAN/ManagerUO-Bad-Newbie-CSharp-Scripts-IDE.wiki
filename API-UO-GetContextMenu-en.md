# UO.GetContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the item strings of the current context menu model.

## Exact syntax

```text
UO.GetContextMenu() -> Any
```

## Parameters

No parameters.

## Returns

Array rows from ServerMenus.Context.GetYokoItems(); if there is no model, an empty array.

## Behavior

- Does not send RequestContextMenu and does not wait for a server response. To get a new menu, first request it separately and wait for the model to appear. ClearContextMenu deletes the model after reading.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Reads the item strings of the current context menu model. At this stage `GetContextMenu` are called. Does not send RequestContextMenu and does not wait for a server response. To get a new menu, first request it separately and wait for the model to appear. ClearContextMenu deletes the model after reading.

```csharp
case "getcontextmenu": return StringArray(bridge.GetContextMenu());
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

#### 4. GetContextMenu

The `GetContextMenu` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string[] GetContextMenu() => Invoke(() => _world.ServerMenus.Context?.GetYokoItems() ?? Array.Empty<string>());
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetContextMenu`.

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

Result of the external command: Array lines from ServerMenus.Context.GetYokoItems(); if there is no model, an empty array.


## Examples

### Read current menu

```vb
# Read current menu
#
# Reads the item strings of the current context menu model.
#
# Array rows from ServerMenus.Context.GetYokoItems(); if there is no model, an empty array.

SUB Main()
    # The existing model is read.

    # The existing model is read.
    VAR entries = UO.GetContextMenu()
    FOR i = 0 TO GetArrayLength(entries)-1
        UO.Print(entries[i])
    NEXT
END SUB
```

**Parameter and execution notes:**

- The existing model is read.

### Request and read later

```vb
# Request and read later
#
# Reads the item strings of the current context menu model.
#
# Array rows from ServerMenus.Context.GetYokoItems(); if there is no model, an empty array.

SUB Main()
    # 500 ms - example pause, not a guarantee of a server response; an empty array is acceptable.

    # 500 ms - example pause, not a guarantee of a server response; an empty array is acceptable.
    UO.RequestContextMenu(UO.Self())
    WAIT(500)
    VAR entries = UO.GetContextMenu()
    UO.Print(STR(GetArrayLength(entries)))
END SUB
```

**Parameter and execution notes:**

- 500 ms - example pause, not a guarantee of a server response; an empty array is acceptable.

### Picture before cleaning

```vb
# Picture before cleaning
#
# Reads the item strings of the current context menu model.
#
# Array rows from ServerMenus.Context.GetYokoItems(); if there is no model, an empty array.

SUB Main()
    # The saved array does not disappear after clearing the menu model.

    # The saved array does not disappear after clearing the menu model.
    VAR entries = UO.GetContextMenu()
    UO.ClearContextMenu()
    UO.Print(STR(GetArrayLength(entries)))
END SUB
```

**Parameter and execution notes:**

- The saved array does not disappear after clearing the menu model.

---

[ru](API-UO-GetContextMenu) · [en](API-UO-GetContextMenu-en) · [uk](API-UO-GetContextMenu-uk) · [de](API-UO-GetContextMenu-de) · [fr](API-UO-GetContextMenu-fr) · [it](API-UO-GetContextMenu-it) · [es](API-UO-GetContextMenu-es) · [zh-tw](API-UO-GetContextMenu-zh-tw) · [ja](API-UO-GetContextMenu-ja) · [ko](API-UO-GetContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
