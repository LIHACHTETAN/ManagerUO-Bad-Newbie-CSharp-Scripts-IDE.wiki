[Українська](UO-Topic-buffs-effects) · [Русский](RU-UO-Topic-buffs-effects) · [English](EN-UO-Topic-buffs-effects) · [Deutsch](DE-UO-Topic-buffs-effects) · [Français](FR-UO-Topic-buffs-effects) · [Italiano](IT-UO-Topic-buffs-effects) · [Español](ES-UO-Topic-buffs-effects) · [繁體中文](ZH-TW-UO-Topic-buffs-effects) · [日本語](JA-UO-Topic-buffs-effects) · [한국어](KO-UO-Topic-buffs-effects)

# Buff ed effetti

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Pannello di controllo degli effetti e dello stato. Un controllo di stato negativo non significa che tutti i possibili effetti siano assenti.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Buff Bar | [UO.GetBuffBarInfo](IT-API-UO-GetBuffBarInfo) |
| Poison | [UO.Poisoned](IT-API-UO-Poisoned) |
| Paralyze | [UO.Paralyzed](IT-API-UO-Paralyzed) |
| Frozen | [UO.Frozen](IT-API-UO-Frozen) |
| Flying | [UO.Flying](IT-API-UO-Flying) |
| Resistenza | [UO.GetResist](IT-API-UO-GetResist) · [UO.GetPhysicalResist](IT-API-UO-GetPhysicalResist) · [UO.GetFireResist](IT-API-UO-GetFireResist) · [UO.GetColdResist](IT-API-UO-GetColdResist) · [UO.GetPoisonResist](IT-API-UO-GetPoisonResist) · [UO.GetEnergyResist](IT-API-UO-GetEnergyResist) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Buff Bar

[UO.GetBuffBarInfo](IT-API-UO-GetBuffBarInfo)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.GetBuffBarInfo

[Parametri, risultato e tutti gli scenari](IT-API-UO-GetBuffBarInfo)

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.Paralyzed

[Parametri, risultato e tutti gli scenari](IT-API-UO-Paralyzed)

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
