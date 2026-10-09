# UO.ReqProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Prints the well-known profile character text.

## Exact syntax

```text
UO.ReqProfile() -> Unit
UO.ReqProfile(mobile:Any) -> Unit
```

## Parameters

- `mobile` — Optional serial/alias. Without argument - "lasttarget". This is not a local ClassicUO settings profile.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- ExecuteLegacyManualAlias calls GetProfile, then SystemMessage. Bridge.GetProfile sends RequestProfile, then checks CharacterPanels.Profile.CurrentText for up to 3 seconds with pauses 25 ms. Already existing text can be returned immediately; with timeout it displays a message and gives an empty line. This command prints the text but does not return it.
- For the value String use UO.GetProfile. The presence of text is not proof of successful renaming or character status.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Prints the well-known profile character text.

ExecuteLegacyManualAlias calls GetProfile, then SystemMessage. Bridge.GetProfile sends RequestProfile, then checks CharacterPanels.Profile.CurrentText for up to 3 seconds with pauses 25 ms. Already existing text can be returned immediately; with timeout it displays a message and gives an empty line. This command prints the text but does not return it.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. GetProfile

ExecuteLegacyManualAlias calls GetProfile, then SystemMessage. Bridge.GetProfile sends RequestProfile, then checks CharacterPanels.Profile.CurrentText for up to 3 seconds with pauses 25 ms. Already existing text can be returned immediately; with timeout it displays a message and gives an empty line. This command prints the text but does not return it.

For the value String use UO.GetProfile. The presence of text is not proof of successful renaming or character status.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetProfile`.

#### 3. GetProfile

For the value String use UO.GetProfile. The presence of text is not proof of successful renaming or character status.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetProfile`.

For the value String use UO.GetProfile. The presence of text is not proof of successful renaming or character status.


## Examples

### Direct call

```vb
# Direct call
#
# Prints the well-known profile character text.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Prints the well-known profile character text.

    # Prints the well-known profile character text.
    UO.ReqProfile()
End Sub
```

**Parameter and execution notes:**

- Prints the well-known profile character text.

### Explicit option

```vb
# Explicit option
#
# Prints the well-known profile character text.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # ExecuteLegacyManualAlias calls GetProfile, then SystemMessage. Bridge.GetProfile
    # sends RequestProfile, then up to 3 seconds checks CharacterPanels.Profile.CurrentText with
    # pauses 25 ms. Already existing text can be returned immediately; when timeout displays a message and gives
    # empty line. This command prints the text but does not return it.

    # ExecuteLegacyManualAlias calls GetProfile, then SystemMessage. Bridge.GetProfile sends RequestProfile, then checks CharacterPanels.Profile.CurrentText for up to 3 seconds with pauses 25 ms. Already existing text can be returned immediately; with timeout it displays a message and gives an empty line. This command prints the text but does not return it.
    UO.ReqProfile("self")
End Sub
```

**Parameter and execution notes:**

- ExecuteLegacyManualAlias calls GetProfile, then SystemMessage. Bridge.GetProfile sends RequestProfile, then checks CharacterPanels.Profile.CurrentText for up to 3 seconds with pauses 25 ms. Already existing text can be returned immediately; with timeout it displays a message and gives an empty line. This command prints the text but does not return it.

### Complete helper function

```vb
# Complete helper function
#
# Prints the well-known profile character text.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # For the value String use UO.GetProfile. The presence of text is not evidence
    # successful renaming or character status.

    # For the value String use UO.GetProfile. The presence of text is not proof of successful renaming or character status.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.ReqProfile(id)
    End If
End Sub
```

**Parameter and execution notes:**

- For the value String use UO.GetProfile. The presence of text is not proof of successful renaming or character status.

---

[ru](API-UO-ReqProfile) · [en](API-UO-ReqProfile-en) · [uk](API-UO-ReqProfile-uk) · [de](API-UO-ReqProfile-de) · [fr](API-UO-ReqProfile-fr) · [it](API-UO-ReqProfile-it) · [es](API-UO-ReqProfile-es) · [zh-tw](API-UO-ReqProfile-zh-tw) · [ja](API-UO-ReqProfile-ja) · [ko](API-UO-ReqProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
