# UO.GetBuffBarInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns a snapshot buff icons of the current character.

## Exact syntax

```text
UO.GetBuffBarInfo() -> Any
```

## Parameters

No parameters.

## Returns

Array lines of format type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 for Timer=uint.MaxValue; otherwise max(0,Timer-Time.Ticks). No character/icons - empty array.

## Behavior

- The data is taken from Player.BuffIcons.Values, without a request to the server. The remainingMilliseconds value refers to the client timer and may be out of date; -1 indicates an indefinite timer, not an error. Text can contain | characters, so it is not expected to have exactly four prime words.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Returns a snapshot buff icons of the current character. At this stage `GetBuffBarInfo` are called. The data is taken from Player.BuffIcons.Values, without a request to the server. The remainingMilliseconds value refers to the client timer and may be out of date; -1 indicates an indefinite timer, not an error. Text can contain | characters, so it is not expected to have exactly four prime words.

```csharp
case "getbuffbarinfo": return StringArray(bridge.GetBuffBarInfo());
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

#### 4. GetBuffBarInfo

The `GetBuffBarInfo` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string[] GetBuffBarInfo() => Invoke(() => _world.Player?.BuffIcons.Values
            .Select(buff => string.Join("|",
                (int)buff.Type,
                buff.Graphic,
                buff.Timer == uint.MaxValue ? -1 : Math.Max(0L, buff.Timer - Time.Ticks),
                buff.Text ?? string.Empty))
            .ToArray() ?? Array.Empty<string>());
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetBuffBarInfo`.

Result of the external command: Array lines of format type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 for Timer=uint.MaxValue; otherwise max(0,Timer-Time.Ticks). No character/icons - empty array.


## Examples

### Display snapshot buff bar

```vb
# Display snapshot buff bar
#
# Returns a snapshot buff icons of the current character.
#
# Array lines of format type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 for
# Timer=uint.MaxValue; otherwise max(0,Timer-Time.Ticks). No character/icons - empty array.

SUB Main()
    # Each line contains type, graphic, the remainder of the timer, and text.

    # Each line contains type, graphic, the remainder of the timer, and text.
    VAR buffs = UO.GetBuffBarInfo()
    FOR i = 0 TO GetArrayLength(buffs)-1
        UO.Print(buffs[i])
    NEXT
END SUB
```

**Parameter and execution notes:**

- Each line contains type, graphic, the remainder of the timer, and text.

### Number of known buffs

```vb
# Number of known buffs
#
# Returns a snapshot buff icons of the current character.
#
# Array lines of format type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 for
# Timer=uint.MaxValue; otherwise max(0,Timer-Time.Ticks). No character/icons - empty array.

SUB Main()
    # The size reflects the current client icons.

    # The size reflects the current client icons.
    VAR buffs = UO.GetBuffBarInfo()
    UO.Print(STR(GetArrayLength(buffs)))
END SUB
```

**Parameter and execution notes:**

- The size reflects the current client icons.

### Fresh shot after a break

```vb
# Fresh shot after a break
#
# Returns a snapshot buff icons of the current character.
#
# Array lines of format type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 for
# Timer=uint.MaxValue; otherwise max(0,Timer-Time.Ticks). No character/icons - empty array.

SUB Main()
    # The new call rereads the current set; the old array remains a snapshot.

    # The new call rereads the current set; the old array remains a snapshot.
    VAR before = UO.GetBuffBarInfo()
    WAIT(1000)
    VAR after = UO.GetBuffBarInfo()
    UO.Print(STR(GetArrayLength(before))+' '+STR(GetArrayLength(after)))
END SUB
```

**Parameter and execution notes:**

- The new call rereads the current set; the old array remains a snapshot.

---

[ru](API-UO-GetBuffBarInfo) · [en](API-UO-GetBuffBarInfo-en) · [uk](API-UO-GetBuffBarInfo-uk) · [de](API-UO-GetBuffBarInfo-de) · [fr](API-UO-GetBuffBarInfo-fr) · [it](API-UO-GetBuffBarInfo-it) · [es](API-UO-GetBuffBarInfo-es) · [zh-tw](API-UO-GetBuffBarInfo-zh-tw) · [ja](API-UO-GetBuffBarInfo-ja) · [ko](API-UO-GetBuffBarInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
