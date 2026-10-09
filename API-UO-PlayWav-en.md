# UO.PlayWav

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Plays a local audio file.

## Exact syntax

```text
UO.PlayWav(FileName:Any) -> Any
UO.PlayWav(file:String) -> Integer
```

## Parameters

- `file` — Path to the audio file. The absolute path is preserved, the relative path is resolved from CUOEnviroment.ExecutablePath. The extension itself is not checked: the file reads SoundEffect.FromStream.
- `FileName` — Path to the audio file. The absolute path is preserved, the relative path is resolved from CUOEnviroment.ExecutablePath. The extension itself is not checked: the file reads SoundEffect.FromStream.

## Returns

Integer Boolean: 1 - sound.Play() accepted, 0 - no file, playback failure or error caught. This is not the end of playback.

## Behavior

- Bridge opens the file for reading, decodes SoundEffect.FromStream, stores received sounds in a limited list _sounds and deletes/Dispose old ones when the limit is reached.
- If a file/error does not exist, a message is displayed, the result is 0. The command does not wait for the end of the sound and does not transfer the file to the server.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. PlayWav

Plays a local audio file.

Bridge opens the file for reading, decodes SoundEffect.FromStream, stores received sounds in a limited list _sounds and deletes/Dispose old ones when the limit is reached.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `PlayWav`.

#### 2. PlayWav

Bridge opens the file for reading, decodes SoundEffect.FromStream, stores received sounds in a limited list _sounds and deletes/Dispose old ones when the limit is reached.

Integer Boolean: 1 - sound.Play() accepted, 0 - no file, playback failure or error caught. This is not the end of playback.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `PlayWav`.

If a file/error does not exist, a message is displayed, the result is 0. The command does not wait for the end of the sound and does not transfer the file to the server.


## Examples

### Direct call

```vb
# Direct call
#
# Plays a local audio file.
#
# Integer Boolean: 1 - sound.Play() accepted, 0 - no file, playback failure or caught
# error. This is not the end of playback.

Sub Main()
    # Plays a local audio file.

    # Plays a local audio file.
    UO.Print(UO.PlayWav("alert.wav"))
End Sub
```

**Parameter and execution notes:**

- Plays a local audio file.

### Explicit option

```vb
# Explicit option
#
# Plays a local audio file.
#
# Integer Boolean: 1 - sound.Play() accepted, 0 - no file, playback failure or caught
# error. This is not the end of playback.

Sub Main()
    # Bridge opens the file for reading, decodes SoundEffect.FromStream, stores received sounds in
    # limited _sounds list and deletes/Dispose old ones when the limit is reached.

    # Bridge opens the file for reading, decodes SoundEffect.FromStream, stores received sounds in a limited list _sounds and deletes/Dispose old ones when the limit is reached.
    UO.Print(UO.PlayWav("C:\UO Sounds\alert.wav"))
End Sub
```

**Parameter and execution notes:**

- Bridge opens the file for reading, decodes SoundEffect.FromStream, stores received sounds in a limited list _sounds and deletes/Dispose old ones when the limit is reached.

### Complete helper function

```vb
# Complete helper function
#
# Plays a local audio file.
#
# Integer Boolean: 1 - sound.Play() accepted, 0 - no file, playback failure or caught
# error. This is not the end of playback.

Sub Main()
    # If a file/error does not exist, a message is displayed, the result is 0. The team doesn't wait for the end
    # sound and does not transfer the file to the server.

    # If a file/error does not exist, a message is displayed, the result is 0. The command does not wait for the end of the sound and does not transfer the file to the server.
    Dim accepted = UO.PlayWav("alert.wav")
    If accepted = 0 Then
        UO.Print("Audio file could not be played")
    End If
End Sub
```

**Parameter and execution notes:**

- If a file/error does not exist, a message is displayed, the result is 0. The command does not wait for the end of the sound and does not transfer the file to the server.

---

[ru](API-UO-PlayWav) · [en](API-UO-PlayWav-en) · [uk](API-UO-PlayWav-uk) · [de](API-UO-PlayWav-de) · [fr](API-UO-PlayWav-fr) · [it](API-UO-PlayWav-it) · [es](API-UO-PlayWav-es) · [zh-tw](API-UO-PlayWav-zh-tw) · [ja](API-UO-PlayWav-ja) · [ko](API-UO-PlayWav-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
