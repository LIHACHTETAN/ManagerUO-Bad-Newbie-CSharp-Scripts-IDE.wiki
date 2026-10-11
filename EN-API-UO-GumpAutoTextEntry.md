[Українська](API-UO-GumpAutoTextEntry) · [Русский](RU-API-UO-GumpAutoTextEntry) · [English](EN-API-UO-GumpAutoTextEntry) · [Deutsch](DE-API-UO-GumpAutoTextEntry) · [Français](FR-API-UO-GumpAutoTextEntry) · [Italiano](IT-API-UO-GumpAutoTextEntry) · [Español](ES-API-UO-GumpAutoTextEntry) · [繁體中文](ZH-TW-API-UO-GumpAutoTextEntry) · [日本語](JA-API-UO-GumpAutoTextEntry) · [한국어](KO-API-UO-GumpAutoTextEntry)

# UO.GumpAutoTextEntry

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.GumpAutoTextEntry(object? arg0, object? arg1);
```

Sets the value of the element once in the first suitable server gump; if the element does not exist yet, saves the wait.

## Parameters

- `TextEntryID` - int - exact ID of the element of the corresponding type. This is not an index, not a GumpID, and not a serial window; 0 is the usual ID, without substitution of the first element.
- `Value` — string — field text, including an empty line for clearing. Restrictions on the length and allowed characters of the field itself are preserved.

## Return value

void - returns nothing: neither success, nor a new value, nor server confirmation.

## Behavior

- First checks existing windows in the current interface order, then new or updated server layouts. Fires once on the first match of type and ID. For a specific window, use NumGump* with an index.
- All pending fields are applied before automatic button responses. Repeat of the same type and ID in one script replaces a value that has not yet been executed. Limit — 1024 pending client fields; exceeding causes a script error.
- Normal completion of the procedure saves the wait. Canceling an owner or Terminate with its name removes its pendings; TerminateAll deletes everything, including those remaining after completion of procedures. Changing the world clears the queue. Expectations are not saved to the profile.
- Text delimited by a field can be shortened or rejected; the found element still consumes a one-time action. The command does not send a button response and does not wait for the server. To check, use GetGumpInfo/NumGumpTextEntry.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Immediate filling - direct script

**Parameters and execution flow:**

- The first parameter 33 is an example ID of the desired element; replace it with the real ID from InfoGump. The second is the value to be set. If there is no element, the action remains pending.

```csharp
UO.GumpAutoTextEntry(33, "500");
```

### 2. Fill Before Open - Script Function

**Parameters and execution flow:**

- 33 — ID of the element, 100 — example of ButtonID confirmation, 0x40001234 — serial of the object that opens the form. Replace all three values ​​with your own. The field will be filled before the answer, even if the window arrived later.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GumpAutoTextEntry(33, "500");
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

### 3. Replacing a Pending Value - Script Class

**Parameters and execution flow:**

- Both calls use ID 33. If the element has not yet appeared, the last value applies. If the window is already open, both changes are performed immediately in order.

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
        UO.GumpAutoTextEntry(33, "500");
        UO.GumpAutoTextEntry(33, "");
        return null;
    }
}
```
