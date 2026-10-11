[Українська](UO-Topic-character) · [Русский](RU-UO-Topic-character) · [English](EN-UO-Topic-character) · [Deutsch](DE-UO-Topic-character) · [Français](FR-UO-Topic-character) · [Italiano](IT-UO-Topic-character) · [Español](ES-UO-Topic-character) · [繁體中文](ZH-TW-UO-Topic-character) · [日本語](JA-UO-Topic-character) · [한국어](KO-UO-Topic-character)

# 성격

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

캐릭터의 상태, 특성, 저항 및 장비. 특정 엔터티의 경우 명령 카드에 serial가 포함된 오버로드를 사용하세요.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| Identity | [UO.Self](KO-API-UO-Self) · [UO.GetSerial](KO-API-UO-GetSerial) · [UO.GetName](KO-API-UO-GetName) · [UO.GetTitle](KO-API-UO-GetTitle) · [UO.GetSex](KO-API-UO-GetSex) · [UO.GetRace](KO-API-UO-GetRace) |
| Stats | [UO.HP](KO-API-UO-HP) · [UO.MaxHP](KO-API-UO-MaxHP) · [UO.Mana](KO-API-UO-Mana) · [UO.MaxMana](KO-API-UO-MaxMana) · [UO.Stamina](KO-API-UO-Stamina) · [UO.MaxStamina](KO-API-UO-MaxStamina) · UO.Str · [UO.Dex](KO-API-UO-Dex) · [UO.Int](KO-API-UO-Int) · [UO.Weight](KO-API-UO-Weight) · [UO.MaxWeight](KO-API-UO-MaxWeight) · [UO.Luck](KO-API-UO-Luck) · [UO.GetStatLockState](KO-API-UO-GetStatLockState) · [UO.SetStatLockState](KO-API-UO-SetStatLockState) |
| Status | [UO.Alive](KO-API-UO-Alive) · [UO.Dead](KO-API-UO-Dead) · [UO.Hidden](KO-API-UO-Hidden) · [UO.Poisoned](KO-API-UO-Poisoned) · [UO.Frozen](KO-API-UO-Frozen) · [UO.Paralyzed](KO-API-UO-Paralyzed) · [UO.Flying](KO-API-UO-Flying) · [UO.WarMode](KO-API-UO-WarMode) · [UO.IsYellowHits](KO-API-UO-IsYellowHits) |
| Resists | [UO.PhysicalResist](KO-API-UO-PhysicalResist) · [UO.GetPhysicalResist](KO-API-UO-GetPhysicalResist) · [UO.ResistPhysical](KO-API-UO-ResistPhysical) · [UO.GetResistPhysical](KO-API-UO-GetResistPhysical) · [UO.FireResist](KO-API-UO-FireResist) · [UO.GetFireResist](KO-API-UO-GetFireResist) · [UO.ResistFire](KO-API-UO-ResistFire) · [UO.GetResistFire](KO-API-UO-GetResistFire) · [UO.ColdResist](KO-API-UO-ColdResist) · [UO.GetColdResist](KO-API-UO-GetColdResist) · [UO.ResistCold](KO-API-UO-ResistCold) · [UO.GetResistCold](KO-API-UO-GetResistCold) · [UO.PoisonResist](KO-API-UO-PoisonResist) · [UO.GetPoisonResist](KO-API-UO-GetPoisonResist) · [UO.ResistPoison](KO-API-UO-ResistPoison) · [UO.GetResistPoison](KO-API-UO-GetResistPoison) · [UO.EnergyResist](KO-API-UO-EnergyResist) · [UO.GetEnergyResist](KO-API-UO-GetEnergyResist) · [UO.ResistEnergy](KO-API-UO-ResistEnergy) · [UO.GetResistEnergy](KO-API-UO-GetResistEnergy) · [UO.GetResist](KO-API-UO-GetResist) |
| 캐릭터 레이어 | [UO.ObjAtLayer](KO-API-UO-ObjAtLayer) · [UO.ObjAtLayerEx](KO-API-UO-ObjAtLayerEx) · [UO.GetLayer](KO-API-UO-GetLayer) · [UO.GetEquipment](KO-API-UO-GetEquipment) |
| Equipment | [UO.GetEquipment](KO-API-UO-GetEquipment) · [UO.EquipItems](KO-API-UO-EquipItems) · [UO.UnequipItems](KO-API-UO-UnequipItems) · [UO.WearItem](KO-API-UO-WearItem) |
| Dress / Undress | [UO.SetDress](KO-API-UO-SetDress) · [UO.Dress](KO-API-UO-Dress) · [UO.Undress](KO-API-UO-Undress) · [UO.DressSavedSet](KO-API-UO-DressSavedSet) |
| Arm / Disarm | [UO.SetArm](KO-API-UO-SetArm) · [UO.Arm](KO-API-UO-Arm) · [UO.Disarm](KO-API-UO-Disarm) |
| Mount / Dismount | [UO.Mount](KO-API-UO-Mount) · [UO.Dismount](KO-API-UO-Dismount) |
| Paperdoll | [UO.UseSelfPaperdollScroll](KO-API-UO-UseSelfPaperdollScroll) · [UO.UseOtherPaperdollScroll](KO-API-UO-UseOtherPaperdollScroll) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 신원

[UO.Self](KO-API-UO-Self) · [UO.CharacterTitle](KO-API-UO-CharacterTitle) · [UO.CharName](KO-API-UO-CharName) · [UO.CharTitle](KO-API-UO-CharTitle) · [UO.GetRace](KO-API-UO-GetRace) · [UO.GetSex](KO-API-UO-GetSex) · [UO.Race](KO-API-UO-Race) · [UO.Sex](KO-API-UO-Sex) · [UO.IsFemale](KO-API-UO-IsFemale) · [UO.GetTitle](KO-API-UO-GetTitle)

### 통계

[UO.Armor](KO-API-UO-Armor) · [UO.GetArmor](KO-API-UO-GetArmor) · [UO.HP](KO-API-UO-HP) · [UO.GetHP](KO-API-UO-GetHP) · [UO.Life](KO-API-UO-Life) · [UO.GetLife](KO-API-UO-GetLife) · [UO.MaxHP](KO-API-UO-MaxHP) · [UO.GetMaxHP](KO-API-UO-GetMaxHP) · [UO.MaxLife](KO-API-UO-MaxLife) · [UO.GetMaxLife](KO-API-UO-GetMaxLife) · [UO.Mana](KO-API-UO-Mana) · [UO.GetMana](KO-API-UO-GetMana) · [UO.MaxMana](KO-API-UO-MaxMana) · [UO.GetMaxMana](KO-API-UO-GetMaxMana) · [UO.Stam](KO-API-UO-Stam) · [UO.GetStam](KO-API-UO-GetStam) · [UO.Stamina](KO-API-UO-Stamina) · [UO.GetStamina](KO-API-UO-GetStamina) · [UO.MaxStam](KO-API-UO-MaxStam) · [UO.GetMaxStam](KO-API-UO-GetMaxStam) · [UO.MaxStamina](KO-API-UO-MaxStamina) · [UO.GetMaxStamina](KO-API-UO-GetMaxStamina) · UO.Str · [UO.GetStr](KO-API-UO-GetStr) · [UO.Strength](KO-API-UO-Strength) · [UO.GetStrength](KO-API-UO-GetStrength) · [UO.Dex](KO-API-UO-Dex) · [UO.GetDex](KO-API-UO-GetDex) · [UO.Dexterity](KO-API-UO-Dexterity) · [UO.GetDexterity](KO-API-UO-GetDexterity) · [UO.Int](KO-API-UO-Int) · [UO.GetInt](KO-API-UO-GetInt) · [UO.Intelligence](KO-API-UO-Intelligence) · [UO.GetIntelligence](KO-API-UO-GetIntelligence) · [UO.Weight](KO-API-UO-Weight) · [UO.GetWeight](KO-API-UO-GetWeight) · [UO.MaxWeight](KO-API-UO-MaxWeight) · [UO.GetMaxWeight](KO-API-UO-GetMaxWeight) · [UO.Luck](KO-API-UO-Luck) · [UO.GetLuck](KO-API-UO-GetLuck) · [UO.Gold](KO-API-UO-Gold) · [UO.GetGold](KO-API-UO-GetGold) · [UO.GetStatLockState](KO-API-UO-GetStatLockState) · [UO.SetStatLockState](KO-API-UO-SetStatLockState) · [UO.SetStatState](KO-API-UO-SetStatState) · [UO.RequestStats](KO-API-UO-RequestStats) · [UO.GetStatus](KO-API-UO-GetStatus) · [UO.GetPlayerStatusText](KO-API-UO-GetPlayerStatusText) · [UO.LastStatus](KO-API-UO-LastStatus) · [UO.LastStatusX](KO-API-UO-LastStatusX) · [UO.LastStatusY](KO-API-UO-LastStatusY) · [UO.GetARStatus](KO-API-UO-GetARStatus) · [UO.SetARStatus](KO-API-UO-SetARStatus) · [UO.SetARExtParams](KO-API-UO-SetARExtParams)

### 상태

[UO.Alive](KO-API-UO-Alive) · [UO.GetAlive](KO-API-UO-GetAlive) · [UO.IsAlive](KO-API-UO-IsAlive) · [UO.Dead](KO-API-UO-Dead) · [UO.GetDead](KO-API-UO-GetDead) · [UO.IsDead](KO-API-UO-IsDead) · [UO.Hidden](KO-API-UO-Hidden) · [UO.GetHidden](KO-API-UO-GetHidden) · [UO.IsHidden](KO-API-UO-IsHidden) · [UO.Poison](KO-API-UO-Poison) · [UO.Poisoned](KO-API-UO-Poisoned) · [UO.GetPoisoned](KO-API-UO-GetPoisoned) · [UO.IsPoisoned](KO-API-UO-IsPoisoned) · [UO.Frozen](KO-API-UO-Frozen) · [UO.GetFrozen](KO-API-UO-GetFrozen) · [UO.IsFrozen](KO-API-UO-IsFrozen) · [UO.Paralyzed](KO-API-UO-Paralyzed) · [UO.GetParalisa](KO-API-UO-GetParalisa) · [UO.GetParalysed](KO-API-UO-GetParalysed) · [UO.GetParalyzed](KO-API-UO-GetParalyzed) · [UO.IsParalysed](KO-API-UO-IsParalysed) · [UO.IsParalyzed](KO-API-UO-IsParalyzed) · [UO.Flying](KO-API-UO-Flying) · [UO.GetFlying](KO-API-UO-GetFlying) · [UO.IsFlying](KO-API-UO-IsFlying) · [UO.ToggleFly](KO-API-UO-ToggleFly) · [UO.GetYellowBar](KO-API-UO-GetYellowBar) · [UO.IsYellowHits](KO-API-UO-IsYellowHits) · [UO.TicksDead](KO-API-UO-TicksDead)

### 저항하다

[UO.PhysicalResist](KO-API-UO-PhysicalResist) · [UO.GetPhysicalResist](KO-API-UO-GetPhysicalResist) · [UO.ResistPhysical](KO-API-UO-ResistPhysical) · [UO.GetResistPhysical](KO-API-UO-GetResistPhysical) · [UO.FireResist](KO-API-UO-FireResist) · [UO.GetFireResist](KO-API-UO-GetFireResist) · [UO.ResistFire](KO-API-UO-ResistFire) · [UO.GetResistFire](KO-API-UO-GetResistFire) · [UO.ColdResist](KO-API-UO-ColdResist) · [UO.GetColdResist](KO-API-UO-GetColdResist) · [UO.ResistCold](KO-API-UO-ResistCold) · [UO.GetResistCold](KO-API-UO-GetResistCold) · [UO.PoisonResist](KO-API-UO-PoisonResist) · [UO.GetPoisonResist](KO-API-UO-GetPoisonResist) · [UO.ResistPoison](KO-API-UO-ResistPoison) · [UO.GetResistPoison](KO-API-UO-GetResistPoison) · [UO.EnergyResist](KO-API-UO-EnergyResist) · [UO.GetEnergyResist](KO-API-UO-GetEnergyResist) · [UO.ResistEnergy](KO-API-UO-ResistEnergy) · [UO.GetResistEnergy](KO-API-UO-GetResistEnergy) · [UO.GetResist](KO-API-UO-GetResist)

### 장비

[UO.GetEquipment](KO-API-UO-GetEquipment) · [UO.ObjAtLayer](KO-API-UO-ObjAtLayer) · [UO.ObjAtLayerEx](KO-API-UO-ObjAtLayerEx) · [UO.Equip](KO-API-UO-Equip) · [UO.EquipT](KO-API-UO-EquipT) · [UO.EquipItems](KO-API-UO-EquipItems) · [UO.Unequip](KO-API-UO-Unequip) · [UO.UnequipItems](KO-API-UO-UnequipItems) · [UO.WearItem](KO-API-UO-WearItem) · [UO.EquipLastWeapon](KO-API-UO-EquipLastWeapon) · [UO.RemoveEarrings](KO-API-UO-RemoveEarrings) · [UO.RemoveHat](KO-API-UO-RemoveHat) · [UO.RemoveNeckless](KO-API-UO-RemoveNeckless) · [UO.RemoveRing](KO-API-UO-RemoveRing)

### Dress / Undress

[UO.Dress](KO-API-UO-Dress) · [UO.Undress](KO-API-UO-Undress) · [UO.SetDress](KO-API-UO-SetDress) · [UO.UnsetDress](KO-API-UO-UnsetDress) · [UO.DressSavedSet](KO-API-UO-DressSavedSet) · [UO.EquipDressSet](KO-API-UO-EquipDressSet) · [UO.DressSpeed](KO-API-UO-DressSpeed) · [UO.SetDressSpeed](KO-API-UO-SetDressSpeed)

### Arm / Disarm

[UO.Arm](KO-API-UO-Arm) · [UO.Disarm](KO-API-UO-Disarm) · [UO.SetArm](KO-API-UO-SetArm) · [UO.UnsetArm](KO-API-UO-UnsetArm)

### Mount / Dismount

[UO.Mount](KO-API-UO-Mount) · [UO.Dismount](KO-API-UO-Dismount)

### 종이인형

[UO.UseSelfPaperdollScroll](KO-API-UO-UseSelfPaperdollScroll) · [UO.UseOtherPaperdollScroll](KO-API-UO-UseOtherPaperdollScroll)

### 캐릭터 레이어

[모든 레이어: 목적, 의미 및 예시](KO-Constants-and-Special-Values#character-layers). 장착한 아이템의 레이어 번호 serial와 graphic는 다른 값입니다.

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.HP

[매개변수, 결과 및 모든 시나리오](KO-API-UO-HP)

```csharp
var value = UO.HP();
UO.Print("HP: " + Convert.ToString(value));
```

### UO.ObjAtLayer

[매개변수, 결과 및 모든 시나리오](KO-API-UO-ObjAtLayer)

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
