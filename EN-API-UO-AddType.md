[Українська](API-UO-AddType) · [Русский](RU-API-UO-AddType) · [English](EN-API-UO-AddType) · [Deutsch](DE-API-UO-AddType) · [Français](FR-API-UO-AddType) · [Italiano](IT-API-UO-AddType) · [Español](ES-API-UO-AddType) · [繁體中文](ZH-TW-API-UO-AddType) · [日本語](JA-API-UO-AddType) · [한국어](KO-API-UO-AddType)

# UO.AddType

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.AddType(object? arg0);
void UO.AddType(object? arg0, object? arg1);
```

Stores a friendly name for the item or body graphic type mobile. For example, after UO.AddType("bandage", 0x0E21) you can search for or use bandages through the name "bandage" without repeating the numeric type on each line. This is setting up a name → Graphic mapping, not creating an item or remembering one specific ID.

## Parameters

- `name` - Required string in quotes - your type name. Edge spaces are removed, case is not important: "Bandage" and "bandage" are one entry. Empty string, numeric name, word any, character | and control characters are prohibited. This is the parameter value, not a new variable or UO command: subsequent calls also require quotes.
- `type` - Optional int 0..65535: Graphic/type, such as 0x0E21 or 3617. A string with a decimal/hexadecimal number or the name of an already saved type is acceptable; the latter copies its current number, does not create a connection between names. ID of the form 0x40001001, negative number, fraction and unknown name are not accepted. If there is no argument, a selection cursor appears: click on the loaded item, including inside the container, or mobile. The Graphic of the selected object is saved; ground surface and static tile are not suitable.

## Return value

void - no return value. Write on a separate line, without var result = and without comparison with true/1. The command does not return the selected type, serial, or success flag. When canceling with the mouse, the old entry is retained; if there was no name before, it remains undefined. The next line of script runs after a normal cancel, so don't automatically trigger the action assuming the user has definitely selected a new item.

## Behavior

- The form AddType(name, type) stores the number immediately, without a cursor and without a network action. A repeat with the same name replaces its type. An erroneous value does not destroy the previous entry. The form AddType(name) is waiting for selection; Esc, replacing the cursor with another action, or an inappropriate target leaves the entry unchanged. Forcibly stopping the script interrupts the wait and frees only the cursor that belongs to it.
- Type names are kept separate from AddObject: the same word can denote type in FindType and serial in UseObject. AddType("supply", 0x0E21) does not by itself make UseObject("supply") valid. For a specific item, use AddObject/GetSerial; for a family of items - AddType and the type parameter.
- Names are resolved in the type parameters FindType (all forms), FindTypeEx, FindTypesArrayEx, FindList, FindNotoriety, GetWorldItems, UseType, UseFromGround, Count, CountGround, CountEx, EquipT, WaitTargetType, WaitTargetGround and WaitTargetObjectType. In masks of types GetMobiles/FindAnyType/WaitTarget you can combine names via | or array; the rules of notoriety remain separate. The words human/near and other FindMobile filters are not overridden.
- Only Graphic is saved, no color, quantity, container, item name, layer or properties. Two items of the same type of different colors require a separate color in the search. The entry does not confirm that the item currently exists, is available, or that the server will allow the action.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Raise one found stack of gold - direct script

**Parameters and execution flow:**

- gold_stack - name; 0x0EED – Graphic gold. FindType: -1 - any color, ground - earth, 2 - search radius. The string serial or an empty string is returned.
- MoveItem receives the found serial, 0 for the entire stack and backpack as the destination. This is one stack, not all the stacks in the radius. Transfer availability and actual results depend on the server; the type definition itself does not carry anything.

```csharp
UO.AddType("gold_stack", 0x0EED);
var item = UO.FindType("gold_stack", -1, "ground", 2);
if (Truth(item == ""))
{
    UO.Print("No loaded gold stack within 2 tiles");
    return null;
}
var moved = UO.MoveItem(item, 0, "backpack");
if (Truth(moved == 0))
{
    UO.Print("Move request failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Use bandage only when low on health - script function

**Parameters and execution flow:**

- The string number 0x0E21 is stored as an int Graphic. Life/MaxHP compares the character's HP. FindType searches for any color recursively in the knapsack; -1 in distance uses standard search behavior.
- self is the purpose of application, bandage after FindType is a variable with serial. The target's queue is prepared before using the item. The script sends the usage and does not assert that the treatment has already completed; The timer/treatment rules depend on the server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddType("bandage", "0x0E21");
    if (Truth(UO.Life() >= UO.MaxHP()))
    {
        return null;
    }

    var bandage = UO.FindType("bandage", -1, "backpack", -1, true);
    if (Truth(bandage == ""))
    {
        UO.Print("No loaded bandages in backpack");
        return null;
    }

    UO.WaitTargetObject("self");
    UO.UseObject(bandage);
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Assign your tool to the mouse, apply it as a separate procedure - script class

**Parameters and execution flow:**

- Main contains only name, so the cursor opens. The tool type is saved, not its ID and not its color. UseSavedTool is a normal standalone procedure C#, not a built-in command.
- UseType searches for an instance of a saved type of any color in the backpack and uses it; returns int serial or 0 if absent. If the name was never defined, it is an argument error, not the result of 0. After unassignment, Main does not call UseSavedTool.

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
        UO.AddType("my_tool");
        return null;
    }

    void UseSavedTool()
    {
        var used = UO.UseType("my_tool", -1, "backpack");
        if (Truth(used == 0))
        {
            UO.Print("No matching loaded tool in backpack");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
