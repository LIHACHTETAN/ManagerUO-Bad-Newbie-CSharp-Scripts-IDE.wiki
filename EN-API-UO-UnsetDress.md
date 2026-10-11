[Українська](API-UO-UnsetDress) · [Русский](RU-API-UO-UnsetDress) · [English](EN-API-UO-UnsetDress) · [Deutsch](DE-API-UO-UnsetDress) · [Français](FR-API-UO-UnsetDress) · [Italiano](IT-API-UO-UnsetDress) · [Español](ES-API-UO-UnsetDress) · [繁體中文](ZH-TW-API-UO-UnsetDress) · [日本語](JA-API-UO-UnsetDress) · [한국어](KO-API-UO-UnsetDress)

# UO.UnsetDress

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.UnsetDress(object? arg0);
```

Deletes an entry for a named set of clothes without removing the items.

## Parameters

- `name` — String name of the set, such as "travel" or "battle". Names are case insensitive. Clothing and weapon sets are kept separately: the same name is allowed in both. This is not a ID thing or a filename. Only SetDress allows the absence of a name: then a separate set is recorded for DressSavedSet/EquipDressSet.

## Return value

void - no value. Call on a separate line; do not assign the result or compare it to true. Saving and deleting changes the entry, not the equipment.

## Behavior

- Clothing: layers 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Weapons: 1 and 2 only. Hair, beard, backpack, animal and bank are not included in these sets.
- Specific serial already loaded things are recorded in their own layers. Saving the same name again replaces the entry. Empty layers also make sense: when restored, the corresponding occupied layer will be released into its own backpack. Therefore, a saved completely empty set removes things from its layers.
- The set is stored in the runtime state. The call itself does not create a file and does not guarantee that the set will be transferred to another profile or a new runtime. First, save the desired set in its used state. Loading/saving the general state of the client is a separate mechanism.
- The deletion only affects the entry of the selected name. Items remain on the character, other names and other types of sets are not affected. Re-deleting a missing entry is acceptable. UnsetDress and UnsetArm have a name required.
- [UO.SetDress](EN-API-UO-SetDress) · [UO.Dress](EN-API-UO-Dress) · [UO.DressSavedSet](EN-API-UO-DressSavedSet) · [UO.SetArm](EN-API-UO-SetArm) · [UO.Arm](EN-API-UO-Arm) · [UO.DressSpeed](EN-API-UO-DressSpeed)
- In a regular client host, this state data is taken from the GetPersistentState manager and is common to scripts/chat/macros of the same world/profile, and does not belong to one script. Another process or an apparently separate InjectionRuntimeState has a different state. Loading/clearing a profile can replace it; saved serial are still checked against the loaded world.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct use - direct script

**Parameters and execution flow:**

- Only the specified entry is deleted. Clothes/weapons cannot be removed.

```csharp
UO.UnsetDress("travel");
```

### 2. Names and Query Mode - Script Function

**Parameters and execution flow:**

- The names travel and battle are deleted separately. The same name of a different type of set is retained.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.UnsetDress("travel");
    UO.UnsetDress("battle");
    return null;
}
```

### 3. Complete Helper Script - Script Class

**Parameters and execution flow:**

- CleanupSets is a fully declared procedure for cleaning up two proper names. prefix generates entry names, not file paths.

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
        CleanupSets("mine_");
        return null;
    }

    void CleanupSets(dynamic prefix)
    {
        UO.UnsetDress(prefix + "travel");
        UO.UnsetDress(prefix + "battle");
    }
}
```
