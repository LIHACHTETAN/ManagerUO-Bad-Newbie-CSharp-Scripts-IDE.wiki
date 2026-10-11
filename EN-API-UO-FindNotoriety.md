[Українська](API-UO-FindNotoriety) · [Русский](RU-API-UO-FindNotoriety) · [English](EN-API-UO-FindNotoriety) · [Deutsch](DE-API-UO-FindNotoriety) · [Français](FR-API-UO-FindNotoriety) · [Italiano](IT-API-UO-FindNotoriety) · [Español](ES-API-UO-FindNotoriety) · [繁體中文](ZH-TW-API-UO-FindNotoriety) · [日本語](JA-API-UO-FindNotoriety) · [한국어](KO-API-UO-FindNotoriety)

# UO.FindNotoriety

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.FindNotoriety(object? arg0, object? arg1);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Searches for another mobile based on one body/type and allowed notoriety. Suitable when you need a certain kind of character with the right attitude; advanced shapes allow you to limit radius, height and hue. This is only an object selection, not an attack.

## Parameters

- `type` — One body numeric graphic or hex string; not serial, not type of the worn item and not the array. 0x0190 (400) - male human, 0x0191 (401) - female human; These are different precision filters. The two body require separate calls or GetMobiles with a mask. -1 or 0xFFFF - any body.
- `notoriety` — Relationship status to the character received from the server: 0 — unknown, 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 - Invulnerable. The number means one status; "5|6" or an array of numbers - any of the above. It's not the color of the clothes or the class. A negative number (usually -1), 0xFFFF, "any", an empty string or an empty array separately disables this filter. An invalid string without valid numbers does not find anyone. The order of statuses does not set priority. The 5 filter selects Enemy rather than automatically selecting any NPC/monster; actual values ​​depend on the server. Multiple values ​​are combined as OR: the number 5, the string "5|6", or a flat array of numbers/numeric strings. You can mix flat array and individual arguments. The order of values ​​does not give priority. Non-numeric tokens are excluded; a completely erroneous mask finds nothing. Nested arrays are not numbers and are ignored as invalid elements; multidimensional masks are not supported. Feature of the two-argument numeric form: only a negative code disables the filter, the numeric 0xFFFF is considered a literal code and usually does not find anyone.
- `distance` — Horizontal radius in cells inclusive: 5 allows distance 0..5. The distance is max(abs(dx),abs(dy)), so the adjacent diagonal is also 1. By default or if the number is negative, UO.FindDistance() is taken rather than unlimited search. 0 leaves the same X/Y cell. Not the length of the route; obstacles and floors are not checked by this parameter.
- `nearest` - false/0 default: first matching in world enumeration order, no guarantee of closest or smaller ID. true/1: closest, if equal, smaller serial.
- `maxZ` — Maximum abs(target's Z - own character's Z), inclusive, in world Z units. This is not the number of floors or X/Y cells. maxZ=4 with Z player 10 allows Z target 6..14; 0 requires exactly the same height. By default/for a negative number, UO.FindVertical() is taken. On the stairs, an equal Z can eliminate the desired target. Even a small difference in Z does not prove the accessibility of the floor.
- `color` — Hue of the mobile itself: int or numeric/hex string. Negative number (-1 by default) and 0xFFFF - any hue; 0 is precisely the hue of 0, and not any meaning. Not the color of the notoriety strip or the shade of the clothing. This parameter does not check the color of the item being worn.
- `container` - Absent by default: world. When specified, ground/"ground"/UO.Ground(), numbers 0/1, and -1/"my" are acceptable as compatible world designations in this particular command. An explicit container serial or "backpack" returns 0: there are no mobiles inside the container. Does not add search for things.

## Return value

int - serial of the selected mobile or 0 if there is no suitable one. This is ID, not graphic/type, the number of objects found or true/false: use if (found != 0) { ... }, not found == true. A found ID can be passed to UO.AddObject, UO.Attack or UO.Follow, but each game action is called separately.

## Behavior

- The search only reads mobiles already downloaded by the client; destroyed entries and Ignore are excluded. The call itself does not open target, does not attack, does not go to the target, and does not request remote objects from the server.
- The distance is geometric max(abs(dx),abs(dy)), not the route length. Proximity does not guarantee the absence of a wall or the accessibility of another floor. Condition may change upon return.
- Life, stealth and line of sight are not automatically checked. If they are important, use GetMobiles with aliveOnly/visibleOnly or your own checks. Having a server with Enemy status does not make any NPC eligible.
- From 2 to 7 arguments. To transmit maxZ you need to specify the previous distance and nearest. For multiple notoriety in this command, use a single mask "5|6" or a flat array in the second argument; the third argument is distance, not the second status.
- An important difference in form: two arguments with NUMERIC notoriety call bridge.FindNotoriety, discarding the old FindItem/FindCount/GetFoundItems and recording all matches. Two STRING/ARARY arguments, as well as any forms with 3..7 arguments, return only ID, retaining the same Find* fields. Do not read FindCount as the result of an extended query.
- All forms exclude self and Ignore, use the Z limit; live/visible filters and no line of sight. No matches returns 0. Unreadable type/distance/maxZ/color causes a conversion error.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Count men and women with Enemy reputation - direct script

**Parameters and execution flow:**

- 0x0190 (400) is a male human body, 0x0191 (401) is a female human body. 5 - Enemy. Each call receives ONE body; the string 0x0190|0x0191 is not supported at this position. The current FindDistance/FindVertical are used.
- After the second call, FindItem/FindCount/GetFoundItems refer to female bodies only; the first quantity is stored in menCount. The returned man/woman is the first serial or 0, not the number. NPC with such bodies can also be included in the result; ghosts and other races are not included in these two body.

```csharp
var man = UO.FindNotoriety(0x0190, 5);
var menCount = UO.FindCount();
var woman = UO.FindNotoriety(0x0191, 5);
var womenCount = UO.FindCount();
UO.Print("Male humans: " + Convert.ToString(menCount));
UO.Print("Female humans: " + Convert.ToString(womenCount));
UO.Print("Total humans: " + Convert.ToString(menCount + womenCount));
```

### 2. Closest of two height-limited statuses - script function

**Parameters and execution flow:**

- -1 in the first parameter — any body; -1 in the sixth - any hue. ground - world. FindCount has not been updated since this form; use found.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindNotoriety(-1, "5|6", 12, true, 4, -1, "ground");
    if (Truth(found != 0))
    {
        UO.AddObject("near_enemy", found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Array of statuses in the second parameter - scenario class

**Parameters and execution flow:**

- The array contains two codes. Missing tail arguments mean the current radius/Z, nearest=false and any hue. This is not the notation UO.FindNotoriety(type,5,6): there 6 would be the radius.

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
        dynamic[] allowed = new dynamic[checked((int)(1) + 1)];
        allowed[0] = 5;
        allowed[1] = 6;
        var found = UO.FindNotoriety(0x0191, allowed);
        if (Truth(found != 0))
        {
            UO.AddObject("allowed_mobile", found);
            UO.Print("Selected ID: " + Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
