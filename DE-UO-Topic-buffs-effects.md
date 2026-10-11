[Українська](UO-Topic-buffs-effects) · [Русский](RU-UO-Topic-buffs-effects) · [English](EN-UO-Topic-buffs-effects) · [Deutsch](DE-UO-Topic-buffs-effects) · [Français](FR-UO-Topic-buffs-effects) · [Italiano](IT-UO-Topic-buffs-effects) · [Español](ES-UO-Topic-buffs-effects) · [繁體中文](ZH-TW-UO-Topic-buffs-effects) · [日本語](JA-UO-Topic-buffs-effects) · [한국어](KO-UO-Topic-buffs-effects)

# Buffs und Effekte

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Bedienfeld für Effekte und Statusprüfung. Eine negative Statusprüfung bedeutet nicht, dass alle möglichen Auswirkungen fehlen.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Buff Bar | [UO.GetBuffBarInfo](DE-API-UO-GetBuffBarInfo) |
| Poison | [UO.Poisoned](DE-API-UO-Poisoned) |
| Paralyze | [UO.Paralyzed](DE-API-UO-Paralyzed) |
| Frozen | [UO.Frozen](DE-API-UO-Frozen) |
| Flying | [UO.Flying](DE-API-UO-Flying) |
| Widerstand | [UO.GetResist](DE-API-UO-GetResist) · [UO.GetPhysicalResist](DE-API-UO-GetPhysicalResist) · [UO.GetFireResist](DE-API-UO-GetFireResist) · [UO.GetColdResist](DE-API-UO-GetColdResist) · [UO.GetPoisonResist](DE-API-UO-GetPoisonResist) · [UO.GetEnergyResist](DE-API-UO-GetEnergyResist) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Buff-Bar

[UO.GetBuffBarInfo](DE-API-UO-GetBuffBarInfo)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.GetBuffBarInfo

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-GetBuffBarInfo)

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.Paralyzed

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-Paralyzed)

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
