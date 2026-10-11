[Українська](UO-Topic-character-Part-2) · [Русский](RU-UO-Topic-character-Part-2) · [English](EN-UO-Topic-character-Part-2) · [Deutsch](DE-UO-Topic-character-Part-2) · [Français](FR-UO-Topic-character-Part-2) · [Italiano](IT-UO-Topic-character-Part-2) · [Español](ES-UO-Topic-character-Part-2) · [繁體中文](ZH-TW-UO-Topic-character-Part-2) · [日本語](JA-UO-Topic-character-Part-2) · [한국어](KO-UO-Topic-character-Part-2)

# Character — 2

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## Reference parts

[1](EN-UO-Topic-character) · [2](EN-UO-Topic-character-Part-2) · [3](EN-UO-Topic-character-Part-3) · [4](EN-UO-Topic-character-Part-4)

## Complete command reference

---

<a name="uo-getintelligence"></a>
## UO.GetIntelligence

[Українська](UO-Topic-character-Part-2#uo-getintelligence) · [Русский](RU-UO-Topic-character-Part-2#uo-getintelligence) · [English](EN-UO-Topic-character-Part-2#uo-getintelligence) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getintelligence) · [Français](FR-UO-Topic-character-Part-2#uo-getintelligence) · [Italiano](IT-UO-Topic-character-Part-2#uo-getintelligence) · [Español](ES-UO-Topic-character-Part-2#uo-getintelligence) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getintelligence) · [日本語](JA-UO-Topic-character-Part-2#uo-getintelligence) · [한국어](KO-UO-Topic-character-Part-2#uo-getintelligence)

<a name="uo-getintelligence-c-signatures"></a>
### C# signatures

```csharp
int UO.GetIntelligence();
```

Reads the character's current Intelligence (INT).

<a name="uo-getintelligence-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getintelligence-return-value"></a>
### Return value

int — current stat points, 0..65535 in the client model; not percentage, ID, skill, lock mode or bool. 0 also means missing/deleted character or inaccessible object. Compare with the numerical requirement, not == true. This is not a stat cap or a guaranteed base value without modifiers.

<a name="uo-getintelligence-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reads Player.Intelligence if Player exists and has not been destroyed; otherwise 0. A dead character present is not a removed object. The stat is not calculated from HP, mana, or stamina.
- GetStr/GetInt/GetDex accept ObjID. Data PlayerMobile is only available for self; for another serial - 0, even for loaded mobile. Someone else's characteristics are not substituted or guessed.
- Invoke reads on the game stream with the ability to cancel the wait by script. Does not query status, does not open target, does not send a packet, does not change the characteristic and does not add delay.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- Equivalent characteristic names with UO. and without it, not case sensitive: `Int Intelligence GetInt GetIntelligence`.

<a name="uo-getintelligence-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getintelligence-1-read-and-display-points---direct-script"></a>
#### 1. Read and display points - direct script

**Parameters and execution flow:**

- value stores the numeric result; Convert.ToString just formats it for the magazine. There are no arguments or character actions.

```csharp
var value = UO.GetIntelligence();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="uo-getintelligence-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- before and after separate 1000 ms; UO.Wait added to the example. change=after-before can be positive, zero or negative. By itself, it does not distinguish between all intermediate updates and exit from the world.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetIntelligence();
    await Delay(1000);
    var after = UO.GetIntelligence();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getintelligence-3-complete-requirement-validation-function---script-class"></a>
#### 3. Complete Requirement Validation Function - Script Class

**Parameters and execution flow:**

- minimum=80 is an example of a requirement, not a client limit. AttributeAtLeast(minimum) rejects the missing character, reads the characteristic once and returns bool: true or false if >= minimum. The logical meaning is given by the comparison, not the characteristic itself.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetIntelligence();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getlife"></a>
## UO.GetLife

[Українська](UO-Topic-character-Part-2#uo-getlife) · [Русский](RU-UO-Topic-character-Part-2#uo-getlife) · [English](EN-UO-Topic-character-Part-2#uo-getlife) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getlife) · [Français](FR-UO-Topic-character-Part-2#uo-getlife) · [Italiano](IT-UO-Topic-character-Part-2#uo-getlife) · [Español](ES-UO-Topic-character-Part-2#uo-getlife) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getlife) · [日本語](JA-UO-Topic-character-Part-2#uo-getlife) · [한국어](KO-UO-Topic-character-Part-2#uo-getlife)

<a name="uo-getlife-c-signatures"></a>
### C# signatures

```csharp
int UO.GetLife();
```

Reads the current health from the local model.

<a name="uo-getlife-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getlife-return-value"></a>
### Return value

int is the value of the Hits field, not a percentage or a bool. 0 can be a real value or an indication of missing data. Zero maximum cannot be used as a divisor. Someone else's mobile may have unknown meanings. HP/HitsMax may contain relative server scale instead of exact points. HP=0 does not prove death; That's what Dead/IsDead is for.

<a name="uo-getlife-behavior"></a>
### Behavior

- The command does not open status and does not request a server update. The client only reads the already loaded data. Does not change characteristics and does not send packets.
- The result is a separate reading. The world can change between Exists and the next challenge; multiple queries do not form an atomic snapshot.
- When reading an object, World.Get rejects the missing or IsDestroyed and produces 0. HP/HitsMax are read from the Entity, including items with these fields; Mana/Stamina - only for Mobile. Without an argument, self is read. The variant of the same name without parameters does not necessarily have a variant with ID: see signatures.
- Reading without arguments also returns 0 for a missing or destroyed Player. This also applies to direct Mana/Stamina and their maximums, not just World.Get forms. A dead character present can retain values.

<a name="uo-getlife-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getlife-1-print-your-characters-value---direct-script"></a>
#### 1. Print your character's value - direct script

**Parameters and execution flow:**

- The call without arguments reads self. value stores one number, Convert.ToString converts it for message only.

```csharp
var value = UO.GetLife();
UO.Print("GetLife: " + Convert.ToString(value));
```

<a name="uo-getlife-2-apply-value-in-check-or-calculation---script-function"></a>
#### 2. Apply value in check or calculation - script function

**Parameters and execution flow:**

- The applied threshold or calculation for this field is shown. The numbers in the condition are example settings, not server limits. Before dividing by the maximum, its positivity is checked.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetLife();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlife-3-full-helper-function-readvalue---script-class"></a>
#### 3. Full Helper Function ReadValue - Script Class

**Parameters and execution flow:**

- This name does not have a form with ID. ReadValue without parameters reads self; the two calls are separated by UO.Wait(1000). Comparing two snapshots may miss intermediate changes.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.GetLife();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-getluck"></a>
## UO.GetLuck

[Українська](UO-Topic-character-Part-2#uo-getluck) · [Русский](RU-UO-Topic-character-Part-2#uo-getluck) · [English](EN-UO-Topic-character-Part-2#uo-getluck) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getluck) · [Français](FR-UO-Topic-character-Part-2#uo-getluck) · [Italiano](IT-UO-Topic-character-Part-2#uo-getluck) · [Español](ES-UO-Topic-character-Part-2#uo-getluck) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getluck) · [日本語](JA-UO-Topic-character-Part-2#uo-getluck) · [한국어](KO-UO-Topic-character-Part-2#uo-getluck)

<a name="uo-getluck-c-signatures"></a>
### C# signatures

```csharp
int UO.GetLuck();
```

Reads your character's status counter: luck points.

<a name="uo-getluck-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getluck-return-value"></a>
### Return value

int — luck points, 0..65535 in the client model. 0 can be a real value, no data, or a missing/destroyed Player. This is quantity, not bool, ID or type: 1 means one unit, not success. The command does not iterate over objects and does not return an array.

<a name="uo-getluck-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reading on the game thread takes Player.Luck if the current Player exists and has not been destroyed; otherwise 0. Equipment is not sorted, bonuses are not recalculated, status is not requested, and there is no waiting for updates. A present ghost is not equal to a destroyed Player.
- Luck reads server luck points stored as UInt16 from status type >= 4. This is not a percentage, a random number, or a guarantee of the quality of the loot. When reading, the client does not calculate the drop rate and does not add equipment bonuses.
- CharacterStatus checks the required body before updating. Weight is in its own extended status, slots are with type 3, Luck - with type 4, server slots WeightMax - with type 5. A compact/old package without an optional counter leaves its previous cache. The new Player starts from scratch; the call does not prove receipt of a fresh status.
- RegisterCharacterGetterAliases adds missing no-argument functions and inline names for the field. Existing compatibility branches read the same bridge field. The case of the name is not important; intrinsic without parentheses is read again if it is not overridden by a variable.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.

<a name="uo-getluck-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getluck-1-display-saved-counter---direct-script"></a>
#### 1. Display saved counter - direct script

**Parameters and execution flow:**

- value stores one no-argument call to its own character; Convert.ToString formats the number for the log without changing its meaning.

```csharp
var value = UO.GetLuck();
UO.Print("Luck: " + Convert.ToString(value));
```

<a name="uo-getluck-2-observe-change---script-function"></a>
#### 2. Observe Change - Script Function

**Parameters and execution flow:**

- UO.Wait(500) separates before and after by 500 milliseconds. difference can be positive, zero or negative; Interim updates and character changes may be skipped. Pause is an example.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetLuck();
    await Delay(500);
    var after = UO.GetLuck();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getluck-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- LuckAtLeast(minimum) receives a numeric requirement; 1000 is an example, not a limit or percentage. Rejects the absence of a Player, reads luck once and returns bool: true or false by value >= minimum. Luck itself is not bool. Cached points are compared and loot drops are not predicted.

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
        if (Truth(Truth(LuckAtLeast(1000)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic LuckAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetLuck();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getmana"></a>
## UO.GetMana

[Українська](UO-Topic-character-Part-2#uo-getmana) · [Русский](RU-UO-Topic-character-Part-2#uo-getmana) · [English](EN-UO-Topic-character-Part-2#uo-getmana) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmana) · [Français](FR-UO-Topic-character-Part-2#uo-getmana) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmana) · [Español](ES-UO-Topic-character-Part-2#uo-getmana) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmana) · [日本語](JA-UO-Topic-character-Part-2#uo-getmana) · [한국어](KO-UO-Topic-character-Part-2#uo-getmana)

<a name="uo-getmana-c-signatures"></a>
### C# signatures

```csharp
int UO.GetMana();
dynamic UO.GetMana(object? arg0);
```

Reads the current mana from the local model.

<a name="uo-getmana-parameters"></a>
### Parameters

- `ObjID` — Optional object in the forms shown: serial number/hex string, self, lasttarget, or registered name AddObject. This is not type. Without an argument, self is read. Unknown text in some forms causes a conversion error; check the name before calling.

<a name="uo-getmana-return-value"></a>
### Return value

int is the value of the Mana field, not a percentage or a bool. 0 can be a real value or an indication of missing data. Zero maximum cannot be used as a divisor. Someone else's mobile may have unknown meanings. HP/HitsMax may contain relative server scale instead of exact points. HP=0 does not prove death; That's what Dead/IsDead is for.

<a name="uo-getmana-behavior"></a>
### Behavior

- The command does not open status and does not request a server update. The client only reads the already loaded data. Does not change characteristics and does not send packets.
- The result is a separate reading. The world can change between Exists and the next challenge; multiple queries do not form an atomic snapshot.
- When reading an object, World.Get rejects the missing or IsDestroyed and produces 0. HP/HitsMax are read from the Entity, including items with these fields; Mana/Stamina - only for Mobile. Without an argument, self is read. The variant of the same name without parameters does not necessarily have a variant with ID: see signatures.
- Reading without arguments also returns 0 for a missing or destroyed Player. This also applies to direct Mana/Stamina and their maximums, not just World.Get forms. A dead character present can retain values.

<a name="uo-getmana-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getmana-1-print-your-characters-value---direct-script"></a>
#### 1. Print your character's value - direct script

**Parameters and execution flow:**

- The call without arguments reads self. value stores one number, Convert.ToString converts it for message only.

```csharp
var value = UO.GetMana();
UO.Print("GetMana: " + Convert.ToString(value));
```

<a name="uo-getmana-2-apply-value-in-check-or-calculation---script-function"></a>
#### 2. Apply value in check or calculation - script function

**Parameters and execution flow:**

- The applied threshold or calculation for this field is shown. The numbers in the condition are example settings, not server limits. Before dividing by the maximum, its positivity is checked.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetMana();
    if (Truth(value >= 10))
    {
        UO.Print("At least ten mana points are known");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmana-3-full-helper-function-readvalue---script-class"></a>
#### 3. Full Helper Function ReadValue - Script Class

**Parameters and execution flow:**

- lasttarget - previously selected object; Exists checks for existence. obj is the only parameter of ReadValue. The function returns the command number unchanged and is given in its entirety.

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
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetMana(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getmaxhp"></a>
## UO.GetMaxHP

[Українська](UO-Topic-character-Part-2#uo-getmaxhp) · [Русский](RU-UO-Topic-character-Part-2#uo-getmaxhp) · [English](EN-UO-Topic-character-Part-2#uo-getmaxhp) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmaxhp) · [Français](FR-UO-Topic-character-Part-2#uo-getmaxhp) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmaxhp) · [Español](ES-UO-Topic-character-Part-2#uo-getmaxhp) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmaxhp) · [日本語](JA-UO-Topic-character-Part-2#uo-getmaxhp) · [한국어](KO-UO-Topic-character-Part-2#uo-getmaxhp)

<a name="uo-getmaxhp-c-signatures"></a>
### C# signatures

```csharp
int UO.GetMaxHP();
int UO.GetMaxHP(object? arg0);
```

Reads maximum health from the local model.

<a name="uo-getmaxhp-parameters"></a>
### Parameters

- `ObjID` — Optional object in the forms shown: serial number/hex string, self, lasttarget, or registered name AddObject. This is not type. Without an argument, self is read. Unknown text in some forms causes a conversion error; check the name before calling.
- `id` — Optional object in the forms shown: serial number/hex string, self, lasttarget, or registered name AddObject. This is not type. Without an argument, self is read. Unknown text in some forms causes a conversion error; check the name before calling.

<a name="uo-getmaxhp-return-value"></a>
### Return value

int is the value of the HitsMax field, not a percentage or a bool. 0 can be a true value or an indication of missing data. Zero maximum cannot be used as a divisor. Someone else's mobile may have unknown meanings. HP/HitsMax may contain relative server scale instead of exact points. HP=0 does not prove death; That's what Dead/IsDead is for.

<a name="uo-getmaxhp-behavior"></a>
### Behavior

- The command does not open status and does not request a server update. The client only reads the already loaded data. Does not change characteristics and does not send packets.
- The result is a separate reading. The world can change between Exists and the next challenge; multiple queries do not form an atomic snapshot.
- When reading an object, World.Get rejects the missing or IsDestroyed and produces 0. HP/HitsMax are read from the Entity, including items with these fields; Mana/Stamina - only for Mobile. Without an argument, self is read. The variant of the same name without parameters does not necessarily have a variant with ID: see signatures.
- Reading without arguments also returns 0 for a missing or destroyed Player. This also applies to direct Mana/Stamina and their maximums, not just World.Get forms. A dead character present can retain values.

<a name="uo-getmaxhp-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getmaxhp-1-print-your-characters-value---direct-script"></a>
#### 1. Print your character's value - direct script

**Parameters and execution flow:**

- The call without arguments reads self. value stores one number, Convert.ToString converts it for message only.

```csharp
var value = UO.GetMaxHP();
UO.Print("GetMaxHP: " + Convert.ToString(value));
```

<a name="uo-getmaxhp-2-apply-value-in-check-or-calculation---script-function"></a>
#### 2. Apply value in check or calculation - script function

**Parameters and execution flow:**

- The applied threshold or calculation for this field is shown. The numbers in the condition are example settings, not server limits. Before dividing by the maximum, its positivity is checked.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetMaxHP();
    if (Truth(value > 0))
    {
        UO.Print("Known HP percent: " + Convert.ToString(UO.GetHP() * 100 / value));
    }
    else
    {
        UO.Print("HP maximum unavailable");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmaxhp-3-full-helper-function-readvalue---script-class"></a>
#### 3. Full Helper Function ReadValue - Script Class

**Parameters and execution flow:**

- lasttarget - previously selected object; Exists checks for existence. obj is the only parameter of ReadValue. The function returns the command number unchanged and is given in its entirety.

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
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetMaxHP(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getmaxlife"></a>
## UO.GetMaxLife

[Українська](UO-Topic-character-Part-2#uo-getmaxlife) · [Русский](RU-UO-Topic-character-Part-2#uo-getmaxlife) · [English](EN-UO-Topic-character-Part-2#uo-getmaxlife) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmaxlife) · [Français](FR-UO-Topic-character-Part-2#uo-getmaxlife) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmaxlife) · [Español](ES-UO-Topic-character-Part-2#uo-getmaxlife) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmaxlife) · [日本語](JA-UO-Topic-character-Part-2#uo-getmaxlife) · [한국어](KO-UO-Topic-character-Part-2#uo-getmaxlife)

<a name="uo-getmaxlife-c-signatures"></a>
### C# signatures

```csharp
int UO.GetMaxLife();
```

Reads maximum health from the local model.

<a name="uo-getmaxlife-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getmaxlife-return-value"></a>
### Return value

int is the value of the HitsMax field, not a percentage or a bool. 0 can be a true value or an indication of missing data. Zero maximum cannot be used as a divisor. Someone else's mobile may have unknown meanings. HP/HitsMax may contain relative server scale instead of exact points. HP=0 does not prove death; That's what Dead/IsDead is for.

<a name="uo-getmaxlife-behavior"></a>
### Behavior

- The command does not open status and does not request a server update. The client only reads the already loaded data. Does not change characteristics and does not send packets.
- The result is a separate reading. The world can change between Exists and the next challenge; multiple queries do not form an atomic snapshot.
- When reading an object, World.Get rejects the missing or IsDestroyed and produces 0. HP/HitsMax are read from the Entity, including items with these fields; Mana/Stamina - only for Mobile. Without an argument, self is read. The variant of the same name without parameters does not necessarily have a variant with ID: see signatures.
- Reading without arguments also returns 0 for a missing or destroyed Player. This also applies to direct Mana/Stamina and their maximums, not just World.Get forms. A dead character present can retain values.

<a name="uo-getmaxlife-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getmaxlife-1-print-your-characters-value---direct-script"></a>
#### 1. Print your character's value - direct script

**Parameters and execution flow:**

- The call without arguments reads self. value stores one number, Convert.ToString converts it for message only.

```csharp
var value = UO.GetMaxLife();
UO.Print("GetMaxLife: " + Convert.ToString(value));
```

<a name="uo-getmaxlife-2-apply-value-in-check-or-calculation---script-function"></a>
#### 2. Apply value in check or calculation - script function

**Parameters and execution flow:**

- The applied threshold or calculation for this field is shown. The numbers in the condition are example settings, not server limits. Before dividing by the maximum, its positivity is checked.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetMaxLife();
    if (Truth(value > 0))
    {
        UO.Print("Known HP percent: " + Convert.ToString(UO.GetHP() * 100 / value));
    }
    else
    {
        UO.Print("HP maximum unavailable");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmaxlife-3-full-helper-function-readvalue---script-class"></a>
#### 3. Full Helper Function ReadValue - Script Class

**Parameters and execution flow:**

- This name does not have a form with ID. ReadValue without parameters reads self; the two calls are separated by UO.Wait(1000). Comparing two snapshots may miss intermediate changes.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.GetMaxLife();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-getmaxmana"></a>
## UO.GetMaxMana

[Українська](UO-Topic-character-Part-2#uo-getmaxmana) · [Русский](RU-UO-Topic-character-Part-2#uo-getmaxmana) · [English](EN-UO-Topic-character-Part-2#uo-getmaxmana) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmaxmana) · [Français](FR-UO-Topic-character-Part-2#uo-getmaxmana) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmaxmana) · [Español](ES-UO-Topic-character-Part-2#uo-getmaxmana) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmaxmana) · [日本語](JA-UO-Topic-character-Part-2#uo-getmaxmana) · [한국어](KO-UO-Topic-character-Part-2#uo-getmaxmana)

<a name="uo-getmaxmana-c-signatures"></a>
### C# signatures

```csharp
int UO.GetMaxMana();
dynamic UO.GetMaxMana(object? arg0);
```

Reads maximum mana from the local model.

<a name="uo-getmaxmana-parameters"></a>
### Parameters

- `ObjID` — Optional object in the forms shown: serial number/hex string, self, lasttarget, or registered name AddObject. This is not type. Without an argument, self is read. Unknown text in some forms causes a conversion error; check the name before calling.

<a name="uo-getmaxmana-return-value"></a>
### Return value

int is the value of the ManaMax field, not a percentage or a bool. 0 can be a true value or an indication of missing data. Zero maximum cannot be used as a divisor. Someone else's mobile may have unknown meanings. HP/HitsMax may contain relative server scale instead of exact points. HP=0 does not prove death; That's what Dead/IsDead is for.

<a name="uo-getmaxmana-behavior"></a>
### Behavior

- The command does not open status and does not request a server update. The client only reads the already loaded data. Does not change characteristics and does not send packets.
- The result is a separate reading. The world can change between Exists and the next challenge; multiple queries do not form an atomic snapshot.
- When reading an object, World.Get rejects the missing or IsDestroyed and produces 0. HP/HitsMax are read from the Entity, including items with these fields; Mana/Stamina - only for Mobile. Without an argument, self is read. The variant of the same name without parameters does not necessarily have a variant with ID: see signatures.
- Reading without arguments also returns 0 for a missing or destroyed Player. This also applies to direct Mana/Stamina and their maximums, not just World.Get forms. A dead character present can retain values.

<a name="uo-getmaxmana-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getmaxmana-1-print-your-characters-value---direct-script"></a>
#### 1. Print your character's value - direct script

**Parameters and execution flow:**

- The call without arguments reads self. value stores one number, Convert.ToString converts it for message only.

```csharp
var value = UO.GetMaxMana();
UO.Print("GetMaxMana: " + Convert.ToString(value));
```

<a name="uo-getmaxmana-2-apply-value-in-check-or-calculation---script-function"></a>
#### 2. Apply value in check or calculation - script function

**Parameters and execution flow:**

- The applied threshold or calculation for this field is shown. The numbers in the condition are example settings, not server limits. Before dividing by the maximum, its positivity is checked.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetMaxMana();
    if (Truth(value > 0))
    {
        UO.Print("Mana percent: " + Convert.ToString(UO.Mana() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmaxmana-3-full-helper-function-readvalue---script-class"></a>
#### 3. Full Helper Function ReadValue - Script Class

**Parameters and execution flow:**

- lasttarget - previously selected object; Exists checks for existence. obj is the only parameter of ReadValue. The function returns the command number unchanged and is given in its entirety.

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
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetMaxMana(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getmaxstam"></a>
## UO.GetMaxStam

[Українська](UO-Topic-character-Part-2#uo-getmaxstam) · [Русский](RU-UO-Topic-character-Part-2#uo-getmaxstam) · [English](EN-UO-Topic-character-Part-2#uo-getmaxstam) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmaxstam) · [Français](FR-UO-Topic-character-Part-2#uo-getmaxstam) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmaxstam) · [Español](ES-UO-Topic-character-Part-2#uo-getmaxstam) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmaxstam) · [日本語](JA-UO-Topic-character-Part-2#uo-getmaxstam) · [한국어](KO-UO-Topic-character-Part-2#uo-getmaxstam)

<a name="uo-getmaxstam-c-signatures"></a>
### C# signatures

```csharp
int UO.GetMaxStam();
dynamic UO.GetMaxStam(object? arg0);
```

Reads the maximum endurance from the local model.

<a name="uo-getmaxstam-parameters"></a>
### Parameters

- `ObjID` — Optional object in the forms shown: serial number/hex string, self, lasttarget, or registered name AddObject. This is not type. Without an argument, self is read. Unknown text in some forms causes a conversion error; check the name before calling.

<a name="uo-getmaxstam-return-value"></a>
### Return value

int is the value of the StaminaMax field, not a percentage or a bool. 0 can be a true value or an indication of missing data. Zero maximum cannot be used as a divisor. Someone else's mobile may have unknown meanings. HP/HitsMax may contain relative server scale instead of exact points. HP=0 does not prove death; That's what Dead/IsDead is for.

<a name="uo-getmaxstam-behavior"></a>
### Behavior

- The command does not open status and does not request a server update. The client only reads the already loaded data. Does not change characteristics and does not send packets.
- The result is a separate reading. The world can change between Exists and the next challenge; multiple queries do not form an atomic snapshot.
- When reading an object, World.Get rejects the missing or IsDestroyed and produces 0. HP/HitsMax are read from the Entity, including items with these fields; Mana/Stamina - only for Mobile. Without an argument, self is read. The variant of the same name without parameters does not necessarily have a variant with ID: see signatures.
- Reading without arguments also returns 0 for a missing or destroyed Player. This also applies to direct Mana/Stamina and their maximums, not just World.Get forms. A dead character present can retain values.

<a name="uo-getmaxstam-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getmaxstam-1-print-your-characters-value---direct-script"></a>
#### 1. Print your character's value - direct script

**Parameters and execution flow:**

- The call without arguments reads self. value stores one number, Convert.ToString converts it for message only.

```csharp
var value = UO.GetMaxStam();
UO.Print("GetMaxStam: " + Convert.ToString(value));
```

<a name="uo-getmaxstam-2-apply-value-in-check-or-calculation---script-function"></a>
#### 2. Apply value in check or calculation - script function

**Parameters and execution flow:**

- The applied threshold or calculation for this field is shown. The numbers in the condition are example settings, not server limits. Before dividing by the maximum, its positivity is checked.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetMaxStam();
    if (Truth(value > 0))
    {
        UO.Print("Stamina percent: " + Convert.ToString(UO.Stamina() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmaxstam-3-full-helper-function-readvalue---script-class"></a>
#### 3. Full Helper Function ReadValue - Script Class

**Parameters and execution flow:**

- lasttarget - previously selected object; Exists checks for existence. obj is the only parameter of ReadValue. The function returns the command number unchanged and is given in its entirety.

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
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetMaxStam(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getmaxstamina"></a>
## UO.GetMaxStamina

[Українська](UO-Topic-character-Part-2#uo-getmaxstamina) · [Русский](RU-UO-Topic-character-Part-2#uo-getmaxstamina) · [English](EN-UO-Topic-character-Part-2#uo-getmaxstamina) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmaxstamina) · [Français](FR-UO-Topic-character-Part-2#uo-getmaxstamina) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmaxstamina) · [Español](ES-UO-Topic-character-Part-2#uo-getmaxstamina) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmaxstamina) · [日本語](JA-UO-Topic-character-Part-2#uo-getmaxstamina) · [한국어](KO-UO-Topic-character-Part-2#uo-getmaxstamina)

<a name="uo-getmaxstamina-c-signatures"></a>
### C# signatures

```csharp
int UO.GetMaxStamina();
```

Reads the maximum endurance from the local model.

<a name="uo-getmaxstamina-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getmaxstamina-return-value"></a>
### Return value

int is the value of the StaminaMax field, not a percentage or a bool. 0 can be a true value or an indication of missing data. Zero maximum cannot be used as a divisor. Someone else's mobile may have unknown meanings. HP/HitsMax may contain relative server scale instead of exact points. HP=0 does not prove death; That's what Dead/IsDead is for.

<a name="uo-getmaxstamina-behavior"></a>
### Behavior

- The command does not open status and does not request a server update. The client only reads the already loaded data. Does not change characteristics and does not send packets.
- The result is a separate reading. The world can change between Exists and the next challenge; multiple queries do not form an atomic snapshot.
- When reading an object, World.Get rejects the missing or IsDestroyed and produces 0. HP/HitsMax are read from the Entity, including items with these fields; Mana/Stamina - only for Mobile. Without an argument, self is read. The variant of the same name without parameters does not necessarily have a variant with ID: see signatures.
- Reading without arguments also returns 0 for a missing or destroyed Player. This also applies to direct Mana/Stamina and their maximums, not just World.Get forms. A dead character present can retain values.

<a name="uo-getmaxstamina-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getmaxstamina-1-print-your-characters-value---direct-script"></a>
#### 1. Print your character's value - direct script

**Parameters and execution flow:**

- The call without arguments reads self. value stores one number, Convert.ToString converts it for message only.

```csharp
var value = UO.GetMaxStamina();
UO.Print("GetMaxStamina: " + Convert.ToString(value));
```

<a name="uo-getmaxstamina-2-apply-value-in-check-or-calculation---script-function"></a>
#### 2. Apply value in check or calculation - script function

**Parameters and execution flow:**

- The applied threshold or calculation for this field is shown. The numbers in the condition are example settings, not server limits. Before dividing by the maximum, its positivity is checked.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetMaxStamina();
    if (Truth(value > 0))
    {
        UO.Print("Stamina percent: " + Convert.ToString(UO.Stamina() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmaxstamina-3-full-helper-function-readvalue---script-class"></a>
#### 3. Full Helper Function ReadValue - Script Class

**Parameters and execution flow:**

- This name does not have a form with ID. ReadValue without parameters reads self; the two calls are separated by UO.Wait(1000). Comparing two snapshots may miss intermediate changes.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.GetMaxStamina();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-getmaxweight"></a>
## UO.GetMaxWeight

[Українська](UO-Topic-character-Part-2#uo-getmaxweight) · [Русский](RU-UO-Topic-character-Part-2#uo-getmaxweight) · [English](EN-UO-Topic-character-Part-2#uo-getmaxweight) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmaxweight) · [Français](FR-UO-Topic-character-Part-2#uo-getmaxweight) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmaxweight) · [Español](ES-UO-Topic-character-Part-2#uo-getmaxweight) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmaxweight) · [日本語](JA-UO-Topic-character-Part-2#uo-getmaxweight) · [한국어](KO-UO-Topic-character-Part-2#uo-getmaxweight)

<a name="uo-getmaxweight-c-signatures"></a>
### C# signatures

```csharp
int UO.GetMaxWeight();
```

Reads your character's status counter: maximum weight in stones.

<a name="uo-getmaxweight-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getmaxweight-return-value"></a>
### Return value

int — maximum weight in stones, 0..65535 in the client model. 0 can be a real value, no data, or a missing/destroyed Player. This is quantity, not bool, ID or type: 1 means one unit, not success. The command does not iterate over objects and does not return an array.

<a name="uo-getmaxweight-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reading on the game thread takes Player.WeightMax if the current Player exists and has not been destroyed; otherwise 0. Equipment is not sorted, bonuses are not recalculated, status is not requested, and there is no waiting for updates. A present ghost is not equal to a destroyed Player.
- MaxWeight reads WeightMax cache. The native status type >= 5 sets the server limit to UInt16, even if it is equal to 0. The old extended status calculates it once upon reception: protocol UO >= 5.0.0a - 7 * floor(Convert.ToString / 2) + 40; the older one is Convert.ToString * 4 + 25. The result is saved as UInt16; extreme values ​​are wrapped modulo 65536. Convert.ToString=101 gives 390 or 429 respectively. When changing Convert.ToString separately, the getter itself does not recalculate the limit.
- CharacterStatus checks the required body before updating. Weight is in its own extended status, slots are with type 3, Luck - with type 4, server slots WeightMax - with type 5. A compact/old package without an optional counter leaves its previous cache. The new Player starts from scratch; the call does not prove receipt of a fresh status.
- RegisterCharacterGetterAliases adds missing no-argument functions and inline names for the field. Existing compatibility branches read the same bridge field. The case of the name is not important; intrinsic without parentheses is read again if it is not overridden by a variable.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.

<a name="uo-getmaxweight-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getmaxweight-1-display-saved-counter---direct-script"></a>
#### 1. Display saved counter - direct script

**Parameters and execution flow:**

- value stores one no-argument call to its own character; Convert.ToString formats the number for the log without changing its meaning.

```csharp
var value = UO.GetMaxWeight();
UO.Print("WeightMax: " + Convert.ToString(value));
```

<a name="uo-getmaxweight-2-observe-change---script-function"></a>
#### 2. Observe Change - Script Function

**Parameters and execution flow:**

- UO.Wait(500) separates before and after by 500 milliseconds. difference can be positive, zero or negative; Interim updates and character changes may be skipped. Pause is an example.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetMaxWeight();
    await Delay(500);
    var after = UO.GetMaxWeight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getmaxweight-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- CanCarry(extra) gets extra weight in stones; 10 is an example, not the number of stacks. Rejects negative extra, no Player, or maximum <= 0, reads the current weight and limit, then returns bool: true or false by extra <= maximum - current. Subtraction avoids current + extra overflow. When overloaded, the result is false even for extra=0. This is a local assessment, not a server resolution; reads are not atomic, and the zero weight may be unknown.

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
        if (Truth(Truth(CanCarry(10)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic CanCarry(dynamic extra)
    {
        if (Truth(extra < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.Weight();
        var maximum = UO.GetMaxWeight();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extra <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getparalisa"></a>
## UO.GetParalisa

[Українська](UO-Topic-character-Part-2#uo-getparalisa) · [Русский](RU-UO-Topic-character-Part-2#uo-getparalisa) · [English](EN-UO-Topic-character-Part-2#uo-getparalisa) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getparalisa) · [Français](FR-UO-Topic-character-Part-2#uo-getparalisa) · [Italiano](IT-UO-Topic-character-Part-2#uo-getparalisa) · [Español](ES-UO-Topic-character-Part-2#uo-getparalisa) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getparalisa) · [日本語](JA-UO-Topic-character-Part-2#uo-getparalisa) · [한국어](KO-UO-Topic-character-Part-2#uo-getparalisa)

<a name="uo-getparalisa-c-signatures"></a>
### C# signatures

```csharp
int UO.GetParalisa();
int UO.GetParalisa(object? arg0);
```

Checks the character's paralysis flag known to the client.

<a name="uo-getparalisa-parameters"></a>
### Parameters

- `value` - Optional serial/ID mobile: number, hex string, self, lasttarget or other standard object name or AddObject name. This is not a graphic/type. Without an argument, self is used. Unknown name resolves to 0; target doesn't open.

<a name="uo-getparalisa-return-value"></a>
### Return value

Numeric flag int: 1 (condition met) - loaded mobile has flag IsParalyzed; 0 (condition not met) - no flag, mobile unknown, deleted, or the object is an item. This is not a time of paralysis and does not guarantee the ability to move with a result of 0.

<a name="uo-getparalisa-behavior"></a>
### Behavior

- Use Paralyzed to check the paralysis flag. The variants Is/Get, GetParalisa, Frozen and GetLocked read the same flag.
- The command only reads local data. It does not apply or remove paralysis, does not wait for it to end, and does not send an update request to the server.
- The result of this command is of type int: use if (value != 0) or if (value == 0). Direct comparisons with true/false and if (value) in C# are not allowed. The value preserves the meaning of the flag, not the quantity or ID.

<a name="uo-getparalisa-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getparalisa-1-test-yourself-via-true---direct-script"></a>
#### 1. Test yourself via true - direct script

**Parameters and execution flow:**

- Empty parentheses select self. state stores one snapshot of the flag; true — numeric constant 1.
- A false result does not rule out a wall, lack of stamina, or other reason for stopping.

```csharp
var state = UO.GetParalisa();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getparalisa-2-check-selected-mobile---script-function"></a>
#### 2. Check selected mobile - script function

**Parameters and execution flow:**

- target stores the hex string serial of the last target. IsNpc checks that this is a loaded mobile, including players.
- The command with the argument reads target. She doesn't select a new character or change lasttarget.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetParalisa(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getparalisa-3-limited-wait-for-paralysis-to-be-removed---scenario-class"></a>
#### 3. Limited wait for paralysis to be removed - scenario class

**Parameters and execution flow:**

- No more than 10 pauses for 100 ms. Each call without an argument reads self again.
- After the loop, the presence of self is checked separately. This is an observation for about a second plus the execution of commands, and not a guaranteed removal of paralysis.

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
        var attempts = 0;
        while (Truth(Truth(UO.GetParalisa()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.GetParalisa()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getparalysed"></a>
## UO.GetParalysed

[Українська](UO-Topic-character-Part-2#uo-getparalysed) · [Русский](RU-UO-Topic-character-Part-2#uo-getparalysed) · [English](EN-UO-Topic-character-Part-2#uo-getparalysed) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getparalysed) · [Français](FR-UO-Topic-character-Part-2#uo-getparalysed) · [Italiano](IT-UO-Topic-character-Part-2#uo-getparalysed) · [Español](ES-UO-Topic-character-Part-2#uo-getparalysed) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getparalysed) · [日本語](JA-UO-Topic-character-Part-2#uo-getparalysed) · [한국어](KO-UO-Topic-character-Part-2#uo-getparalysed)

<a name="uo-getparalysed-c-signatures"></a>
### C# signatures

```csharp
int UO.GetParalysed();
int UO.GetParalysed(object? arg0);
```

Checks the character's paralysis flag known to the client.

<a name="uo-getparalysed-parameters"></a>
### Parameters

- `value` - Optional serial/ID mobile: number, hex string, self, lasttarget or other standard object name or AddObject name. This is not a graphic/type. Without an argument, self is used. Unknown name resolves to 0; target doesn't open.

<a name="uo-getparalysed-return-value"></a>
### Return value

Numeric flag int: 1 (condition met) - loaded mobile has flag IsParalyzed; 0 (condition not met) - no flag, mobile unknown, deleted, or the object is an item. This is not a time of paralysis and does not guarantee the ability to move with a result of 0.

<a name="uo-getparalysed-behavior"></a>
### Behavior

- Use Paralyzed to check the paralysis flag. The variants Is/Get, GetParalisa, Frozen and GetLocked read the same flag.
- The command only reads local data. It does not apply or remove paralysis, does not wait for it to end, and does not send an update request to the server.
- The result of this command is of type int: use if (value != 0) or if (value == 0). Direct comparisons with true/false and if (value) in C# are not allowed. The value preserves the meaning of the flag, not the quantity or ID.

<a name="uo-getparalysed-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getparalysed-1-test-yourself-via-true---direct-script"></a>
#### 1. Test yourself via true - direct script

**Parameters and execution flow:**

- Empty parentheses select self. state stores one snapshot of the flag; true — numeric constant 1.
- A false result does not rule out a wall, lack of stamina, or other reason for stopping.

```csharp
var state = UO.GetParalysed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getparalysed-2-check-selected-mobile---script-function"></a>
#### 2. Check selected mobile - script function

**Parameters and execution flow:**

- target stores the hex string serial of the last target. IsNpc checks that this is a loaded mobile, including players.
- The command with the argument reads target. She doesn't select a new character or change lasttarget.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetParalysed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getparalysed-3-limited-wait-for-paralysis-to-be-removed---scenario-class"></a>
#### 3. Limited wait for paralysis to be removed - scenario class

**Parameters and execution flow:**

- No more than 10 pauses for 100 ms. Each call without an argument reads self again.
- After the loop, the presence of self is checked separately. This is an observation for about a second plus the execution of commands, and not a guaranteed removal of paralysis.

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
        var attempts = 0;
        while (Truth(Truth(UO.GetParalysed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.GetParalysed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getparalyzed"></a>
## UO.GetParalyzed

[Українська](UO-Topic-character-Part-2#uo-getparalyzed) · [Русский](RU-UO-Topic-character-Part-2#uo-getparalyzed) · [English](EN-UO-Topic-character-Part-2#uo-getparalyzed) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getparalyzed) · [Français](FR-UO-Topic-character-Part-2#uo-getparalyzed) · [Italiano](IT-UO-Topic-character-Part-2#uo-getparalyzed) · [Español](ES-UO-Topic-character-Part-2#uo-getparalyzed) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getparalyzed) · [日本語](JA-UO-Topic-character-Part-2#uo-getparalyzed) · [한국어](KO-UO-Topic-character-Part-2#uo-getparalyzed)

<a name="uo-getparalyzed-c-signatures"></a>
### C# signatures

```csharp
int UO.GetParalyzed();
int UO.GetParalyzed(object? arg0);
```

Checks the character's paralysis flag known to the client.

<a name="uo-getparalyzed-parameters"></a>
### Parameters

- `value` - Optional serial/ID mobile: number, hex string, self, lasttarget or other standard object name or AddObject name. This is not a graphic/type. Without an argument, self is used. Unknown name resolves to 0; target doesn't open.

<a name="uo-getparalyzed-return-value"></a>
### Return value

Numeric flag int: 1 (condition met) - loaded mobile has flag IsParalyzed; 0 (condition not met) - no flag, mobile unknown, deleted, or the object is an item. This is not a time of paralysis and does not guarantee the ability to move with a result of 0.

<a name="uo-getparalyzed-behavior"></a>
### Behavior

- Use Paralyzed to check the paralysis flag. The variants Is/Get, GetParalisa, Frozen and GetLocked read the same flag.
- The command only reads local data. It does not apply or remove paralysis, does not wait for it to end, and does not send an update request to the server.
- The result of this command is of type int: use if (value != 0) or if (value == 0). Direct comparisons with true/false and if (value) in C# are not allowed. The value preserves the meaning of the flag, not the quantity or ID.

<a name="uo-getparalyzed-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getparalyzed-1-test-yourself-via-true---direct-script"></a>
#### 1. Test yourself via true - direct script

**Parameters and execution flow:**

- Empty parentheses select self. state stores one snapshot of the flag; true — numeric constant 1.
- A false result does not rule out a wall, lack of stamina, or other reason for stopping.

```csharp
var state = UO.GetParalyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getparalyzed-2-check-selected-mobile---script-function"></a>
#### 2. Check selected mobile - script function

**Parameters and execution flow:**

- target stores the hex string serial of the last target. IsNpc checks that this is a loaded mobile, including players.
- The command with the argument reads target. She doesn't select a new character or change lasttarget.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetParalyzed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getparalyzed-3-limited-wait-for-paralysis-to-be-removed---scenario-class"></a>
#### 3. Limited wait for paralysis to be removed - scenario class

**Parameters and execution flow:**

- No more than 10 pauses for 100 ms. Each call without an argument reads self again.
- After the loop, the presence of self is checked separately. This is an observation for about a second plus the execution of commands, and not a guaranteed removal of paralysis.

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
        var attempts = 0;
        while (Truth(Truth(UO.GetParalyzed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.GetParalyzed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getphysicalresist"></a>
## UO.GetPhysicalResist

[Українська](UO-Topic-character-Part-2#uo-getphysicalresist) · [Русский](RU-UO-Topic-character-Part-2#uo-getphysicalresist) · [English](EN-UO-Topic-character-Part-2#uo-getphysicalresist) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getphysicalresist) · [Français](FR-UO-Topic-character-Part-2#uo-getphysicalresist) · [Italiano](IT-UO-Topic-character-Part-2#uo-getphysicalresist) · [Español](ES-UO-Topic-character-Part-2#uo-getphysicalresist) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getphysicalresist) · [日本語](JA-UO-Topic-character-Part-2#uo-getphysicalresist) · [한국어](KO-UO-Topic-character-Part-2#uo-getphysicalresist)

<a name="uo-getphysicalresist-c-signatures"></a>
### C# signatures

```csharp
int UO.GetPhysicalResist();
```

Reads the current character's resistance field: physical armor/resistance.

<a name="uo-getphysicalresist-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getphysicalresist-return-value"></a>
### Return value

int — signed status value, -32768..32767 in the client model. The negative value is retained. 0 can be real resistance, lack of data or missing/destroyed Player; GetResist also gives 0 for an unknown selector. This is not a bool, ID, skill or resistance limit. 1 means one point, not success.

<a name="uo-getphysicalresist-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reading on the game thread takes Player.PhysicalResistance if the current Player exists and has not been destroyed; otherwise 0. Equipment is not sorted, bonuses are not recalculated, status is not requested, and there is no waiting for updates. A present ghost is not equal to a destroyed Player.
- PhysicalResistance - server armor/status field: the classic server can transmit armor rating, and rules with resistances can transmit physical resistance. API does not convert from one to the other and does not calculate the percentage of damage reduction. Armor and physical aliases read the same field.
- CharacterStatus checks the required body before changing the name, health and own characteristics, then translates each resistance word into a signed Int16. A trimmed mandatory body does not change the previous data. The optional tail type 6 retains the same rules; resistance commands do not read maximum limits from it.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- RegisterCharacterGetterAliases adds missing no-argument functions and inline names for the field. Existing compatibility branches read the same bridge field. The case of the name is not important; intrinsic without parentheses is read again if it is not overridden by a variable.

<a name="uo-getphysicalresist-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getphysicalresist-1-print-saved-value---direct-script"></a>
#### 1. Print saved value - direct script

**Parameters and execution flow:**

- value stores the result of one call. Convert.ToString formats the number for the log. There are no arguments: you can read your own character.

```csharp
var value = UO.GetPhysicalResist();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="uo-getphysicalresist-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- Between before and after there are UO.Wait(500) milliseconds; difference can be negative. Interim updates may be missed. The pause refers to the example, not the delay API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetPhysicalResist();
    await Delay(500);
    var after = UO.GetPhysicalResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getphysicalresist-3-complete-minimum-resistance-test-function---script-class"></a>
#### 3. Complete Minimum Resistance Test Function - Script Class

**Parameters and execution flow:**

- minimum=50 is an example of a requirement, not a client limit. ResistanceAtLeast rejects the missing Player, reads one value and returns bool: true or false if value >= minimum. The resistance itself is not bool. The function is fully declared below.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetPhysicalResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getplayerstatustext"></a>
## UO.GetPlayerStatusText

[Українська](UO-Topic-character-Part-2#uo-getplayerstatustext) · [Русский](RU-UO-Topic-character-Part-2#uo-getplayerstatustext) · [English](EN-UO-Topic-character-Part-2#uo-getplayerstatustext) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getplayerstatustext) · [Français](FR-UO-Topic-character-Part-2#uo-getplayerstatustext) · [Italiano](IT-UO-Topic-character-Part-2#uo-getplayerstatustext) · [Español](ES-UO-Topic-character-Part-2#uo-getplayerstatustext) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getplayerstatustext) · [日本語](JA-UO-Topic-character-Part-2#uo-getplayerstatustext) · [한국어](KO-UO-Topic-character-Part-2#uo-getplayerstatustext)

<a name="uo-getplayerstatustext-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetPlayerStatusText(object? arg0);
```

Generates a short text of the object's name and health.

<a name="uo-getplayerstatustext-parameters"></a>
### Parameters

- `ObjID` — Serial/ID of a specific object: int, decimal/hex string or set alias self, backpack, lasttarget, lastobject or name AddObject. This is not a graphic/type.

<a name="uo-getplayerstatustext-return-value"></a>
### Return value

string in the format "name HP/MaxHP". For example "Raven 75/100". For an unknown object, usually "0/0" with a leading space. This is text, not a structure, bool or open status gump.

<a name="uo-getplayerstatustext-behavior"></a>
### Behavior

- GetName/GetHP/GetMaxHP are read without asking for an update. Do not parse text by space to get ID or HP: the name may contain spaces, use separate getter commands for numbers.

<a name="uo-getplayerstatustext-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getplayerstatustext-1-show-your-health---direct-script"></a>
#### 1. Show your health - direct script

**Parameters and execution flow:**

- ObjID=self - current character.
- Print shows the finished text in the journal.

```csharp
UO.Print(UO.GetPlayerStatusText("self"));
```

<a name="uo-getplayerstatustext-2-check-target-before-showing---script-function"></a>
#### 2. Check target before showing - script function

**Parameters and execution flow:**

- ObjID=serial of the last target.
- Exists prevents output of an unknown object like 0/0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        UO.Print(UO.GetPlayerStatusText(target));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getplayerstatustext-3-save-two-snapshots---script-class"></a>
#### 3. Save Two Snapshots - Script Class

**Parameters and execution flow:**

- 500 - milliseconds between readings.
- The text of the name/HP is compared, not all characteristics of the character.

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
        var before = UO.GetPlayerStatusText("self");
        await Delay(500);
        var after = UO.GetPlayerStatusText("self");
        if (Truth(before != after))
        {
            UO.Print(after);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getpoisonresist"></a>
## UO.GetPoisonResist

[Українська](UO-Topic-character-Part-2#uo-getpoisonresist) · [Русский](RU-UO-Topic-character-Part-2#uo-getpoisonresist) · [English](EN-UO-Topic-character-Part-2#uo-getpoisonresist) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getpoisonresist) · [Français](FR-UO-Topic-character-Part-2#uo-getpoisonresist) · [Italiano](IT-UO-Topic-character-Part-2#uo-getpoisonresist) · [Español](ES-UO-Topic-character-Part-2#uo-getpoisonresist) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getpoisonresist) · [日本語](JA-UO-Topic-character-Part-2#uo-getpoisonresist) · [한국어](KO-UO-Topic-character-Part-2#uo-getpoisonresist)

<a name="uo-getpoisonresist-c-signatures"></a>
### C# signatures

```csharp
int UO.GetPoisonResist();
```

Reads the current character's resistance field: poison.

<a name="uo-getpoisonresist-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getpoisonresist-return-value"></a>
### Return value

int — signed status value, -32768..32767 in the client model. The negative value is retained. 0 can be real resistance, lack of data or missing/destroyed Player; GetResist also gives 0 for an unknown selector. This is not a bool, ID, skill or resistance limit. 1 means one point, not success.

<a name="uo-getpoisonresist-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reading on the game thread takes Player.PoisonResistance if the current Player exists and has not been destroyed; otherwise 0. Equipment is not sorted, bonuses are not recalculated, status is not requested, and there is no waiting for updates. A present ghost is not equal to a destroyed Player.
- Elemental fields come in extended CharacterStatus (0x11), type >= 4. The command itself does not check the server epoch. Compact/old status without these fields leaves the previous cache; The new Player is originally 0. Poison Resistance is not a Poisoned flag; It's also not a Resisting Spells skill.
- CharacterStatus checks the required body before changing the name, health and own characteristics, then translates each resistance word into a signed Int16. A trimmed mandatory body does not change the previous data. The optional tail type 6 retains the same rules; resistance commands do not read maximum limits from it.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- RegisterCharacterGetterAliases adds missing no-argument functions and inline names for the field. Existing compatibility branches read the same bridge field. The case of the name is not important; intrinsic without parentheses is read again if it is not overridden by a variable.

<a name="uo-getpoisonresist-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getpoisonresist-1-print-saved-value---direct-script"></a>
#### 1. Print saved value - direct script

**Parameters and execution flow:**

- value stores the result of one call. Convert.ToString formats the number for the log. There are no arguments: you can read your own character.

```csharp
var value = UO.GetPoisonResist();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="uo-getpoisonresist-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- Between before and after there are UO.Wait(500) milliseconds; difference can be negative. Interim updates may be missed. The pause refers to the example, not the delay API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetPoisonResist();
    await Delay(500);
    var after = UO.GetPoisonResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getpoisonresist-3-complete-minimum-resistance-test-function---script-class"></a>
#### 3. Complete Minimum Resistance Test Function - Script Class

**Parameters and execution flow:**

- minimum=50 is an example of a requirement, not a client limit. ResistanceAtLeast rejects the missing Player, reads one value and returns bool: true or false if value >= minimum. The resistance itself is not bool. The function is fully declared below.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetPoisonResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getpoisoned"></a>
## UO.GetPoisoned

[Українська](UO-Topic-character-Part-2#uo-getpoisoned) · [Русский](RU-UO-Topic-character-Part-2#uo-getpoisoned) · [English](EN-UO-Topic-character-Part-2#uo-getpoisoned) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getpoisoned) · [Français](FR-UO-Topic-character-Part-2#uo-getpoisoned) · [Italiano](IT-UO-Topic-character-Part-2#uo-getpoisoned) · [Español](ES-UO-Topic-character-Part-2#uo-getpoisoned) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getpoisoned) · [日本語](JA-UO-Topic-character-Part-2#uo-getpoisoned) · [한국어](KO-UO-Topic-character-Part-2#uo-getpoisoned)

<a name="uo-getpoisoned-c-signatures"></a>
### C# signatures

```csharp
int UO.GetPoisoned();
int UO.GetPoisoned(object? arg0);
```

Checks the character's poisoning.

<a name="uo-getpoisoned-parameters"></a>
### Parameters

- `value` — Optional object in the forms shown: serial number/hex string, self, lasttarget, or registered name AddObject. This is not type. Without an argument, self is read. Unknown text in some forms causes a conversion error; check the name before calling.

<a name="uo-getpoisoned-return-value"></a>
### Return value

Numeric flag int: 1 (condition met), 0 (condition not met). This is a numeric flag: in C# check result != 0 or result == 0. Direct comparison of int with true/false and if (result) is not allowed. 1 - mobile has IsPoisoned, 0 has no flag or mobile is missing. The degree of poison and the remaining time are not returned.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-getpoisoned-behavior"></a>
### Behavior

- Reads the local model: does not open target, does not request status, does not change the flag, and does not send the packet. A destroyed object is considered missing even before the entry is deleted from the dictionary.
- The result is a separate reading. The world can change between Exists and the next challenge; multiple queries do not form an atomic snapshot.
- For Poisoned/Flying, the protocol version is taken into account: up to 7.0.0.0 bit 0x04 means poison; starting with 7.0.0.0 it means flight and the poison is stored separately. Flight is not calculated from Z.

<a name="uo-getpoisoned-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getpoisoned-1-check-your-own-state---direct-script"></a>
#### 1. Check your own state - direct script

**Parameters and execution flow:**

- Empty parentheses read self. active saves the result once; true and false define two branches. Print only displays an example message.

```csharp
var active = UO.GetPoisoned();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpoisoned-2-selected-object-and-full-function-readstate---script-function"></a>
#### 2. Selected object and full function ReadState - script function

**Parameters and execution flow:**

- lasttarget - previously selected object. Exists checks for its presence. obj is the only parameter ReadState; the function returns the result of the command without modification. Its definition is included in the copied code.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.GetPoisoned(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpoisoned-3-notice-a-change-in-half-a-second---script-class"></a>
#### 3. Notice a change in half a second - script class

**Parameters and execution flow:**

- Two calls without arguments read self, UO.Wait(500) sets 500 milliseconds. Two images are compared; intermediate transitions may be skipped. There is no endless waiting.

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
        var before = UO.GetPoisoned();
        await Delay(500);
        var after = UO.GetPoisoned();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getrace"></a>
## UO.GetRace

[Українська](UO-Topic-character-Part-2#uo-getrace) · [Русский](RU-UO-Topic-character-Part-2#uo-getrace) · [English](EN-UO-Topic-character-Part-2#uo-getrace) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getrace) · [Français](FR-UO-Topic-character-Part-2#uo-getrace) · [Italiano](IT-UO-Topic-character-Part-2#uo-getrace) · [Español](ES-UO-Topic-character-Part-2#uo-getrace) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getrace) · [日本語](JA-UO-Topic-character-Part-2#uo-getrace) · [한국어](KO-UO-Topic-character-Part-2#uo-getrace)

<a name="uo-getrace-c-signatures"></a>
### C# signatures

```csharp
int UO.GetRace();
```

Reads the character's race from the client model.

<a name="uo-getrace-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getrace-return-value"></a>
### Return value

int — 1=human, 2=elf, 3=gargoyle according to the client model. 0 means no character loaded. This is not body/graphic and not serial.

<a name="uo-getrace-behavior"></a>
### Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

<a name="uo-getrace-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getrace-1-display-the-current-value-of-your-character---direct-script"></a>
#### 1. Display the current value of your character - direct script

**Parameters and execution flow:**

- A call without arguments refers to self. The character's race is stored in value.
- Convert.ToString converts the number to be output and does not change the meaning of the result.

```csharp
var value = UO.GetRace();
UO.Print("GetRace: " + Convert.ToString(value));
```

<a name="uo-getrace-2-use-value-in-application-validation---script-function"></a>
#### 2. Use Value in Application Validation - Script Function

**Parameters and execution flow:**

- The value is read once without any arguments. The character's race is used in the calculation or condition shown.
- Numerical thresholds are examples of script conditions and not new client limits. The field stores the server units and restrictions described above.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetRace();
    if (Truth(value == 3))
    {
        UO.Print("Player race is gargoyle");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getrace-3-watch-change-in-one-second---script-class"></a>
#### 3. Watch change in one second - script class

**Parameters and execution flow:**

- Both calls without an argument read their current value. UO.Wait(1000) gives a pause in milliseconds between shots.
- Change compared: character race. An example does not change anything in the world and does not wait endlessly. Events within this second may be missed.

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
        var before = UO.GetRace();
        await Delay(1000);
        var after = UO.GetRace();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getresist"></a>
## UO.GetResist

[Українська](UO-Topic-character-Part-2#uo-getresist) · [Русский](RU-UO-Topic-character-Part-2#uo-getresist) · [English](EN-UO-Topic-character-Part-2#uo-getresist) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getresist) · [Français](FR-UO-Topic-character-Part-2#uo-getresist) · [Italiano](IT-UO-Topic-character-Part-2#uo-getresist) · [Español](ES-UO-Topic-character-Part-2#uo-getresist) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getresist) · [日本語](JA-UO-Topic-character-Part-2#uo-getresist) · [한국어](KO-UO-Topic-character-Part-2#uo-getresist)

<a name="uo-getresist-c-signatures"></a>
### C# signatures

```csharp
int UO.GetResist(object? arg0);
```

Reads one of your character's resistances using a numeric or string selector.

<a name="uo-getresist-parameters"></a>
### Parameters

- `resistance` — resistance is required. Numbers: 0=physical, 1=fire, 2=cold, 3=poison, 4=energy. Lines: physical/phys/armor, fire, cold, poison, energy. Case and trailing spaces are ignored. There is no serial, type, hue, target cursor or second argument.

<a name="uo-getresist-return-value"></a>
### Return value

int — signed status value, -32768..32767 in the client model. The negative value is retained. 0 can be real resistance, lack of data or missing/destroyed Player; GetResist also gives 0 for an unknown selector. This is not a bool, ID, skill or resistance limit. 1 means one point, not success.

<a name="uo-getresist-behavior"></a>
### Behavior

- GetResistance first distinguishes the value type: the strings "1" and "0" are unknown names, give 0 and are not numeric selectors. A non-string double discards the fraction to zero: 1.9 -> fire, -0.9 -> physical. true=1 selects fire, false=0 selects physical; Array/null is also converted to 0. Use an explicit integer or a valid name. The names AddObject are not allowed.
- GetResistance selects exactly one bridge field. Unknown numbers/names give int 0 without reading the field. The command does not remove five values ​​atomically and does not change the resistance.
- PhysicalResistance - server armor/status field: the classic server can transmit armor rating, and rules with resistances can transmit physical resistance. API does not convert from one to the other and does not calculate the percentage of damage reduction. Armor and physical aliases read the same field.
- Elemental fields come in extended CharacterStatus (0x11), type >= 4. The command itself does not check the server epoch. Compact/old status without these fields leaves the previous cache; The new Player is originally 0. Poison Resistance is not a Poisoned flag; It's also not a Resisting Spells skill.
- CharacterStatus checks the required body before changing the name, health and own characteristics, then translates each resistance word into a signed Int16. A trimmed mandatory body does not change the previous data. The optional tail type 6 retains the same rules; resistance commands do not read maximum limits from it.
- Invoke reads on the game stream with the ability to cancel the wait by script. Does not query status, does not open target, does not send a packet, does not change the characteristic and does not add delay.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.

<a name="uo-getresist-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getresist-1-select-by-name-with-different-case---direct-script"></a>
#### 1. Select by name with different case - direct script

**Parameters and execution flow:**

- resistance=" FiRe " selects fire after removing trailing spaces and is case insensitive. value remains a signed number; the sight does not appear.

```csharp
var value = UO.GetResist(" FiRe ");
UO.Print("Fire resistance: " + Convert.ToString(value));
```

<a name="uo-getresist-2-compare-numeric-and-string-selectors---script-function"></a>
#### 2. Compare numeric and string selectors - script function

**Parameters and execution flow:**

- 2 selects cold; "poison" - poison. These are selectors, not serial. Comparing two snapshots returns bool; Poison Resistance does not tell whether a character is poisoned.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cold = UO.GetResist(2);
    var poison = UO.GetResist("poison");
    if (Truth(cold < poison))
    {
        UO.Print("Cold resistance is lower");
    }
    else
    {
        UO.Print("Cold resistance is equal or higher");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getresist-3-complete-minimum-resistance-test-function---script-class"></a>
#### 3. Complete Minimum Resistance Test Function - Script Class

**Parameters and execution flow:**

- minimum=50 is an example of a requirement, not a client limit. ResistanceAtLeast rejects the missing Player, reads one value and returns bool: true or false if value >= minimum. The resistance itself is not bool. The function is fully declared below.
- selector is passed from the function to GetResist without changes; the example uses "fire". The function checks for the presence of Player, but does not validate the arbitrary selector and does not confirm the freshness of the status. Use the selector from the list above.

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
        if (Truth(Truth(ResistanceAtLeast("fire", 50)) == true))
        {
            UO.Print("Local fire resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic selector, dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResist(selector);
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getresistcold"></a>
## UO.GetResistCold

[Українська](UO-Topic-character-Part-2#uo-getresistcold) · [Русский](RU-UO-Topic-character-Part-2#uo-getresistcold) · [English](EN-UO-Topic-character-Part-2#uo-getresistcold) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getresistcold) · [Français](FR-UO-Topic-character-Part-2#uo-getresistcold) · [Italiano](IT-UO-Topic-character-Part-2#uo-getresistcold) · [Español](ES-UO-Topic-character-Part-2#uo-getresistcold) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getresistcold) · [日本語](JA-UO-Topic-character-Part-2#uo-getresistcold) · [한국어](KO-UO-Topic-character-Part-2#uo-getresistcold)

<a name="uo-getresistcold-c-signatures"></a>
### C# signatures

```csharp
int UO.GetResistCold();
```

Reads the current character's resistance field: cold.

<a name="uo-getresistcold-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getresistcold-return-value"></a>
### Return value

int — signed status value, -32768..32767 in the client model. The negative value is retained. 0 can be real resistance, lack of data or missing/destroyed Player; GetResist also gives 0 for an unknown selector. This is not a bool, ID, skill or resistance limit. 1 means one point, not success.

<a name="uo-getresistcold-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reading on the game thread takes Player.ColdResistance if the current Player exists and has not been destroyed; otherwise 0. Equipment is not sorted, bonuses are not recalculated, status is not requested, and there is no waiting for updates. A present ghost is not equal to a destroyed Player.
- Elemental fields come in extended CharacterStatus (0x11), type >= 4. The command itself does not check the server epoch. Compact/old status without these fields leaves the previous cache; The new Player is originally 0. Poison Resistance is not a Poisoned flag; It's also not a Resisting Spells skill.
- CharacterStatus checks the required body before changing the name, health and own characteristics, then translates each resistance word into a signed Int16. A trimmed mandatory body does not change the previous data. The optional tail type 6 retains the same rules; resistance commands do not read maximum limits from it.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- RegisterCharacterGetterAliases adds missing no-argument functions and inline names for the field. Existing compatibility branches read the same bridge field. The case of the name is not important; intrinsic without parentheses is read again if it is not overridden by a variable.

<a name="uo-getresistcold-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getresistcold-1-print-saved-value---direct-script"></a>
#### 1. Print saved value - direct script

**Parameters and execution flow:**

- value stores the result of one call. Convert.ToString formats the number for the log. There are no arguments: you can read your own character.

```csharp
var value = UO.GetResistCold();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="uo-getresistcold-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- Between before and after there are UO.Wait(500) milliseconds; difference can be negative. Interim updates may be missed. The pause refers to the example, not the delay API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistCold();
    await Delay(500);
    var after = UO.GetResistCold();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getresistcold-3-complete-minimum-resistance-test-function---script-class"></a>
#### 3. Complete Minimum Resistance Test Function - Script Class

**Parameters and execution flow:**

- minimum=50 is an example of a requirement, not a client limit. ResistanceAtLeast rejects the missing Player, reads one value and returns bool: true or false if value >= minimum. The resistance itself is not bool. The function is fully declared below.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistCold();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getresistenergy"></a>
## UO.GetResistEnergy

[Українська](UO-Topic-character-Part-2#uo-getresistenergy) · [Русский](RU-UO-Topic-character-Part-2#uo-getresistenergy) · [English](EN-UO-Topic-character-Part-2#uo-getresistenergy) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getresistenergy) · [Français](FR-UO-Topic-character-Part-2#uo-getresistenergy) · [Italiano](IT-UO-Topic-character-Part-2#uo-getresistenergy) · [Español](ES-UO-Topic-character-Part-2#uo-getresistenergy) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getresistenergy) · [日本語](JA-UO-Topic-character-Part-2#uo-getresistenergy) · [한국어](KO-UO-Topic-character-Part-2#uo-getresistenergy)

<a name="uo-getresistenergy-c-signatures"></a>
### C# signatures

```csharp
int UO.GetResistEnergy();
```

Reads the current character's resistance field: energy.

<a name="uo-getresistenergy-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getresistenergy-return-value"></a>
### Return value

int — signed status value, -32768..32767 in the client model. The negative value is retained. 0 can be real resistance, lack of data or missing/destroyed Player; GetResist also gives 0 for an unknown selector. This is not a bool, ID, skill or resistance limit. 1 means one point, not success.

<a name="uo-getresistenergy-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reading on the game thread takes Player.EnergyResistance if the current Player exists and has not been destroyed; otherwise 0. Equipment is not sorted, bonuses are not recalculated, status is not requested, and there is no waiting for updates. A present ghost is not equal to a destroyed Player.
- Elemental fields come in extended CharacterStatus (0x11), type >= 4. The command itself does not check the server epoch. Compact/old status without these fields leaves the previous cache; The new Player is originally 0. Poison Resistance is not a Poisoned flag; It's also not a Resisting Spells skill.
- CharacterStatus checks the required body before changing the name, health and own characteristics, then translates each resistance word into a signed Int16. A trimmed mandatory body does not change the previous data. The optional tail type 6 retains the same rules; resistance commands do not read maximum limits from it.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- RegisterCharacterGetterAliases adds missing no-argument functions and inline names for the field. Existing compatibility branches read the same bridge field. The case of the name is not important; intrinsic without parentheses is read again if it is not overridden by a variable.

<a name="uo-getresistenergy-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getresistenergy-1-print-saved-value---direct-script"></a>
#### 1. Print saved value - direct script

**Parameters and execution flow:**

- value stores the result of one call. Convert.ToString formats the number for the log. There are no arguments: you can read your own character.

```csharp
var value = UO.GetResistEnergy();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="uo-getresistenergy-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- Between before and after there are UO.Wait(500) milliseconds; difference can be negative. Interim updates may be missed. The pause refers to the example, not the delay API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistEnergy();
    await Delay(500);
    var after = UO.GetResistEnergy();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getresistenergy-3-complete-minimum-resistance-test-function---script-class"></a>
#### 3. Complete Minimum Resistance Test Function - Script Class

**Parameters and execution flow:**

- minimum=50 is an example of a requirement, not a client limit. ResistanceAtLeast rejects the missing Player, reads one value and returns bool: true or false if value >= minimum. The resistance itself is not bool. The function is fully declared below.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistEnergy();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getresistfire"></a>
## UO.GetResistFire

[Українська](UO-Topic-character-Part-2#uo-getresistfire) · [Русский](RU-UO-Topic-character-Part-2#uo-getresistfire) · [English](EN-UO-Topic-character-Part-2#uo-getresistfire) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getresistfire) · [Français](FR-UO-Topic-character-Part-2#uo-getresistfire) · [Italiano](IT-UO-Topic-character-Part-2#uo-getresistfire) · [Español](ES-UO-Topic-character-Part-2#uo-getresistfire) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getresistfire) · [日本語](JA-UO-Topic-character-Part-2#uo-getresistfire) · [한국어](KO-UO-Topic-character-Part-2#uo-getresistfire)

<a name="uo-getresistfire-c-signatures"></a>
### C# signatures

```csharp
int UO.GetResistFire();
```

Reads the current character's resistance field: fire.

<a name="uo-getresistfire-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getresistfire-return-value"></a>
### Return value

int — signed status value, -32768..32767 in the client model. The negative value is retained. 0 can be real resistance, lack of data or missing/destroyed Player; GetResist also gives 0 for an unknown selector. This is not a bool, ID, skill or resistance limit. 1 means one point, not success.

<a name="uo-getresistfire-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reading on the game thread takes Player.FireResistance if the current Player exists and has not been destroyed; otherwise 0. Equipment is not sorted, bonuses are not recalculated, status is not requested, and there is no waiting for updates. A present ghost is not equal to a destroyed Player.
- Elemental fields come in extended CharacterStatus (0x11), type >= 4. The command itself does not check the server epoch. Compact/old status without these fields leaves the previous cache; The new Player is originally 0. Poison Resistance is not a Poisoned flag; It's also not a Resisting Spells skill.
- CharacterStatus checks the required body before changing the name, health and own characteristics, then translates each resistance word into a signed Int16. A trimmed mandatory body does not change the previous data. The optional tail type 6 retains the same rules; resistance commands do not read maximum limits from it.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- RegisterCharacterGetterAliases adds missing no-argument functions and inline names for the field. Existing compatibility branches read the same bridge field. The case of the name is not important; intrinsic without parentheses is read again if it is not overridden by a variable.

<a name="uo-getresistfire-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getresistfire-1-print-saved-value---direct-script"></a>
#### 1. Print saved value - direct script

**Parameters and execution flow:**

- value stores the result of one call. Convert.ToString formats the number for the log. There are no arguments: you can read your own character.

```csharp
var value = UO.GetResistFire();
UO.Print("FireResistance: " + Convert.ToString(value));
```

<a name="uo-getresistfire-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- Between before and after there are UO.Wait(500) milliseconds; difference can be negative. Interim updates may be missed. The pause refers to the example, not the delay API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistFire();
    await Delay(500);
    var after = UO.GetResistFire();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getresistfire-3-complete-minimum-resistance-test-function---script-class"></a>
#### 3. Complete Minimum Resistance Test Function - Script Class

**Parameters and execution flow:**

- minimum=50 is an example of a requirement, not a client limit. ResistanceAtLeast rejects the missing Player, reads one value and returns bool: true or false if value >= minimum. The resistance itself is not bool. The function is fully declared below.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistFire();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getresistphysical"></a>
## UO.GetResistPhysical

[Українська](UO-Topic-character-Part-2#uo-getresistphysical) · [Русский](RU-UO-Topic-character-Part-2#uo-getresistphysical) · [English](EN-UO-Topic-character-Part-2#uo-getresistphysical) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getresistphysical) · [Français](FR-UO-Topic-character-Part-2#uo-getresistphysical) · [Italiano](IT-UO-Topic-character-Part-2#uo-getresistphysical) · [Español](ES-UO-Topic-character-Part-2#uo-getresistphysical) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getresistphysical) · [日本語](JA-UO-Topic-character-Part-2#uo-getresistphysical) · [한국어](KO-UO-Topic-character-Part-2#uo-getresistphysical)

<a name="uo-getresistphysical-c-signatures"></a>
### C# signatures

```csharp
int UO.GetResistPhysical();
```

Reads the current character's resistance field: physical armor/resistance.

<a name="uo-getresistphysical-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getresistphysical-return-value"></a>
### Return value

int — signed status value, -32768..32767 in the client model. The negative value is retained. 0 can be real resistance, lack of data or missing/destroyed Player; GetResist also gives 0 for an unknown selector. This is not a bool, ID, skill or resistance limit. 1 means one point, not success.

<a name="uo-getresistphysical-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reading on the game thread takes Player.PhysicalResistance if the current Player exists and has not been destroyed; otherwise 0. Equipment is not sorted, bonuses are not recalculated, status is not requested, and there is no waiting for updates. A present ghost is not equal to a destroyed Player.
- PhysicalResistance - server armor/status field: the classic server can transmit armor rating, and rules with resistances can transmit physical resistance. API does not convert from one to the other and does not calculate the percentage of damage reduction. Armor and physical aliases read the same field.
- CharacterStatus checks the required body before changing the name, health and own characteristics, then translates each resistance word into a signed Int16. A trimmed mandatory body does not change the previous data. The optional tail type 6 retains the same rules; resistance commands do not read maximum limits from it.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- RegisterCharacterGetterAliases adds missing no-argument functions and inline names for the field. Existing compatibility branches read the same bridge field. The case of the name is not important; intrinsic without parentheses is read again if it is not overridden by a variable.

<a name="uo-getresistphysical-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getresistphysical-1-print-saved-value---direct-script"></a>
#### 1. Print saved value - direct script

**Parameters and execution flow:**

- value stores the result of one call. Convert.ToString formats the number for the log. There are no arguments: you can read your own character.

```csharp
var value = UO.GetResistPhysical();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="uo-getresistphysical-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- Between before and after there are UO.Wait(500) milliseconds; difference can be negative. Interim updates may be missed. The pause refers to the example, not the delay API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistPhysical();
    await Delay(500);
    var after = UO.GetResistPhysical();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getresistphysical-3-complete-minimum-resistance-test-function---script-class"></a>
#### 3. Complete Minimum Resistance Test Function - Script Class

**Parameters and execution flow:**

- minimum=50 is an example of a requirement, not a client limit. ResistanceAtLeast rejects the missing Player, reads one value and returns bool: true or false if value >= minimum. The resistance itself is not bool. The function is fully declared below.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistPhysical();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getresistpoison"></a>
## UO.GetResistPoison

[Українська](UO-Topic-character-Part-2#uo-getresistpoison) · [Русский](RU-UO-Topic-character-Part-2#uo-getresistpoison) · [English](EN-UO-Topic-character-Part-2#uo-getresistpoison) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getresistpoison) · [Français](FR-UO-Topic-character-Part-2#uo-getresistpoison) · [Italiano](IT-UO-Topic-character-Part-2#uo-getresistpoison) · [Español](ES-UO-Topic-character-Part-2#uo-getresistpoison) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getresistpoison) · [日本語](JA-UO-Topic-character-Part-2#uo-getresistpoison) · [한국어](KO-UO-Topic-character-Part-2#uo-getresistpoison)

<a name="uo-getresistpoison-c-signatures"></a>
### C# signatures

```csharp
int UO.GetResistPoison();
```

Reads the current character's resistance field: poison.

<a name="uo-getresistpoison-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getresistpoison-return-value"></a>
### Return value

int — signed status value, -32768..32767 in the client model. The negative value is retained. 0 can be real resistance, lack of data or missing/destroyed Player; GetResist also gives 0 for an unknown selector. This is not a bool, ID, skill or resistance limit. 1 means one point, not success.

<a name="uo-getresistpoison-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reading on the game thread takes Player.PoisonResistance if the current Player exists and has not been destroyed; otherwise 0. Equipment is not sorted, bonuses are not recalculated, status is not requested, and there is no waiting for updates. A present ghost is not equal to a destroyed Player.
- Elemental fields come in extended CharacterStatus (0x11), type >= 4. The command itself does not check the server epoch. Compact/old status without these fields leaves the previous cache; The new Player is originally 0. Poison Resistance is not a Poisoned flag; It's also not a Resisting Spells skill.
- CharacterStatus checks the required body before changing the name, health and own characteristics, then translates each resistance word into a signed Int16. A trimmed mandatory body does not change the previous data. The optional tail type 6 retains the same rules; resistance commands do not read maximum limits from it.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- RegisterCharacterGetterAliases adds missing no-argument functions and inline names for the field. Existing compatibility branches read the same bridge field. The case of the name is not important; intrinsic without parentheses is read again if it is not overridden by a variable.

<a name="uo-getresistpoison-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getresistpoison-1-print-saved-value---direct-script"></a>
#### 1. Print saved value - direct script

**Parameters and execution flow:**

- value stores the result of one call. Convert.ToString formats the number for the log. There are no arguments: you can read your own character.

```csharp
var value = UO.GetResistPoison();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="uo-getresistpoison-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- Between before and after there are UO.Wait(500) milliseconds; difference can be negative. Interim updates may be missed. The pause refers to the example, not the delay API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistPoison();
    await Delay(500);
    var after = UO.GetResistPoison();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getresistpoison-3-complete-minimum-resistance-test-function---script-class"></a>
#### 3. Complete Minimum Resistance Test Function - Script Class

**Parameters and execution flow:**

- minimum=50 is an example of a requirement, not a client limit. ResistanceAtLeast rejects the missing Player, reads one value and returns bool: true or false if value >= minimum. The resistance itself is not bool. The function is fully declared below.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistPoison();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getsex"></a>
## UO.GetSex

[Українська](UO-Topic-character-Part-2#uo-getsex) · [Русский](RU-UO-Topic-character-Part-2#uo-getsex) · [English](EN-UO-Topic-character-Part-2#uo-getsex) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getsex) · [Français](FR-UO-Topic-character-Part-2#uo-getsex) · [Italiano](IT-UO-Topic-character-Part-2#uo-getsex) · [Español](ES-UO-Topic-character-Part-2#uo-getsex) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getsex) · [日本語](JA-UO-Topic-character-Part-2#uo-getsex) · [한국어](KO-UO-Topic-character-Part-2#uo-getsex)

<a name="uo-getsex-c-signatures"></a>
### C# signatures

```csharp
int UO.GetSex();
```

Reads the gender and race code from the client model.

<a name="uo-getsex-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getsex-return-value"></a>
### Return value

int - compatible code: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Without a character is also 0, so check Exists(self) for availability. This is not a simple bool female.

<a name="uo-getsex-behavior"></a>
### Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

<a name="uo-getsex-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getsex-1-display-the-current-value-of-your-character---direct-script"></a>
#### 1. Display the current value of your character - direct script

**Parameters and execution flow:**

- A call without arguments refers to self. The gender and race code is stored in value.
- Convert.ToString converts the number to be output and does not change the meaning of the result.

```csharp
var value = UO.GetSex();
UO.Print("GetSex: " + Convert.ToString(value));
```

<a name="uo-getsex-2-use-value-in-application-validation---script-function"></a>
#### 2. Use Value in Application Validation - Script Function

**Parameters and execution flow:**

- The value is read once without any arguments. The gender and race code is used in the calculation or condition shown.
- Numerical thresholds are examples of script conditions and not new client limits. The field stores the server units and restrictions described above.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetSex();
    if (Truth(value == 4) || Truth(value == 5))
    {
        UO.Print("Gargoyle sex/race code");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getsex-3-watch-change-in-one-second---script-class"></a>
#### 3. Watch change in one second - script class

**Parameters and execution flow:**

- Both calls without an argument read their current value. UO.Wait(1000) gives a pause in milliseconds between shots.
- Change is compared: gender and race code. An example does not change anything in the world and does not wait endlessly. Events within this second may be missed.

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
        var before = UO.GetSex();
        await Delay(1000);
        var after = UO.GetSex();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getstam"></a>
## UO.GetStam

[Українська](UO-Topic-character-Part-2#uo-getstam) · [Русский](RU-UO-Topic-character-Part-2#uo-getstam) · [English](EN-UO-Topic-character-Part-2#uo-getstam) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getstam) · [Français](FR-UO-Topic-character-Part-2#uo-getstam) · [Italiano](IT-UO-Topic-character-Part-2#uo-getstam) · [Español](ES-UO-Topic-character-Part-2#uo-getstam) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getstam) · [日本語](JA-UO-Topic-character-Part-2#uo-getstam) · [한국어](KO-UO-Topic-character-Part-2#uo-getstam)

<a name="uo-getstam-c-signatures"></a>
### C# signatures

```csharp
int UO.GetStam();
dynamic UO.GetStam(object? arg0);
```

Reads the current stamina from the local model.

<a name="uo-getstam-parameters"></a>
### Parameters

- `ObjID` — Optional object in the forms shown: serial number/hex string, self, lasttarget, or registered name AddObject. This is not type. Without an argument, self is read. Unknown text in some forms causes a conversion error; check the name before calling.

<a name="uo-getstam-return-value"></a>
### Return value

int is the value of the Stamina field, not a percentage or a bool. 0 can be a real value or an indication of missing data. Zero maximum cannot be used as a divisor. Someone else's mobile may have unknown meanings. HP/HitsMax may contain relative server scale instead of exact points. HP=0 does not prove death; That's what Dead/IsDead is for.

<a name="uo-getstam-behavior"></a>
### Behavior

- The command does not open status and does not request a server update. The client only reads the already loaded data. Does not change characteristics and does not send packets.
- The result is a separate reading. The world can change between Exists and the next challenge; multiple queries do not form an atomic snapshot.
- When reading an object, World.Get rejects the missing or IsDestroyed and produces 0. HP/HitsMax are read from the Entity, including items with these fields; Mana/Stamina - only for Mobile. Without an argument, self is read. The variant of the same name without parameters does not necessarily have a variant with ID: see signatures.
- Reading without arguments also returns 0 for a missing or destroyed Player. This also applies to direct Mana/Stamina and their maximums, not just World.Get forms. A dead character present can retain values.

<a name="uo-getstam-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getstam-1-print-your-characters-value---direct-script"></a>
#### 1. Print your character's value - direct script

**Parameters and execution flow:**

- The call without arguments reads self. value stores one number, Convert.ToString converts it for message only.

```csharp
var value = UO.GetStam();
UO.Print("GetStam: " + Convert.ToString(value));
```

<a name="uo-getstam-2-apply-value-in-check-or-calculation---script-function"></a>
#### 2. Apply value in check or calculation - script function

**Parameters and execution flow:**

- The applied threshold or calculation for this field is shown. The numbers in the condition are example settings, not server limits. Before dividing by the maximum, its positivity is checked.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetStam();
    if (Truth(value < 15))
    {
        UO.Print("Known stamina is below the movement threshold of 15");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstam-3-full-helper-function-readvalue---script-class"></a>
#### 3. Full Helper Function ReadValue - Script Class

**Parameters and execution flow:**

- lasttarget - previously selected object; Exists checks for existence. obj is the only parameter of ReadValue. The function returns the command number unchanged and is given in its entirety.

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
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetStam(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getstamina"></a>
## UO.GetStamina

[Українська](UO-Topic-character-Part-2#uo-getstamina) · [Русский](RU-UO-Topic-character-Part-2#uo-getstamina) · [English](EN-UO-Topic-character-Part-2#uo-getstamina) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getstamina) · [Français](FR-UO-Topic-character-Part-2#uo-getstamina) · [Italiano](IT-UO-Topic-character-Part-2#uo-getstamina) · [Español](ES-UO-Topic-character-Part-2#uo-getstamina) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getstamina) · [日本語](JA-UO-Topic-character-Part-2#uo-getstamina) · [한국어](KO-UO-Topic-character-Part-2#uo-getstamina)

<a name="uo-getstamina-c-signatures"></a>
### C# signatures

```csharp
int UO.GetStamina();
```

Reads the current stamina from the local model.

<a name="uo-getstamina-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getstamina-return-value"></a>
### Return value

int is the value of the Stamina field, not a percentage or a bool. 0 can be a real value or an indication of missing data. Zero maximum cannot be used as a divisor. Someone else's mobile may have unknown meanings. HP/HitsMax may contain relative server scale instead of exact points. HP=0 does not prove death; That's what Dead/IsDead is for.

<a name="uo-getstamina-behavior"></a>
### Behavior

- The command does not open status and does not request a server update. The client only reads the already loaded data. Does not change characteristics and does not send packets.
- The result is a separate reading. The world can change between Exists and the next challenge; multiple queries do not form an atomic snapshot.
- When reading an object, World.Get rejects the missing or IsDestroyed and produces 0. HP/HitsMax are read from the Entity, including items with these fields; Mana/Stamina - only for Mobile. Without an argument, self is read. The variant of the same name without parameters does not necessarily have a variant with ID: see signatures.
- Reading without arguments also returns 0 for a missing or destroyed Player. This also applies to direct Mana/Stamina and their maximums, not just World.Get forms. A dead character present can retain values.

<a name="uo-getstamina-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getstamina-1-print-your-characters-value---direct-script"></a>
#### 1. Print your character's value - direct script

**Parameters and execution flow:**

- The call without arguments reads self. value stores one number, Convert.ToString converts it for message only.

```csharp
var value = UO.GetStamina();
UO.Print("GetStamina: " + Convert.ToString(value));
```

<a name="uo-getstamina-2-apply-value-in-check-or-calculation---script-function"></a>
#### 2. Apply value in check or calculation - script function

**Parameters and execution flow:**

- The applied threshold or calculation for this field is shown. The numbers in the condition are example settings, not server limits. Before dividing by the maximum, its positivity is checked.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetStamina();
    if (Truth(value < 15))
    {
        UO.Print("Known stamina is below the movement threshold of 15");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstamina-3-full-helper-function-readvalue---script-class"></a>
#### 3. Full Helper Function ReadValue - Script Class

**Parameters and execution flow:**

- This name does not have a form with ID. ReadValue without parameters reads self; the two calls are separated by UO.Wait(1000). Comparing two snapshots may miss intermediate changes.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.GetStamina();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-getstatlockstate"></a>
## UO.GetStatLockState

[Українська](UO-Topic-character-Part-2#uo-getstatlockstate) · [Русский](RU-UO-Topic-character-Part-2#uo-getstatlockstate) · [English](EN-UO-Topic-character-Part-2#uo-getstatlockstate) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getstatlockstate) · [Français](FR-UO-Topic-character-Part-2#uo-getstatlockstate) · [Italiano](IT-UO-Topic-character-Part-2#uo-getstatlockstate) · [Español](ES-UO-Topic-character-Part-2#uo-getstatlockstate) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getstatlockstate) · [日本語](JA-UO-Topic-character-Part-2#uo-getstatlockstate) · [한국어](KO-UO-Topic-character-Part-2#uo-getstatlockstate)

<a name="uo-getstatlockstate-c-signatures"></a>
### C# signatures

```csharp
int UO.GetStatLockState(object? arg0);
```

Reads the local characteristic change mode.

<a name="uo-getstatlockstate-parameters"></a>
### Parameters

- `statNum` - Mandatory characteristic number: 0 - Convert.ToString, 1 - DEX, 2 - INT. This is not its current value and not the name of the string.

<a name="uo-getstatlockstate-return-value"></a>
### Return value

int: 0 — increase, 1 — decrease, 2 — blocking. This is a mode code, not true/false. For a number outside 0..2 returns −1. If the character is missing, a valid number returns 0 by default; this is not a confirmation of the state of the server.

<a name="uo-getstatlockstate-behavior"></a>
### Behavior

- Reading is performed via Invoke on the game thread based on the data already received; network packets are not sent. The skill is not used or trained. Two requests - two separate snapshots.
- Mandatory characteristic number: 0 - Convert.ToString, 1 - DEX, 2 - INT. This is not its current value and not the name of the string.
- ExecuteClientApiCompatibility selects the command branch. Text reads the skill selector, Arg reads the numeric numbers and modes. An unconvertible argument may fail the call with a conversion error.

<a name="uo-getstatlockstate-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getstatlockstate-1-read-and-output---direct-script"></a>
#### 1. Read and output - direct script

**Parameters and execution flow:**

- In the example, selector and, when recording, mode are explicitly specified. The first line selects a skill by name or a characteristic by number. Print only prints the result.

```csharp
var selector = 0;
var mode = UO.GetStatLockState(selector);
UO.Print(Convert.ToString(mode));
```

<a name="uo-getstatlockstate-2-apply-in-condition-or-comparison---script-function"></a>
#### 2. Apply in condition or comparison - script function

**Parameters and execution flow:**

- The threshold 95.1 and modes 0/1/2 are given as an example. −1 is checked before changing mode. After writing, only the local copy is read; it's not waiting for the server to respond.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var mode = UO.GetStatLockState(0);
    if (Truth(mode == 2))
    {
        UO.Print("Locked");
    }
    else
    {
        if (Truth(mode == -1))
        {
            UO.Print("Unknown selector");
        }
        else
        {
            UO.Print("Mode: " + Convert.ToString(mode));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatlockstate-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- All the helper code is given below Main. selector selects a skill/characteristic, mode sets the recording mode. ReadValue/ReadMode return the original number; ApplyMode checks the arguments, performs the action, and does not return a value. UO.Wait(1000) in the reading example separates two pictures.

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
        var before = ReadMode(0);
        await Delay(1000);
        var after = ReadMode(0);
        UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        return null;
    }

    dynamic ReadMode(dynamic selector)
    {
        return UO.GetStatLockState(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-getstatus"></a>
## UO.GetStatus

[Українська](UO-Topic-character-Part-2#uo-getstatus) · [Русский](RU-UO-Topic-character-Part-2#uo-getstatus) · [English](EN-UO-Topic-character-Part-2#uo-getstatus) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getstatus) · [Français](FR-UO-Topic-character-Part-2#uo-getstatus) · [Italiano](IT-UO-Topic-character-Part-2#uo-getstatus) · [Español](ES-UO-Topic-character-Part-2#uo-getstatus) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getstatus) · [日本語](JA-UO-Topic-character-Part-2#uo-getstatus) · [한국어](KO-UO-Topic-character-Part-2#uo-getstatus)

<a name="uo-getstatus-c-signatures"></a>
### C# signatures

```csharp
void UO.GetStatus(object? arg0);
```

Sends a server request for the status of the specified mobile.

<a name="uo-getstatus-parameters"></a>
### Parameters

- `id` — Serial of the object or supported name of self/backpack/lasttarget/saved object; numeric strings and 0x strings are resolved by runtime.

<a name="uo-getstatus-return-value"></a>
### Return value

void - no return value.

<a name="uo-getstatus-behavior"></a>
### Behavior

- string-form resolves name via GetObject; The int-form renders serial directly. Bridge calls GameActions.RequestMobileStatus(world,serial,true). The command does not return data and does not wait for a response. Read GetHP/GetMaxHP and other getters separately after the world update.

<a name="uo-getstatus-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getstatus-1-requesting-self-status---direct-script"></a>
#### 1. Requesting self status - direct script

**Parameters and execution flow:**

- A status request is sent without waiting for a response.

```csharp
UO.GetStatus("self");
```

<a name="uo-getstatus-2-query-by-serial--script-function"></a>
#### 2. Query by serial — script function

**Parameters and execution flow:**

- The int form sends the same request.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.Self();
    UO.GetStatus(id);
    return null;
}
```

<a name="uo-getstatus-3-reading-after-a-pause---script-class"></a>
#### 3. Reading after a pause - script class

**Parameters and execution flow:**

- A pause does not guarantee a new answer; getters return the current local model.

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
        UO.GetStatus("self");
        await Delay(500);
        UO.Print(Convert.ToString(UO.GetHP()) + "/" + Convert.ToString(UO.GetMaxHP()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-getstr"></a>
## UO.GetStr

[Українська](UO-Topic-character-Part-2#uo-getstr) · [Русский](RU-UO-Topic-character-Part-2#uo-getstr) · [English](EN-UO-Topic-character-Part-2#uo-getstr) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getstr) · [Français](FR-UO-Topic-character-Part-2#uo-getstr) · [Italiano](IT-UO-Topic-character-Part-2#uo-getstr) · [Español](ES-UO-Topic-character-Part-2#uo-getstr) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getstr) · [日本語](JA-UO-Topic-character-Part-2#uo-getstr) · [한국어](KO-UO-Topic-character-Part-2#uo-getstr)

<a name="uo-getstr-c-signatures"></a>
### C# signatures

```csharp
int UO.GetStr();
int UO.GetStr(object? arg0);
```

Reads the current power (Strength, Convert.ToString) of the character.

<a name="uo-getstr-parameters"></a>
### Parameters

- `ObjID` — ObjID only in the form shown with one argument: serial character number, decimal/0x hex string, "self", "lasttarget" or name AddObject. Selects an object, not a graphic/type. Without an argument, the current character is read.

<a name="uo-getstr-return-value"></a>
### Return value

int — current stat points, 0..65535 in the client model; not percentage, ID, skill, lock mode or bool. 0 also means missing/deleted character or inaccessible object. Compare with the numerical requirement, not == true. This is not a stat cap or a guaranteed base value without modifiers.

<a name="uo-getstr-behavior"></a>
### Behavior

- Supported are () for self and (ObjID) for an explicit object. There are no other optional arguments.
- Reads Player.Strength if Player exists and has not been destroyed; otherwise 0. A dead character present is not a removed object. The stat is not calculated from HP, mana, or stamina.
- GetStr/GetInt/GetDex accept ObjID. Data PlayerMobile is only available for self; for another serial - 0, even for loaded mobile. Someone else's characteristics are not substituted or guessed.
- Invoke reads on the game stream with the ability to cancel the wait by script. Does not query status, does not open target, does not send a packet, does not change the characteristic and does not add delay.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- Equivalent characteristic names with UO. and without it, not case sensitive: `Convert.ToString Strength GetStr GetStrength`.
- ExecuteClientApiCompatibility.Arg first resolves the object name, then converts the number. An unknown non-numeric string causes a conversion error, not a target. double is converted to int, Array/void is converted to 0. To select a character, use the correct serial, not such transformations.

<a name="uo-getstr-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getstr-1-read-and-display-points---direct-script"></a>
#### 1. Read and display points - direct script

**Parameters and execution flow:**

- value stores the numeric result; Convert.ToString just formats it for the magazine. There are no arguments or character actions.

```csharp
var value = UO.GetStr();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="uo-getstr-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- before and after separate 1000 ms; UO.Wait added to the example. change=after-before can be positive, zero or negative. By itself, it does not distinguish between all intermediate updates and exit from the world.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetStr();
    await Delay(1000);
    var after = UO.GetStr();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getstr-3-complete-requirement-validation-function---script-class"></a>
#### 3. Complete Requirement Validation Function - Script Class

**Parameters and execution flow:**

- minimum=80 is an example of a requirement, not a client limit. AttributeAtLeast(minimum) rejects the missing character, reads the characteristic once and returns bool: true or false if >= minimum. The logical meaning is given by the comparison, not the characteristic itself.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetStr();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-getstr-4-select-character-by-serial-and-object-name---direct-script"></a>
#### 4. Select character by serial and object name - direct script

**Parameters and execution flow:**

- id is the result of UO.Self(), not type. AddObject stores ID as statSubject without target cursor because the second argument is specified. Both calls select the same character, but the readings are not atomic.

```csharp
var id = UO.Self();
if (Truth(id != 0))
{
    UO.AddObject("statSubject", id);
    var direct = UO.GetStr(id);
    var byName = UO.GetStr("statSubject");
    UO.Print("Direct: " + Convert.ToString(direct) + "; alias: " + Convert.ToString(byName));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-getstrength"></a>
## UO.GetStrength

[Українська](UO-Topic-character-Part-2#uo-getstrength) · [Русский](RU-UO-Topic-character-Part-2#uo-getstrength) · [English](EN-UO-Topic-character-Part-2#uo-getstrength) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getstrength) · [Français](FR-UO-Topic-character-Part-2#uo-getstrength) · [Italiano](IT-UO-Topic-character-Part-2#uo-getstrength) · [Español](ES-UO-Topic-character-Part-2#uo-getstrength) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getstrength) · [日本語](JA-UO-Topic-character-Part-2#uo-getstrength) · [한국어](KO-UO-Topic-character-Part-2#uo-getstrength)

<a name="uo-getstrength-c-signatures"></a>
### C# signatures

```csharp
int UO.GetStrength();
```

Reads the current power (Strength, Convert.ToString) of the character.

<a name="uo-getstrength-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getstrength-return-value"></a>
### Return value

int — current stat points, 0..65535 in the client model; not percentage, ID, skill, lock mode or bool. 0 also means missing/deleted character or inaccessible object. Compare with the numerical requirement, not == true. This is not a stat cap or a guaranteed base value without modifiers.

<a name="uo-getstrength-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reads Player.Strength if Player exists and has not been destroyed; otherwise 0. A dead character present is not a removed object. The stat is not calculated from HP, mana, or stamina.
- GetStr/GetInt/GetDex accept ObjID. Data PlayerMobile is only available for self; for another serial - 0, even for loaded mobile. Someone else's characteristics are not substituted or guessed.
- Invoke reads on the game stream with the ability to cancel the wait by script. Does not query status, does not open target, does not send a packet, does not change the characteristic and does not add delay.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- Equivalent characteristic names with UO. and without it, not case sensitive: `Convert.ToString Strength GetStr GetStrength`.

<a name="uo-getstrength-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getstrength-1-read-and-display-points---direct-script"></a>
#### 1. Read and display points - direct script

**Parameters and execution flow:**

- value stores the numeric result; Convert.ToString just formats it for the magazine. There are no arguments or character actions.

```csharp
var value = UO.GetStrength();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="uo-getstrength-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- before and after separate 1000 ms; UO.Wait added to the example. change=after-before can be positive, zero or negative. By itself, it does not distinguish between all intermediate updates and exit from the world.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetStrength();
    await Delay(1000);
    var after = UO.GetStrength();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getstrength-3-complete-requirement-validation-function---script-class"></a>
#### 3. Complete Requirement Validation Function - Script Class

**Parameters and execution flow:**

- minimum=80 is an example of a requirement, not a client limit. AttributeAtLeast(minimum) rejects the missing character, reads the characteristic once and returns bool: true or false if >= minimum. The logical meaning is given by the comparison, not the characteristic itself.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetStrength();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gettitle"></a>
## UO.GetTitle

[Українська](UO-Topic-character-Part-2#uo-gettitle) · [Русский](RU-UO-Topic-character-Part-2#uo-gettitle) · [English](EN-UO-Topic-character-Part-2#uo-gettitle) · [Deutsch](DE-UO-Topic-character-Part-2#uo-gettitle) · [Français](FR-UO-Topic-character-Part-2#uo-gettitle) · [Italiano](IT-UO-Topic-character-Part-2#uo-gettitle) · [Español](ES-UO-Topic-character-Part-2#uo-gettitle) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-gettitle) · [日本語](JA-UO-Topic-character-Part-2#uo-gettitle) · [한국어](KO-UO-Topic-character-Part-2#uo-gettitle)

<a name="uo-gettitle-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetTitle(object? arg0);
```

Reads the character's title known to the client: for example, profession or signature after the name.

<a name="uo-gettitle-parameters"></a>
### Parameters

- `ObjID` — Required serial/ID object, not type and not cliloc. Allows int, decimal/hex string, self, backpack, lasttarget, finditem or name AddObject. 0 means no object.

<a name="uo-gettitle-return-value"></a>
### Return value

string — text of the Title field for Mobile. Empty string if title is unknown, the object is not a character, or ID is missing. It is not serial, a full name, or an array of properties. GetAltName uses the same field as GetTitle.

<a name="uo-gettitle-behavior"></a>
### Behavior

- The call itself reads local data, does not wait for the server and does not send a single click. To request a name/title, use ClickOnObject alone; the response comes asynchronously.
- An empty string is also acceptable for an existing character. The Exists check answers another question: whether the object is loaded.
- In this implementation, the alternate name is mapped to the character's Title field.

<a name="uo-gettitle-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-gettitle-1-title-of-your-character---direct-script"></a>
#### 1. Title of your character - direct script

**Parameters and execution flow:**

- ObjID=self — character of the current client.
- title contains only the title; an empty field does not mean a script error.

```csharp
var title = UO.GetTitle("self");
UO.Print(title);
```

<a name="uo-gettitle-2-check-selected-character---script-function"></a>
#### 2. Check selected character - script function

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
        var title = UO.GetTitle(id);
        if (Truth(title != ""))
        {
            UO.Print(UO.GetName(id) + " " + title);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettitle-3-prompt-for-name-before-reading---script-class"></a>
#### 3. Prompt for name before reading - script class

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
            UO.Print(UO.GetTitle(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getweight"></a>
## UO.GetWeight

[Українська](UO-Topic-character-Part-2#uo-getweight) · [Русский](RU-UO-Topic-character-Part-2#uo-getweight) · [English](EN-UO-Topic-character-Part-2#uo-getweight) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getweight) · [Français](FR-UO-Topic-character-Part-2#uo-getweight) · [Italiano](IT-UO-Topic-character-Part-2#uo-getweight) · [Español](ES-UO-Topic-character-Part-2#uo-getweight) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getweight) · [日本語](JA-UO-Topic-character-Part-2#uo-getweight) · [한국어](KO-UO-Topic-character-Part-2#uo-getweight)

<a name="uo-getweight-c-signatures"></a>
### C# signatures

```csharp
int UO.GetWeight();
```

Reads your character's status counter: current weight in stones.

<a name="uo-getweight-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getweight-return-value"></a>
### Return value

int — current weight in stones, 0..65535 in the client model. 0 can be a real value, no data, or a missing/destroyed Player. This is quantity, not bool, ID or type: 1 means one unit, not success. The command does not iterate over objects and does not return an array.

<a name="uo-getweight-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reading on the game thread takes Player.Weight if the current Player exists and has not been destroyed; otherwise 0. Equipment is not sorted, bonuses are not recalculated, status is not requested, and there is no waiting for updates. A present ghost is not equal to a destroyed Player.
- Weight reads the total weight reported by the server, in stones. What weights of the body, equipment and enclosed bags are included in the amount are determined by the rules of the shard. The team does not walk through containers, add up item weights, or update closed bags. This is not the Weight property of an individual item, nor is it the number of items.
- CharacterStatus checks the required body before updating. Weight is in its own extended status, slots are with type 3, Luck - with type 4, server slots WeightMax - with type 5. A compact/old package without an optional counter leaves its previous cache. The new Player starts from scratch; the call does not prove receipt of a fresh status.
- RegisterCharacterGetterAliases adds missing no-argument functions and inline names for the field. Existing compatibility branches read the same bridge field. The case of the name is not important; intrinsic without parentheses is read again if it is not overridden by a variable.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.

<a name="uo-getweight-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getweight-1-display-saved-counter---direct-script"></a>
#### 1. Display saved counter - direct script

**Parameters and execution flow:**

- value stores one no-argument call to its own character; Convert.ToString formats the number for the log without changing its meaning.

```csharp
var value = UO.GetWeight();
UO.Print("Weight: " + Convert.ToString(value));
```

<a name="uo-getweight-2-observe-change---script-function"></a>
#### 2. Observe Change - Script Function

**Parameters and execution flow:**

- UO.Wait(500) separates before and after by 500 milliseconds. difference can be positive, zero or negative; Interim updates and character changes may be skipped. Pause is an example.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetWeight();
    await Delay(500);
    var after = UO.GetWeight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getweight-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- CanCarry(extra) gets extra weight in stones; 10 is an example, not the number of stacks. Rejects negative extra, no Player, or maximum <= 0, reads the current weight and limit, then returns bool: true or false by extra <= maximum - current. Subtraction avoids current + extra overflow. When overloaded, the result is false even for extra=0. This is a local assessment, not a server resolution; reads are not atomic, and the zero weight may be unknown.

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
        if (Truth(Truth(CanCarry(10)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic CanCarry(dynamic extra)
    {
        if (Truth(extra < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.GetWeight();
        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extra <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getyellowbar"></a>
## UO.GetYellowBar

[Українська](UO-Topic-character-Part-2#uo-getyellowbar) · [Русский](RU-UO-Topic-character-Part-2#uo-getyellowbar) · [English](EN-UO-Topic-character-Part-2#uo-getyellowbar) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getyellowbar) · [Français](FR-UO-Topic-character-Part-2#uo-getyellowbar) · [Italiano](IT-UO-Topic-character-Part-2#uo-getyellowbar) · [Español](ES-UO-Topic-character-Part-2#uo-getyellowbar) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getyellowbar) · [日本語](JA-UO-Topic-character-Part-2#uo-getyellowbar) · [한국어](KO-UO-Topic-character-Part-2#uo-getyellowbar)

<a name="uo-getyellowbar-c-signatures"></a>
### C# signatures

```csharp
int UO.GetYellowBar(object? arg0);
```

Checks the yellow health bar flag mobile.

<a name="uo-getyellowbar-parameters"></a>
### Parameters

- `id` — Mandatory serial/ID of a specific object: int, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not a graphic/type. Unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass self.
- `ObjID` — Mandatory serial/ID of a specific object: int, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not a graphic/type. Unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass self.
- `MobID` — Mandatory serial/ID of a specific object: int, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not a graphic/type. Unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass self.

<a name="uo-getyellowbar-return-value"></a>
### Return value

int 1 — the loaded mobile has the attribute IsYellowHits. int 0 - the attribute is missing, the object is not mobile, unknown or deleted. This is a server/compatible flag, not a theme color IDE or a quantity HP. The absence of a flag does not prove vulnerability: the server may indicate protection differently.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-getyellowbar-behavior"></a>
### Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After UO.Wait or other action, the object and its flags may change.
- This is a server/compatible flag, not the theme color IDE or the quantity HP. The absence of a flag does not prove vulnerability: the server may indicate protection differently.

<a name="uo-getyellowbar-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getyellowbar-1-check-your-own-state---direct-script"></a>
#### 1. Check your own state - direct script

**Parameters and execution flow:**

- The self argument explicitly selects its character. state - 1/0 only.
- This is a server/compatible flag, not the theme color IDE or the quantity HP. The absence of a flag does not prove vulnerability: the server may indicate protection differently.

```csharp
var state = UO.GetYellowBar("self");
var hp = UO.GetHP("self");
UO.Print("Yellow flag: " + Convert.ToString(state));
UO.Print("Known HP: " + Convert.ToString(hp));
```

<a name="uo-getyellowbar-2-check-selected-mobile---script-function"></a>
#### 2. Check selected mobile - script function

**Parameters and execution flow:**

- IsNpc excludes subject and unknown object. target stores one serial, not a live link to a changing lasttarget.
- The result refers to the field IsYellowHits. The data is updated only after the client receives the appropriate state.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetYellowBar(target);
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

<a name="uo-getyellowbar-3-compare-state-before-and-after-pause---script-class"></a>
#### 3. Compare state before and after pause - script class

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
            var before = UO.GetYellowBar(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.GetYellowBar(target);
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

---

<a name="uo-gold"></a>
## UO.Gold

[Українська](UO-Topic-character-Part-2#uo-gold) · [Русский](RU-UO-Topic-character-Part-2#uo-gold) · [English](EN-UO-Topic-character-Part-2#uo-gold) · [Deutsch](DE-UO-Topic-character-Part-2#uo-gold) · [Français](FR-UO-Topic-character-Part-2#uo-gold) · [Italiano](IT-UO-Topic-character-Part-2#uo-gold) · [Español](ES-UO-Topic-character-Part-2#uo-gold) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-gold) · [日本語](JA-UO-Topic-character-Part-2#uo-gold) · [한국어](KO-UO-Topic-character-Part-2#uo-gold)

<a name="uo-gold-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.Gold();
```

Reads the amount of gold from the current character's status.

<a name="uo-gold-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-gold-return-value"></a>
### Return value

int/double — non-negative sum 0..4294967295. Up to 2147483647 inclusive, an int is returned, above - a double (Double), exactly representing any 32-bit unsigned integer. 0 also means no current undeleted Player or amount received. It's not bool, ID, number of stacks, or knapsack/bank traversal.

<a name="uo-gold-behavior"></a>
### Behavior

- There are no parameters. Reads the Player.Gold cache from CharacterStatus (0x11). The server determines what gold is included in its counter; the team does not go through the bags or ask for bank balances. No/destroyed Player - 0; a ghost present can maintain a status amount.
- ReadGoldValue reads bridge.Gold once. The old C# bridge retains the Int32 signature and transmits UInt32 bits. unchecked conversion restores the unsigned sum; a small amount turns into int, a large amount into double. The most significant bit no longer turns the balance negative. The conversion is local, there are no packages.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.

<a name="uo-gold-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-gold-1-withdraw-the-received-amount---direct-script"></a>
#### 1. Withdraw the received amount - direct script

**Parameters and execution flow:**

- amount stores one result; Convert.ToString formats it for magazine. Gold is not sought, carried, or spent.

```csharp
var amount = UO.Gold();
UO.Print("Status gold: " + Convert.ToString(amount));
```

<a name="uo-gold-2-full-function-canafford-with-big-price---script-function"></a>
#### 2. Full function CanAfford with big price - script function

**Parameters and execution flow:**

- price=3000000000.0 is an example of price, not the limit. CanAfford(price) rejects a negative price or no Player, reads the amount once and returns bool: true or false if amount >= price. The amount itself is not bool. The function is fully defined below.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var price = 3000000000.0;
    if (Truth(Truth(CanAfford(price)) == true))
    {
        UO.Print("Local balance is sufficient");
    }
    else
    {
        UO.Print("Local check failed");
    }

    return null;
}

dynamic CanAfford(dynamic price)
{
    if (Truth(price < 0) || Truth(UO.Self() == 0))
    {
        return false;
    }

    var amount = UO.Gold();
    return amount >= price;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gold-3-observe-balance-change---script-class"></a>
#### 3. Observe Balance Change - Script Class

**Parameters and execution flow:**

- before/after separates UO.Wait(500) milliseconds. difference=after-before can be negative when the balance decreases; This is not a fixed unsigned counter overflow. Interim updates and character changes may be missed.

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
        var before = UO.Gold();
        await Delay(500);
        var after = UO.Gold();
        var difference = after - before;
        UO.Print("Balance change: " + Convert.ToString(difference));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-hp"></a>
## UO.HP

[Українська](UO-Topic-character-Part-2#uo-hp) · [Русский](RU-UO-Topic-character-Part-2#uo-hp) · [English](EN-UO-Topic-character-Part-2#uo-hp) · [Deutsch](DE-UO-Topic-character-Part-2#uo-hp) · [Français](FR-UO-Topic-character-Part-2#uo-hp) · [Italiano](IT-UO-Topic-character-Part-2#uo-hp) · [Español](ES-UO-Topic-character-Part-2#uo-hp) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-hp) · [日本語](JA-UO-Topic-character-Part-2#uo-hp) · [한국어](KO-UO-Topic-character-Part-2#uo-hp)

<a name="uo-hp-c-signatures"></a>
### C# signatures

```csharp
int UO.HP();
```

Reads the current health from the local model.

<a name="uo-hp-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-hp-return-value"></a>
### Return value

int is the value of the Hits field, not a percentage or a bool. 0 can be a real value or an indication of missing data. Zero maximum cannot be used as a divisor. Someone else's mobile may have unknown meanings. HP/HitsMax may contain relative server scale instead of exact points. HP=0 does not prove death; That's what Dead/IsDead is for.

<a name="uo-hp-behavior"></a>
### Behavior

- The command does not open status and does not request a server update. The client only reads the already loaded data. Does not change characteristics and does not send packets.
- The result is a separate reading. The world can change between Exists and the next challenge; multiple queries do not form an atomic snapshot.
- When reading an object, World.Get rejects the missing or IsDestroyed and produces 0. HP/HitsMax are read from the Entity, including items with these fields; Mana/Stamina - only for Mobile. Without an argument, self is read. The variant of the same name without parameters does not necessarily have a variant with ID: see signatures.
- Reading without arguments also returns 0 for a missing or destroyed Player. This also applies to direct Mana/Stamina and their maximums, not just World.Get forms. A dead character present can retain values.

<a name="uo-hp-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-hp-1-print-your-characters-value---direct-script"></a>
#### 1. Print your character's value - direct script

**Parameters and execution flow:**

- The call without arguments reads self. value stores one number, Convert.ToString converts it for message only.

```csharp
var value = UO.HP();
UO.Print("HP: " + Convert.ToString(value));
```

<a name="uo-hp-2-apply-value-in-check-or-calculation---script-function"></a>
#### 2. Apply value in check or calculation - script function

**Parameters and execution flow:**

- The applied threshold or calculation for this field is shown. The numbers in the condition are example settings, not server limits. Before dividing by the maximum, its positivity is checked.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.HP();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-hp-3-full-helper-function-readvalue---script-class"></a>
#### 3. Full Helper Function ReadValue - Script Class

**Parameters and execution flow:**

- This name does not have a form with ID. ReadValue without parameters reads self; the two calls are separated by UO.Wait(1000). Comparing two snapshots may miss intermediate changes.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.HP();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-hidden"></a>
## UO.Hidden

[Українська](UO-Topic-character-Part-2#uo-hidden) · [Русский](RU-UO-Topic-character-Part-2#uo-hidden) · [English](EN-UO-Topic-character-Part-2#uo-hidden) · [Deutsch](DE-UO-Topic-character-Part-2#uo-hidden) · [Français](FR-UO-Topic-character-Part-2#uo-hidden) · [Italiano](IT-UO-Topic-character-Part-2#uo-hidden) · [Español](ES-UO-Topic-character-Part-2#uo-hidden) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-hidden) · [日本語](JA-UO-Topic-character-Part-2#uo-hidden) · [한국어](KO-UO-Topic-character-Part-2#uo-hidden)

<a name="uo-hidden-c-signatures"></a>
### C# signatures

```csharp
int UO.Hidden();
int UO.Hidden(object? arg0);
```

Tests the character's stealth.

<a name="uo-hidden-parameters"></a>
### Parameters

- `idText` — Optional object in the forms shown: serial number/hex string, self, lasttarget, or registered name AddObject. This is not type. Without an argument, self is read. Unknown text in some forms causes a conversion error; check the name before calling.
- `id` — Optional object in the forms shown: serial number/hex string, self, lasttarget, or registered name AddObject. This is not type. Without an argument, self is read. Unknown text in some forms causes a conversion error; check the name before calling.

<a name="uo-hidden-return-value"></a>
### Return value

Numeric flag int: 1 (condition met), 0 (condition not met). This is a numeric flag: in C# check result != 0 or result == 0. Direct comparison of int with true/false and if (result) is not allowed. 1 - mobile has IsHidden, 0 has no flag or mobile is missing. This is a server flag, not visibility behind a wall.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-hidden-behavior"></a>
### Behavior

- Reads the local model: does not open target, does not request status, does not change the flag, and does not send the packet. A destroyed object is considered missing even before the entry is deleted from the dictionary.
- The result is a separate reading. The world can change between Exists and the next challenge; multiple queries do not form an atomic snapshot.

<a name="uo-hidden-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-hidden-1-check-your-own-state---direct-script"></a>
#### 1. Check your own state - direct script

**Parameters and execution flow:**

- Empty parentheses read self. active saves the result once; true and false define two branches. Print only displays an example message.

```csharp
var active = UO.Hidden();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-hidden-2-selected-object-and-full-function-readstate---script-function"></a>
#### 2. Selected object and full function ReadState - script function

**Parameters and execution flow:**

- lasttarget - previously selected object. Exists checks for its presence. obj is the only parameter ReadState; the function returns the result of the command without modification. Its definition is included in the copied code.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.Hidden(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-hidden-3-notice-a-change-in-half-a-second---script-class"></a>
#### 3. Notice a change in half a second - script class

**Parameters and execution flow:**

- Two calls without arguments read self, UO.Wait(500) sets 500 milliseconds. Two images are compared; intermediate transitions may be skipped. There is no endless waiting.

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
        var before = UO.Hidden();
        await Delay(500);
        var after = UO.Hidden();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-int"></a>
## UO.Int

[Українська](UO-Topic-character-Part-2#uo-int) · [Русский](RU-UO-Topic-character-Part-2#uo-int) · [English](EN-UO-Topic-character-Part-2#uo-int) · [Deutsch](DE-UO-Topic-character-Part-2#uo-int) · [Français](FR-UO-Topic-character-Part-2#uo-int) · [Italiano](IT-UO-Topic-character-Part-2#uo-int) · [Español](ES-UO-Topic-character-Part-2#uo-int) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-int) · [日本語](JA-UO-Topic-character-Part-2#uo-int) · [한국어](KO-UO-Topic-character-Part-2#uo-int)

<a name="uo-int-c-signatures"></a>
### C# signatures

```csharp
int UO.Int();
```

Reads the character's current Intelligence (INT).

<a name="uo-int-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-int-return-value"></a>
### Return value

int — current stat points, 0..65535 in the client model; not percentage, ID, skill, lock mode or bool. 0 also means missing/deleted character or inaccessible object. Compare with the numerical requirement, not == true. This is not a stat cap or a guaranteed base value without modifiers.

<a name="uo-int-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reads Player.Intelligence if Player exists and has not been destroyed; otherwise 0. A dead character present is not a removed object. The stat is not calculated from HP, mana, or stamina.
- GetStr/GetInt/GetDex accept ObjID. Data PlayerMobile is only available for self; for another serial - 0, even for loaded mobile. Someone else's characteristics are not substituted or guessed.
- Invoke reads on the game stream with the ability to cancel the wait by script. Does not query status, does not open target, does not send a packet, does not change the characteristic and does not add delay.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- Equivalent characteristic names with UO. and without it, not case sensitive: `Int Intelligence GetInt GetIntelligence`.

<a name="uo-int-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-int-1-read-and-display-points---direct-script"></a>
#### 1. Read and display points - direct script

**Parameters and execution flow:**

- value stores the numeric result; Convert.ToString just formats it for the magazine. There are no arguments or character actions.

```csharp
var value = UO.Int();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="uo-int-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- before and after separate 1000 ms; UO.Wait added to the example. change=after-before can be positive, zero or negative. By itself, it does not distinguish between all intermediate updates and exit from the world.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Int();
    await Delay(1000);
    var after = UO.Int();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-int-3-complete-requirement-validation-function---script-class"></a>
#### 3. Complete Requirement Validation Function - Script Class

**Parameters and execution flow:**

- minimum=80 is an example of a requirement, not a client limit. AttributeAtLeast(minimum) rejects the missing character, reads the characteristic once and returns bool: true or false if >= minimum. The logical meaning is given by the comparison, not the characteristic itself.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Int();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-intelligence"></a>
## UO.Intelligence

[Українська](UO-Topic-character-Part-2#uo-intelligence) · [Русский](RU-UO-Topic-character-Part-2#uo-intelligence) · [English](EN-UO-Topic-character-Part-2#uo-intelligence) · [Deutsch](DE-UO-Topic-character-Part-2#uo-intelligence) · [Français](FR-UO-Topic-character-Part-2#uo-intelligence) · [Italiano](IT-UO-Topic-character-Part-2#uo-intelligence) · [Español](ES-UO-Topic-character-Part-2#uo-intelligence) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-intelligence) · [日本語](JA-UO-Topic-character-Part-2#uo-intelligence) · [한국어](KO-UO-Topic-character-Part-2#uo-intelligence)

<a name="uo-intelligence-c-signatures"></a>
### C# signatures

```csharp
int UO.Intelligence();
```

Reads the character's current Intelligence (INT).

<a name="uo-intelligence-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-intelligence-return-value"></a>
### Return value

int — current stat points, 0..65535 in the client model; not percentage, ID, skill, lock mode or bool. 0 also means missing/deleted character or inaccessible object. Compare with the numerical requirement, not == true. This is not a stat cap or a guaranteed base value without modifiers.

<a name="uo-intelligence-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reads Player.Intelligence if Player exists and has not been destroyed; otherwise 0. A dead character present is not a removed object. The stat is not calculated from HP, mana, or stamina.
- GetStr/GetInt/GetDex accept ObjID. Data PlayerMobile is only available for self; for another serial - 0, even for loaded mobile. Someone else's characteristics are not substituted or guessed.
- Invoke reads on the game stream with the ability to cancel the wait by script. Does not query status, does not open target, does not send a packet, does not change the characteristic and does not add delay.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- Equivalent characteristic names with UO. and without it, not case sensitive: `Int Intelligence GetInt GetIntelligence`.

<a name="uo-intelligence-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-intelligence-1-read-and-display-points---direct-script"></a>
#### 1. Read and display points - direct script

**Parameters and execution flow:**

- value stores the numeric result; Convert.ToString just formats it for the magazine. There are no arguments or character actions.

```csharp
var value = UO.Intelligence();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="uo-intelligence-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- before and after separate 1000 ms; UO.Wait added to the example. change=after-before can be positive, zero or negative. By itself, it does not distinguish between all intermediate updates and exit from the world.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Intelligence();
    await Delay(1000);
    var after = UO.Intelligence();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-intelligence-3-complete-requirement-validation-function---script-class"></a>
#### 3. Complete Requirement Validation Function - Script Class

**Parameters and execution flow:**

- minimum=80 is an example of a requirement, not a client limit. AttributeAtLeast(minimum) rejects the missing character, reads the characteristic once and returns bool: true or false if >= minimum. The logical meaning is given by the comparison, not the characteristic itself.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Intelligence();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isalive"></a>
## UO.IsAlive

[Українська](UO-Topic-character-Part-2#uo-isalive) · [Русский](RU-UO-Topic-character-Part-2#uo-isalive) · [English](EN-UO-Topic-character-Part-2#uo-isalive) · [Deutsch](DE-UO-Topic-character-Part-2#uo-isalive) · [Français](FR-UO-Topic-character-Part-2#uo-isalive) · [Italiano](IT-UO-Topic-character-Part-2#uo-isalive) · [Español](ES-UO-Topic-character-Part-2#uo-isalive) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-isalive) · [日本語](JA-UO-Topic-character-Part-2#uo-isalive) · [한국어](KO-UO-Topic-character-Part-2#uo-isalive)

<a name="uo-isalive-c-signatures"></a>
### C# signatures

```csharp
int UO.IsAlive();
int UO.IsAlive(object? arg0);
```

Checks for the presence of an object without a sign of death.

<a name="uo-isalive-parameters"></a>
### Parameters

- `value` — Optional object in the forms shown: serial number/hex string, self, lasttarget, or registered name AddObject. This is not type. Without an argument, self is read. Unknown text in some forms causes a conversion error; check the name before calling.

<a name="uo-isalive-return-value"></a>
### Return value

Numeric flag int: 1 (condition met), 0 (condition not met). This is a numeric flag: in C# check result != 0 or result == 0. Direct comparison of int with true/false and if (result) is not allowed. 1 - positive serial exists and is not marked dead. The famous item also gives 1: this is not the mobile filter. A dead/missing object gives 0.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-isalive-behavior"></a>
### Behavior

- Reads the local model: does not open target, does not request status, does not change the flag, and does not send the packet. A destroyed object is considered missing even before the entry is deleted from the dictionary.
- The result is a separate reading. The world can change between Exists and the next challenge; multiple queries do not form an atomic snapshot.

<a name="uo-isalive-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-isalive-1-check-your-own-state---direct-script"></a>
#### 1. Check your own state - direct script

**Parameters and execution flow:**

- Empty parentheses read self. active saves the result once; true and false define two branches. Print only displays an example message.

```csharp
var active = UO.IsAlive();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isalive-2-selected-object-and-full-function-readstate---script-function"></a>
#### 2. Selected object and full function ReadState - script function

**Parameters and execution flow:**

- lasttarget - previously selected object. Exists checks for its presence. obj is the only parameter ReadState; the function returns the result of the command without modification. Its definition is included in the copied code.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.IsAlive(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isalive-3-notice-a-change-in-half-a-second---script-class"></a>
#### 3. Notice a change in half a second - script class

**Parameters and execution flow:**

- Two calls without arguments read self, UO.Wait(500) sets 500 milliseconds. Two images are compared; intermediate transitions may be skipped. There is no endless waiting.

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
        var before = UO.IsAlive();
        await Delay(500);
        var after = UO.IsAlive();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isdead"></a>
## UO.IsDead

[Українська](UO-Topic-character-Part-2#uo-isdead) · [Русский](RU-UO-Topic-character-Part-2#uo-isdead) · [English](EN-UO-Topic-character-Part-2#uo-isdead) · [Deutsch](DE-UO-Topic-character-Part-2#uo-isdead) · [Français](FR-UO-Topic-character-Part-2#uo-isdead) · [Italiano](IT-UO-Topic-character-Part-2#uo-isdead) · [Español](ES-UO-Topic-character-Part-2#uo-isdead) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-isdead) · [日本語](JA-UO-Topic-character-Part-2#uo-isdead) · [한국어](KO-UO-Topic-character-Part-2#uo-isdead)

<a name="uo-isdead-c-signatures"></a>
### C# signatures

```csharp
int UO.IsDead();
dynamic UO.IsDead(object? arg0);
```

Checks character death.

<a name="uo-isdead-parameters"></a>
### Parameters

- `ObjID` — Optional object in the forms shown: serial number/hex string, self, lasttarget, or registered name AddObject. This is not type. Without an argument, self is read. Unknown text in some forms causes a conversion error; check the name before calling.

<a name="uo-isdead-return-value"></a>
### Return value

Numeric flag int: 1 (condition met), 0 (condition not met). This is a numeric flag: in C# check result != 0 or result == 0. Direct comparison of int with true/false and if (result) is not allowed. 1 - mobile has IsDead, 0 has no sign or mobile is absent. HP=0 by itself does not mean death.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-isdead-behavior"></a>
### Behavior

- Reads the local model: does not open target, does not request status, does not change the flag, and does not send the packet. A destroyed object is considered missing even before the entry is deleted from the dictionary.
- The result is a separate reading. The world can change between Exists and the next challenge; multiple queries do not form an atomic snapshot.

<a name="uo-isdead-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-isdead-1-check-your-own-state---direct-script"></a>
#### 1. Check your own state - direct script

**Parameters and execution flow:**

- Empty parentheses read self. active saves the result once; true and false define two branches. Print only displays an example message.

```csharp
var active = UO.IsDead();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isdead-2-selected-object-and-full-function-readstate---script-function"></a>
#### 2. Selected object and full function ReadState - script function

**Parameters and execution flow:**

- lasttarget - previously selected object. Exists checks for its presence. obj is the only parameter ReadState; the function returns the result of the command without modification. Its definition is included in the copied code.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.IsDead(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isdead-3-notice-a-change-in-half-a-second---script-class"></a>
#### 3. Notice a change in half a second - script class

**Parameters and execution flow:**

- Two calls without arguments read self, UO.Wait(500) sets 500 milliseconds. Two images are compared; intermediate transitions may be skipped. There is no endless waiting.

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
        var before = UO.IsDead();
        await Delay(500);
        var after = UO.IsDead();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isfemale"></a>
## UO.IsFemale

[Українська](UO-Topic-character-Part-2#uo-isfemale) · [Русский](RU-UO-Topic-character-Part-2#uo-isfemale) · [English](EN-UO-Topic-character-Part-2#uo-isfemale) · [Deutsch](DE-UO-Topic-character-Part-2#uo-isfemale) · [Français](FR-UO-Topic-character-Part-2#uo-isfemale) · [Italiano](IT-UO-Topic-character-Part-2#uo-isfemale) · [Español](ES-UO-Topic-character-Part-2#uo-isfemale) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-isfemale) · [日本語](JA-UO-Topic-character-Part-2#uo-isfemale) · [한국어](KO-UO-Topic-character-Part-2#uo-isfemale)

<a name="uo-isfemale-c-signatures"></a>
### C# signatures

```csharp
int UO.IsFemale(object? arg0);
```

Checks the sign of female gender mobile.

<a name="uo-isfemale-parameters"></a>
### Parameters

- `id` — Mandatory serial/ID of a specific object: int, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not a graphic/type. Unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass self.
- `ObjID` — Mandatory serial/ID of a specific object: int, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not a graphic/type. Unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass self.
- `MobID` — Mandatory serial/ID of a specific object: int, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not a graphic/type. Unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass self.

<a name="uo-isfemale-return-value"></a>
### Return value

int 1 — the loaded mobile has the attribute IsFemale. int 0 - the attribute is missing, the object is not mobile, unknown or deleted. Does not determine the race, name, age, or type of the object's owner.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-isfemale-behavior"></a>
### Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After UO.Wait or other action, the object and its flags may change.
- Does not determine the race, name, age, or type of the object's owner.

<a name="uo-isfemale-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-isfemale-1-check-your-own-state---direct-script"></a>
#### 1. Check your own state - direct script

**Parameters and execution flow:**

- The self argument explicitly selects its character. state - 1/0 only.
- Does not determine the race, name, age, or type of the object's owner.

```csharp
var state = UO.IsFemale("self");
if (Truth(state))
{
    UO.Print("Female flag is set");
}
else
{
    UO.Print("Female flag is not set");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isfemale-2-check-selected-mobile---script-function"></a>
#### 2. Check selected mobile - script function

**Parameters and execution flow:**

- IsNpc excludes subject and unknown object. target stores one serial, not a live link to a changing lasttarget.
- The result refers to the field IsFemale. The data is updated only after the client receives the appropriate state.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsFemale(target);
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

<a name="uo-isfemale-3-compare-state-before-and-after-pause---script-class"></a>
#### 3. Compare state before and after pause - script class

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
            var before = UO.IsFemale(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsFemale(target);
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

---

<a name="uo-isflying"></a>
## UO.IsFlying

[Українська](UO-Topic-character-Part-2#uo-isflying) · [Русский](RU-UO-Topic-character-Part-2#uo-isflying) · [English](EN-UO-Topic-character-Part-2#uo-isflying) · [Deutsch](DE-UO-Topic-character-Part-2#uo-isflying) · [Français](FR-UO-Topic-character-Part-2#uo-isflying) · [Italiano](IT-UO-Topic-character-Part-2#uo-isflying) · [Español](ES-UO-Topic-character-Part-2#uo-isflying) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-isflying) · [日本語](JA-UO-Topic-character-Part-2#uo-isflying) · [한국어](KO-UO-Topic-character-Part-2#uo-isflying)

<a name="uo-isflying-c-signatures"></a>
### C# signatures

```csharp
int UO.IsFlying();
int UO.IsFlying(object? arg0);
```

Checks if the character is currently flying. This is usually needed for Gargoyle: for example, before starting a route or before requesting to enable a flight. Answers the question “is my character flying now?” without argument. The command only reads the state: it does not enable flight, land or move the character.

<a name="uo-isflying-parameters"></a>
### Parameters

- `value` - Optional character serial: number, hex string, self, lasttarget or name saved via UO.AddObject. Without argument, your character is used. This is the ID of a specific mobile, not the graphic/type and not the Z coordinate. An unknown name, missing/deleted mobile or item gives 0.

<a name="uo-isflying-return-value"></a>
### Return value

Numeric flag int: 1 (condition met), 0 (condition not met). This is a numeric flag: in C# check result != 0 or result == 0. Direct comparison of int with true/false and if (result) is not allowed. 1 - mobile has IsFlying, 0 has no flag or mobile is missing. Altitude Z by itself does not mean flight.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-isflying-behavior"></a>
### Behavior

- The main gaming application is the flight of Gargoyle. However, the getter does not check the race: in this client it reads the 0x04 bit of mobile with protocol version 7.0.0.0 and newer. On the old protocol it returns 0. Standing on a roof, high Z, wing animations, or the Gargoyle race itself are not proof of flight enabled.
- There is a separate UO.ToggleFly() for changing state: it sends a switch request rather than a "turn on" command. If you are already flying, a repeat call requests landing. The server may fail; after prompting, read Flying again with limited waiting. false is also possible without character/data available, so check Connected before playing the action.
- Reads the local model: does not open target, does not request status, does not change the flag, and does not send the packet. A destroyed object is considered missing even before the entry is deleted from the dictionary.
- The result is a separate reading. The world can change between Exists and the next challenge; multiple queries do not form an atomic snapshot.

<a name="uo-isflying-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-isflying-1-check-mode-before-next-script-step---direct-script"></a>
#### 1. Check mode before next script step - direct script

**Parameters and execution flow:**

- Empty parentheses indicate self. true is equal to 1, false is equal to 0; if UO.Flying() { ... } is acceptable. This example doesn't switch anything.

```csharp
var active = UO.IsFlying();
if (Truth(Truth(active) == true))
{
    UO.Print("Flying mode active");
}
else
{
    UO.Print("Ground mode or character data unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isflying-2-check-previously-selected-character---script-function"></a>
#### 2. Check previously selected character - script function

**Parameters and execution flow:**

- ReadState(obj) accepts serial/alias and returns state. The full definition is below; the absence of an object is handled before reading. Someone else's character is also checked against the data already received by the client.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(target != 0) && Truth(UO.Exists(target)))
    {
        if (Truth(ReadState(target)))
        {
            UO.AddObject("flying_mobile", target);
        }
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    if (!(Truth(UO.Exists(obj))))
    {
        return false;
    }

    return UO.IsFlying(obj);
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

<a name="uo-isflying-3-request-a-flight-once-and-wait-for-the-result---scenario-class"></a>
#### 3. Request a flight once and wait for the result - scenario class

**Parameters and execution flow:**

- The example is for your Gargoyle on a flight-supporting server. EnsureFlight(timeoutMs) returns 1/true if flight is observed, otherwise 0/false. 2000 — waiting limit in milliseconds; checks every 50 ms. If you are already flying, ToggleFly is not called. At most one request is sent, then the response status is checked. Script pause/scheduler delay can increase real time.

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
        if (Truth(await EnsureFlight(2000)))
        {
            UO.Print("Flight confirmed; ready for the next stage");
        }
        else
        {
            UO.Print("Flight not confirmed; route was not started");
        }

        return null;
    }

    async Task<dynamic> EnsureFlight(dynamic timeoutMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        if (Truth(UO.IsFlying()))
        {
            return true;
        }

        UO.ToggleFly();
        var waited = 0;
        while (Truth(waited < timeoutMs))
        {
            if (!(Truth(UO.Connected())))
            {
                return false;
            }

            if (Truth(UO.IsFlying()))
            {
                return true;
            }

            await Delay(50);
            waited += 50;
        }

        return UO.IsFlying();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
