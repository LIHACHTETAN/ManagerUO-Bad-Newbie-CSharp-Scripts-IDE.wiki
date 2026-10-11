[Українська](API-UO-GetFollowersMax) · [Русский](RU-API-UO-GetFollowersMax) · [English](EN-API-UO-GetFollowersMax) · [Deutsch](DE-API-UO-GetFollowersMax) · [Français](FR-API-UO-GetFollowersMax) · [Italiano](IT-API-UO-GetFollowersMax) · [Español](ES-API-UO-GetFollowersMax) · [繁體中文](ZH-TW-API-UO-GetFollowersMax) · [日本語](JA-API-UO-GetFollowersMax) · [한국어](KO-API-UO-GetFollowersMax)

# UO.GetFollowersMax

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.GetFollowersMax();
```

Helps decide in advance whether the character has enough space for the next tamed or summoned creature. Followers shows the occupied management slots, FollowersMax is their total limit. This is not the number of animals nearby or the movement command Follow.
Reads your character's status counter: maximum pet control slots.

## Parameters

There are no parameters.

## Return value

int — maximum pet control slots, 0..255 in the client model. 0 can be a real value, no data, or a missing/destroyed Player. This is quantity, not bool, ID or type: 1 means one unit, not success. The command does not iterate over objects and does not return an array.

## Behavior

- For example, 3 from 5 is occupied - slot 2 is free. The value 4 can mean four creatures for one slot, one for four, or some other combination. For a creature at 2, the “busy < maximum” check slot is not enough: you need maximum - current >= 2. The cost of a specific creature and the limit are determined by the server; do not substitute the constant 5 for FollowersMax.
- 0 does not prove that the pet is lost, died or released: it may be empty or the status has not yet been updated. An increase in the counter is just an additional sign of a change in control; it does not determine which creature is tamed. Also check the messages from the server and the pet itself. These slots are not equal to places in the stable.
- The command takes no arguments. Use the exact signatures above.
- Reading on the game thread takes Player.FollowersMax if the current Player exists and has not been destroyed; otherwise 0. Equipment is not sorted, bonuses are not recalculated, status is not requested, and there is no waiting for updates. A present ghost is not equal to a destroyed Player.
- PetsMax/FollowersMax reports the total slot limit allowed by the server from status type >= 3, not free slots. There may be more occupied slots than the limit. Consider the free capacity as maximum - current, replacing the negative result with 0. The team does not release anything, does not tame or call upon anything.
- CharacterStatus checks the required body before updating. Weight is in its own extended status, slots are with type 3, Luck - with type 4, server slots WeightMax - with type 5. A compact/old package without an optional counter leaves its previous cache. The new Player starts from scratch; the call does not prove receipt of a fresh status.
- RegisterCharacterGetterAliases adds missing no-argument functions and inline names for the field. Existing compatibility branches read the same bridge field. The case of the name is not important; intrinsic without parentheses is read again if it is not overridden by a variable.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Calculate available slots before exiting - direct script

**Parameters and execution flow:**

- current - busy, maximum - limit, freeSlots - difference. With an unknown/zero limit or inconsistent data, the example terminates without asserting that the space is free. The command only reads the latest status, does not request a new update.

```csharp
var current = UO.Followers();
var maximum = UO.GetFollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Check Capacity Before Animal Taming - Script Function

**Parameters and execution flow:**

- First, select the desired animal so that its ID is in the lasttarget. requiredSlots=2 - example setting, replace it with the real cost of this creature on your server. If there is not enough space, the target is not set and the skill is not called. Otherwise, the target's queue is prepared BEFORE the single argument UseSkill("Animal Taming"). Starting an attempt does not guarantee success: skill, range, tameability and server response are important.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.GetFollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Reuse check for creatures of different costs - scenario class

**Parameters and execution flow:**

- CanAddFollower is a fully declared user helper, not a new UO command. It returns 1/true if there is a sufficient cache limit, otherwise 0/false. The extraSlots parameter is the cost of the creature being ADDED, not its type/ID. 2 - example; The function does not tame or summon. The check should be repeated immediately before action.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.GetFollowersMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
