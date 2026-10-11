[Українська](UO-Topic-magic) · [Русский](RU-UO-Topic-magic) · [English](EN-UO-Topic-magic) · [Deutsch](DE-UO-Topic-magic) · [Français](FR-UO-Topic-magic) · [Italiano](IT-UO-Topic-magic) · [Español](ES-UO-Topic-magic) · [繁體中文](ZH-TW-UO-Topic-magic) · [日本語](JA-UO-Topic-magic) · [한국어](KO-UO-Topic-magic)

# Magia

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Incantesimi, abilità e movimento con la magia. Per un'azione mirata, fissare in anticipo l'obiettivo e verificare le condizioni di applicazione.

## Incantesimi: tutti i nomi e i numeri

[Apri catalogo completo ed esempi](IT-Spell-Catalog)

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Cast | [UO.Cast](IT-API-UO-Cast) |
| CastToObject | [UO.CastToObject](IT-API-UO-CastToObject) |
| CastAbility | [UO.CastAbility](IT-API-UO-CastAbility) |
| Active Spell Ability | [UO.IsActiveSpellAbility](IT-API-UO-IsActiveSpellAbility) |
| Spell Timers | [UO.TicksSpell](IT-API-UO-TicksSpell) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Colata

[UO.Cast](IT-API-UO-Cast) · [UO.CastToObject](IT-API-UO-CastToObject) · [UO.CastAbility](IT-API-UO-CastAbility) · [UO.IsActiveSpellAbility](IT-API-UO-IsActiveSpellAbility) · [UO.TicksSpell](IT-API-UO-TicksSpell)

### Viaggio

[UO.AddRecall](IT-API-UO-AddRecall) · [UO.AddGate](IT-API-UO-AddGate)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.Cast

[Parametri, risultato e tutti gli scenari](IT-API-UO-Cast)

```csharp
UO.CancelWaitTarget();
if (Truth(UO.Cast("Cure")))
{
    UO.Print("Choose the character with the spell cursor");
}
else
{
    UO.Print("Cure request rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.CastToObject

[Parametri, risultato e tutti gli scenari](IT-API-UO-CastToObject)

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```
