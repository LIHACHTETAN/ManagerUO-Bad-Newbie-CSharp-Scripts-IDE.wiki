[Українська](UO-Topic-character) · [Русский](RU-UO-Topic-character) · [English](EN-UO-Topic-character) · [Deutsch](DE-UO-Topic-character) · [Français](FR-UO-Topic-character) · [Italiano](IT-UO-Topic-character) · [Español](ES-UO-Topic-character) · [繁體中文](ZH-TW-UO-Topic-character) · [日本語](JA-UO-Topic-character) · [한국어](KO-UO-Topic-character)

# Carattere

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Lo stato del tuo personaggio, caratteristiche, resistenze ed equipaggiamento. Per un'entità specifica, utilizzare un sovraccarico con serial se è nella scheda comando.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Identity | [UO.Self](IT-API-UO-Self) · [UO.GetSerial](IT-API-UO-GetSerial) · [UO.GetName](IT-API-UO-GetName) · [UO.GetTitle](IT-API-UO-GetTitle) · [UO.GetSex](IT-API-UO-GetSex) · [UO.GetRace](IT-API-UO-GetRace) |
| Stats | [UO.HP](IT-API-UO-HP) · [UO.MaxHP](IT-API-UO-MaxHP) · [UO.Mana](IT-API-UO-Mana) · [UO.MaxMana](IT-API-UO-MaxMana) · [UO.Stamina](IT-API-UO-Stamina) · [UO.MaxStamina](IT-API-UO-MaxStamina) · UO.Str · [UO.Dex](IT-API-UO-Dex) · [UO.Int](IT-API-UO-Int) · [UO.Weight](IT-API-UO-Weight) · [UO.MaxWeight](IT-API-UO-MaxWeight) · [UO.Luck](IT-API-UO-Luck) · [UO.GetStatLockState](IT-API-UO-GetStatLockState) · [UO.SetStatLockState](IT-API-UO-SetStatLockState) |
| Status | [UO.Alive](IT-API-UO-Alive) · [UO.Dead](IT-API-UO-Dead) · [UO.Hidden](IT-API-UO-Hidden) · [UO.Poisoned](IT-API-UO-Poisoned) · [UO.Frozen](IT-API-UO-Frozen) · [UO.Paralyzed](IT-API-UO-Paralyzed) · [UO.Flying](IT-API-UO-Flying) · [UO.WarMode](IT-API-UO-WarMode) · [UO.IsYellowHits](IT-API-UO-IsYellowHits) |
| Resists | [UO.PhysicalResist](IT-API-UO-PhysicalResist) · [UO.GetPhysicalResist](IT-API-UO-GetPhysicalResist) · [UO.ResistPhysical](IT-API-UO-ResistPhysical) · [UO.GetResistPhysical](IT-API-UO-GetResistPhysical) · [UO.FireResist](IT-API-UO-FireResist) · [UO.GetFireResist](IT-API-UO-GetFireResist) · [UO.ResistFire](IT-API-UO-ResistFire) · [UO.GetResistFire](IT-API-UO-GetResistFire) · [UO.ColdResist](IT-API-UO-ColdResist) · [UO.GetColdResist](IT-API-UO-GetColdResist) · [UO.ResistCold](IT-API-UO-ResistCold) · [UO.GetResistCold](IT-API-UO-GetResistCold) · [UO.PoisonResist](IT-API-UO-PoisonResist) · [UO.GetPoisonResist](IT-API-UO-GetPoisonResist) · [UO.ResistPoison](IT-API-UO-ResistPoison) · [UO.GetResistPoison](IT-API-UO-GetResistPoison) · [UO.EnergyResist](IT-API-UO-EnergyResist) · [UO.GetEnergyResist](IT-API-UO-GetEnergyResist) · [UO.ResistEnergy](IT-API-UO-ResistEnergy) · [UO.GetResistEnergy](IT-API-UO-GetResistEnergy) · [UO.GetResist](IT-API-UO-GetResist) |
| Livelli di caratteri | [UO.ObjAtLayer](IT-API-UO-ObjAtLayer) · [UO.ObjAtLayerEx](IT-API-UO-ObjAtLayerEx) · [UO.GetLayer](IT-API-UO-GetLayer) · [UO.GetEquipment](IT-API-UO-GetEquipment) |
| Equipment | [UO.GetEquipment](IT-API-UO-GetEquipment) · [UO.EquipItems](IT-API-UO-EquipItems) · [UO.UnequipItems](IT-API-UO-UnequipItems) · [UO.WearItem](IT-API-UO-WearItem) |
| Dress / Undress | [UO.SetDress](IT-API-UO-SetDress) · [UO.Dress](IT-API-UO-Dress) · [UO.Undress](IT-API-UO-Undress) · [UO.DressSavedSet](IT-API-UO-DressSavedSet) |
| Arm / Disarm | [UO.SetArm](IT-API-UO-SetArm) · [UO.Arm](IT-API-UO-Arm) · [UO.Disarm](IT-API-UO-Disarm) |
| Mount / Dismount | [UO.Mount](IT-API-UO-Mount) · [UO.Dismount](IT-API-UO-Dismount) |
| Paperdoll | [UO.UseSelfPaperdollScroll](IT-API-UO-UseSelfPaperdollScroll) · [UO.UseOtherPaperdollScroll](IT-API-UO-UseOtherPaperdollScroll) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Identità

[UO.Self](IT-API-UO-Self) · [UO.CharacterTitle](IT-API-UO-CharacterTitle) · [UO.CharName](IT-API-UO-CharName) · [UO.CharTitle](IT-API-UO-CharTitle) · [UO.GetRace](IT-API-UO-GetRace) · [UO.GetSex](IT-API-UO-GetSex) · [UO.Race](IT-API-UO-Race) · [UO.Sex](IT-API-UO-Sex) · [UO.IsFemale](IT-API-UO-IsFemale) · [UO.GetTitle](IT-API-UO-GetTitle)

### Statistiche

[UO.Armor](IT-API-UO-Armor) · [UO.GetArmor](IT-API-UO-GetArmor) · [UO.HP](IT-API-UO-HP) · [UO.GetHP](IT-API-UO-GetHP) · [UO.Life](IT-API-UO-Life) · [UO.GetLife](IT-API-UO-GetLife) · [UO.MaxHP](IT-API-UO-MaxHP) · [UO.GetMaxHP](IT-API-UO-GetMaxHP) · [UO.MaxLife](IT-API-UO-MaxLife) · [UO.GetMaxLife](IT-API-UO-GetMaxLife) · [UO.Mana](IT-API-UO-Mana) · [UO.GetMana](IT-API-UO-GetMana) · [UO.MaxMana](IT-API-UO-MaxMana) · [UO.GetMaxMana](IT-API-UO-GetMaxMana) · [UO.Stam](IT-API-UO-Stam) · [UO.GetStam](IT-API-UO-GetStam) · [UO.Stamina](IT-API-UO-Stamina) · [UO.GetStamina](IT-API-UO-GetStamina) · [UO.MaxStam](IT-API-UO-MaxStam) · [UO.GetMaxStam](IT-API-UO-GetMaxStam) · [UO.MaxStamina](IT-API-UO-MaxStamina) · [UO.GetMaxStamina](IT-API-UO-GetMaxStamina) · UO.Str · [UO.GetStr](IT-API-UO-GetStr) · [UO.Strength](IT-API-UO-Strength) · [UO.GetStrength](IT-API-UO-GetStrength) · [UO.Dex](IT-API-UO-Dex) · [UO.GetDex](IT-API-UO-GetDex) · [UO.Dexterity](IT-API-UO-Dexterity) · [UO.GetDexterity](IT-API-UO-GetDexterity) · [UO.Int](IT-API-UO-Int) · [UO.GetInt](IT-API-UO-GetInt) · [UO.Intelligence](IT-API-UO-Intelligence) · [UO.GetIntelligence](IT-API-UO-GetIntelligence) · [UO.Weight](IT-API-UO-Weight) · [UO.GetWeight](IT-API-UO-GetWeight) · [UO.MaxWeight](IT-API-UO-MaxWeight) · [UO.GetMaxWeight](IT-API-UO-GetMaxWeight) · [UO.Luck](IT-API-UO-Luck) · [UO.GetLuck](IT-API-UO-GetLuck) · [UO.Gold](IT-API-UO-Gold) · [UO.GetGold](IT-API-UO-GetGold) · [UO.GetStatLockState](IT-API-UO-GetStatLockState) · [UO.SetStatLockState](IT-API-UO-SetStatLockState) · [UO.SetStatState](IT-API-UO-SetStatState) · [UO.RequestStats](IT-API-UO-RequestStats) · [UO.GetStatus](IT-API-UO-GetStatus) · [UO.GetPlayerStatusText](IT-API-UO-GetPlayerStatusText) · [UO.LastStatus](IT-API-UO-LastStatus) · [UO.LastStatusX](IT-API-UO-LastStatusX) · [UO.LastStatusY](IT-API-UO-LastStatusY) · [UO.GetARStatus](IT-API-UO-GetARStatus) · [UO.SetARStatus](IT-API-UO-SetARStatus) · [UO.SetARExtParams](IT-API-UO-SetARExtParams)

### Stato

[UO.Alive](IT-API-UO-Alive) · [UO.GetAlive](IT-API-UO-GetAlive) · [UO.IsAlive](IT-API-UO-IsAlive) · [UO.Dead](IT-API-UO-Dead) · [UO.GetDead](IT-API-UO-GetDead) · [UO.IsDead](IT-API-UO-IsDead) · [UO.Hidden](IT-API-UO-Hidden) · [UO.GetHidden](IT-API-UO-GetHidden) · [UO.IsHidden](IT-API-UO-IsHidden) · [UO.Poison](IT-API-UO-Poison) · [UO.Poisoned](IT-API-UO-Poisoned) · [UO.GetPoisoned](IT-API-UO-GetPoisoned) · [UO.IsPoisoned](IT-API-UO-IsPoisoned) · [UO.Frozen](IT-API-UO-Frozen) · [UO.GetFrozen](IT-API-UO-GetFrozen) · [UO.IsFrozen](IT-API-UO-IsFrozen) · [UO.Paralyzed](IT-API-UO-Paralyzed) · [UO.GetParalisa](IT-API-UO-GetParalisa) · [UO.GetParalysed](IT-API-UO-GetParalysed) · [UO.GetParalyzed](IT-API-UO-GetParalyzed) · [UO.IsParalysed](IT-API-UO-IsParalysed) · [UO.IsParalyzed](IT-API-UO-IsParalyzed) · [UO.Flying](IT-API-UO-Flying) · [UO.GetFlying](IT-API-UO-GetFlying) · [UO.IsFlying](IT-API-UO-IsFlying) · [UO.ToggleFly](IT-API-UO-ToggleFly) · [UO.GetYellowBar](IT-API-UO-GetYellowBar) · [UO.IsYellowHits](IT-API-UO-IsYellowHits) · [UO.TicksDead](IT-API-UO-TicksDead)

### Resiste

[UO.PhysicalResist](IT-API-UO-PhysicalResist) · [UO.GetPhysicalResist](IT-API-UO-GetPhysicalResist) · [UO.ResistPhysical](IT-API-UO-ResistPhysical) · [UO.GetResistPhysical](IT-API-UO-GetResistPhysical) · [UO.FireResist](IT-API-UO-FireResist) · [UO.GetFireResist](IT-API-UO-GetFireResist) · [UO.ResistFire](IT-API-UO-ResistFire) · [UO.GetResistFire](IT-API-UO-GetResistFire) · [UO.ColdResist](IT-API-UO-ColdResist) · [UO.GetColdResist](IT-API-UO-GetColdResist) · [UO.ResistCold](IT-API-UO-ResistCold) · [UO.GetResistCold](IT-API-UO-GetResistCold) · [UO.PoisonResist](IT-API-UO-PoisonResist) · [UO.GetPoisonResist](IT-API-UO-GetPoisonResist) · [UO.ResistPoison](IT-API-UO-ResistPoison) · [UO.GetResistPoison](IT-API-UO-GetResistPoison) · [UO.EnergyResist](IT-API-UO-EnergyResist) · [UO.GetEnergyResist](IT-API-UO-GetEnergyResist) · [UO.ResistEnergy](IT-API-UO-ResistEnergy) · [UO.GetResistEnergy](IT-API-UO-GetResistEnergy) · [UO.GetResist](IT-API-UO-GetResist)

### Attrezzatura

[UO.GetEquipment](IT-API-UO-GetEquipment) · [UO.ObjAtLayer](IT-API-UO-ObjAtLayer) · [UO.ObjAtLayerEx](IT-API-UO-ObjAtLayerEx) · [UO.Equip](IT-API-UO-Equip) · [UO.EquipT](IT-API-UO-EquipT) · [UO.EquipItems](IT-API-UO-EquipItems) · [UO.Unequip](IT-API-UO-Unequip) · [UO.UnequipItems](IT-API-UO-UnequipItems) · [UO.WearItem](IT-API-UO-WearItem) · [UO.EquipLastWeapon](IT-API-UO-EquipLastWeapon) · [UO.RemoveEarrings](IT-API-UO-RemoveEarrings) · [UO.RemoveHat](IT-API-UO-RemoveHat) · [UO.RemoveNeckless](IT-API-UO-RemoveNeckless) · [UO.RemoveRing](IT-API-UO-RemoveRing)

### Dress / Undress

[UO.Dress](IT-API-UO-Dress) · [UO.Undress](IT-API-UO-Undress) · [UO.SetDress](IT-API-UO-SetDress) · [UO.UnsetDress](IT-API-UO-UnsetDress) · [UO.DressSavedSet](IT-API-UO-DressSavedSet) · [UO.EquipDressSet](IT-API-UO-EquipDressSet) · [UO.DressSpeed](IT-API-UO-DressSpeed) · [UO.SetDressSpeed](IT-API-UO-SetDressSpeed)

### Arm / Disarm

[UO.Arm](IT-API-UO-Arm) · [UO.Disarm](IT-API-UO-Disarm) · [UO.SetArm](IT-API-UO-SetArm) · [UO.UnsetArm](IT-API-UO-UnsetArm)

### Mount / Dismount

[UO.Mount](IT-API-UO-Mount) · [UO.Dismount](IT-API-UO-Dismount)

### Bambola di carta

[UO.UseSelfPaperdollScroll](IT-API-UO-UseSelfPaperdollScroll) · [UO.UseOtherPaperdollScroll](IT-API-UO-UseOtherPaperdollScroll)

### Livelli di caratteri

[Tutti i livelli: scopo, significati ed esempi](IT-Constants-and-Special-Values#character-layers). Il numero del livello, serial dell'oggetto equipaggiato e il suo graphic hanno valori diversi.

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.HP

[Parametri, risultato e tutti gli scenari](IT-API-UO-HP)

```csharp
var value = UO.HP();
UO.Print("HP: " + Convert.ToString(value));
```

### UO.ObjAtLayer

[Parametri, risultato e tutti gli scenari](IT-API-UO-ObjAtLayer)

```csharp
object? hand = UO.ObjAtLayer("Rhand");
if (hand is string serial)
{
    UO.Print("Right hand serial: " + serial);
}
else
{
    UO.Print("Right hand is empty or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
