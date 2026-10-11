[Українська](API-UO-PlayWav) · [Русский](RU-API-UO-PlayWav) · [English](EN-API-UO-PlayWav) · [Deutsch](DE-API-UO-PlayWav) · [Français](FR-API-UO-PlayWav) · [Italiano](IT-API-UO-PlayWav) · [Español](ES-API-UO-PlayWav) · [繁體中文](ZH-TW-API-UO-PlayWav) · [日本語](JA-API-UO-PlayWav) · [한국어](KO-API-UO-PlayWav)

# UO.PlayWav

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.PlayWav(object? arg0);
```

Plays a local audio file.

## Parameters

- `file` — Path to the audio file. The absolute path is preserved, the relative path is resolved from CUOEnviroment.ExecutablePath. The extension itself is not checked: the file reads SoundEffect.FromStream.
- `FileName` — Path to the audio file. The absolute path is preserved, the relative path is resolved from CUOEnviroment.ExecutablePath. The extension itself is not checked: the file reads SoundEffect.FromStream.

## Return value

Numeric flag int: 1 - sound.Play() accepted, 0 - no file, playback failed or error caught. This is not the end of playback.

## Behavior

- Bridge opens the file for reading, decodes SoundEffect.FromStream, stores received sounds in a limited _sounds list, and deletes/Dispose old ones when the limit is reached.
- If a file/error does not exist, a message is displayed, the result is 0. The command does not wait for the end of the sound and does not transfer the file to the server.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Plays a local audio file.

```csharp
UO.Print(UO.PlayWav("alert.wav"));
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge opens the file for reading, decodes SoundEffect.FromStream, stores received sounds in a limited _sounds list, and deletes/Dispose old ones when the limit is reached.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.PlayWav("C:\\UO Sounds\\alert.wav"));
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- If a file/error does not exist, a message is displayed, the result is 0. The command does not wait for the end of the sound and does not transfer the file to the server.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var accepted = UO.PlayWav("alert.wav");
        if (Truth(accepted == 0))
        {
            UO.Print("Audio file could not be played");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
