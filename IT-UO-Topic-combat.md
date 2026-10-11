[Українська](UO-Topic-combat) · [Русский](RU-UO-Topic-combat) · [English](EN-UO-Topic-combat) · [Deutsch](DE-UO-Topic-combat) · [Français](FR-UO-Topic-combat) · [Italiano](IT-UO-Topic-combat) · [Español](ES-UO-Topic-combat) · [繁體中文](ZH-TW-UO-Topic-combat) · [日本語](JA-UO-Topic-combat) · [한국어](KO-UO-Topic-combat)

# Combattere

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Attacco, modalità di combattimento, abilità delle armi e cura delle bende. La richiesta del client e l'azione intrapresa dal server sono diverse.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Attack | [UO.Attack](IT-API-UO-Attack) |
| AttackNearest | [UO.AttackNearest](IT-API-UO-AttackNearest) |
| LastAttack | [UO.LastAttack](IT-API-UO-LastAttack) |
| WarMode | [UO.WarMode](IT-API-UO-WarMode) |
| WarTarget | [UO.WarTargetID](IT-API-UO-WarTargetID) |
| Abilità delle armi | [UO.GetWeaponAbilities](IT-API-UO-GetWeaponAbilities) · [UO.GetAbilityID](IT-API-UO-GetAbilityID) · [UO.GetAbilityName](IT-API-UO-GetAbilityName) · [UO.GetActiveAbility](IT-API-UO-GetActiveAbility) |
| Primary Ability | [UO.UsePrimaryAbility](IT-API-UO-UsePrimaryAbility) |
| Secondary Ability | [UO.UseSecondaryAbility](IT-API-UO-UseSecondaryAbility) |
| Special Moves | [UO.Specmove](IT-API-UO-Specmove) |
| BandageSelf | [UO.BandageSelf](IT-API-UO-BandageSelf) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Attack

[UO.Attack](IT-API-UO-Attack) · [UO.AttackNearest](IT-API-UO-AttackNearest) · [UO.LastAttack](IT-API-UO-LastAttack) · [UO.WarMode](IT-API-UO-WarMode) · [UO.IsWarMode](IT-API-UO-IsWarMode) · [UO.SetWarMode](IT-API-UO-SetWarMode) · [UO.WarTargetID](IT-API-UO-WarTargetID)

### Abilità delle armi

[UO.GetWeaponAbilities](IT-API-UO-GetWeaponAbilities) · [UO.GetAbilityID](IT-API-UO-GetAbilityID) · [UO.GetAbilityName](IT-API-UO-GetAbilityName) · [UO.GetActiveAbility](IT-API-UO-GetActiveAbility) · [UO.UseAbility](IT-API-UO-UseAbility) · [UO.UsePrimaryAbility](IT-API-UO-UsePrimaryAbility) · [UO.UseSecondaryAbility](IT-API-UO-UseSecondaryAbility) · [UO.Specmove](IT-API-UO-Specmove)

### BandageSelf

[UO.BandageSelf](IT-API-UO-BandageSelf)

## Corsi di attrezzatura personalizzata

[UO.SetClassMask](IT-API-UO-SetClassMask) · [UO.ClearClassMask](IT-API-UO-ClearClassMask) · [UO.AttackNearest](IT-API-UO-AttackNearest)

I nomi dei gruppi e le tipologie di capi indossati sono specificati dalla sceneggiatura; l'ordine dei nomi fino a `|` specifica la priorità.

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.Attack

[Parametri, risultato e tutti gli scenari](IT-API-UO-Attack)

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

### UO.GetWeaponAbilities

[Parametri, risultato e tutti gli scenari](IT-API-UO-GetWeaponAbilities)

```csharp
var abilities = UO.GetWeaponAbilities();
UO.Print(UO.GetArrayLength(abilities));
```
