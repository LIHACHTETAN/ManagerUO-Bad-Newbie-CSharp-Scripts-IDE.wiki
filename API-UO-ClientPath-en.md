# UO.ClientPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns the client installation/executable directory.

## Exact syntax

```text
UO.ClientPath() -> String
```

## Parameters

No parameters.

## Returns

String — path to the directory. This is not Boolean, not an array, and not ID. An empty path means the value is not available; don't use it as your default current working folder.

## Behavior

- Reads CUOEnviroment.ExecutablePath. This is not a driving route, a list of waypoints, a script folder, or a path to game data.
- The command only reads the path, does not open, create or save anything. The trailing delimiter should not be assumed; example helper adds it if necessary.
- The name is game/client API and spelled with UO. ClientPath returns the client directory, ClientProfilePath returns the active profile directory.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. ExecuteClientApiCompatibility

Selects branch ClientPath and reads bridge.ClientPath.

Wraps the path in InjectionValue with the value String; there is no network request.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Reads CUOEnviroment.ExecutablePath. This is not a driving route, a list of waypoints, a script folder, or a path to game data.


## Examples

### Read the path

```vb
# Read the path
#
# Returns the client installation/executable directory.
#
# String — path to the directory. This is not Boolean, not an array, and not ID. An empty path
# means the value is not available; don't use it as your default current working folder.

SUB Main()
    # There are no arguments. folder - string; an empty value is processed separately.

    # There are no arguments. folder - string; an empty value is processed separately.
    VAR folder = UO.ClientPath()
    IF folder = "" THEN
        UO.Print("Folder is not available")
        RETURN
    END IF
    UO.Print(folder)
END SUB
```

**Parameter and execution notes:**

- There are no arguments. folder - string; an empty value is processed separately.

### Compare client folder with profile folder

```vb
# Compare client folder with profile folder
#
# Returns the client installation/executable directory.
#
# String — path to the directory. This is not Boolean, not an array, and not ID. An empty path
# means the value is not available; don't use it as your default current working folder.

SUB Main()
    # These folders have different purposes. The script outputs both lines without changing the
    # configuration or profile.

    # These folders have different purposes. The script outputs both lines without changing the configuration or profile.
    VAR client = UO.ClientPath()
    VAR profile = UO.ClientProfilePath()
    UO.Print("Client: " + client)
    IF profile = "" THEN
        UO.Print("No current profile")
    ELSE
        UO.Print("Profile: " + profile)
    END IF
END SUB
```

**Parameter and execution notes:**

- These folders have different purposes. The script outputs both lines without changing the configuration or profile.

### Full function of building the path to your file

```vb
# Full function of building the path to your file
#
# Returns the client installation/executable directory.
#
# String — path to the directory. This is not Boolean, not an array, and not ID. An empty path
# means the value is not available; don't use it as your default current working folder.

SUB Main()
    # ChildPath is shown in its entirety: folder is the resulting directory, leaf is the file name.
    # This is a string concatenation for a given name, not a universal path normalizer.
    # The file is not created or read; First you can check the resulting string.

    VAR folder = UO.ClientPath()
    VAR filePath = ChildPath(folder, "sample.json")
    IF filePath <> "" THEN
        UO.Print("Example path: " + filePath)
    END IF
END SUB

FUNCTION ChildPath(folder, leaf)
    # Only the name of your own file, for example sample.json.
    IF folder = "" THEN
        RETURN ""
    END IF
    VAR last = Right(folder, 1)
    IF last = "/" OR last = "\" THEN
        RETURN folder + leaf
    END IF
    RETURN folder + "/" + leaf
END FUNCTION
```

**Parameter and execution notes:**

- ChildPath is shown in its entirety: folder is the resulting directory, leaf is the file name. This is a string concatenation for a given name, not a universal path normalizer.
- The file is not created or read; First you can check the resulting string.

---

[ru](API-UO-ClientPath) · [en](API-UO-ClientPath-en) · [uk](API-UO-ClientPath-uk) · [de](API-UO-ClientPath-de) · [fr](API-UO-ClientPath-fr) · [it](API-UO-ClientPath-it) · [es](API-UO-ClientPath-es) · [zh-tw](API-UO-ClientPath-zh-tw) · [ja](API-UO-ClientPath-ja) · [ko](API-UO-ClientPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
