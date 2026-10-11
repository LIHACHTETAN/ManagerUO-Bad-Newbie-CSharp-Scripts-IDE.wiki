[Українська](API-UO-SetEventProc) · [Русский](RU-API-UO-SetEventProc) · [English](EN-API-UO-SetEventProc) · [Deutsch](DE-API-UO-SetEventProc) · [Français](FR-API-UO-SetEventProc) · [Italiano](IT-API-UO-SetEventProc) · [Español](ES-API-UO-SetEventProc) · [繁體中文](ZH-TW-API-UO-SetEventProc) · [日本語](JA-API-UO-SetEventProc) · [한국어](KO-API-UO-SetEventProc)

# UO.SetEventProc

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.SetEventProc(object? arg0, object? arg1);
```

Designates a procedure that the client will run when an observed state changes: for example, when health is lost, mana changes, or a new mobile appears. Allows you to separate the reaction from the main cycle. Registration itself does not run anything: The main script must remain active; C#-control points, WaitAsync and UO.Wait handle events.

## Parameters

- `Eventname` — A string with one of five names: ChangeHitPoints, ChangeMana, ChangeStamina, Death, SeeNewPlayer. Case is not important; the prefix ev is acceptable, for example evChangeMana. Whitespace around the edges is removed. There is no numeric catalog of events; an arbitrary name does not create a new event.

## Return value

void - no value. Call on a separate line, without var result = and without comparison with true/1. Completing registration does not confirm that the handler was found, started, or that the server took an action. If the procedure name is not found on the event, the call does not occur.

## Behavior

- Both arguments are required. Subscription is recurring: new detected changes cause new launch attempts. In one running script, one handler is assigned to one normalized event name; re-registration replaces it and updates the initial snapshot. SetEventProc(event, "") unsubscribes in the same script. For a one-time reaction, use SetEvent(event, true, false, "Handler").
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

### 1. Monitor health changes for 10 seconds - direct script

**Parameters and execution flow:**

- ChangeHitPoints observes HP of his character. OnHealthChanged - name of the method below/above Main in the same loaded file. UO.Wait handles events; an empty second argument disables repetition.
- The handler only warns and does not automatically select treatment. When changing HP 60 → 50 → 70 two reactions are performed; This is not a hit counter.

```csharp
var registrationOnHealthChanged = RegisterRoutine("OnHealthChanged", OnHealthChanged);
UO.SetEventProc("ChangeHitPoints", "OnHealthChanged");
try
{
    for (int tick = (int)(1); tick <= 40; tick += (int)(1))
    {
        UO.Wait(250);
    }
}
finally
{
    UO.SetEventProc("ChangeHitPoints", "");
}

void OnHealthChanged()
{
    var hp = UO.HP();
    if (Truth(hp < 40))
    {
        UO.Print("Low health: " + Convert.ToString(hp) + ". Check healing or retreat.");
    }
    else
    {
        UO.Print("Health changed: " + Convert.ToString(hp));
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Monitoring mana and stamina during preparation is a script function

**Parameters and execution flow:**

- evChangeMana and ChangeMana are one event. There are two independent subscriptions and two different handlers, not two handlers under the same name. Thresholds 20 and 10 can be changed.
- The wait lasts 5 seconds. Resource recovery is also detected, but if does not issue a warning when the value is already above the threshold.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationOnManaChanged = RegisterRoutine("OnManaChanged", OnManaChanged);
    var registrationOnStaminaChanged = RegisterRoutine("OnStaminaChanged", OnStaminaChanged);
    UO.SetEventProc("evChangeMana", "OnManaChanged");
    UO.SetEventProc("ChangeStamina", "OnStaminaChanged");
    try
    {
        for (int tick = (int)(1); tick <= 20; tick += (int)(1))
        {
            UO.Wait(250);
        }
    }
    finally
    {
        UO.SetEventProc("ChangeMana", "");
        UO.SetEventProc("ChangeStamina", "");
    }

    return null;
}

void OnManaChanged()
{
    if (Truth(UO.Mana() < 20))
    {
        UO.Print("Mana below 20: postpone expensive spells");
    }
}

void OnStaminaChanged()
{
    if (Truth(UO.Stamina() < 10))
    {
        UO.Print("Stamina below 10: consider a movement break");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Notice new mobiles, then disable monitoring - script class

**Parameters and execution flow:**

- SeeNewPlayer detects the occurrence of serial in the loaded set of mobiles, including NPC. Loading five creatures at once does not guarantee five summons.
- GetMobiles() - separate reading of the actual set, not ID from the event. To select an enemy requires explicit conditions; the example does not intentionally attack anyone.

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
        var registrationOnMobileAppeared = RegisterRoutine("OnMobileAppeared", OnMobileAppeared);
        UO.SetEventProc("SeeNewPlayer", "OnMobileAppeared");
        try
        {
            UO.Wait(5000);
        }
        finally
        {
            UO.SetEventProc("SeeNewPlayer", "");
        }

        UO.Wait(1000);
        return null;
    }

    void OnMobileAppeared()
    {
        var mobiles = UO.GetMobiles();
        UO.Print("Loaded mobiles now: " + Convert.ToString(ArrayLength(mobiles)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```
