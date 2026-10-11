[Українська](API-UO-GetNotoriety) · [Русский](RU-API-UO-GetNotoriety) · [English](EN-API-UO-GetNotoriety) · [Deutsch](DE-API-UO-GetNotoriety) · [Français](FR-API-UO-GetNotoriety) · [Italiano](IT-API-UO-GetNotoriety) · [Español](ES-API-UO-GetNotoriety) · [繁體中文](ZH-TW-API-UO-GetNotoriety) · [日本語](JA-API-UO-GetNotoriety) · [한국어](KO-API-UO-GetNotoriety)

# UO.GetNotoriety

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.GetNotoriety();
int UO.GetNotoriety(object? arg0);
```

Reads the character's reputation from the client model.

## Parameters

- `id` — Optional object only in the specified one-parameter forms: serial number/hex string, "self", "lasttarget" or name AddObject. This is not a graphic/type. Without argument, one's own character is read. Before reading another object, check UO.Exists; an unknown name does not open the target cursor.
- `ObjID` — Optional object only in the specified one-parameter forms: serial number/hex string, "self", "lasttarget" or name AddObject. This is not a graphic/type. Without argument, one's own character is read. Before reading another object, check UO.Exists; an unknown name does not open the target cursor.

## Return value

int — 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer, 7=invulnerable. This is a status code, not hue, karma or fame. Unknown mobile gives 0.

## Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Display the current value of your character - direct script

**Parameters and execution flow:**

- A call without arguments refers to self. The character's reputation is stored in value.
- Convert.ToString converts the number to be output and does not change the meaning of the result.

```csharp
var value = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(value));
```

### 2. Use Value in Application Validation - Script Function

**Parameters and execution flow:**

- The value is read once without any arguments. The character's reputation is used in the calculation or condition shown.
- Numerical thresholds are examples of script conditions and not new client limits. The field stores the server units and restrictions described above.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetNotoriety();
    if (Truth(value == 3) || Truth(value == 4))
    {
        UO.Print("Gray or criminal notoriety");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Read property of selected object - script class

**Parameters and execution flow:**

- The single argument selects the lasttarget object; its serial must be known to the client. Graphic/type is not passed here.
- The data of another object may be unknown even with positive Exists. For the coordinates of an item in a bag, the position of the container is obtained, not the world point.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var targetValue = UO.GetNotoriety("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(targetValue));
        }
        else
        {
            UO.Print("Target is not loaded");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
