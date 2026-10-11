[Українська](UO-Topic-character) · [Русский](RU-UO-Topic-character) · [English](EN-UO-Topic-character) · [Deutsch](DE-UO-Topic-character) · [Français](FR-UO-Topic-character) · [Italiano](IT-UO-Topic-character) · [Español](ES-UO-Topic-character) · [繁體中文](ZH-TW-UO-Topic-character) · [日本語](JA-UO-Topic-character) · [한국어](KO-UO-Topic-character)

# Character

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

The state of your character, characteristics, resistances and equipment. For a specific entity, use the serial overload if it is in the command card.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Identity | [UO.Self](EN-API-UO-Self) · [UO.GetSerial](EN-API-UO-GetSerial) · [UO.GetName](EN-API-UO-GetName) · [UO.GetTitle](EN-API-UO-GetTitle) · [UO.GetSex](EN-API-UO-GetSex) · [UO.GetRace](EN-API-UO-GetRace) |
| Stats | [UO.HP](EN-API-UO-HP) · [UO.MaxHP](EN-API-UO-MaxHP) · [UO.Mana](EN-API-UO-Mana) · [UO.MaxMana](EN-API-UO-MaxMana) · [UO.Stamina](EN-API-UO-Stamina) · [UO.MaxStamina](EN-API-UO-MaxStamina) · UO.Str · [UO.Dex](EN-API-UO-Dex) · [UO.Int](EN-API-UO-Int) · [UO.Weight](EN-API-UO-Weight) · [UO.MaxWeight](EN-API-UO-MaxWeight) · [UO.Luck](EN-API-UO-Luck) · [UO.GetStatLockState](EN-API-UO-GetStatLockState) · [UO.SetStatLockState](EN-API-UO-SetStatLockState) |
| Status | [UO.Alive](EN-API-UO-Alive) · [UO.Dead](EN-API-UO-Dead) · [UO.Hidden](EN-API-UO-Hidden) · [UO.Poisoned](EN-API-UO-Poisoned) · [UO.Frozen](EN-API-UO-Frozen) · [UO.Paralyzed](EN-API-UO-Paralyzed) · [UO.Flying](EN-API-UO-Flying) · [UO.WarMode](EN-API-UO-WarMode) · [UO.IsYellowHits](EN-API-UO-IsYellowHits) |
| Resists | [UO.PhysicalResist](EN-API-UO-PhysicalResist) · [UO.GetPhysicalResist](EN-API-UO-GetPhysicalResist) · [UO.ResistPhysical](EN-API-UO-ResistPhysical) · [UO.GetResistPhysical](EN-API-UO-GetResistPhysical) · [UO.FireResist](EN-API-UO-FireResist) · [UO.GetFireResist](EN-API-UO-GetFireResist) · [UO.ResistFire](EN-API-UO-ResistFire) · [UO.GetResistFire](EN-API-UO-GetResistFire) · [UO.ColdResist](EN-API-UO-ColdResist) · [UO.GetColdResist](EN-API-UO-GetColdResist) · [UO.ResistCold](EN-API-UO-ResistCold) · [UO.GetResistCold](EN-API-UO-GetResistCold) · [UO.PoisonResist](EN-API-UO-PoisonResist) · [UO.GetPoisonResist](EN-API-UO-GetPoisonResist) · [UO.ResistPoison](EN-API-UO-ResistPoison) · [UO.GetResistPoison](EN-API-UO-GetResistPoison) · [UO.EnergyResist](EN-API-UO-EnergyResist) · [UO.GetEnergyResist](EN-API-UO-GetEnergyResist) · [UO.ResistEnergy](EN-API-UO-ResistEnergy) · [UO.GetResistEnergy](EN-API-UO-GetResistEnergy) · [UO.GetResist](EN-API-UO-GetResist) |
| Character Layers | [UO.ObjAtLayer](EN-API-UO-ObjAtLayer) · [UO.ObjAtLayerEx](EN-API-UO-ObjAtLayerEx) · [UO.GetLayer](EN-API-UO-GetLayer) · [UO.GetEquipment](EN-API-UO-GetEquipment) |
| Equipment | [UO.GetEquipment](EN-API-UO-GetEquipment) · [UO.EquipItems](EN-API-UO-EquipItems) · [UO.UnequipItems](EN-API-UO-UnequipItems) · [UO.WearItem](EN-API-UO-WearItem) |
| Dress / Undress | [UO.SetDress](EN-API-UO-SetDress) · [UO.Dress](EN-API-UO-Dress) · [UO.Undress](EN-API-UO-Undress) · [UO.DressSavedSet](EN-API-UO-DressSavedSet) |
| Arm / Disarm | [UO.SetArm](EN-API-UO-SetArm) · [UO.Arm](EN-API-UO-Arm) · [UO.Disarm](EN-API-UO-Disarm) |
| Mount / Dismount | [UO.Mount](EN-API-UO-Mount) · [UO.Dismount](EN-API-UO-Dismount) |
| Paperdoll | [UO.UseSelfPaperdollScroll](EN-API-UO-UseSelfPaperdollScroll) · [UO.UseOtherPaperdollScroll](EN-API-UO-UseOtherPaperdollScroll) |

<a id="все-команды-темы"></a>
## All theme commands

### Identity

[UO.Self](EN-API-UO-Self) · [UO.CharacterTitle](EN-API-UO-CharacterTitle) · [UO.CharName](EN-API-UO-CharName) · [UO.CharTitle](EN-API-UO-CharTitle) · [UO.GetRace](EN-API-UO-GetRace) · [UO.GetSex](EN-API-UO-GetSex) · [UO.Race](EN-API-UO-Race) · [UO.Sex](EN-API-UO-Sex) · [UO.IsFemale](EN-API-UO-IsFemale) · [UO.GetTitle](EN-API-UO-GetTitle)

### Stats

[UO.Armor](EN-API-UO-Armor) · [UO.GetArmor](EN-API-UO-GetArmor) · [UO.HP](EN-API-UO-HP) · [UO.GetHP](EN-API-UO-GetHP) · [UO.Life](EN-API-UO-Life) · [UO.GetLife](EN-API-UO-GetLife) · [UO.MaxHP](EN-API-UO-MaxHP) · [UO.GetMaxHP](EN-API-UO-GetMaxHP) · [UO.MaxLife](EN-API-UO-MaxLife) · [UO.GetMaxLife](EN-API-UO-GetMaxLife) · [UO.Mana](EN-API-UO-Mana) · [UO.GetMana](EN-API-UO-GetMana) · [UO.MaxMana](EN-API-UO-MaxMana) · [UO.GetMaxMana](EN-API-UO-GetMaxMana) · [UO.Stam](EN-API-UO-Stam) · [UO.GetStam](EN-API-UO-GetStam) · [UO.Stamina](EN-API-UO-Stamina) · [UO.GetStamina](EN-API-UO-GetStamina) · [UO.MaxStam](EN-API-UO-MaxStam) · [UO.GetMaxStam](EN-API-UO-GetMaxStam) · [UO.MaxStamina](EN-API-UO-MaxStamina) · [UO.GetMaxStamina](EN-API-UO-GetMaxStamina) · UO.Str · [UO.GetStr](EN-API-UO-GetStr) · [UO.Strength](EN-API-UO-Strength) · [UO.GetStrength](EN-API-UO-GetStrength) · [UO.Dex](EN-API-UO-Dex) · [UO.GetDex](EN-API-UO-GetDex) · [UO.Dexterity](EN-API-UO-Dexterity) · [UO.GetDexterity](EN-API-UO-GetDexterity) · [UO.Int](EN-API-UO-Int) · [UO.GetInt](EN-API-UO-GetInt) · [UO.Intelligence](EN-API-UO-Intelligence) · [UO.GetIntelligence](EN-API-UO-GetIntelligence) · [UO.Weight](EN-API-UO-Weight) · [UO.GetWeight](EN-API-UO-GetWeight) · [UO.MaxWeight](EN-API-UO-MaxWeight) · [UO.GetMaxWeight](EN-API-UO-GetMaxWeight) · [UO.Luck](EN-API-UO-Luck) · [UO.GetLuck](EN-API-UO-GetLuck) · [UO.Gold](EN-API-UO-Gold) · [UO.GetGold](EN-API-UO-GetGold) · [UO.GetStatLockState](EN-API-UO-GetStatLockState) · [UO.SetStatLockState](EN-API-UO-SetStatLockState) · [UO.SetStatState](EN-API-UO-SetStatState) · [UO.RequestStats](EN-API-UO-RequestStats) · [UO.GetStatus](EN-API-UO-GetStatus) · [UO.GetPlayerStatusText](EN-API-UO-GetPlayerStatusText) · [UO.LastStatus](EN-API-UO-LastStatus) · [UO.LastStatusX](EN-API-UO-LastStatusX) · [UO.LastStatusY](EN-API-UO-LastStatusY) · [UO.GetARStatus](EN-API-UO-GetARStatus) · [UO.SetARStatus](EN-API-UO-SetARStatus) · [UO.SetARExtParams](EN-API-UO-SetARExtParams)

### Status

[UO.Alive](EN-API-UO-Alive) · [UO.GetAlive](EN-API-UO-GetAlive) · [UO.IsAlive](EN-API-UO-IsAlive) · [UO.Dead](EN-API-UO-Dead) · [UO.GetDead](EN-API-UO-GetDead) · [UO.IsDead](EN-API-UO-IsDead) · [UO.Hidden](EN-API-UO-Hidden) · [UO.GetHidden](EN-API-UO-GetHidden) · [UO.IsHidden](EN-API-UO-IsHidden) · [UO.Poison](EN-API-UO-Poison) · [UO.Poisoned](EN-API-UO-Poisoned) · [UO.GetPoisoned](EN-API-UO-GetPoisoned) · [UO.IsPoisoned](EN-API-UO-IsPoisoned) · [UO.Frozen](EN-API-UO-Frozen) · [UO.GetFrozen](EN-API-UO-GetFrozen) · [UO.IsFrozen](EN-API-UO-IsFrozen) · [UO.Paralyzed](EN-API-UO-Paralyzed) · [UO.GetParalisa](EN-API-UO-GetParalisa) · [UO.GetParalysed](EN-API-UO-GetParalysed) · [UO.GetParalyzed](EN-API-UO-GetParalyzed) · [UO.IsParalysed](EN-API-UO-IsParalysed) · [UO.IsParalyzed](EN-API-UO-IsParalyzed) · [UO.Flying](EN-API-UO-Flying) · [UO.GetFlying](EN-API-UO-GetFlying) · [UO.IsFlying](EN-API-UO-IsFlying) · [UO.ToggleFly](EN-API-UO-ToggleFly) · [UO.GetYellowBar](EN-API-UO-GetYellowBar) · [UO.IsYellowHits](EN-API-UO-IsYellowHits) · [UO.TicksDead](EN-API-UO-TicksDead)

### Resists

[UO.PhysicalResist](EN-API-UO-PhysicalResist) · [UO.GetPhysicalResist](EN-API-UO-GetPhysicalResist) · [UO.ResistPhysical](EN-API-UO-ResistPhysical) · [UO.GetResistPhysical](EN-API-UO-GetResistPhysical) · [UO.FireResist](EN-API-UO-FireResist) · [UO.GetFireResist](EN-API-UO-GetFireResist) · [UO.ResistFire](EN-API-UO-ResistFire) · [UO.GetResistFire](EN-API-UO-GetResistFire) · [UO.ColdResist](EN-API-UO-ColdResist) · [UO.GetColdResist](EN-API-UO-GetColdResist) · [UO.ResistCold](EN-API-UO-ResistCold) · [UO.GetResistCold](EN-API-UO-GetResistCold) · [UO.PoisonResist](EN-API-UO-PoisonResist) · [UO.GetPoisonResist](EN-API-UO-GetPoisonResist) · [UO.ResistPoison](EN-API-UO-ResistPoison) · [UO.GetResistPoison](EN-API-UO-GetResistPoison) · [UO.EnergyResist](EN-API-UO-EnergyResist) · [UO.GetEnergyResist](EN-API-UO-GetEnergyResist) · [UO.ResistEnergy](EN-API-UO-ResistEnergy) · [UO.GetResistEnergy](EN-API-UO-GetResistEnergy) · [UO.GetResist](EN-API-UO-GetResist)

### Equipment

[UO.GetEquipment](EN-API-UO-GetEquipment) · [UO.ObjAtLayer](EN-API-UO-ObjAtLayer) · [UO.ObjAtLayerEx](EN-API-UO-ObjAtLayerEx) · [UO.Equip](EN-API-UO-Equip) · [UO.EquipT](EN-API-UO-EquipT) · [UO.EquipItems](EN-API-UO-EquipItems) · [UO.Unequip](EN-API-UO-Unequip) · [UO.UnequipItems](EN-API-UO-UnequipItems) · [UO.WearItem](EN-API-UO-WearItem) · [UO.EquipLastWeapon](EN-API-UO-EquipLastWeapon) · [UO.RemoveEarrings](EN-API-UO-RemoveEarrings) · [UO.RemoveHat](EN-API-UO-RemoveHat) · [UO.RemoveNeckless](EN-API-UO-RemoveNeckless) · [UO.RemoveRing](EN-API-UO-RemoveRing)

### Dress / Undress

[UO.Dress](EN-API-UO-Dress) · [UO.Undress](EN-API-UO-Undress) · [UO.SetDress](EN-API-UO-SetDress) · [UO.UnsetDress](EN-API-UO-UnsetDress) · [UO.DressSavedSet](EN-API-UO-DressSavedSet) · [UO.EquipDressSet](EN-API-UO-EquipDressSet) · [UO.DressSpeed](EN-API-UO-DressSpeed) · [UO.SetDressSpeed](EN-API-UO-SetDressSpeed)

### Arm / Disarm

[UO.Arm](EN-API-UO-Arm) · [UO.Disarm](EN-API-UO-Disarm) · [UO.SetArm](EN-API-UO-SetArm) · [UO.UnsetArm](EN-API-UO-UnsetArm)

### Mount / Dismount

[UO.Mount](EN-API-UO-Mount) · [UO.Dismount](EN-API-UO-Dismount)

### Paperdoll

[UO.UseSelfPaperdollScroll](EN-API-UO-UseSelfPaperdollScroll) · [UO.UseOtherPaperdollScroll](EN-API-UO-UseOtherPaperdollScroll)

### Character Layers

[All layers: purpose, meanings and examples](EN-Constants-and-Special-Values#character-layers). The layer number, serial of the item being worn and its graphic are different values.

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.HP

[Parameters, result and all scenarios](EN-API-UO-HP)

```csharp
var value = UO.HP();
UO.Print("HP: " + Convert.ToString(value));
```

### UO.ObjAtLayer

[Parameters, result and all scenarios](EN-API-UO-ObjAtLayer)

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
