[Українська](API-UO-MoveItems) · [Русский](RU-API-UO-MoveItems) · [English](EN-API-UO-MoveItems) · [Deutsch](DE-API-UO-MoveItems) · [Français](FR-API-UO-MoveItems) · [Italiano](IT-API-UO-MoveItems) · [Español](ES-API-UO-MoveItems) · [繁體中文](ZH-TW-API-UO-MoveItems) · [日本語](JA-API-UO-MoveItems) · [한국어](KO-API-UO-MoveItems)

# UO.MoveItems

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.MoveItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

Transfers all suitable items directly from one container to another or to the ground. Items are selected by graphic and hue; each stack is transferred entirely. This is carrying things, not character walking or interactive activation of MassMove.

## Parameters

- `Container` — Serial of the source container, such as backpack, "backpack", name AddObject, or hex-ID. The content must already be downloaded. 0 is not a valid source; ground does not select things around the character. For a backpack, use backpack rather than self.
- `ItemsType` - Graphic item, for example 0x0EED - gold. Not ID things and not the mobile body. Negative number or 0xFFFF - all types. Array/type mask is not accepted.
- `ItemsColor` — Hue things. -1 (or other negative number) and 0xFFFF - any; 0 - only hue 0. Not serial and not notoriety.
- `MoveIntoID` — Serial of the destination container or object alias. For your backpack - backpack. For land - the number 0 (also ground/"ground"/UO.Ground()). The source and destination must be different. -1 is not short for backpack in this command. Self - serial mobile rather than automatically replacing his backpack.
- `X` — For a non-zero container, the position INSIDE its gump; -1,-1 leave the placement to the server. On the ground - world coordinates 0..65535, both are required and non-negative. Not the screen pixels of the game world and not the end point of the route.
- `Y` — For a non-zero container, the position INSIDE its gump; -1,-1 leave the placement to the server. On the ground - world coordinates 0..65535, both are required and non-negative. Not the screen pixels of the game world and not the end point of the route.
- `Z` — Height of the world when laid out on the ground; use the actual altitude of the site (protocol range -128..127). In the container example, indicate 0. This is not an equipment layer index.
- `DelayMS` — Delay between accepted requests in milliseconds. In reality, max(GrabDelay, max(0, DelayMS)); there is also a wait after the last transfer sent. 350 does not mean 350 items and does not guarantee confirmation in 350 ms.

## Return value

Registration object? actually returns int 1/true if at least one transfer request is accepted, otherwise 0/false. This is not a number of items or a guarantee that ALL matches will be carried over. Check the content after the server responds. An emergency cancellation aborts the procedure and is not required to return false.

## Behavior

- All eight arguments are required. A list of direct children of the original container is created once; There is no recursive traversal. Once a bag is included in the list, it is moved as one item along with its contents, rather than being unpacked.
- Takes the entire current stack of each match. The limit on the number of items or units is not set by this command; for such scenarios see [UO.MassMove](EN-API-UO-MassMove). Ignore is not used as an additional filter for this sample.
- Before each action, it re-checks that the item is still in its original container. Prohibition of nesting a container in itself/descendant and unavailability of the item may result in a skip. A queue is not a transaction: actions already submitted are not rolled back.
- If source=0, identical source/destination or ground with negative X/Y, returns 0 and reports an error. The server determines the resolution, range, capacity and final result. Do not perform other operations with lifted items at the same time.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Collect gold from a selected chest into a backpack - direct script

**Parameters and execution flow:**

- 0x0EED - type of gold; -1 to ItemsColor — any hue. -1,-1 after backpack - automatic position in the gump, not the ground. 350 ms - the minimum desired delay, taking into account GrabDelay. All straight stacks of gold are taken whole.

```csharp
var source = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(source == 0) || Truth(source == UO.Backpack()) || !(Truth(UO.Exists(source))))
{
    return null;
}
var sent = UO.MoveItems(source, 0x0EED, -1, "backpack", -1, -1, 0, 350);
if (Truth(Truth(sent) == false))
{
    UO.Print("No gold transfer request was accepted");
}

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Place bandages in the specified location of the chest gump - script function

**Parameters and execution flow:**

- 0x0E21 - bandages, not a human body. backpack - source, destination - serial of the chest. All matches are directed to one point 30,40; the server can merge the stacks or adjust the position.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var destination = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(destination == 0) || Truth(destination == UO.Backpack()) || !(Truth(UO.Exists(destination))))
    {
        return null;
    }

    var sent = UO.MoveItems("backpack", 0x0E21, -1, destination, 30, 40, 0, 350);
    if (Truth(sent != 0))
    {
        UO.Print("Transfer requested; verify the destination contents");
    }

    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Place all straight stacks of the selected type side by side on the ground - scenario class

**Parameters and execution flow:**

- itemType specifies the type, not the quantity; all of its straight stacks are carried in a backpack. X+1/Y/Z is an example of an adjacent point at the same height: for a slope/wall, select the correct coordinate. 0 assignment is required for world mode. true only indicates an accepted request, not a freed backpack.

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
        if (!(Truth(DropTypeBesideMe(0x0EED))))
        {
            UO.Print("No ground drop request was accepted");
        }

        return null;
    }

    dynamic DropTypeBesideMe(dynamic itemType)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        var x = UO.GetX() + 1;
        var y = UO.GetY();
        var z = UO.GetZ();
        return UO.MoveItems("backpack", itemType, -1, 0, x, y, z, 350);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
