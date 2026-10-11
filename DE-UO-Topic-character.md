[Українська](UO-Topic-character) · [Русский](RU-UO-Topic-character) · [English](EN-UO-Topic-character) · [Deutsch](DE-UO-Topic-character) · [Français](FR-UO-Topic-character) · [Italiano](IT-UO-Topic-character) · [Español](ES-UO-Topic-character) · [繁體中文](ZH-TW-UO-Topic-character) · [日本語](JA-UO-Topic-character) · [한국어](KO-UO-Topic-character)

# Charakter

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Der Zustand Ihres Charakters, Ihrer Eigenschaften, Widerstände und Ihrer Ausrüstung. Verwenden Sie für eine bestimmte Entität eine Überladung mit serial, wenn diese in der Befehlskarte enthalten ist.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Identity | [UO.Self](DE-API-UO-Self) · [UO.GetSerial](DE-API-UO-GetSerial) · [UO.GetName](DE-API-UO-GetName) · [UO.GetTitle](DE-API-UO-GetTitle) · [UO.GetSex](DE-API-UO-GetSex) · [UO.GetRace](DE-API-UO-GetRace) |
| Stats | [UO.HP](DE-API-UO-HP) · [UO.MaxHP](DE-API-UO-MaxHP) · [UO.Mana](DE-API-UO-Mana) · [UO.MaxMana](DE-API-UO-MaxMana) · [UO.Stamina](DE-API-UO-Stamina) · [UO.MaxStamina](DE-API-UO-MaxStamina) · UO.Str · [UO.Dex](DE-API-UO-Dex) · [UO.Int](DE-API-UO-Int) · [UO.Weight](DE-API-UO-Weight) · [UO.MaxWeight](DE-API-UO-MaxWeight) · [UO.Luck](DE-API-UO-Luck) · [UO.GetStatLockState](DE-API-UO-GetStatLockState) · [UO.SetStatLockState](DE-API-UO-SetStatLockState) |
| Status | [UO.Alive](DE-API-UO-Alive) · [UO.Dead](DE-API-UO-Dead) · [UO.Hidden](DE-API-UO-Hidden) · [UO.Poisoned](DE-API-UO-Poisoned) · [UO.Frozen](DE-API-UO-Frozen) · [UO.Paralyzed](DE-API-UO-Paralyzed) · [UO.Flying](DE-API-UO-Flying) · [UO.WarMode](DE-API-UO-WarMode) · [UO.IsYellowHits](DE-API-UO-IsYellowHits) |
| Resists | [UO.PhysicalResist](DE-API-UO-PhysicalResist) · [UO.GetPhysicalResist](DE-API-UO-GetPhysicalResist) · [UO.ResistPhysical](DE-API-UO-ResistPhysical) · [UO.GetResistPhysical](DE-API-UO-GetResistPhysical) · [UO.FireResist](DE-API-UO-FireResist) · [UO.GetFireResist](DE-API-UO-GetFireResist) · [UO.ResistFire](DE-API-UO-ResistFire) · [UO.GetResistFire](DE-API-UO-GetResistFire) · [UO.ColdResist](DE-API-UO-ColdResist) · [UO.GetColdResist](DE-API-UO-GetColdResist) · [UO.ResistCold](DE-API-UO-ResistCold) · [UO.GetResistCold](DE-API-UO-GetResistCold) · [UO.PoisonResist](DE-API-UO-PoisonResist) · [UO.GetPoisonResist](DE-API-UO-GetPoisonResist) · [UO.ResistPoison](DE-API-UO-ResistPoison) · [UO.GetResistPoison](DE-API-UO-GetResistPoison) · [UO.EnergyResist](DE-API-UO-EnergyResist) · [UO.GetEnergyResist](DE-API-UO-GetEnergyResist) · [UO.ResistEnergy](DE-API-UO-ResistEnergy) · [UO.GetResistEnergy](DE-API-UO-GetResistEnergy) · [UO.GetResist](DE-API-UO-GetResist) |
| Zeichenebenen | [UO.ObjAtLayer](DE-API-UO-ObjAtLayer) · [UO.ObjAtLayerEx](DE-API-UO-ObjAtLayerEx) · [UO.GetLayer](DE-API-UO-GetLayer) · [UO.GetEquipment](DE-API-UO-GetEquipment) |
| Equipment | [UO.GetEquipment](DE-API-UO-GetEquipment) · [UO.EquipItems](DE-API-UO-EquipItems) · [UO.UnequipItems](DE-API-UO-UnequipItems) · [UO.WearItem](DE-API-UO-WearItem) |
| Dress / Undress | [UO.SetDress](DE-API-UO-SetDress) · [UO.Dress](DE-API-UO-Dress) · [UO.Undress](DE-API-UO-Undress) · [UO.DressSavedSet](DE-API-UO-DressSavedSet) |
| Arm / Disarm | [UO.SetArm](DE-API-UO-SetArm) · [UO.Arm](DE-API-UO-Arm) · [UO.Disarm](DE-API-UO-Disarm) |
| Mount / Dismount | [UO.Mount](DE-API-UO-Mount) · [UO.Dismount](DE-API-UO-Dismount) |
| Paperdoll | [UO.UseSelfPaperdollScroll](DE-API-UO-UseSelfPaperdollScroll) · [UO.UseOtherPaperdollScroll](DE-API-UO-UseOtherPaperdollScroll) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Identität

[UO.Self](DE-API-UO-Self) · [UO.CharacterTitle](DE-API-UO-CharacterTitle) · [UO.CharName](DE-API-UO-CharName) · [UO.CharTitle](DE-API-UO-CharTitle) · [UO.GetRace](DE-API-UO-GetRace) · [UO.GetSex](DE-API-UO-GetSex) · [UO.Race](DE-API-UO-Race) · [UO.Sex](DE-API-UO-Sex) · [UO.IsFemale](DE-API-UO-IsFemale) · [UO.GetTitle](DE-API-UO-GetTitle)

### Statistiken

[UO.Armor](DE-API-UO-Armor) · [UO.GetArmor](DE-API-UO-GetArmor) · [UO.HP](DE-API-UO-HP) · [UO.GetHP](DE-API-UO-GetHP) · [UO.Life](DE-API-UO-Life) · [UO.GetLife](DE-API-UO-GetLife) · [UO.MaxHP](DE-API-UO-MaxHP) · [UO.GetMaxHP](DE-API-UO-GetMaxHP) · [UO.MaxLife](DE-API-UO-MaxLife) · [UO.GetMaxLife](DE-API-UO-GetMaxLife) · [UO.Mana](DE-API-UO-Mana) · [UO.GetMana](DE-API-UO-GetMana) · [UO.MaxMana](DE-API-UO-MaxMana) · [UO.GetMaxMana](DE-API-UO-GetMaxMana) · [UO.Stam](DE-API-UO-Stam) · [UO.GetStam](DE-API-UO-GetStam) · [UO.Stamina](DE-API-UO-Stamina) · [UO.GetStamina](DE-API-UO-GetStamina) · [UO.MaxStam](DE-API-UO-MaxStam) · [UO.GetMaxStam](DE-API-UO-GetMaxStam) · [UO.MaxStamina](DE-API-UO-MaxStamina) · [UO.GetMaxStamina](DE-API-UO-GetMaxStamina) · UO.Str · [UO.GetStr](DE-API-UO-GetStr) · [UO.Strength](DE-API-UO-Strength) · [UO.GetStrength](DE-API-UO-GetStrength) · [UO.Dex](DE-API-UO-Dex) · [UO.GetDex](DE-API-UO-GetDex) · [UO.Dexterity](DE-API-UO-Dexterity) · [UO.GetDexterity](DE-API-UO-GetDexterity) · [UO.Int](DE-API-UO-Int) · [UO.GetInt](DE-API-UO-GetInt) · [UO.Intelligence](DE-API-UO-Intelligence) · [UO.GetIntelligence](DE-API-UO-GetIntelligence) · [UO.Weight](DE-API-UO-Weight) · [UO.GetWeight](DE-API-UO-GetWeight) · [UO.MaxWeight](DE-API-UO-MaxWeight) · [UO.GetMaxWeight](DE-API-UO-GetMaxWeight) · [UO.Luck](DE-API-UO-Luck) · [UO.GetLuck](DE-API-UO-GetLuck) · [UO.Gold](DE-API-UO-Gold) · [UO.GetGold](DE-API-UO-GetGold) · [UO.GetStatLockState](DE-API-UO-GetStatLockState) · [UO.SetStatLockState](DE-API-UO-SetStatLockState) · [UO.SetStatState](DE-API-UO-SetStatState) · [UO.RequestStats](DE-API-UO-RequestStats) · [UO.GetStatus](DE-API-UO-GetStatus) · [UO.GetPlayerStatusText](DE-API-UO-GetPlayerStatusText) · [UO.LastStatus](DE-API-UO-LastStatus) · [UO.LastStatusX](DE-API-UO-LastStatusX) · [UO.LastStatusY](DE-API-UO-LastStatusY) · [UO.GetARStatus](DE-API-UO-GetARStatus) · [UO.SetARStatus](DE-API-UO-SetARStatus) · [UO.SetARExtParams](DE-API-UO-SetARExtParams)

### Status

[UO.Alive](DE-API-UO-Alive) · [UO.GetAlive](DE-API-UO-GetAlive) · [UO.IsAlive](DE-API-UO-IsAlive) · [UO.Dead](DE-API-UO-Dead) · [UO.GetDead](DE-API-UO-GetDead) · [UO.IsDead](DE-API-UO-IsDead) · [UO.Hidden](DE-API-UO-Hidden) · [UO.GetHidden](DE-API-UO-GetHidden) · [UO.IsHidden](DE-API-UO-IsHidden) · [UO.Poison](DE-API-UO-Poison) · [UO.Poisoned](DE-API-UO-Poisoned) · [UO.GetPoisoned](DE-API-UO-GetPoisoned) · [UO.IsPoisoned](DE-API-UO-IsPoisoned) · [UO.Frozen](DE-API-UO-Frozen) · [UO.GetFrozen](DE-API-UO-GetFrozen) · [UO.IsFrozen](DE-API-UO-IsFrozen) · [UO.Paralyzed](DE-API-UO-Paralyzed) · [UO.GetParalisa](DE-API-UO-GetParalisa) · [UO.GetParalysed](DE-API-UO-GetParalysed) · [UO.GetParalyzed](DE-API-UO-GetParalyzed) · [UO.IsParalysed](DE-API-UO-IsParalysed) · [UO.IsParalyzed](DE-API-UO-IsParalyzed) · [UO.Flying](DE-API-UO-Flying) · [UO.GetFlying](DE-API-UO-GetFlying) · [UO.IsFlying](DE-API-UO-IsFlying) · [UO.ToggleFly](DE-API-UO-ToggleFly) · [UO.GetYellowBar](DE-API-UO-GetYellowBar) · [UO.IsYellowHits](DE-API-UO-IsYellowHits) · [UO.TicksDead](DE-API-UO-TicksDead)

### Widersteht

[UO.PhysicalResist](DE-API-UO-PhysicalResist) · [UO.GetPhysicalResist](DE-API-UO-GetPhysicalResist) · [UO.ResistPhysical](DE-API-UO-ResistPhysical) · [UO.GetResistPhysical](DE-API-UO-GetResistPhysical) · [UO.FireResist](DE-API-UO-FireResist) · [UO.GetFireResist](DE-API-UO-GetFireResist) · [UO.ResistFire](DE-API-UO-ResistFire) · [UO.GetResistFire](DE-API-UO-GetResistFire) · [UO.ColdResist](DE-API-UO-ColdResist) · [UO.GetColdResist](DE-API-UO-GetColdResist) · [UO.ResistCold](DE-API-UO-ResistCold) · [UO.GetResistCold](DE-API-UO-GetResistCold) · [UO.PoisonResist](DE-API-UO-PoisonResist) · [UO.GetPoisonResist](DE-API-UO-GetPoisonResist) · [UO.ResistPoison](DE-API-UO-ResistPoison) · [UO.GetResistPoison](DE-API-UO-GetResistPoison) · [UO.EnergyResist](DE-API-UO-EnergyResist) · [UO.GetEnergyResist](DE-API-UO-GetEnergyResist) · [UO.ResistEnergy](DE-API-UO-ResistEnergy) · [UO.GetResistEnergy](DE-API-UO-GetResistEnergy) · [UO.GetResist](DE-API-UO-GetResist)

### Ausrüstung

[UO.GetEquipment](DE-API-UO-GetEquipment) · [UO.ObjAtLayer](DE-API-UO-ObjAtLayer) · [UO.ObjAtLayerEx](DE-API-UO-ObjAtLayerEx) · [UO.Equip](DE-API-UO-Equip) · [UO.EquipT](DE-API-UO-EquipT) · [UO.EquipItems](DE-API-UO-EquipItems) · [UO.Unequip](DE-API-UO-Unequip) · [UO.UnequipItems](DE-API-UO-UnequipItems) · [UO.WearItem](DE-API-UO-WearItem) · [UO.EquipLastWeapon](DE-API-UO-EquipLastWeapon) · [UO.RemoveEarrings](DE-API-UO-RemoveEarrings) · [UO.RemoveHat](DE-API-UO-RemoveHat) · [UO.RemoveNeckless](DE-API-UO-RemoveNeckless) · [UO.RemoveRing](DE-API-UO-RemoveRing)

### Dress / Undress

[UO.Dress](DE-API-UO-Dress) · [UO.Undress](DE-API-UO-Undress) · [UO.SetDress](DE-API-UO-SetDress) · [UO.UnsetDress](DE-API-UO-UnsetDress) · [UO.DressSavedSet](DE-API-UO-DressSavedSet) · [UO.EquipDressSet](DE-API-UO-EquipDressSet) · [UO.DressSpeed](DE-API-UO-DressSpeed) · [UO.SetDressSpeed](DE-API-UO-SetDressSpeed)

### Arm / Disarm

[UO.Arm](DE-API-UO-Arm) · [UO.Disarm](DE-API-UO-Disarm) · [UO.SetArm](DE-API-UO-SetArm) · [UO.UnsetArm](DE-API-UO-UnsetArm)

### Mount / Dismount

[UO.Mount](DE-API-UO-Mount) · [UO.Dismount](DE-API-UO-Dismount)

### Papierpuppe

[UO.UseSelfPaperdollScroll](DE-API-UO-UseSelfPaperdollScroll) · [UO.UseOtherPaperdollScroll](DE-API-UO-UseOtherPaperdollScroll)

### Charakterebenen

[Alle Ebenen: Zweck, Bedeutungen und Beispiele](DE-Constants-and-Special-Values#character-layers). Die Ebenennummer serial des ausgerüsteten Gegenstands und sein graphic sind unterschiedliche Werte.

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.HP

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-HP)

```csharp
var value = UO.HP();
UO.Print("HP: " + Convert.ToString(value));
```

### UO.ObjAtLayer

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-ObjAtLayer)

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
