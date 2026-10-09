# UO.CharName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the character's name.

## Exact syntax

```text
UO.CharName() -> Any
```

## Parameters

No parameters.

## Returns

String is a name known to the client. An empty string means an empty/unknown value or no object. This is not serial and not the profile path. The game name/title is not translated according to the IDE language.

## Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Reads the character's name. At this stage `GetName` are called. Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls. These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

```csharp
case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetName

The `GetName` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `Get` are called.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetName`.

Result of the external command: String is a name known to the client. An empty string means an empty/unknown value or no object. This is not serial and not the profile path. The game name/title is not translated according to the IDE language.


## Examples

### Show text after login

```vb
# Show text after login
#
# Reads the character's name.
#
# String is a name known to the client. An empty string means an empty/unknown value or no
# object. This is not serial and not the profile path. The game name/title is not translated
# according to the IDE language.

SUB Main()
    # There are no parameters: read self.
    # The empty string is handled explicitly; this is not the text "0".

    # There are no parameters: read self.
    VAR text = UO.CharName()
    IF text <> '' THEN
        UO.Print(text)
    ELSE
        UO.Print('Text is unavailable')
    END IF
END SUB
```

**Parameter and execution notes:**

- There are no parameters: read self.
- The empty string is handled explicitly; this is not the text "0".

### Add text to log message

```vb
# Add text to log message
#
# Reads the character's name.
#
# String is a name known to the client. An empty string means an empty/unknown value or no
# object. This is not serial and not the profile path. The game name/title is not translated
# according to the IDE language.

SUB Main()
    # Your character is read, the value is stored as a line.
    # The + operator joins strings; STR is not needed for this result.

    # Your character is read, the value is stored as a line.
    VAR text = UO.CharName()
    UO.Print('Player имя: ' + text)
END SUB
```

**Parameter and execution notes:**

- Your character is read, the value is stored as a line.
- The + operator joins strings; STR is not needed for this result.

### Compare two photos

```vb
# Compare two photos
#
# Reads the character's name.
#
# String is a name known to the client. An empty string means an empty/unknown value or no
# object. This is not serial and not the profile path. The game name/title is not translated
# according to the IDE language.

SUB Main()
    # Both calls refer to self; WAIT sets the pause 1000 ms.
    # The difference may mean updating data or leaving the world. The example does not change the
    # name or title.

    # Both calls refer to self; WAIT sets the pause 1000 ms.
    VAR previous = UO.CharName()
    WAIT(1000)
    VAR current = UO.CharName()
    IF previous <> current THEN
        UO.Print('Updated text: ' + current)
    END IF
END SUB
```

**Parameter and execution notes:**

- Both calls refer to self; WAIT sets the pause 1000 ms.
- The difference may mean updating data or leaving the world. The example does not change the name or title.

---

[ru](API-UO-CharName) · [en](API-UO-CharName-en) · [uk](API-UO-CharName-uk) · [de](API-UO-CharName-de) · [fr](API-UO-CharName-fr) · [it](API-UO-CharName-it) · [es](API-UO-CharName-es) · [zh-tw](API-UO-CharName-zh-tw) · [ja](API-UO-CharName-ja) · [ko](API-UO-CharName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
