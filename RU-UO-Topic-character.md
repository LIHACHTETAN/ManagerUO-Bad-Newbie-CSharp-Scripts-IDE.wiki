[Українська](UO-Topic-character) · [Русский](RU-UO-Topic-character) · [English](EN-UO-Topic-character) · [Deutsch](DE-UO-Topic-character) · [Français](FR-UO-Topic-character) · [Italiano](IT-UO-Topic-character) · [Español](ES-UO-Topic-character) · [繁體中文](ZH-TW-UO-Topic-character) · [日本語](JA-UO-Topic-character) · [한국어](KO-UO-Topic-character)

# Характер

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Состояние своего персонажа, характеристики, сопротивления и экипировка. Для конкретной сущности используйте перегрузку с serial, если она есть в карточке команды.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Identity | [UO.Self](RU-API-UO-Self) · [UO.GetSerial](RU-API-UO-GetSerial) · [UO.GetName](RU-API-UO-GetName) · [UO.GetTitle](RU-API-UO-GetTitle) · [UO.GetSex](RU-API-UO-GetSex) · [UO.GetRace](RU-API-UO-GetRace) |
| Stats | [UO.HP](RU-API-UO-HP) · [UO.MaxHP](RU-API-UO-MaxHP) · [UO.Mana](RU-API-UO-Mana) · [UO.MaxMana](RU-API-UO-MaxMana) · [UO.Stamina](RU-API-UO-Stamina) · [UO.MaxStamina](RU-API-UO-MaxStamina) · UO.Str · [UO.Dex](RU-API-UO-Dex) · [UO.Int](RU-API-UO-Int) · [UO.Weight](RU-API-UO-Weight) · [UO.MaxWeight](RU-API-UO-MaxWeight) · [UO.Luck](RU-API-UO-Luck) · [UO.GetStatLockState](RU-API-UO-GetStatLockState) · [UO.SetStatLockState](RU-API-UO-SetStatLockState) |
| Status | [UO.Alive](RU-API-UO-Alive) · [UO.Dead](RU-API-UO-Dead) · [UO.Hidden](RU-API-UO-Hidden) · [UO.Poisoned](RU-API-UO-Poisoned) · [UO.Frozen](RU-API-UO-Frozen) · [UO.Paralyzed](RU-API-UO-Paralyzed) · [UO.Flying](RU-API-UO-Flying) · [UO.WarMode](RU-API-UO-WarMode) · [UO.IsYellowHits](RU-API-UO-IsYellowHits) |
| Resists | [UO.PhysicalResist](RU-API-UO-PhysicalResist) · [UO.GetPhysicalResist](RU-API-UO-GetPhysicalResist) · [UO.ResistPhysical](RU-API-UO-ResistPhysical) · [UO.GetResistPhysical](RU-API-UO-GetResistPhysical) · [UO.FireResist](RU-API-UO-FireResist) · [UO.GetFireResist](RU-API-UO-GetFireResist) · [UO.ResistFire](RU-API-UO-ResistFire) · [UO.GetResistFire](RU-API-UO-GetResistFire) · [UO.ColdResist](RU-API-UO-ColdResist) · [UO.GetColdResist](RU-API-UO-GetColdResist) · [UO.ResistCold](RU-API-UO-ResistCold) · [UO.GetResistCold](RU-API-UO-GetResistCold) · [UO.PoisonResist](RU-API-UO-PoisonResist) · [UO.GetPoisonResist](RU-API-UO-GetPoisonResist) · [UO.ResistPoison](RU-API-UO-ResistPoison) · [UO.GetResistPoison](RU-API-UO-GetResistPoison) · [UO.EnergyResist](RU-API-UO-EnergyResist) · [UO.GetEnergyResist](RU-API-UO-GetEnergyResist) · [UO.ResistEnergy](RU-API-UO-ResistEnergy) · [UO.GetResistEnergy](RU-API-UO-GetResistEnergy) · [UO.GetResist](RU-API-UO-GetResist) |
| Слои персонажей | [UO.ObjAtLayer](RU-API-UO-ObjAtLayer) · [UO.ObjAtLayerEx](RU-API-UO-ObjAtLayerEx) · [UO.GetLayer](RU-API-UO-GetLayer) · [UO.GetEquipment](RU-API-UO-GetEquipment) |
| Equipment | [UO.GetEquipment](RU-API-UO-GetEquipment) · [UO.EquipItems](RU-API-UO-EquipItems) · [UO.UnequipItems](RU-API-UO-UnequipItems) · [UO.WearItem](RU-API-UO-WearItem) |
| Dress / Undress | [UO.SetDress](RU-API-UO-SetDress) · [UO.Dress](RU-API-UO-Dress) · [UO.Undress](RU-API-UO-Undress) · [UO.DressSavedSet](RU-API-UO-DressSavedSet) |
| Arm / Disarm | [UO.SetArm](RU-API-UO-SetArm) · [UO.Arm](RU-API-UO-Arm) · [UO.Disarm](RU-API-UO-Disarm) |
| Mount / Dismount | [UO.Mount](RU-API-UO-Mount) · [UO.Dismount](RU-API-UO-Dismount) |
| Paperdoll | [UO.UseSelfPaperdollScroll](RU-API-UO-UseSelfPaperdollScroll) · [UO.UseOtherPaperdollScroll](RU-API-UO-UseOtherPaperdollScroll) |

<a id="все-команды-темы"></a>
## Все команды темы

### Личность

[UO.Self](RU-API-UO-Self) · [UO.CharacterTitle](RU-API-UO-CharacterTitle) · [UO.CharName](RU-API-UO-CharName) · [UO.CharTitle](RU-API-UO-CharTitle) · [UO.GetRace](RU-API-UO-GetRace) · [UO.GetSex](RU-API-UO-GetSex) · [UO.Race](RU-API-UO-Race) · [UO.Sex](RU-API-UO-Sex) · [UO.IsFemale](RU-API-UO-IsFemale) · [UO.GetTitle](RU-API-UO-GetTitle)

### Статистика

[UO.Armor](RU-API-UO-Armor) · [UO.GetArmor](RU-API-UO-GetArmor) · [UO.HP](RU-API-UO-HP) · [UO.GetHP](RU-API-UO-GetHP) · [UO.Life](RU-API-UO-Life) · [UO.GetLife](RU-API-UO-GetLife) · [UO.MaxHP](RU-API-UO-MaxHP) · [UO.GetMaxHP](RU-API-UO-GetMaxHP) · [UO.MaxLife](RU-API-UO-MaxLife) · [UO.GetMaxLife](RU-API-UO-GetMaxLife) · [UO.Mana](RU-API-UO-Mana) · [UO.GetMana](RU-API-UO-GetMana) · [UO.MaxMana](RU-API-UO-MaxMana) · [UO.GetMaxMana](RU-API-UO-GetMaxMana) · [UO.Stam](RU-API-UO-Stam) · [UO.GetStam](RU-API-UO-GetStam) · [UO.Stamina](RU-API-UO-Stamina) · [UO.GetStamina](RU-API-UO-GetStamina) · [UO.MaxStam](RU-API-UO-MaxStam) · [UO.GetMaxStam](RU-API-UO-GetMaxStam) · [UO.MaxStamina](RU-API-UO-MaxStamina) · [UO.GetMaxStamina](RU-API-UO-GetMaxStamina) · UO.Str · [UO.GetStr](RU-API-UO-GetStr) · [UO.Strength](RU-API-UO-Strength) · [UO.GetStrength](RU-API-UO-GetStrength) · [UO.Dex](RU-API-UO-Dex) · [UO.GetDex](RU-API-UO-GetDex) · [UO.Dexterity](RU-API-UO-Dexterity) · [UO.GetDexterity](RU-API-UO-GetDexterity) · [UO.Int](RU-API-UO-Int) · [UO.GetInt](RU-API-UO-GetInt) · [UO.Intelligence](RU-API-UO-Intelligence) · [UO.GetIntelligence](RU-API-UO-GetIntelligence) · [UO.Weight](RU-API-UO-Weight) · [UO.GetWeight](RU-API-UO-GetWeight) · [UO.MaxWeight](RU-API-UO-MaxWeight) · [UO.GetMaxWeight](RU-API-UO-GetMaxWeight) · [UO.Luck](RU-API-UO-Luck) · [UO.GetLuck](RU-API-UO-GetLuck) · [UO.Gold](RU-API-UO-Gold) · [UO.GetGold](RU-API-UO-GetGold) · [UO.GetStatLockState](RU-API-UO-GetStatLockState) · [UO.SetStatLockState](RU-API-UO-SetStatLockState) · [UO.SetStatState](RU-API-UO-SetStatState) · [UO.RequestStats](RU-API-UO-RequestStats) · [UO.GetStatus](RU-API-UO-GetStatus) · [UO.GetPlayerStatusText](RU-API-UO-GetPlayerStatusText) · [UO.LastStatus](RU-API-UO-LastStatus) · [UO.LastStatusX](RU-API-UO-LastStatusX) · [UO.LastStatusY](RU-API-UO-LastStatusY) · [UO.GetARStatus](RU-API-UO-GetARStatus) · [UO.SetARStatus](RU-API-UO-SetARStatus) · [UO.SetARExtParams](RU-API-UO-SetARExtParams)

### Статус

[UO.Alive](RU-API-UO-Alive) · [UO.GetAlive](RU-API-UO-GetAlive) · [UO.IsAlive](RU-API-UO-IsAlive) · [UO.Dead](RU-API-UO-Dead) · [UO.GetDead](RU-API-UO-GetDead) · [UO.IsDead](RU-API-UO-IsDead) · [UO.Hidden](RU-API-UO-Hidden) · [UO.GetHidden](RU-API-UO-GetHidden) · [UO.IsHidden](RU-API-UO-IsHidden) · [UO.Poison](RU-API-UO-Poison) · [UO.Poisoned](RU-API-UO-Poisoned) · [UO.GetPoisoned](RU-API-UO-GetPoisoned) · [UO.IsPoisoned](RU-API-UO-IsPoisoned) · [UO.Frozen](RU-API-UO-Frozen) · [UO.GetFrozen](RU-API-UO-GetFrozen) · [UO.IsFrozen](RU-API-UO-IsFrozen) · [UO.Paralyzed](RU-API-UO-Paralyzed) · [UO.GetParalisa](RU-API-UO-GetParalisa) · [UO.GetParalysed](RU-API-UO-GetParalysed) · [UO.GetParalyzed](RU-API-UO-GetParalyzed) · [UO.IsParalysed](RU-API-UO-IsParalysed) · [UO.IsParalyzed](RU-API-UO-IsParalyzed) · [UO.Flying](RU-API-UO-Flying) · [UO.GetFlying](RU-API-UO-GetFlying) · [UO.IsFlying](RU-API-UO-IsFlying) · [UO.ToggleFly](RU-API-UO-ToggleFly) · [UO.GetYellowBar](RU-API-UO-GetYellowBar) · [UO.IsYellowHits](RU-API-UO-IsYellowHits) · [UO.TicksDead](RU-API-UO-TicksDead)

### Сопротивляется

[UO.PhysicalResist](RU-API-UO-PhysicalResist) · [UO.GetPhysicalResist](RU-API-UO-GetPhysicalResist) · [UO.ResistPhysical](RU-API-UO-ResistPhysical) · [UO.GetResistPhysical](RU-API-UO-GetResistPhysical) · [UO.FireResist](RU-API-UO-FireResist) · [UO.GetFireResist](RU-API-UO-GetFireResist) · [UO.ResistFire](RU-API-UO-ResistFire) · [UO.GetResistFire](RU-API-UO-GetResistFire) · [UO.ColdResist](RU-API-UO-ColdResist) · [UO.GetColdResist](RU-API-UO-GetColdResist) · [UO.ResistCold](RU-API-UO-ResistCold) · [UO.GetResistCold](RU-API-UO-GetResistCold) · [UO.PoisonResist](RU-API-UO-PoisonResist) · [UO.GetPoisonResist](RU-API-UO-GetPoisonResist) · [UO.ResistPoison](RU-API-UO-ResistPoison) · [UO.GetResistPoison](RU-API-UO-GetResistPoison) · [UO.EnergyResist](RU-API-UO-EnergyResist) · [UO.GetEnergyResist](RU-API-UO-GetEnergyResist) · [UO.ResistEnergy](RU-API-UO-ResistEnergy) · [UO.GetResistEnergy](RU-API-UO-GetResistEnergy) · [UO.GetResist](RU-API-UO-GetResist)

### Оборудование

[UO.GetEquipment](RU-API-UO-GetEquipment) · [UO.ObjAtLayer](RU-API-UO-ObjAtLayer) · [UO.ObjAtLayerEx](RU-API-UO-ObjAtLayerEx) · [UO.Equip](RU-API-UO-Equip) · [UO.EquipT](RU-API-UO-EquipT) · [UO.EquipItems](RU-API-UO-EquipItems) · [UO.Unequip](RU-API-UO-Unequip) · [UO.UnequipItems](RU-API-UO-UnequipItems) · [UO.WearItem](RU-API-UO-WearItem) · [UO.EquipLastWeapon](RU-API-UO-EquipLastWeapon) · [UO.RemoveEarrings](RU-API-UO-RemoveEarrings) · [UO.RemoveHat](RU-API-UO-RemoveHat) · [UO.RemoveNeckless](RU-API-UO-RemoveNeckless) · [UO.RemoveRing](RU-API-UO-RemoveRing)

### Dress / Undress

[UO.Dress](RU-API-UO-Dress) · [UO.Undress](RU-API-UO-Undress) · [UO.SetDress](RU-API-UO-SetDress) · [UO.UnsetDress](RU-API-UO-UnsetDress) · [UO.DressSavedSet](RU-API-UO-DressSavedSet) · [UO.EquipDressSet](RU-API-UO-EquipDressSet) · [UO.DressSpeed](RU-API-UO-DressSpeed) · [UO.SetDressSpeed](RU-API-UO-SetDressSpeed)

### Arm / Disarm

[UO.Arm](RU-API-UO-Arm) · [UO.Disarm](RU-API-UO-Disarm) · [UO.SetArm](RU-API-UO-SetArm) · [UO.UnsetArm](RU-API-UO-UnsetArm)

### Mount / Dismount

[UO.Mount](RU-API-UO-Mount) · [UO.Dismount](RU-API-UO-Dismount)

### Бумажная кукла

[UO.UseSelfPaperdollScroll](RU-API-UO-UseSelfPaperdollScroll) · [UO.UseOtherPaperdollScroll](RU-API-UO-UseOtherPaperdollScroll)

### Слои персонажей

[Все слои: назначение, значения и примеры](RU-Constants-and-Special-Values#character-layers). Номер слоя, serial надетого предмета и его graphic — разные значения.

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.HP

[Параметры, результат и все сценарии](RU-API-UO-HP)

```csharp
var value = UO.HP();
UO.Print("HP: " + Convert.ToString(value));
```

### UO.ObjAtLayer

[Параметры, результат и все сценарии](RU-API-UO-ObjAtLayer)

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
