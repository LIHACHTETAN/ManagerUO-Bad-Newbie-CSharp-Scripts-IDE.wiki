[Українська](API-UO-Random) · [Русский](RU-API-UO-Random) · [English](EN-API-UO-Random) · [Deutsch](DE-API-UO-Random) · [Français](FR-API-UO-Random) · [Italiano](IT-API-UO-Random) · [Español](ES-API-UO-Random) · [繁體中文](ZH-TW-API-UO-Random) · [日本語](JA-API-UO-Random) · [한국어](KO-API-UO-Random)

# UO.Random

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.Random(object? arg0);
int UO.Random(object? arg0, object? arg1);
```

Returns a random integer. The new form UO.Random(min, max) selects the number FROM min TO max inclusive. The previous form UO.Random(max) is retained: it selects from 0 to max−1. The result can be stored in a variable and used as a delay, coordinate, index or condition.

## Parameters

- `min` — The first argument of the two-argument form ONLY is the lower bound included, an integer from −2147483648 to 2147483647. Can be negative, zero or positive. Should not be more than max. In the one-argument form there is no min, and the passed number means max.
- `max` — In two-argument form, the second argument, the included upper bound int from −2147483648 to 2147483647. In the former one-argument form, a single argument, EXCLUDED upper bound, an integer from 0 to 2147483647; Random(0) returns 0. A negative max in one-argument form is not allowed.

## Return value

int is one pseudo-random integer. With two arguments min ≤ result ≤ max; both borders can fall out. With one positive argument 0 ≤ result < max. Repeating a previously drawn number is acceptable: the team does not select numbers without repetitions.

## Behavior

- Exactly two forms are supported: UO.Random(max) and UO.Random(min, max). A call without arguments is not registered. For a "from and to" range, use two arguments.
- Random(5, 5) always returns 5. Random(10, 1) reports a range error: boundaries are not silently swapped. Random(-10, -1) is correct because −10 is less than −1.
- Both boundaries are integers int; for decimal fractions, you can select whole units of the desired scale and then divide. For example, Random(0, 100) / 100.0 gives discrete values ​​from 0 to 1 in increments of 0,01.
- The full range of Random(-2147483648, 2147483647) is acceptable. The implementation does not add 1 to max in int and therefore does not overflow at the upper bound. For wide ranges, discarding extra values ​​is used so that the remainder of the division does not bias the selection.
- The call calculates the number locally, does not send packets, and does not itself pause. For a random pause, pass the result to UO.Wait. Your script should maintain the minimum latency required by the server.
- Store the result in var if you need the same number multiple times. Two separate calls to Random may return different values. The command does not check whether the selected square is valid for movement or transfer: this is checked by the corresponding game command.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Random number from 1 to 6 - direct script

**Parameters and execution flow:**

- min gets lower=1, max gets upper=6. There are exactly six possible values: 1, 2, 3, 4, 5 and 6.
- roll stores one received number. Print displays exactly this; Convert.ToString converts int to a string. Running it again may give the same number.

```csharp
var lower = 1;
var upper = 6;
var roll = UO.Random(lower, upper);
UO.Print("Roll: " + Convert.ToString(roll));
```

### 2. Random pause between 350 and 700 milliseconds - script function

**Parameters and execution flow:**

- min=350 and max=700 define the enabled delay limits. The result, such as 350, 512 or 700, is written to delay.
- UO.Wait receives one delay argument in milliseconds. The pause occurs in UO.Wait; Random only calculates the number.
- Choose the lower limit based on the actions and requirements of your server. The random delay is not a substitute for waiting for the server to respond if the next action needs that response.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var delay = UO.Random(350, 700);
    UO.Print("Waiting " + Convert.ToString(delay) + " ms");
    UO.Wait(delay);
    UO.Print("Wait finished");
    return null;
}
```

### 3. Select one of three actions as a condition - scenario class

**Parameters and execution flow:**

- min=1, max=3: choice is 1, 2 or 3. Each branch corresponds to one of the valid numbers.
- The call to Random is executed once before the if. If you call it again in each condition, these will be different elections.
- Replace Print with the desired actions in your script, keeping the condition, range, and server response checks for those actions.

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
        var choice = UO.Random(1, 3);
        if (Truth(choice == 1))
        {
            UO.Print("First action");
        }
        else
        {
            if (Truth(choice == 2))
            {
                UO.Print("Second action");
            }
            else
            {
                UO.Print("Third action");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Select a place for MassMove inside the backpack - direct script

**Parameters and execution flow:**

- First Random: min=50, max=90, result x. Second: min=60, max=100, result y. These are two independent coordinates inside the container, not screen coordinates or map coordinates.
- In MassMove delay=350 ms, quantity=10 integer items, type=0 is determined by the first manual transfer, destination=backpack, x/y are taken from variables, z=0.
- After the command, drag the sample with the mouse from the original container. This entire inclusion of MassMove uses one selected position. Randomizing the position of each individual item requires a loop with separate MoveItem rather than a single call to MassMove.
- Select the X/Y range within the available area of ​​your backpack. The server may change the placement of items.

```csharp
var x = UO.Random(50, 90);
var y = UO.Random(60, 100);
UO.MassMove(350, 10, 0, "backpack", x, y, 0);
UO.Print("Drag a source item; position: " + Convert.ToString(x) + ", " + Convert.ToString(y));
```

### 5. Negative offset relative to the original coordinate - script function

**Parameters and execution flow:**

- In both calls min=−2 and max=2: −2, −1, 0, 1, 2 are possible. GetX/GetY reads the character's coordinates without arguments.
- x/y is just a calculated cell in a square around the character. This example does not start moving or throw objects.
- A random cell may be impassable or beyond the border of the map. Before game action, use appropriate coordinate and route checks.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var offsetX = UO.Random(-2, 2);
    var offsetY = UO.Random(-2, 2);
    var x = UO.GetX() + offsetX;
    var y = UO.GetY() + offsetY;
    UO.Print("Candidate tile: " + Convert.ToString(x) + ", " + Convert.ToString(y));
    return null;
}
```

### 6. Maintained compatibility with Random(max) - scenario class

**Parameters and execution flow:**

- In Random(count) there is only max=10: no upper bound, 0..9 possible. The number 10 does not appear.
- In Random(0, count−1) min=0 and max=9 inclusive: the valid range is the same, but the call makes a new independent choice.
- count must be positive for index selection. The special compatible case Random(0)=0 does not mean that the empty collection has an element at index 0.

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
        var count = 10;
        var index = UO.Random(count);
        var equivalent = UO.Random(0, count - 1);
        UO.Print("Index 0..9: " + Convert.ToString(index));
        UO.Print("Another independent index: " + Convert.ToString(equivalent));
        return null;
    }
}
```

### 7. Equal Bounds and Full Range int - Direct Script

**Parameters and execution flow:**

- min=7 and max=7 give a single result 7.
- min=−100 and max=−50 give only negative numbers, including both boundaries.
- The last call covers the entire signed 32-bit int. Its result can be positive, negative or zero.
- Boundaries are passed from smaller to larger. The erroneous call to Random(10, 1) stops with the message min must not exceed max; it does not need to be used for an inverted range.

```csharp
var fixedValue = UO.Random(7, 7);
var negative = UO.Random(-100, -50);
var signedValue = UO.Random(-2147483648, 2147483647);
UO.Print("Fixed: " + Convert.ToString(fixedValue));
UO.Print("Negative: " + Convert.ToString(negative));
UO.Print("Signed Integer: " + Convert.ToString(signedValue));
```
