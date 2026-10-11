[Українська](API-UO-EmptyContainer) · [Русский](RU-API-UO-EmptyContainer) · [English](EN-API-UO-EmptyContainer) · [Deutsch](DE-API-UO-EmptyContainer) · [Français](FR-API-UO-EmptyContainer) · [Italiano](IT-API-UO-EmptyContainer) · [Español](ES-API-UO-EmptyContainer) · [繁體中文](ZH-TW-API-UO-EmptyContainer) · [日本語](JA-API-UO-EmptyContainer) · [한국어](KO-API-UO-EmptyContainer)

# UO.EmptyContainer

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.EmptyContainer(object? arg0);
int UO.EmptyContainer(object? arg0, object? arg1);
int UO.EmptyContainer(object? arg0, object? arg1, object? arg2);
```

Transfers all direct contents of a chest, bag, or corpse to the specified container. The first parameter is always the delay in milliseconds. If no source is specified, a local target cursor appears: select the source container. The default destination is the current character's backpack.

## Parameters

- `delay` — First required parameter: delay between transfers, in milliseconds. For example 350 - 0,35 seconds. Integer values ​​are used; negative ones are reduced to 0. GrabDelay is not added separately to this delay. The last pause is saved so that the next line does not overtake the last request.
- `source` — Second optional parameter: serial of the source container, a numeric/hex string or saved object name. lastobject, lastcontainer, lasttarget, lastcorpse, backpack/my are supported. If the parameter is missing or equal to 0, a crosshair appears. Select a container item or a corpse; Esc cancels the action.
- `destination` - The third optional parameter is serial or the saved name of the destination container. backpack/self/my select the character's backpack. receiving/catchbag select the installed SetCatchBag container (or backpack if not installed). lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus are valid if they resolve to an accessible container. An unknown or unset alias gives an error. If the parameter is not specified, the backpack is used; the receiving container setting does not change this choice. Destination must exist and be different from source. Ground/0 is not a valid destination container here.

## Return value

int: 1 if the source was non-empty and a transfer request could be sent for each selected direct item; 0 when source is empty, target cursor cancelled, destination is incorrect, download timeout or partial/complete send failure. This is the result of client requests, not a guarantee of server-confirmed emptying.

## Behavior

- Exact forms: EmptyContainer(delay), EmptyContainer(delay, source), EmptyContainer(delay, source, destination). In game chat with the standard prefix: ,emptycontainer 350; from the script: UO.EmptyContainer(350).
- When aiming, the command waits for selection, cancellation, or emergency stop. The client continues to update the image and network. Esc does not send any carries, does not use the old object, and returns 0. If another sight replaces this selection, the action is also canceled.
- If the content has not yet been downloaded, the client opens the source and waits until 3000 ms for the server to respond. Content that is hidden from the client cannot be transferred without obtaining the server data. An inaccessible/too far away chest or a server ban will result in failure rather than selecting another container.
- After receiving the data, a list of direct items is created. Each stack is migrated in its entirety, with one capture and reset request at a time. The enclosed bag is carried entirely; its contents are not searched separately. New items added later are not included in the current list.
- Before each request, it is re-checked that the item is still in the original container. You cannot nest a container within itself or its own child. If the cursor is occupied by another item, the command does not reset it on your behalf.
- A missing destination container is not replaced by a backpack. A result of 1 does not mean that the server has accepted all actions: if necessary, check the contents after updating the server. An emergency stop interrupts the wait; Actions already sent are not rolled back.
- An unknown stored name or invalid argument format causes a API error rather than a 0 return. Distinguish this from a valid serial missing object: for this the operation returns 0.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Select a chest or corpse with a sight and transfer it to the backpack - direct script

**Parameters and execution flow:**

- The only parameter delay=350 specifies the interval 350 ms. source is missing, so the crosshair appears.
- destination is also missing: the contents go to the character’s backpack. Choose the container/corpse itself, not just one item inside it.
- sent receives 1 or 0. The meaning of 0 combines cancellation, emptiness and failure; See also the magazine for details.

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. From a famous chest to a backpack without a target cursor - script function

**Parameters and execution flow:**

- delay=350; source - the real serial of the chest, replace the approximate ID with yours. The sight does not appear.
- The third parameter is not specified, so destination=backpack. All types of direct items and full stacks are included in the carryover.
- Print prints the client's send result, not the number of items or the server's confirmation.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var source = "0x40001234";
    var sent = UO.EmptyContainer(350, source);
    UO.Print("Client request result: " + Convert.ToString(sent));
    return null;
}
```

### 3. Between two selected containers - script class

**Parameters and execution flow:**

- AddObject with one parameter prompts you to select an object and saves its name. The two selections are made sequentially.
- U EmptyContainer delay=350; source=source_bag; destination=destination_bag. The third parameter specifies a specific bag instead of a backpack.
- The names must refer to different containers. The canceled AddObject removes the previous meaning of its name, so the old bag is not accidentally used.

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
        UO.Print("Select source");
        UO.AddObject("source_bag");
        UO.Print("Select destination");
        UO.AddObject("destination_bag");
        var sent = UO.EmptyContainer(350, "source_bag", "destination_bag");
        UO.Print("Client request result: " + Convert.ToString(sent));
        return null;
    }
}
```

### 4. From the last opened container to a given chest - direct script

**Parameters and execution flow:**

- delay=500 — half-second interval. source=lastcontainer - the last container opened by the server in this client.
- destination - explicit ID of your chest; replace example. lastcontainer and lastobject have different meanings: the last container opened and the last object used.
- Before starting, make sure that the last source you opened was the one you need. The carry does not open its nested bags recursively.

```csharp
var destination = "0x40005678";
UO.EmptyContainer(500, "lastcontainer", destination);
```

### 5. Select a source by sight, specify the destination in advance - script function

**Parameters and execution flow:**

- delay=350; source=0 specifically calls the target cursor, while retaining the ability to pass a third parameter.
- destination=storage points to a previously saved chest. Once you select a source, the content is transferred there.
- Esc returns sent=0 without wrapping. If storage is unknown or does not exist, another container is not automatically selected.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("storage", "0x40005678");
    var sent = UO.EmptyContainer(350, 0, "storage");
    return null;
}
```
