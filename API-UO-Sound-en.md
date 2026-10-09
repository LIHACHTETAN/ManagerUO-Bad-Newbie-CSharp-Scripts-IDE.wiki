# UO.Sound

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Plays sound by ID from client resources.

## Exact syntax

```text
UO.Sound(soundId:Any) -> Unit
```

## Parameters

- `soundId` — Integer ID sound resources UO; not the path to WAV and not duration.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- ExecuteLegacyManualAlias calls bridge.PlaySound, where RequireGameView("PlaySound").Audio.PlaySound(sound) is executed on the game thread.
- Requires an open graphics window with audio. A GUI missing error may terminate the call; This Unit command does not return a playback result. For a local file use PlayWav.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Plays sound by ID from client resources.

ExecuteLegacyManualAlias calls bridge.PlaySound, where RequireGameView("PlaySound").Audio.PlaySound(sound) is executed on the game thread.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. PlaySound

ExecuteLegacyManualAlias calls bridge.PlaySound, where RequireGameView("PlaySound").Audio.PlaySound(sound) is executed on the game thread.

Requires an open graphics window with audio. A GUI missing error may terminate the call; This Unit command does not return a playback result. For a local file use PlayWav.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `PlaySound`.

#### 3. RequireGameView

Requires an open graphics window with audio. A GUI missing error may terminate the call; This Unit command does not return a playback result. For a local file use PlayWav.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `RequireGameView`.

Requires an open graphics window with audio. A GUI missing error may terminate the call; This Unit command does not return a playback result. For a local file use PlayWav.


## Examples

### Direct call

```vb
# Direct call
#
# Plays sound by ID from client resources.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Plays sound by ID from client resources.

    # Plays sound by ID from client resources.
    UO.Sound(0x0040)
End Sub
```

**Parameter and execution notes:**

- Plays sound by ID from client resources.

### Explicit option

```vb
# Explicit option
#
# Plays sound by ID from client resources.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # ExecuteLegacyManualAlias calls bridge.PlaySound, where
    # RequireGameView("PlaySound").Audio.PlaySound(sound) is executed on the game thread.

    # ExecuteLegacyManualAlias calls bridge.PlaySound, where RequireGameView("PlaySound").Audio.PlaySound(sound) is executed on the game thread.
    Dim soundId = 0x0040
    UO.Sound(soundId)
End Sub
```

**Parameter and execution notes:**

- ExecuteLegacyManualAlias calls bridge.PlaySound, where RequireGameView("PlaySound").Audio.PlaySound(sound) is executed on the game thread.

### Complete helper function

```vb
# Complete helper function
#
# Plays sound by ID from client resources.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Requires an open graphics window with audio. A GUI missing error may terminate the call;
    # This Unit command does not return a playback result. For a local file use
    # PlayWav.

    # Requires an open graphics window with audio. A GUI missing error may terminate the call; This Unit command does not return a playback result. For a local file use PlayWav.
    UO.Sound(0x0040)
    UO.Wait(250)
    UO.Print("Sound request made")
End Sub
```

**Parameter and execution notes:**

- Requires an open graphics window with audio. A GUI missing error may terminate the call; This Unit command does not return a playback result. For a local file use PlayWav.

---

[ru](API-UO-Sound) · [en](API-UO-Sound-en) · [uk](API-UO-Sound-uk) · [de](API-UO-Sound-de) · [fr](API-UO-Sound-fr) · [it](API-UO-Sound-it) · [es](API-UO-Sound-es) · [zh-tw](API-UO-Sound-zh-tw) · [ja](API-UO-Sound-ja) · [ko](API-UO-Sound-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
