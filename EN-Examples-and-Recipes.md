[Українська](Examples-and-Recipes) · [Русский](RU-Examples-and-Recipes) · [English](EN-Examples-and-Recipes) · [Deutsch](DE-Examples-and-Recipes) · [Français](FR-Examples-and-Recipes) · [Italiano](IT-Examples-and-Recipes) · [Español](ES-Examples-and-Recipes) · [繁體中文](ZH-TW-Examples-and-Recipes) · [日本語](JA-Examples-and-Recipes) · [한국어](KO-Examples-and-Recipes)

# Examples of C#-scripts

All examples are saved as `.csx`. They use game data from the current session.

## Local message

```csharp
UO.Print("Hello from C#!");
await WaitAsync(100);
```

## Several coordinate checks

```csharp
for (int i = 0; i < 3; i++)
{
    UO.Print($"Position: {UO.GetX()}, {UO.GetY()}, {UO.GetZ()}");
    await WaitAsync(500);
}
```

## Collections and calculations

```csharp
var values = new List<int> { 2, 3, 4 };
int total = values.Sum();
UO.Print($"Total = {total}");
```

## Launch arguments

```csharp
string message = Args.Length > 0 ? Args[0] : "No arguments";
UO.Print(message);
```

Syntax, async, UO calls and argument splitting are checked by the automatic C#-probe. The real server response is checked separately.
