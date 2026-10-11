[Українська](UO-Topic-buffs-effects) · [Русский](RU-UO-Topic-buffs-effects) · [English](EN-UO-Topic-buffs-effects) · [Deutsch](DE-UO-Topic-buffs-effects) · [Français](FR-UO-Topic-buffs-effects) · [Italiano](IT-UO-Topic-buffs-effects) · [Español](ES-UO-Topic-buffs-effects) · [繁體中文](ZH-TW-UO-Topic-buffs-effects) · [日本語](JA-UO-Topic-buffs-effects) · [한국어](KO-UO-Topic-buffs-effects)

# Buffs & Effects

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Effects and status check panel. A negative status check does not mean that all possible effects are absent.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Buff Bar | [UO.GetBuffBarInfo](EN-API-UO-GetBuffBarInfo) |
| Poison | [UO.Poisoned](EN-API-UO-Poisoned) |
| Paralyze | [UO.Paralyzed](EN-API-UO-Paralyzed) |
| Frozen | [UO.Frozen](EN-API-UO-Frozen) |
| Flying | [UO.Flying](EN-API-UO-Flying) |
| Resistance | [UO.GetResist](EN-API-UO-GetResist) · [UO.GetPhysicalResist](EN-API-UO-GetPhysicalResist) · [UO.GetFireResist](EN-API-UO-GetFireResist) · [UO.GetColdResist](EN-API-UO-GetColdResist) · [UO.GetPoisonResist](EN-API-UO-GetPoisonResist) · [UO.GetEnergyResist](EN-API-UO-GetEnergyResist) |

<a id="все-команды-темы"></a>
## All theme commands

### Buff Bar

[UO.GetBuffBarInfo](EN-API-UO-GetBuffBarInfo)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.GetBuffBarInfo

[Parameters, result and all scenarios](EN-API-UO-GetBuffBarInfo)

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.Paralyzed

[Parameters, result and all scenarios](EN-API-UO-Paralyzed)

```csharp
var state = UO.Paralyzed();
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
