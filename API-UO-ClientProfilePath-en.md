# UO.ClientProfilePath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns the current client profile directory.

## Exact syntax

```text
UO.ClientProfilePath() -> String
```

## Parameters

No parameters.

## Returns

String — path to the directory. This is not Boolean, not an array, and not ID. An empty path means the value is not available; don't use it as your default current working folder.

## Behavior

- Read ProfileManager.ProfilePath; if the profile has not yet been selected, an empty string is returned. The call itself does not create a profile and does not transfer settings.
- The command only reads the path, does not open, create or save anything. The trailing delimiter should not be assumed; example helper adds it if necessary.
- The name is game/client API and spelled with UO. ClientPath returns the client directory, ClientProfilePath returns the active profile directory.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. ExecuteClientApiCompatibility

Selects branch ClientProfilePath and reads bridge.CurrentProfilePath.

Wraps the path in InjectionValue with the value String; there is no network request.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Read ProfileManager.ProfilePath; if the profile has not yet been selected, an empty string is returned. The call itself does not create a profile and does not transfer settings.


## Examples

### Read the path

```vb
# Read the path
#
# Returns the current client profile directory.
#
# String — path to the directory. This is not Boolean, not an array, and not ID. An empty path
# means the value is not available; don't use it as your default current working folder.

SUB Main()
    # There are no arguments. folder - string; an empty value is processed separately.

    # There are no arguments. folder - string; an empty value is processed separately.
    VAR folder = UO.ClientProfilePath()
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
# Returns the current client profile directory.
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
# Returns the current client profile directory.
#
# String — path to the directory. This is not Boolean, not an array, and not ID. An empty path
# means the value is not available; don't use it as your default current working folder.

SUB Main()
    # ChildPath is shown in its entirety: folder is the resulting directory, leaf is the file name.
    # This is a string concatenation for a given name, not a universal path normalizer.
    # The file is not created or read; First you can check the resulting string.

    VAR folder = UO.ClientProfilePath()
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

[ru](API-UO-ClientProfilePath) · [en](API-UO-ClientProfilePath-en) · [uk](API-UO-ClientProfilePath-uk) · [de](API-UO-ClientProfilePath-de) · [fr](API-UO-ClientProfilePath-fr) · [it](API-UO-ClientProfilePath-it) · [es](API-UO-ClientProfilePath-es) · [zh-tw](API-UO-ClientProfilePath-zh-tw) · [ja](API-UO-ClientProfilePath-ja) · [ko](API-UO-ClientProfilePath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
