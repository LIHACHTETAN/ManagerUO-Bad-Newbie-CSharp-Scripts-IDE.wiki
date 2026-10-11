[Українська](UO-Topic-character) · [Русский](RU-UO-Topic-character) · [English](EN-UO-Topic-character) · [Deutsch](DE-UO-Topic-character) · [Français](FR-UO-Topic-character) · [Italiano](IT-UO-Topic-character) · [Español](ES-UO-Topic-character) · [繁體中文](ZH-TW-UO-Topic-character) · [日本語](JA-UO-Topic-character) · [한국어](KO-UO-Topic-character)

# Personnage

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

L'état de votre personnage, ses caractéristiques, ses résistances et son équipement. Pour une entité spécifique, utilisez une surcharge avec serial si elle est dans la carte de commande.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Identity | [UO.Self](FR-API-UO-Self) · [UO.GetSerial](FR-API-UO-GetSerial) · [UO.GetName](FR-API-UO-GetName) · [UO.GetTitle](FR-API-UO-GetTitle) · [UO.GetSex](FR-API-UO-GetSex) · [UO.GetRace](FR-API-UO-GetRace) |
| Stats | [UO.HP](FR-API-UO-HP) · [UO.MaxHP](FR-API-UO-MaxHP) · [UO.Mana](FR-API-UO-Mana) · [UO.MaxMana](FR-API-UO-MaxMana) · [UO.Stamina](FR-API-UO-Stamina) · [UO.MaxStamina](FR-API-UO-MaxStamina) · UO.Str · [UO.Dex](FR-API-UO-Dex) · [UO.Int](FR-API-UO-Int) · [UO.Weight](FR-API-UO-Weight) · [UO.MaxWeight](FR-API-UO-MaxWeight) · [UO.Luck](FR-API-UO-Luck) · [UO.GetStatLockState](FR-API-UO-GetStatLockState) · [UO.SetStatLockState](FR-API-UO-SetStatLockState) |
| Status | [UO.Alive](FR-API-UO-Alive) · [UO.Dead](FR-API-UO-Dead) · [UO.Hidden](FR-API-UO-Hidden) · [UO.Poisoned](FR-API-UO-Poisoned) · [UO.Frozen](FR-API-UO-Frozen) · [UO.Paralyzed](FR-API-UO-Paralyzed) · [UO.Flying](FR-API-UO-Flying) · [UO.WarMode](FR-API-UO-WarMode) · [UO.IsYellowHits](FR-API-UO-IsYellowHits) |
| Resists | [UO.PhysicalResist](FR-API-UO-PhysicalResist) · [UO.GetPhysicalResist](FR-API-UO-GetPhysicalResist) · [UO.ResistPhysical](FR-API-UO-ResistPhysical) · [UO.GetResistPhysical](FR-API-UO-GetResistPhysical) · [UO.FireResist](FR-API-UO-FireResist) · [UO.GetFireResist](FR-API-UO-GetFireResist) · [UO.ResistFire](FR-API-UO-ResistFire) · [UO.GetResistFire](FR-API-UO-GetResistFire) · [UO.ColdResist](FR-API-UO-ColdResist) · [UO.GetColdResist](FR-API-UO-GetColdResist) · [UO.ResistCold](FR-API-UO-ResistCold) · [UO.GetResistCold](FR-API-UO-GetResistCold) · [UO.PoisonResist](FR-API-UO-PoisonResist) · [UO.GetPoisonResist](FR-API-UO-GetPoisonResist) · [UO.ResistPoison](FR-API-UO-ResistPoison) · [UO.GetResistPoison](FR-API-UO-GetResistPoison) · [UO.EnergyResist](FR-API-UO-EnergyResist) · [UO.GetEnergyResist](FR-API-UO-GetEnergyResist) · [UO.ResistEnergy](FR-API-UO-ResistEnergy) · [UO.GetResistEnergy](FR-API-UO-GetResistEnergy) · [UO.GetResist](FR-API-UO-GetResist) |
| Calques de caractères | [UO.ObjAtLayer](FR-API-UO-ObjAtLayer) · [UO.ObjAtLayerEx](FR-API-UO-ObjAtLayerEx) · [UO.GetLayer](FR-API-UO-GetLayer) · [UO.GetEquipment](FR-API-UO-GetEquipment) |
| Equipment | [UO.GetEquipment](FR-API-UO-GetEquipment) · [UO.EquipItems](FR-API-UO-EquipItems) · [UO.UnequipItems](FR-API-UO-UnequipItems) · [UO.WearItem](FR-API-UO-WearItem) |
| Dress / Undress | [UO.SetDress](FR-API-UO-SetDress) · [UO.Dress](FR-API-UO-Dress) · [UO.Undress](FR-API-UO-Undress) · [UO.DressSavedSet](FR-API-UO-DressSavedSet) |
| Arm / Disarm | [UO.SetArm](FR-API-UO-SetArm) · [UO.Arm](FR-API-UO-Arm) · [UO.Disarm](FR-API-UO-Disarm) |
| Mount / Dismount | [UO.Mount](FR-API-UO-Mount) · [UO.Dismount](FR-API-UO-Dismount) |
| Paperdoll | [UO.UseSelfPaperdollScroll](FR-API-UO-UseSelfPaperdollScroll) · [UO.UseOtherPaperdollScroll](FR-API-UO-UseOtherPaperdollScroll) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Identité

[UO.Self](FR-API-UO-Self) · [UO.CharacterTitle](FR-API-UO-CharacterTitle) · [UO.CharName](FR-API-UO-CharName) · [UO.CharTitle](FR-API-UO-CharTitle) · [UO.GetRace](FR-API-UO-GetRace) · [UO.GetSex](FR-API-UO-GetSex) · [UO.Race](FR-API-UO-Race) · [UO.Sex](FR-API-UO-Sex) · [UO.IsFemale](FR-API-UO-IsFemale) · [UO.GetTitle](FR-API-UO-GetTitle)

### Statistiques

[UO.Armor](FR-API-UO-Armor) · [UO.GetArmor](FR-API-UO-GetArmor) · [UO.HP](FR-API-UO-HP) · [UO.GetHP](FR-API-UO-GetHP) · [UO.Life](FR-API-UO-Life) · [UO.GetLife](FR-API-UO-GetLife) · [UO.MaxHP](FR-API-UO-MaxHP) · [UO.GetMaxHP](FR-API-UO-GetMaxHP) · [UO.MaxLife](FR-API-UO-MaxLife) · [UO.GetMaxLife](FR-API-UO-GetMaxLife) · [UO.Mana](FR-API-UO-Mana) · [UO.GetMana](FR-API-UO-GetMana) · [UO.MaxMana](FR-API-UO-MaxMana) · [UO.GetMaxMana](FR-API-UO-GetMaxMana) · [UO.Stam](FR-API-UO-Stam) · [UO.GetStam](FR-API-UO-GetStam) · [UO.Stamina](FR-API-UO-Stamina) · [UO.GetStamina](FR-API-UO-GetStamina) · [UO.MaxStam](FR-API-UO-MaxStam) · [UO.GetMaxStam](FR-API-UO-GetMaxStam) · [UO.MaxStamina](FR-API-UO-MaxStamina) · [UO.GetMaxStamina](FR-API-UO-GetMaxStamina) · UO.Str · [UO.GetStr](FR-API-UO-GetStr) · [UO.Strength](FR-API-UO-Strength) · [UO.GetStrength](FR-API-UO-GetStrength) · [UO.Dex](FR-API-UO-Dex) · [UO.GetDex](FR-API-UO-GetDex) · [UO.Dexterity](FR-API-UO-Dexterity) · [UO.GetDexterity](FR-API-UO-GetDexterity) · [UO.Int](FR-API-UO-Int) · [UO.GetInt](FR-API-UO-GetInt) · [UO.Intelligence](FR-API-UO-Intelligence) · [UO.GetIntelligence](FR-API-UO-GetIntelligence) · [UO.Weight](FR-API-UO-Weight) · [UO.GetWeight](FR-API-UO-GetWeight) · [UO.MaxWeight](FR-API-UO-MaxWeight) · [UO.GetMaxWeight](FR-API-UO-GetMaxWeight) · [UO.Luck](FR-API-UO-Luck) · [UO.GetLuck](FR-API-UO-GetLuck) · [UO.Gold](FR-API-UO-Gold) · [UO.GetGold](FR-API-UO-GetGold) · [UO.GetStatLockState](FR-API-UO-GetStatLockState) · [UO.SetStatLockState](FR-API-UO-SetStatLockState) · [UO.SetStatState](FR-API-UO-SetStatState) · [UO.RequestStats](FR-API-UO-RequestStats) · [UO.GetStatus](FR-API-UO-GetStatus) · [UO.GetPlayerStatusText](FR-API-UO-GetPlayerStatusText) · [UO.LastStatus](FR-API-UO-LastStatus) · [UO.LastStatusX](FR-API-UO-LastStatusX) · [UO.LastStatusY](FR-API-UO-LastStatusY) · [UO.GetARStatus](FR-API-UO-GetARStatus) · [UO.SetARStatus](FR-API-UO-SetARStatus) · [UO.SetARExtParams](FR-API-UO-SetARExtParams)

### Statut

[UO.Alive](FR-API-UO-Alive) · [UO.GetAlive](FR-API-UO-GetAlive) · [UO.IsAlive](FR-API-UO-IsAlive) · [UO.Dead](FR-API-UO-Dead) · [UO.GetDead](FR-API-UO-GetDead) · [UO.IsDead](FR-API-UO-IsDead) · [UO.Hidden](FR-API-UO-Hidden) · [UO.GetHidden](FR-API-UO-GetHidden) · [UO.IsHidden](FR-API-UO-IsHidden) · [UO.Poison](FR-API-UO-Poison) · [UO.Poisoned](FR-API-UO-Poisoned) · [UO.GetPoisoned](FR-API-UO-GetPoisoned) · [UO.IsPoisoned](FR-API-UO-IsPoisoned) · [UO.Frozen](FR-API-UO-Frozen) · [UO.GetFrozen](FR-API-UO-GetFrozen) · [UO.IsFrozen](FR-API-UO-IsFrozen) · [UO.Paralyzed](FR-API-UO-Paralyzed) · [UO.GetParalisa](FR-API-UO-GetParalisa) · [UO.GetParalysed](FR-API-UO-GetParalysed) · [UO.GetParalyzed](FR-API-UO-GetParalyzed) · [UO.IsParalysed](FR-API-UO-IsParalysed) · [UO.IsParalyzed](FR-API-UO-IsParalyzed) · [UO.Flying](FR-API-UO-Flying) · [UO.GetFlying](FR-API-UO-GetFlying) · [UO.IsFlying](FR-API-UO-IsFlying) · [UO.ToggleFly](FR-API-UO-ToggleFly) · [UO.GetYellowBar](FR-API-UO-GetYellowBar) · [UO.IsYellowHits](FR-API-UO-IsYellowHits) · [UO.TicksDead](FR-API-UO-TicksDead)

### Résiste

[UO.PhysicalResist](FR-API-UO-PhysicalResist) · [UO.GetPhysicalResist](FR-API-UO-GetPhysicalResist) · [UO.ResistPhysical](FR-API-UO-ResistPhysical) · [UO.GetResistPhysical](FR-API-UO-GetResistPhysical) · [UO.FireResist](FR-API-UO-FireResist) · [UO.GetFireResist](FR-API-UO-GetFireResist) · [UO.ResistFire](FR-API-UO-ResistFire) · [UO.GetResistFire](FR-API-UO-GetResistFire) · [UO.ColdResist](FR-API-UO-ColdResist) · [UO.GetColdResist](FR-API-UO-GetColdResist) · [UO.ResistCold](FR-API-UO-ResistCold) · [UO.GetResistCold](FR-API-UO-GetResistCold) · [UO.PoisonResist](FR-API-UO-PoisonResist) · [UO.GetPoisonResist](FR-API-UO-GetPoisonResist) · [UO.ResistPoison](FR-API-UO-ResistPoison) · [UO.GetResistPoison](FR-API-UO-GetResistPoison) · [UO.EnergyResist](FR-API-UO-EnergyResist) · [UO.GetEnergyResist](FR-API-UO-GetEnergyResist) · [UO.ResistEnergy](FR-API-UO-ResistEnergy) · [UO.GetResistEnergy](FR-API-UO-GetResistEnergy) · [UO.GetResist](FR-API-UO-GetResist)

### Équipement

[UO.GetEquipment](FR-API-UO-GetEquipment) · [UO.ObjAtLayer](FR-API-UO-ObjAtLayer) · [UO.ObjAtLayerEx](FR-API-UO-ObjAtLayerEx) · [UO.Equip](FR-API-UO-Equip) · [UO.EquipT](FR-API-UO-EquipT) · [UO.EquipItems](FR-API-UO-EquipItems) · [UO.Unequip](FR-API-UO-Unequip) · [UO.UnequipItems](FR-API-UO-UnequipItems) · [UO.WearItem](FR-API-UO-WearItem) · [UO.EquipLastWeapon](FR-API-UO-EquipLastWeapon) · [UO.RemoveEarrings](FR-API-UO-RemoveEarrings) · [UO.RemoveHat](FR-API-UO-RemoveHat) · [UO.RemoveNeckless](FR-API-UO-RemoveNeckless) · [UO.RemoveRing](FR-API-UO-RemoveRing)

### Dress / Undress

[UO.Dress](FR-API-UO-Dress) · [UO.Undress](FR-API-UO-Undress) · [UO.SetDress](FR-API-UO-SetDress) · [UO.UnsetDress](FR-API-UO-UnsetDress) · [UO.DressSavedSet](FR-API-UO-DressSavedSet) · [UO.EquipDressSet](FR-API-UO-EquipDressSet) · [UO.DressSpeed](FR-API-UO-DressSpeed) · [UO.SetDressSpeed](FR-API-UO-SetDressSpeed)

### Arm / Disarm

[UO.Arm](FR-API-UO-Arm) · [UO.Disarm](FR-API-UO-Disarm) · [UO.SetArm](FR-API-UO-SetArm) · [UO.UnsetArm](FR-API-UO-UnsetArm)

### Mount / Dismount

[UO.Mount](FR-API-UO-Mount) · [UO.Dismount](FR-API-UO-Dismount)

### Poupée de papier

[UO.UseSelfPaperdollScroll](FR-API-UO-UseSelfPaperdollScroll) · [UO.UseOtherPaperdollScroll](FR-API-UO-UseOtherPaperdollScroll)

### Calques de caractères

[Tous les calques : objectif, significations et exemples](FR-Constants-and-Special-Values#character-layers). Le numéro de couche, serial de l'élément équipé et son graphic sont des valeurs différentes.

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.HP

[Paramètres, résultat et tous les scénarios](FR-API-UO-HP)

```csharp
var value = UO.HP();
UO.Print("HP: " + Convert.ToString(value));
```

### UO.ObjAtLayer

[Paramètres, résultat et tous les scénarios](FR-API-UO-ObjAtLayer)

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
