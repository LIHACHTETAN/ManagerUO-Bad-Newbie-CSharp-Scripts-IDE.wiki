[Українська](API-UO-Attack) · [Русский](RU-API-UO-Attack) · [English](EN-API-UO-Attack) · [Deutsch](DE-API-UO-Attack) · [Français](FR-API-UO-Attack) · [Italiano](IT-API-UO-Attack) · [Español](ES-API-UO-Attack) · [繁體中文](ZH-TW-API-UO-Attack) · [日本語](JA-API-UO-Attack) · [한국어](KO-API-UO-Attack)

# UO.Attack

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.Attack(object? arg0);
```

Directs an attack request to a specific serial. Suitable when the target has already been selected by the user or found by another team; There is no independent search by clothing/distance here.

## Parameters

- `id` — Serial mobile: int, decimal/hex string, or resolvable object name (for example lasttarget or name AddObject). Not graphic/type and not class name. Required argument; 0 is not a combat stop command. To select a target without its ID use search or game target.
- `ObjID` — Serial mobile: int, decimal/hex string, or resolvable object name (for example lasttarget or name AddObject). Not graphic/type and not class name. Required argument; 0 is not a combat stop command. To select a target without its ID use search or game target.

## Return value

void - no value. Write UO.Attack(enemy) on a separate line, not var result=UO.Attack(...). Ending a call does not confirm hit, damage, or server acceptance.

## Behavior

- The challenge itself does not drop dead, distant, self, allies, empty serial, or items. Check the selected target; preferably filtered mobile from GetMobiles/FindMan.
- The standard GameActions is used.Attack: the question of a criminal attack with EnabledCriminalActionQuery is possible. In normal progress, LastAttack/NewTargetSystemSerial are updated and an attack request packet is sent.
- The command does not enable WarMode, does not double-click the mouse, does not plot a route, and does not start a repeated-attack loop. Combat mode and subsequent combat depend on the server.
- A resolution error may occur for a string with an unknown object name. The Exists check proves the presence of the object, but not that it is mobile; GetMobiles is given by mobiles.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Attack the last selected live target after checking - direct script

**Parameters and execution flow:**

- lasttarget can be an item or a friendly character. The allowed list excludes these cases; Attack is called at most once.

```csharp
var selected = UO.LastTarget();
var allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true);
var i = 0;
while (Truth(i < ArrayLength(allowed)))
{
    if (Truth(allowed[i] == selected))
    {
        UO.Attack(selected);
        return null;
    }
    i += 1;
}
UO.Print("Selected target does not pass the filters");

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Find Enemy first, then attack when altitude is available - script function

**Parameters and execution flow:**

- FindMan returns serial and does not attack. The IsDead check is added separately because FindMan does not have aliveOnly.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var enemy = UO.FindMan(5, 6, true, 4, -1, -1, false);
    if (Truth(enemy == 0))
    {
        return null;
    }

    if (Truth(UO.IsDead(enemy) == 0))
    {
        UO.AddObject("enemy", enemy);
        UO.Attack(enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Closest target with separate geometry check - scenario class

**Parameters and execution flow:**

- GetMobiles is already ordered nearest=true. If there is a wall in front of the first target, the next one is checked; the presence of visibleOnly does not in itself replace CheckLOS. Server verification may vary.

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
        var targets = UO.GetMobiles(8, 5, -1, 10, true, false, true, true);
        var i = 0;
        while (Truth(i < ArrayLength(targets)))
        {
            var enemy = targets[i];
            if (Truth(UO.CheckLOS(UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"), UO.GetX(enemy), UO.GetY(enemy), UO.GetZ(enemy), UO.WorldNum())))
            {
                UO.Attack(enemy);
                return null;
            }

            i += 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
