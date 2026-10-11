[Українська](API-UO-SetEvent) · [Русский](RU-API-UO-SetEvent) · [English](EN-API-UO-SetEvent) · [Deutsch](DE-API-UO-SetEvent) · [Français](FR-API-UO-SetEvent) · [Italiano](IT-API-UO-SetEvent) · [Español](ES-API-UO-SetEvent) · [繁體中文](ZH-TW-API-UO-SetEvent) · [日本語](JA-API-UO-SetEvent) · [한국어](KO-API-UO-SetEvent)

# UO.SetEvent

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.SetEvent(object? arg0, object? arg1);
void UO.SetEvent(object? arg0, object? arg1, object? arg2);
void UO.SetEvent(object? arg0, object? arg1, object? arg2, object? arg3);
```

Enables or disables monitoring of changes in the character's state and allows you to select a one-time or repeating reaction. For example, you can cancel the remaining target once after death or receive warnings about low stamina. The handler is specified separately from the condition; the main script should continue to execute UO.Wait.

## Parameters

- `name` — A string with one of five names: ChangeHitPoints, ChangeMana, ChangeStamina, Death, SeeNewPlayer. Case is not important; the prefix ev is acceptable, for example evChangeMana. Whitespace around the edges is removed. There is no numeric catalog of events; an arbitrary name does not create a new event.
- `nameValue` — Same event name as name; this is the name of the first parameter in a four-argument form, not an optional value.
- `stateValue` - true/1 turns on surveillance, false/0 unsubscribes. Pass boolean values ​​without quotes. In a numeric conversion, any non-zero integer includes an observation. Disabling does not wait or stop an already running handler.
- `repeatOrHandler` — The third argument has two purposes. A non-numeric non-empty string, such as "OnManaChanged", specifies an auto-repeat handler. Number/bool sets repeat only: false/0 — one operation, true/1 — repeat; no handler is assigned in this form. The string "1" is also numeric and is not a procedure name. For a one-time handler, use four arguments.
- `repeatValue` - In the form with four arguments: false/0 - delete the subscription after the first detected transition, true/1 - leave it for the next changes. A one-time subscription is also canceled when the handler is not found or the manager rejects its launch; Do not confuse the detection of an event with the successful completion of a procedure.

## Return value

void - no value. Call on a separate line, without var result = and without comparison with true/1. Completing registration does not confirm that the handler was found, started, or that the server took an action. If the procedure name is not found on the event, the call does not occur.

## Behavior

- Two arguments: false disables the event; true involves repeated observation without a handler. Any procedure with a matching name is not automatically substituted. This form does not return a finding and does not replace the HP/Mana/Dead test.
- The four arguments explicitly specify the event name, enable, repeat, and handler. Both boolean parameters are written without quotes. false/0 = one-shot: the subscription is unsubscribed after the first transition detected, not after the end of the handler.
- Re-registration of one event replaces its previous settings and remembers the current state as a new reference point. Subscriptions SetEvent and SetEventProc to one normalized name within one script use one record and do not accumulate.
- ChangeHitPoints compares the current HP self with the previous snapshot; triggers both when losing and restoring health. ChangeMana and ChangeStamina react similarly in both directions. It's not just damage, mana consumption or fatigue.
- Death is triggered when transitioning alive → dead. Registering an already dead character does not immediately call the handler; dying again after resurrection can trigger it again.
- SeeNewPlayer compares the set of downloaded mobiles excluding 0 and self. The name does not mean testing the actual player: this includes NPC and creatures. One or more new serial per check causes one startup attempt. The return of the departed mobile from the loaded set can also be considered a new appearance. ID is not passed to the handler - the necessary objects must be found separately.
- UO.Wait and WaitAsync divide the wait into intervals up to 25 ms and check for events after each; UO.Wait(0) also performs the check. This is polling the available state rather than intercepting every network packet: fast changes and returns between checks may be missed. There is no constant monitoring in a computation cycle without UO.Wait or after the main script has completed.
- The handler name is pre-associated with the C#-delegate via RegisterRoutine. Callback is executed asynchronously in this session; one task does not superimpose on itself. After the end of the main script, her further actions are prohibited.
- A subscription refers to an instance of a running script. Remove it in Main, which created it: the command of the same name inside a separately launched handler will change its own subscriptions. Unregistering does not stop an already running handler. Use try/`finally` for normal exit or handleable error; force stop also stops further polling of this script.
- An unknown non-empty event name is rejected with a system message when registering. An empty name does nothing. The presence of a handler is checked only when triggered; It is better to detect an error in its name in advance through SubExists and checking the script in IDE.

In C# the handler must be explicitly registered: RegisterRoutine("Handler", Handler). Changes to HP, mana and stamina come through the native event queue; Death and SeeNewPlayer are checked against snapshots of the local world. Direct subscriptions with arguments are available via SubscribeEvent("UO.JournalEntry", handler) and similar native names. All subscriptions are released when this execution is completed or canceled.

## Uploaded C#-files

In addition to local delegates, the current manager supports explicitly loaded C#-entries with a key like Child.csx::Main. SubExists and FunRunning accept such a key; CallSub runs the file without Args, and Exec("exec Child.csx::Main 'north gate' 42") passes Args. The key with spaces is enclosed in quotes inside Exec. A unique short name is acceptable, an ambiguous name does not pick a random file. Local registration takes precedence. A file launch gets its own context and lifetime in the current world/manager; local delegates belong to the execution that registered them.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Cancel an incomplete target once after death - direct script

**Parameters and execution flow:**

- The observation lasts eight seconds. Death of an already dead character does not call the handler immediately. The second death event after resurrection is no longer processed in this example.
- The handler checks the target's active cursor at execution time and only then calls CancelTarget. A prepared queue without an active cursor is not canceled in this example. The script does not resurrect the character, stop all scripts, and does not end Main. Don't run the example if you want to keep the target active.

```csharp
var registrationOnFirstDeath = RegisterRoutine("OnFirstDeath", OnFirstDeath);
UO.SetEvent("Death", true, false, "OnFirstDeath");
try
{
    UO.Wait(8000);
}
finally
{
    UO.SetEvent("Death", false);
}

void OnFirstDeath()
{
    if (Truth(UO.Targeting()))
    {
        UO.CancelTarget();
        UO.Print("Death detected: active targeting cancelled");
    }
    else
    {
        UO.Print("Death detected: no active target");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Repeated Stamina Warning: Short Form - Script Function

**Parameters and execution flow:**

- 24 × 250 ms – six seconds. 10 is our threshold in the handler, not the additional argument SetEvent. The increase in endurance is also caused by the handler, but with a value from 10 the message is not displayed.
- true, "OnFatigue" is different from true, true: the latter option specifies repetition without procedure. The script does not increase endurance or change server speed.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationOnFatigue = RegisterRoutine("OnFatigue", OnFatigue);
    UO.SetEvent("evChangeStamina", true, "OnFatigue");
    try
    {
        for (int tick = (int)(1); tick <= 24; tick += (int)(1))
        {
            UO.Wait(250);
        }
    }
    finally
    {
        UO.SetEvent("ChangeStamina", false);
    }

    return null;
}

void OnFatigue()
{
    var staminaNow = UO.Stamina();
    if (Truth(staminaNow < 10))
    {
        UO.Print("Stamina is " + Convert.ToString(staminaNow) + ": consider resting");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Toggle mana handler without accumulating subscriptions - script class

**Parameters and execution flow:**

- For the first two seconds, each detected change triggers OnManaLog. For the next three seconds, OnLowMana is used. Registering a second handler does not itself trigger it.
- The replacement does not interrupt the old procedure that is already running. These short handlers do not use Main local variables. If the imposition of procedures is prohibited, the manager can reject the launch - for this mode, check Mana directly in Main.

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
        var registrationOnManaLog = RegisterRoutine("OnManaLog", OnManaLog);
        var registrationOnLowMana = RegisterRoutine("OnLowMana", OnLowMana);
        UO.SetEvent("ChangeMana", true, true, "OnManaLog");
        try
        {
            UO.Wait(2000);
            UO.SetEvent("ChangeMana", true, true, "OnLowMana");
            UO.Wait(3000);
        }
        finally
        {
            UO.SetEvent("ChangeMana", false);
        }

        return null;
    }

    void OnManaLog()
    {
        UO.Print("Mana now: " + Convert.ToString(UO.Mana()));
    }

    void OnLowMana()
    {
        if (Truth(UO.Mana() < 20))
        {
            UO.Print("Mana below 20: check the cost before casting");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```
