[Українська](API-UO-GetAltName) · [Русский](RU-API-UO-GetAltName) · [English](EN-API-UO-GetAltName) · [Deutsch](DE-API-UO-GetAltName) · [Français](FR-API-UO-GetAltName) · [Italiano](IT-API-UO-GetAltName) · [Español](ES-API-UO-GetAltName) · [繁體中文](ZH-TW-API-UO-GetAltName) · [日本語](JA-API-UO-GetAltName) · [한국어](KO-API-UO-GetAltName)

# UO.GetAltName

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetAltName(object? arg0);
```

Reads the character's title known to the client: for example, profession or signature after the name.

## Parameters

- `ObjID` — Required serial/ID object, not type and not cliloc. Allows int, decimal/hex string, self, backpack, lasttarget, finditem or name AddObject. 0 means no object.

## Return value

string — text of the Title field for Mobile. Empty string if title is unknown, the object is not a character, or ID is missing. It is not serial, a full name, or an array of properties. GetAltName uses the same field as GetTitle.

## Behavior

- The call itself reads local data, does not wait for the server and does not send a single click. To request a name/title, use ClickOnObject alone; the response comes asynchronously.
- An empty string is also acceptable for an existing character. The Exists check answers another question: whether the object is loaded.
- In this implementation, the alternate name is mapped to the character's Title field.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Title of your character - direct script

**Parameters and execution flow:**

- ObjID=self — character of the current client.
- title contains only the title; an empty field does not mean a script error.

```csharp
var title = UO.GetAltName("self");
UO.Print(title);
```

### 2. Check selected character - script function

**Parameters and execution flow:**

- ObjID=id — serial of the last target. GetName and title are read separately.
- The item target does not have a Title field and will give an empty string.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        var title = UO.GetAltName(id);
        if (Truth(title != ""))
        {
            UO.Print(UO.GetName(id) + " " + title);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Prompt for name before reading - script class

**Parameters and execution flow:**

- 350 — example of a pause in milliseconds after a single click; this is not a getter parameter.
- The server may respond later or may not transfer the title. Preserve handling of empty string.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ClickOnObject(id);
            UO.Wait(350);
            UO.Print(UO.GetAltName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
