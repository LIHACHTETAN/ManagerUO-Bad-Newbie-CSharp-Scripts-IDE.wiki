[Українська](API-UO-ExtendedInfo) · [Русский](RU-API-UO-ExtendedInfo) · [English](EN-API-UO-ExtendedInfo) · [Deutsch](DE-API-UO-ExtendedInfo) · [Français](FR-API-UO-ExtendedInfo) · [Italiano](IT-API-UO-ExtendedInfo) · [Español](ES-API-UO-ExtendedInfo) · [繁體中文](ZH-TW-API-UO-ExtendedInfo) · [日本語](JA-API-UO-ExtendedInfo) · [한국어](KO-API-UO-ExtendedInfo)

# UO.ExtendedInfo

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.ExtendedInfo();
```

Returns four fields of the current client connection configuration.

## Parameters

There are no parameters.

## Return value

Array [ClientPath:string, CurrentProfilePath:string, GameServerAddress:string, GameServerPort:int].

## Behavior

- The order of the fields is fixed. ClientPath and CurrentProfilePath are client paths. GameServerAddress and GameServerPort read global Settings.GlobalSettings.IP/Port: This is the configured address, not checking the actual peer manager session. The list does not contain a password and does not prompt the server for information. Blank values ​​are possible before selecting a profile/connection.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Output fields - direct script

**Parameters and execution flow:**

- The array contains mixed types, so Convert.ToString is used.

```csharp
var info = UO.ExtendedInfo();
for (int i = (int)(0); i <= ArrayLength(info)-1; i += (int)(1))
{
    UO.Print(Convert.ToString(info[i]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Print address and port - script function

**Parameters and execution flow:**

- The indices 2 and 3 are the address and port.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.ExtendedInfo();
    UO.Print(Convert.ToString(info[2]) + ":" + Convert.ToString(info[3]));
    return null;
}
```

### 3. Read Profile Path - Script Class

**Parameters and execution flow:**

- Index 1 — CurrentProfilePath, not ClientPath.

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
        var info = UO.ExtendedInfo();
        var path = info[1];
        UO.Print(path);
        return null;
    }
}
```
