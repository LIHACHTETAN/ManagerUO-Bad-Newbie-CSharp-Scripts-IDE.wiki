[Українська](UO-Topic-character) · [Русский](RU-UO-Topic-character) · [English](EN-UO-Topic-character) · [Deutsch](DE-UO-Topic-character) · [Français](FR-UO-Topic-character) · [Italiano](IT-UO-Topic-character) · [Español](ES-UO-Topic-character) · [繁體中文](ZH-TW-UO-Topic-character) · [日本語](JA-UO-Topic-character) · [한국어](KO-UO-Topic-character)

# характер

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Стан свого персонажа, характеристики, опору та екіпірування. Для конкретної сутності використовуйте перевантаження із serial, якщо вона є у картці команди.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Identity | [UO.Self](API-UO-Self) · [UO.GetSerial](API-UO-GetSerial) · [UO.GetName](API-UO-GetName) · [UO.GetTitle](API-UO-GetTitle) · [UO.GetSex](API-UO-GetSex) · [UO.GetRace](API-UO-GetRace) |
| Stats | [UO.HP](API-UO-HP) · [UO.MaxHP](API-UO-MaxHP) · [UO.Mana](API-UO-Mana) · [UO.MaxMana](API-UO-MaxMana) · [UO.Stamina](API-UO-Stamina) · [UO.MaxStamina](API-UO-MaxStamina) · UO.Str · [UO.Dex](API-UO-Dex) · [UO.Int](API-UO-Int) · [UO.Weight](API-UO-Weight) · [UO.MaxWeight](API-UO-MaxWeight) · [UO.Luck](API-UO-Luck) · [UO.GetStatLockState](API-UO-GetStatLockState) · [UO.SetStatLockState](API-UO-SetStatLockState) |
| Status | [UO.Alive](API-UO-Alive) · [UO.Dead](API-UO-Dead) · [UO.Hidden](API-UO-Hidden) · [UO.Poisoned](API-UO-Poisoned) · [UO.Frozen](API-UO-Frozen) · [UO.Paralyzed](API-UO-Paralyzed) · [UO.Flying](API-UO-Flying) · [UO.WarMode](API-UO-WarMode) · [UO.IsYellowHits](API-UO-IsYellowHits) |
| Resists | [UO.PhysicalResist](API-UO-PhysicalResist) · [UO.GetPhysicalResist](API-UO-GetPhysicalResist) · [UO.ResistPhysical](API-UO-ResistPhysical) · [UO.GetResistPhysical](API-UO-GetResistPhysical) · [UO.FireResist](API-UO-FireResist) · [UO.GetFireResist](API-UO-GetFireResist) · [UO.ResistFire](API-UO-ResistFire) · [UO.GetResistFire](API-UO-GetResistFire) · [UO.ColdResist](API-UO-ColdResist) · [UO.GetColdResist](API-UO-GetColdResist) · [UO.ResistCold](API-UO-ResistCold) · [UO.GetResistCold](API-UO-GetResistCold) · [UO.PoisonResist](API-UO-PoisonResist) · [UO.GetPoisonResist](API-UO-GetPoisonResist) · [UO.ResistPoison](API-UO-ResistPoison) · [UO.GetResistPoison](API-UO-GetResistPoison) · [UO.EnergyResist](API-UO-EnergyResist) · [UO.GetEnergyResist](API-UO-GetEnergyResist) · [UO.ResistEnergy](API-UO-ResistEnergy) · [UO.GetResistEnergy](API-UO-GetResistEnergy) · [UO.GetResist](API-UO-GetResist) |
| Шари символів | [UO.ObjAtLayer](API-UO-ObjAtLayer) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx) · [UO.GetLayer](API-UO-GetLayer) · [UO.GetEquipment](API-UO-GetEquipment) |
| Equipment | [UO.GetEquipment](API-UO-GetEquipment) · [UO.EquipItems](API-UO-EquipItems) · [UO.UnequipItems](API-UO-UnequipItems) · [UO.WearItem](API-UO-WearItem) |
| Dress / Undress | [UO.SetDress](API-UO-SetDress) · [UO.Dress](API-UO-Dress) · [UO.Undress](API-UO-Undress) · [UO.DressSavedSet](API-UO-DressSavedSet) |
| Arm / Disarm | [UO.SetArm](API-UO-SetArm) · [UO.Arm](API-UO-Arm) · [UO.Disarm](API-UO-Disarm) |
| Mount / Dismount | [UO.Mount](API-UO-Mount) · [UO.Dismount](API-UO-Dismount) |
| Paperdoll | [UO.UseSelfPaperdollScroll](API-UO-UseSelfPaperdollScroll) · [UO.UseOtherPaperdollScroll](API-UO-UseOtherPaperdollScroll) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Ідентичність

[UO.Self](API-UO-Self) · [UO.CharacterTitle](API-UO-CharacterTitle) · [UO.CharName](API-UO-CharName) · [UO.CharTitle](API-UO-CharTitle) · [UO.GetRace](API-UO-GetRace) · [UO.GetSex](API-UO-GetSex) · [UO.Race](API-UO-Race) · [UO.Sex](API-UO-Sex) · [UO.IsFemale](API-UO-IsFemale) · [UO.GetTitle](API-UO-GetTitle)

### статистика

[UO.Armor](API-UO-Armor) · [UO.GetArmor](API-UO-GetArmor) · [UO.HP](API-UO-HP) · [UO.GetHP](API-UO-GetHP) · [UO.Life](API-UO-Life) · [UO.GetLife](API-UO-GetLife) · [UO.MaxHP](API-UO-MaxHP) · [UO.GetMaxHP](API-UO-GetMaxHP) · [UO.MaxLife](API-UO-MaxLife) · [UO.GetMaxLife](API-UO-GetMaxLife) · [UO.Mana](API-UO-Mana) · [UO.GetMana](API-UO-GetMana) · [UO.MaxMana](API-UO-MaxMana) · [UO.GetMaxMana](API-UO-GetMaxMana) · [UO.Stam](API-UO-Stam) · [UO.GetStam](API-UO-GetStam) · [UO.Stamina](API-UO-Stamina) · [UO.GetStamina](API-UO-GetStamina) · [UO.MaxStam](API-UO-MaxStam) · [UO.GetMaxStam](API-UO-GetMaxStam) · [UO.MaxStamina](API-UO-MaxStamina) · [UO.GetMaxStamina](API-UO-GetMaxStamina) · UO.Str · [UO.GetStr](API-UO-GetStr) · [UO.Strength](API-UO-Strength) · [UO.GetStrength](API-UO-GetStrength) · [UO.Dex](API-UO-Dex) · [UO.GetDex](API-UO-GetDex) · [UO.Dexterity](API-UO-Dexterity) · [UO.GetDexterity](API-UO-GetDexterity) · [UO.Int](API-UO-Int) · [UO.GetInt](API-UO-GetInt) · [UO.Intelligence](API-UO-Intelligence) · [UO.GetIntelligence](API-UO-GetIntelligence) · [UO.Weight](API-UO-Weight) · [UO.GetWeight](API-UO-GetWeight) · [UO.MaxWeight](API-UO-MaxWeight) · [UO.GetMaxWeight](API-UO-GetMaxWeight) · [UO.Luck](API-UO-Luck) · [UO.GetLuck](API-UO-GetLuck) · [UO.Gold](API-UO-Gold) · [UO.GetGold](API-UO-GetGold) · [UO.GetStatLockState](API-UO-GetStatLockState) · [UO.SetStatLockState](API-UO-SetStatLockState) · [UO.SetStatState](API-UO-SetStatState) · [UO.RequestStats](API-UO-RequestStats) · [UO.GetStatus](API-UO-GetStatus) · [UO.GetPlayerStatusText](API-UO-GetPlayerStatusText) · [UO.LastStatus](API-UO-LastStatus) · [UO.LastStatusX](API-UO-LastStatusX) · [UO.LastStatusY](API-UO-LastStatusY) · [UO.GetARStatus](API-UO-GetARStatus) · [UO.SetARStatus](API-UO-SetARStatus) · [UO.SetARExtParams](API-UO-SetARExtParams)

### Статус

[UO.Alive](API-UO-Alive) · [UO.GetAlive](API-UO-GetAlive) · [UO.IsAlive](API-UO-IsAlive) · [UO.Dead](API-UO-Dead) · [UO.GetDead](API-UO-GetDead) · [UO.IsDead](API-UO-IsDead) · [UO.Hidden](API-UO-Hidden) · [UO.GetHidden](API-UO-GetHidden) · [UO.IsHidden](API-UO-IsHidden) · [UO.Poison](API-UO-Poison) · [UO.Poisoned](API-UO-Poisoned) · [UO.GetPoisoned](API-UO-GetPoisoned) · [UO.IsPoisoned](API-UO-IsPoisoned) · [UO.Frozen](API-UO-Frozen) · [UO.GetFrozen](API-UO-GetFrozen) · [UO.IsFrozen](API-UO-IsFrozen) · [UO.Paralyzed](API-UO-Paralyzed) · [UO.GetParalisa](API-UO-GetParalisa) · [UO.GetParalysed](API-UO-GetParalysed) · [UO.GetParalyzed](API-UO-GetParalyzed) · [UO.IsParalysed](API-UO-IsParalysed) · [UO.IsParalyzed](API-UO-IsParalyzed) · [UO.Flying](API-UO-Flying) · [UO.GetFlying](API-UO-GetFlying) · [UO.IsFlying](API-UO-IsFlying) · [UO.ToggleFly](API-UO-ToggleFly) · [UO.GetYellowBar](API-UO-GetYellowBar) · [UO.IsYellowHits](API-UO-IsYellowHits) · [UO.TicksDead](API-UO-TicksDead)

### Чинить опір

[UO.PhysicalResist](API-UO-PhysicalResist) · [UO.GetPhysicalResist](API-UO-GetPhysicalResist) · [UO.ResistPhysical](API-UO-ResistPhysical) · [UO.GetResistPhysical](API-UO-GetResistPhysical) · [UO.FireResist](API-UO-FireResist) · [UO.GetFireResist](API-UO-GetFireResist) · [UO.ResistFire](API-UO-ResistFire) · [UO.GetResistFire](API-UO-GetResistFire) · [UO.ColdResist](API-UO-ColdResist) · [UO.GetColdResist](API-UO-GetColdResist) · [UO.ResistCold](API-UO-ResistCold) · [UO.GetResistCold](API-UO-GetResistCold) · [UO.PoisonResist](API-UO-PoisonResist) · [UO.GetPoisonResist](API-UO-GetPoisonResist) · [UO.ResistPoison](API-UO-ResistPoison) · [UO.GetResistPoison](API-UO-GetResistPoison) · [UO.EnergyResist](API-UO-EnergyResist) · [UO.GetEnergyResist](API-UO-GetEnergyResist) · [UO.ResistEnergy](API-UO-ResistEnergy) · [UO.GetResistEnergy](API-UO-GetResistEnergy) · [UO.GetResist](API-UO-GetResist)

### Обладнання

[UO.GetEquipment](API-UO-GetEquipment) · [UO.ObjAtLayer](API-UO-ObjAtLayer) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx) · [UO.Equip](API-UO-Equip) · [UO.EquipT](API-UO-EquipT) · [UO.EquipItems](API-UO-EquipItems) · [UO.Unequip](API-UO-Unequip) · [UO.UnequipItems](API-UO-UnequipItems) · [UO.WearItem](API-UO-WearItem) · [UO.EquipLastWeapon](API-UO-EquipLastWeapon) · [UO.RemoveEarrings](API-UO-RemoveEarrings) · [UO.RemoveHat](API-UO-RemoveHat) · [UO.RemoveNeckless](API-UO-RemoveNeckless) · [UO.RemoveRing](API-UO-RemoveRing)

### Dress / Undress

[UO.Dress](API-UO-Dress) · [UO.Undress](API-UO-Undress) · [UO.SetDress](API-UO-SetDress) · [UO.UnsetDress](API-UO-UnsetDress) · [UO.DressSavedSet](API-UO-DressSavedSet) · [UO.EquipDressSet](API-UO-EquipDressSet) · [UO.DressSpeed](API-UO-DressSpeed) · [UO.SetDressSpeed](API-UO-SetDressSpeed)

### Arm / Disarm

[UO.Arm](API-UO-Arm) · [UO.Disarm](API-UO-Disarm) · [UO.SetArm](API-UO-SetArm) · [UO.UnsetArm](API-UO-UnsetArm)

### Mount / Dismount

[UO.Mount](API-UO-Mount) · [UO.Dismount](API-UO-Dismount)

### Папердолл

[UO.UseSelfPaperdollScroll](API-UO-UseSelfPaperdollScroll) · [UO.UseOtherPaperdollScroll](API-UO-UseOtherPaperdollScroll)

### Шари символів

[Всі шари: призначення, значення та приклади](Constants-and-Special-Values#character-layers). Номер шару, serial одягненого предмета та його graphic – різні значення.

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.HP

[Параметри, результат та всі сценарії](API-UO-HP)

```csharp
var value = UO.HP();
UO.Print("HP: " + Convert.ToString(value));
```

### UO.ObjAtLayer

[Параметри, результат та всі сценарії](API-UO-ObjAtLayer)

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
