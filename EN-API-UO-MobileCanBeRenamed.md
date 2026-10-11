[Українська](API-UO-MobileCanBeRenamed) · [Русский](RU-API-UO-MobileCanBeRenamed) · [English](EN-API-UO-MobileCanBeRenamed) · [Deutsch](DE-API-UO-MobileCanBeRenamed) · [Français](FR-API-UO-MobileCanBeRenamed) · [Italiano](IT-API-UO-MobileCanBeRenamed) · [Español](ES-API-UO-MobileCanBeRenamed) · [繁體中文](ZH-TW-API-UO-MobileCanBeRenamed) · [日本語](JA-API-UO-MobileCanBeRenamed) · [한국어](KO-API-UO-MobileCanBeRenamed)

# UO.MobileCanBeRenamed

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.MobileCanBeRenamed(object? arg0);
```

Checks the client's known sign of the ability to rename mobile.

## Parameters

- `id` — Mandatory serial/ID of a specific object: int, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not a graphic/type. Unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass self.
- `ObjID` — Mandatory serial/ID of a specific object: int, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not a graphic/type. Unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass self.
- `MobID` — Mandatory serial/ID of a specific object: int, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not a graphic/type. Unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass self.

## Return value

int 1 — the loaded mobile has the attribute IsRenamable. int 0 - the attribute is missing, the object is not mobile, unknown or deleted. This is the last server permission, for example for a pet. The command does not rename the object and does not guarantee that a subsequent request will be accepted by the server.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

## Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After UO.Wait or other action, the object and its flags may change.
- This is the last server permission, for example for a pet. The command does not rename the object and does not guarantee that a subsequent request will be accepted by the server.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Check your own state - direct script

**Parameters and execution flow:**

- The self argument explicitly selects its character. state - 1/0 only.
- This is the last server permission, for example for a pet. The command does not rename the object and does not guarantee that a subsequent request will be accepted by the server.

```csharp
var state = UO.MobileCanBeRenamed("self");
if (Truth(state))
{
    UO.Print("Rename permission flag is present");
}
else
{
    UO.Print("Rename permission flag is absent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Check selected mobile - script function

**Parameters and execution flow:**

- IsNpc excludes subject and unknown object. target stores one serial, not a live link to a changing lasttarget.
- The result refers to the field IsRenamable. The data is updated only after the client receives the appropriate state.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.MobileCanBeRenamed(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Compare state before and after pause - script class

**Parameters and execution flow:**

- UO.Wait(500) — pause in milliseconds. After it, it is separately checked that mobile still exists.
- Two photographs are compared. Intermediate changes may be missed, and this is not a continuous subscription to server events.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.MobileCanBeRenamed(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.MobileCanBeRenamed(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
