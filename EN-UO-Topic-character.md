[Українська](UO-Topic-character) · [Русский](RU-UO-Topic-character) · [English](EN-UO-Topic-character) · [Deutsch](DE-UO-Topic-character) · [Français](FR-UO-Topic-character) · [Italiano](IT-UO-Topic-character) · [Español](ES-UO-Topic-character) · [繁體中文](ZH-TW-UO-Topic-character) · [日本語](JA-UO-Topic-character) · [한국어](KO-UO-Topic-character)

# Character

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

The state of your character, characteristics, resistances and equipment. For a specific entity, use the serial overload if it is in the command card.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Identity | [UO.Self](EN-UO-Topic-character-Part-4#uo-self) · [UO.GetSerial](EN-UO-Topic-items#uo-getserial) · [UO.GetName](EN-UO-Topic-items#uo-getname) · [UO.GetTitle](EN-UO-Topic-character-Part-3#uo-gettitle) · [UO.GetSex](EN-UO-Topic-character-Part-3#uo-getsex) · [UO.GetRace](EN-UO-Topic-character-Part-2#uo-getrace) |
| Stats | [UO.HP](EN-UO-Topic-character-Part-3#uo-hp) · [UO.MaxHP](EN-UO-Topic-character-Part-3#uo-maxhp) · [UO.Mana](EN-UO-Topic-character-Part-3#uo-mana) · [UO.MaxMana](EN-UO-Topic-character-Part-3#uo-maxmana) · [UO.Stamina](EN-UO-Topic-character-Part-4#uo-stamina) · [UO.MaxStamina](EN-UO-Topic-character-Part-4#uo-maxstamina) · [UO.Str](EN-UO-Topic-character-Part-4#uo-str) · [UO.Dex](EN-UO-Topic-character#uo-dex) · [UO.Int](EN-UO-Topic-character-Part-3#uo-int) · [UO.Weight](EN-UO-Topic-character-Part-5#uo-weight) · [UO.MaxWeight](EN-UO-Topic-character-Part-4#uo-maxweight) · [UO.Luck](EN-UO-Topic-character-Part-3#uo-luck) · [UO.GetStatLockState](EN-UO-Topic-character-Part-3#uo-getstatlockstate) · [UO.SetStatLockState](EN-UO-Topic-character-Part-4#uo-setstatlockstate) |
| Status | [UO.Alive](EN-UO-Topic-character#uo-alive) · [UO.Dead](EN-UO-Topic-character#uo-dead) · [UO.Hidden](EN-UO-Topic-character-Part-3#uo-hidden) · [UO.Poisoned](EN-UO-Topic-character-Part-4#uo-poisoned) · [UO.Frozen](EN-UO-Topic-character#uo-frozen) · [UO.Paralyzed](EN-UO-Topic-character-Part-4#uo-paralyzed) · [UO.Flying](EN-UO-Topic-character#uo-flying) · [UO.WarMode](EN-UO-Topic-combat#uo-warmode) · [UO.IsYellowHits](EN-UO-Topic-character-Part-3#uo-isyellowhits) |
| Resists | [UO.PhysicalResist](EN-UO-Topic-character-Part-4#uo-physicalresist) · [UO.GetPhysicalResist](EN-UO-Topic-character-Part-2#uo-getphysicalresist) · [UO.ResistPhysical](EN-UO-Topic-character-Part-4#uo-resistphysical) · [UO.GetResistPhysical](EN-UO-Topic-character-Part-2#uo-getresistphysical) · [UO.FireResist](EN-UO-Topic-character#uo-fireresist) · [UO.GetFireResist](EN-UO-Topic-character-Part-2#uo-getfireresist) · [UO.ResistFire](EN-UO-Topic-character-Part-4#uo-resistfire) · [UO.GetResistFire](EN-UO-Topic-character-Part-2#uo-getresistfire) · [UO.ColdResist](EN-UO-Topic-character#uo-coldresist) · [UO.GetColdResist](EN-UO-Topic-character#uo-getcoldresist) · [UO.ResistCold](EN-UO-Topic-character-Part-4#uo-resistcold) · [UO.GetResistCold](EN-UO-Topic-character-Part-2#uo-getresistcold) · [UO.PoisonResist](EN-UO-Topic-character-Part-4#uo-poisonresist) · [UO.GetPoisonResist](EN-UO-Topic-character-Part-2#uo-getpoisonresist) · [UO.ResistPoison](EN-UO-Topic-character-Part-4#uo-resistpoison) · [UO.GetResistPoison](EN-UO-Topic-character-Part-2#uo-getresistpoison) · [UO.EnergyResist](EN-UO-Topic-character#uo-energyresist) · [UO.GetEnergyResist](EN-UO-Topic-character#uo-getenergyresist) · [UO.ResistEnergy](EN-UO-Topic-character-Part-4#uo-resistenergy) · [UO.GetResistEnergy](EN-UO-Topic-character-Part-2#uo-getresistenergy) · [UO.GetResist](EN-UO-Topic-character-Part-2#uo-getresist) |
| Character Layers | [UO.ObjAtLayer](EN-UO-Topic-character-Part-4#uo-objatlayer) · [UO.ObjAtLayerEx](EN-UO-Topic-character-Part-4#uo-objatlayerex) · [UO.GetLayer](EN-UO-Topic-items#uo-getlayer) · [UO.GetEquipment](EN-UO-Topic-character-Part-2#uo-getequipment) |
| Equipment | [UO.GetEquipment](EN-UO-Topic-character-Part-2#uo-getequipment) · [UO.EquipItems](EN-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](EN-UO-Topic-character-Part-5#uo-unequipitems) · [UO.WearItem](EN-UO-Topic-character-Part-5#uo-wearitem) |
| Dress / Undress | [UO.SetDress](EN-UO-Topic-character-Part-4#uo-setdress) · [UO.Dress](EN-UO-Topic-character#uo-dress) · [UO.Undress](EN-UO-Topic-character-Part-5#uo-undress) · [UO.DressSavedSet](EN-UO-Topic-character#uo-dresssavedset) |
| Arm / Disarm | [UO.SetArm](EN-UO-Topic-character-Part-4#uo-setarm) · [UO.Arm](EN-UO-Topic-character#uo-arm) · [UO.Disarm](EN-UO-Topic-character#uo-disarm) |
| Mount / Dismount | [UO.Mount](EN-UO-Topic-character-Part-4#uo-mount) · [UO.Dismount](EN-UO-Topic-character#uo-dismount) |
| Paperdoll | [UO.UseSelfPaperdollScroll](EN-UO-Topic-character-Part-5#uo-useselfpaperdollscroll) · [UO.UseOtherPaperdollScroll](EN-UO-Topic-character-Part-5#uo-useotherpaperdollscroll) |

<a id="все-команды-темы"></a>
## All theme commands

### Identity

[UO.Self](EN-UO-Topic-character-Part-4#uo-self) · [UO.CharacterTitle](EN-UO-Topic-character#uo-charactertitle) · [UO.CharName](EN-UO-Topic-character#uo-charname) · [UO.CharTitle](EN-UO-Topic-character#uo-chartitle) · [UO.GetRace](EN-UO-Topic-character-Part-2#uo-getrace) · [UO.GetSex](EN-UO-Topic-character-Part-3#uo-getsex) · [UO.Race](EN-UO-Topic-character-Part-4#uo-race) · [UO.Sex](EN-UO-Topic-character-Part-4#uo-sex) · [UO.IsFemale](EN-UO-Topic-character-Part-3#uo-isfemale) · [UO.GetTitle](EN-UO-Topic-character-Part-3#uo-gettitle)

### Stats

[UO.Armor](EN-UO-Topic-character#uo-armor) · [UO.GetArmor](EN-UO-Topic-character#uo-getarmor) · [UO.HP](EN-UO-Topic-character-Part-3#uo-hp) · [UO.GetHP](EN-UO-Topic-character-Part-2#uo-gethp) · [UO.Life](EN-UO-Topic-character-Part-3#uo-life) · [UO.GetLife](EN-UO-Topic-character-Part-2#uo-getlife) · [UO.MaxHP](EN-UO-Topic-character-Part-3#uo-maxhp) · [UO.GetMaxHP](EN-UO-Topic-character-Part-2#uo-getmaxhp) · [UO.MaxLife](EN-UO-Topic-character-Part-3#uo-maxlife) · [UO.GetMaxLife](EN-UO-Topic-character-Part-2#uo-getmaxlife) · [UO.Mana](EN-UO-Topic-character-Part-3#uo-mana) · [UO.GetMana](EN-UO-Topic-character-Part-2#uo-getmana) · [UO.MaxMana](EN-UO-Topic-character-Part-3#uo-maxmana) · [UO.GetMaxMana](EN-UO-Topic-character-Part-2#uo-getmaxmana) · [UO.Stam](EN-UO-Topic-character-Part-4#uo-stam) · [UO.GetStam](EN-UO-Topic-character-Part-3#uo-getstam) · [UO.Stamina](EN-UO-Topic-character-Part-4#uo-stamina) · [UO.GetStamina](EN-UO-Topic-character-Part-3#uo-getstamina) · [UO.MaxStam](EN-UO-Topic-character-Part-3#uo-maxstam) · [UO.GetMaxStam](EN-UO-Topic-character-Part-2#uo-getmaxstam) · [UO.MaxStamina](EN-UO-Topic-character-Part-4#uo-maxstamina) · [UO.GetMaxStamina](EN-UO-Topic-character-Part-2#uo-getmaxstamina) · [UO.Str](EN-UO-Topic-character-Part-4#uo-str) · [UO.GetStr](EN-UO-Topic-character-Part-3#uo-getstr) · [UO.Strength](EN-UO-Topic-character-Part-4#uo-strength) · [UO.GetStrength](EN-UO-Topic-character-Part-3#uo-getstrength) · [UO.Dex](EN-UO-Topic-character#uo-dex) · [UO.GetDex](EN-UO-Topic-character#uo-getdex) · [UO.Dexterity](EN-UO-Topic-character#uo-dexterity) · [UO.GetDexterity](EN-UO-Topic-character#uo-getdexterity) · [UO.Int](EN-UO-Topic-character-Part-3#uo-int) · [UO.GetInt](EN-UO-Topic-character-Part-2#uo-getint) · [UO.Intelligence](EN-UO-Topic-character-Part-3#uo-intelligence) · [UO.GetIntelligence](EN-UO-Topic-character-Part-2#uo-getintelligence) · [UO.Weight](EN-UO-Topic-character-Part-5#uo-weight) · [UO.GetWeight](EN-UO-Topic-character-Part-3#uo-getweight) · [UO.MaxWeight](EN-UO-Topic-character-Part-4#uo-maxweight) · [UO.GetMaxWeight](EN-UO-Topic-character-Part-2#uo-getmaxweight) · [UO.Luck](EN-UO-Topic-character-Part-3#uo-luck) · [UO.GetLuck](EN-UO-Topic-character-Part-2#uo-getluck) · [UO.Gold](EN-UO-Topic-character-Part-3#uo-gold) · [UO.GetGold](EN-UO-Topic-character-Part-2#uo-getgold) · [UO.GetStatLockState](EN-UO-Topic-character-Part-3#uo-getstatlockstate) · [UO.SetStatLockState](EN-UO-Topic-character-Part-4#uo-setstatlockstate) · [UO.SetStatState](EN-UO-Topic-character-Part-4#uo-setstatstate) · [UO.RequestStats](EN-UO-Topic-character-Part-4#uo-requeststats) · [UO.GetStatus](EN-UO-Topic-character-Part-3#uo-getstatus) · [UO.GetPlayerStatusText](EN-UO-Topic-character-Part-2#uo-getplayerstatustext) · [UO.LastStatus](EN-UO-Topic-character-Part-3#uo-laststatus) · [UO.LastStatusX](EN-UO-Topic-character-Part-3#uo-laststatusx) · [UO.LastStatusY](EN-UO-Topic-character-Part-3#uo-laststatusy) · [UO.GetARStatus](EN-UO-Topic-character#uo-getarstatus) · [UO.SetARStatus](EN-UO-Topic-character-Part-4#uo-setarstatus) · [UO.SetARExtParams](EN-UO-Topic-character-Part-4#uo-setarextparams)

### Status

[UO.Alive](EN-UO-Topic-character#uo-alive) · [UO.GetAlive](EN-UO-Topic-character#uo-getalive) · [UO.IsAlive](EN-UO-Topic-character-Part-3#uo-isalive) · [UO.Dead](EN-UO-Topic-character#uo-dead) · [UO.GetDead](EN-UO-Topic-character#uo-getdead) · [UO.IsDead](EN-UO-Topic-character-Part-3#uo-isdead) · [UO.Hidden](EN-UO-Topic-character-Part-3#uo-hidden) · [UO.GetHidden](EN-UO-Topic-character-Part-2#uo-gethidden) · [UO.IsHidden](EN-UO-Topic-character-Part-3#uo-ishidden) · [UO.Poison](EN-UO-Topic-character-Part-4#uo-poison) · [UO.Poisoned](EN-UO-Topic-character-Part-4#uo-poisoned) · [UO.GetPoisoned](EN-UO-Topic-character-Part-2#uo-getpoisoned) · [UO.IsPoisoned](EN-UO-Topic-character-Part-3#uo-ispoisoned) · [UO.Frozen](EN-UO-Topic-character#uo-frozen) · [UO.GetFrozen](EN-UO-Topic-character-Part-2#uo-getfrozen) · [UO.IsFrozen](EN-UO-Topic-character-Part-3#uo-isfrozen) · [UO.Paralyzed](EN-UO-Topic-character-Part-4#uo-paralyzed) · [UO.GetParalisa](EN-UO-Topic-character-Part-2#uo-getparalisa) · [UO.GetParalysed](EN-UO-Topic-character-Part-2#uo-getparalysed) · [UO.GetParalyzed](EN-UO-Topic-character-Part-2#uo-getparalyzed) · [UO.IsParalysed](EN-UO-Topic-character-Part-3#uo-isparalysed) · [UO.IsParalyzed](EN-UO-Topic-character-Part-3#uo-isparalyzed) · [UO.Flying](EN-UO-Topic-character#uo-flying) · [UO.GetFlying](EN-UO-Topic-character-Part-2#uo-getflying) · [UO.IsFlying](EN-UO-Topic-character-Part-3#uo-isflying) · [UO.ToggleFly](EN-UO-Topic-character-Part-4#uo-togglefly) · [UO.GetYellowBar](EN-UO-Topic-character-Part-3#uo-getyellowbar) · [UO.IsYellowHits](EN-UO-Topic-character-Part-3#uo-isyellowhits) · [UO.TicksDead](EN-UO-Topic-character-Part-4#uo-ticksdead)

### Resists

[UO.PhysicalResist](EN-UO-Topic-character-Part-4#uo-physicalresist) · [UO.GetPhysicalResist](EN-UO-Topic-character-Part-2#uo-getphysicalresist) · [UO.ResistPhysical](EN-UO-Topic-character-Part-4#uo-resistphysical) · [UO.GetResistPhysical](EN-UO-Topic-character-Part-2#uo-getresistphysical) · [UO.FireResist](EN-UO-Topic-character#uo-fireresist) · [UO.GetFireResist](EN-UO-Topic-character-Part-2#uo-getfireresist) · [UO.ResistFire](EN-UO-Topic-character-Part-4#uo-resistfire) · [UO.GetResistFire](EN-UO-Topic-character-Part-2#uo-getresistfire) · [UO.ColdResist](EN-UO-Topic-character#uo-coldresist) · [UO.GetColdResist](EN-UO-Topic-character#uo-getcoldresist) · [UO.ResistCold](EN-UO-Topic-character-Part-4#uo-resistcold) · [UO.GetResistCold](EN-UO-Topic-character-Part-2#uo-getresistcold) · [UO.PoisonResist](EN-UO-Topic-character-Part-4#uo-poisonresist) · [UO.GetPoisonResist](EN-UO-Topic-character-Part-2#uo-getpoisonresist) · [UO.ResistPoison](EN-UO-Topic-character-Part-4#uo-resistpoison) · [UO.GetResistPoison](EN-UO-Topic-character-Part-2#uo-getresistpoison) · [UO.EnergyResist](EN-UO-Topic-character#uo-energyresist) · [UO.GetEnergyResist](EN-UO-Topic-character#uo-getenergyresist) · [UO.ResistEnergy](EN-UO-Topic-character-Part-4#uo-resistenergy) · [UO.GetResistEnergy](EN-UO-Topic-character-Part-2#uo-getresistenergy) · [UO.GetResist](EN-UO-Topic-character-Part-2#uo-getresist)

### Equipment

[UO.GetEquipment](EN-UO-Topic-character-Part-2#uo-getequipment) · [UO.ObjAtLayer](EN-UO-Topic-character-Part-4#uo-objatlayer) · [UO.ObjAtLayerEx](EN-UO-Topic-character-Part-4#uo-objatlayerex) · [UO.Equip](EN-UO-Topic-character#uo-equip) · [UO.EquipT](EN-UO-Topic-character#uo-equipt) · [UO.EquipItems](EN-UO-Topic-character#uo-equipitems) · [UO.Unequip](EN-UO-Topic-character-Part-5#uo-unequip) · [UO.UnequipItems](EN-UO-Topic-character-Part-5#uo-unequipitems) · [UO.WearItem](EN-UO-Topic-character-Part-5#uo-wearitem) · [UO.EquipLastWeapon](EN-UO-Topic-character#uo-equiplastweapon) · [UO.RemoveEarrings](EN-UO-Topic-character-Part-4#uo-removeearrings) · [UO.RemoveHat](EN-UO-Topic-character-Part-4#uo-removehat) · [UO.RemoveNeckless](EN-UO-Topic-character-Part-4#uo-removeneckless) · [UO.RemoveRing](EN-UO-Topic-character-Part-4#uo-removering)

### Dress / Undress

[UO.Dress](EN-UO-Topic-character#uo-dress) · [UO.Undress](EN-UO-Topic-character-Part-5#uo-undress) · [UO.SetDress](EN-UO-Topic-character-Part-4#uo-setdress) · [UO.UnsetDress](EN-UO-Topic-character-Part-5#uo-unsetdress) · [UO.DressSavedSet](EN-UO-Topic-character#uo-dresssavedset) · [UO.EquipDressSet](EN-UO-Topic-character#uo-equipdressset) · [UO.DressSpeed](EN-UO-Topic-character#uo-dressspeed) · [UO.SetDressSpeed](EN-UO-Topic-character-Part-4#uo-setdressspeed)

### Arm / Disarm

[UO.Arm](EN-UO-Topic-character#uo-arm) · [UO.Disarm](EN-UO-Topic-character#uo-disarm) · [UO.SetArm](EN-UO-Topic-character-Part-4#uo-setarm) · [UO.UnsetArm](EN-UO-Topic-character-Part-5#uo-unsetarm)

### Mount / Dismount

[UO.Mount](EN-UO-Topic-character-Part-4#uo-mount) · [UO.Dismount](EN-UO-Topic-character#uo-dismount)

### Paperdoll

[UO.UseSelfPaperdollScroll](EN-UO-Topic-character-Part-5#uo-useselfpaperdollscroll) · [UO.UseOtherPaperdollScroll](EN-UO-Topic-character-Part-5#uo-useotherpaperdollscroll)

### Character Layers

[All layers: purpose, meanings and examples](EN-UO-Topic-character-Part-4#uo-objatlayer). The layer number, serial of the item being worn and its graphic are different values.

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.HP

[Parameters, result and all scenarios](EN-UO-Topic-character-Part-3#uo-hp)

```csharp
var value = UO.HP();
UO.Print("HP: " + Convert.ToString(value));
```

### UO.ObjAtLayer

[Parameters, result and all scenarios](EN-UO-Topic-character-Part-4#uo-objatlayer)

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

## Reference parts

[1](EN-UO-Topic-character) · [2](EN-UO-Topic-character-Part-2) · [3](EN-UO-Topic-character-Part-3) · [4](EN-UO-Topic-character-Part-4) · [5](EN-UO-Topic-character-Part-5)

## Complete command reference

---

<a name="uo-alive"></a>
## UO.Alive

[Українська](UO-Topic-character#uo-alive) · [Русский](RU-UO-Topic-character#uo-alive) · [English](EN-UO-Topic-character#uo-alive) · [Deutsch](DE-UO-Topic-character#uo-alive) · [Français](FR-UO-Topic-character#uo-alive) · [Italiano](IT-UO-Topic-character#uo-alive) · [Español](ES-UO-Topic-character#uo-alive) · [繁體中文](ZH-TW-UO-Topic-character#uo-alive) · [日本語](JA-UO-Topic-character#uo-alive) · [한국어](KO-UO-Topic-character#uo-alive)

<a name="uo-alive-c-signatures"></a>
### C# signatures

```csharp
int UO.Alive();
int UO.Alive(object? value);
```

Checks for the presence of an object without a sign of death.

<a name="uo-alive-parameters"></a>
### Parameters

- `value` — Optional object in the forms shown: serial number/hex string, self, lasttarget, or registered name AddObject. This is not type. Without an argument, self is read. Unknown text in some forms causes a conversion error; check the name before calling.

<a name="uo-alive-return-value"></a>
### Return value

Numeric flag int: 1 (condition met), 0 (condition not met). This is a numeric flag: in C# check result != 0 or result == 0. Direct comparison of int with true/false and if (result) is not allowed. 1 - positive serial exists and is not marked dead. The famous item also gives 1: this is not the mobile filter. A dead/missing object gives 0.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-alive-behavior"></a>
### Behavior

- Reads the local model: does not open target, does not request status, does not change the flag, and does not send the packet. A destroyed object is considered missing even before the entry is deleted from the dictionary.
- The result is a separate reading. The world can change between Exists and the next challenge; multiple queries do not form an atomic snapshot.

<a name="uo-alive-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-alive-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Alive();
UO.Print("Alive: " + Convert.ToString(result));
```

<a name="uo-alive-1-check-your-own-state---direct-script"></a>
#### 1. Check your own state - direct script

**Parameters and execution flow:**

- Empty parentheses read self. active saves the result once; true and false define two branches. Print only displays an example message.

```csharp
var active = UO.Alive();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-alive-2-selected-object-and-full-function-readstate---script-function"></a>
#### 2. Selected object and full function ReadState - script function

**Parameters and execution flow:**

- lasttarget - previously selected object. Exists checks for its presence. obj is the only parameter ReadState; the function returns the result of the command without modification. Its definition is included in the copied code.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.Alive(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-alive-3-notice-a-change-in-half-a-second---script-class"></a>
#### 3. Notice a change in half a second - script class

**Parameters and execution flow:**

- Two calls without arguments read self, UO.Wait(500) sets 500 milliseconds. Two images are compared; intermediate transitions may be skipped. There is no endless waiting.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.Alive();
        await Delay(500);
        var after = UO.Alive();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-alive-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-alive-uoalive--uoalive"></a>
#### `UO.Alive()` — `UO.Alive()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Alive]`](EN-Runtime-Helpers-A#helper-a8acc412a4772961).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](EN-Runtime-Helpers-7#helper-792afe6d25ddc95a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](EN-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](EN-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](EN-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="uo-alive-uoalivevalue--uoaliveany"></a>
#### `UO.Alive(value)` — `UO.Alive(Any)`

**Parameters:** `value` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Alive]`](EN-Runtime-Helpers-A#helper-a8acc412a4772961).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](EN-Runtime-Helpers-F#helper-fdd5f51c4afe19ee).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](EN-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](EN-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](EN-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-arm"></a>
## UO.Arm

[Українська](UO-Topic-character#uo-arm) · [Русский](RU-UO-Topic-character#uo-arm) · [English](EN-UO-Topic-character#uo-arm) · [Deutsch](DE-UO-Topic-character#uo-arm) · [Français](FR-UO-Topic-character#uo-arm) · [Italiano](IT-UO-Topic-character#uo-arm) · [Español](ES-UO-Topic-character#uo-arm) · [繁體中文](ZH-TW-UO-Topic-character#uo-arm) · [日本語](JA-UO-Topic-character#uo-arm) · [한국어](KO-UO-Topic-character#uo-arm)

<a name="uo-arm-c-signatures"></a>
### C# signatures

```csharp
void UO.Arm(object? name);
```

Restores a previously saved named set of weapons and shields.

<a name="uo-arm-parameters"></a>
### Parameters

- `name` — String name of the set, such as "travel" or "battle". Names are case insensitive. Clothing and weapon sets are kept separately: the same name is allowed in both. This is not a ID thing or a filename. Only SetDress allows the absence of a name: then a separate set is recorded for DressSavedSet/EquipDressSet.

<a name="uo-arm-return-value"></a>
### Return value

void - no value. Call on a separate line; do not assign the result or compare it to true. Saving and deleting changes the entry, not the equipment.

<a name="uo-arm-behavior"></a>
### Behavior

- Clothing: layers 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Weapons: 1 and 2 only. Hair, beard, backpack, animal and bank are not included in these sets.
- Specific serial already loaded things are recorded in their own layers. Saving the same name again replaces the entry. Empty layers also make sense: when restored, the corresponding occupied layer will be released into its own backpack. Therefore, a saved completely empty set removes things from its layers.
- The set is stored in the runtime state. The call itself does not create a file and does not guarantee that the set will be transferred to another profile or a new runtime. First, save the desired set in its used state. Loading/saving the general state of the client is a separate mechanism.
- An exact match between the current and saved ID is skipped, without being used/raised again. A missing item is not replaced by a similar type. The failure of one operation does not cancel successful ones and does not interfere with the attempts of others; There is no automatic rollback. Need connection and loaded stuff. When removed, a real backpack is used.
- UO.Set("equipfordress", 0) selects the request to use the item (initial mode); non-zero value - pickup/equip. The desired wearable layer is checked in both modes. An item already worn cannot be switched by repeated use. DressSpeed is valid after the accepted request, withdrawal additionally respects DropDelay.
- Dress and Arm return void even on failure. The message that requests have been accepted does not mean confirmation by the server. For continuation dependent on donning, check actual layers with limited expectation.
- [UO.SetDress](EN-UO-Topic-character-Part-4#uo-setdress) · [UO.Dress](EN-UO-Topic-character#uo-dress) · [UO.DressSavedSet](EN-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](EN-UO-Topic-character-Part-4#uo-setarm) · [UO.Arm](EN-UO-Topic-character#uo-arm) · [UO.DressSpeed](EN-UO-Topic-character#uo-dressspeed)

<a name="uo-arm-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-arm-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Arm");
UO.Arm("battle");
```

<a name="uo-arm-1-direct-use---direct-script"></a>
#### 1. Direct use - direct script

**Parameters and execution flow:**

- The required set must be saved earlier in the same runtime state. Don't call SetDress/SetArm just before each restore: this will overwrite the target with the current items.

```csharp
UO.Arm("battle");
```

<a name="uo-arm-2-names-and-query-mode---script-function"></a>
#### 2. Names and Query Mode - Script Function

**Parameters and execution flow:**

- A non-zero equipfordress selects pickup/equip; 350 — milliseconds DressSpeed. These settings remain at runtime after the example. Removal and donning is decided by the server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    UO.Arm("battle");
    return null;
}
```

<a name="uo-arm-3-complete-helper-script---script-class"></a>
#### 3. Complete Helper Script - Script Class

**Parameters and execution flow:**

- lasttarget — ID things that should be included in a previously saved set. The control layer 3 means shoes, 1 means right hand. AwaitSlot makes up to 20 checks with a 100 ms pause and does not repeat the command. This confirms only the selected item, not the entire set.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        UO.Arm("battle");
        return AwaitSlot(1, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-arm-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-arm-uoarmname--uoarmstring"></a>
#### `UO.Arm(name)` — `UO.Arm(String)`

**Parameters:** `name` (String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Arm`](EN-Runtime-Helpers-F#helper-f63ff3905cab5841).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](EN-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip(name, armSets, weaponLayers, "Weapon set requests processed.", "No weapons set with setarm.")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Arm(string name)

            => Equip(name, armSets, weaponLayers, "Weapon set requests processed.", "No weapons set with setarm.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-armor"></a>
## UO.Armor

[Українська](UO-Topic-character#uo-armor) · [Русский](RU-UO-Topic-character#uo-armor) · [English](EN-UO-Topic-character#uo-armor) · [Deutsch](DE-UO-Topic-character#uo-armor) · [Français](FR-UO-Topic-character#uo-armor) · [Italiano](IT-UO-Topic-character#uo-armor) · [Español](ES-UO-Topic-character#uo-armor) · [繁體中文](ZH-TW-UO-Topic-character#uo-armor) · [日本語](JA-UO-Topic-character#uo-armor) · [한국어](KO-UO-Topic-character#uo-armor)

<a name="uo-armor-c-signatures"></a>
### C# signatures

```csharp
int UO.Armor();
```

Reads the current character's resistance field: physical armor/resistance.

<a name="uo-armor-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-armor-return-value"></a>
### Return value

int — signed status value, -32768..32767 in the client model. The negative value is retained. 0 can be real resistance, lack of data or missing/destroyed Player; GetResist also gives 0 for an unknown selector. This is not a bool, ID, skill or resistance limit. 1 means one point, not success.

<a name="uo-armor-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reading on the game thread takes Player.PhysicalResistance if the current Player exists and has not been destroyed; otherwise 0. Equipment is not sorted, bonuses are not recalculated, status is not requested, and there is no waiting for updates. A present ghost is not equal to a destroyed Player.
- PhysicalResistance - server armor/status field: the classic server can transmit armor rating, and rules with resistances can transmit physical resistance. API does not convert from one to the other and does not calculate the percentage of damage reduction. Armor and physical aliases read the same field.
- CharacterStatus checks the required body before changing the name, health and own characteristics, then translates each resistance word into a signed Int16. A trimmed mandatory body does not change the previous data. The optional tail type 6 retains the same rules; resistance commands do not read maximum limits from it.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- These functions register the API. They do not run again for every command call. C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-armor-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-armor-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Armor();
UO.Print("Armor: " + Convert.ToString(result));
```

<a name="uo-armor-1-print-saved-value---direct-script"></a>
#### 1. Print saved value - direct script

**Parameters and execution flow:**

- value stores the result of one call. Convert.ToString formats the number for the log. There are no arguments: you can read your own character.

```csharp
var value = UO.Armor();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="uo-armor-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- Between before and after there are UO.Wait(500) milliseconds; difference can be negative. Interim updates may be missed. The pause refers to the example, not the delay API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Armor();
    await Delay(500);
    var after = UO.Armor();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-armor-3-complete-minimum-resistance-test-function---script-class"></a>
#### 3. Complete Minimum Resistance Test Function - Script Class

**Parameters and execution flow:**

- minimum=50 is an example of a requirement, not a client limit. ResistanceAtLeast rejects the missing Player, reads one value and returns bool: true or false if value >= minimum. The resistance itself is not bool. The function is fully declared below.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Armor();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-armor-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-armor-uoarmor--uoarmor"></a>
#### `UO.Armor()` — `UO.Armor()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-1#helper-122de3509b6c7202).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](EN-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "armor": return new InjectionValue(bridge.Armor);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-charname"></a>
## UO.CharName

[Українська](UO-Topic-character#uo-charname) · [Русский](RU-UO-Topic-character#uo-charname) · [English](EN-UO-Topic-character#uo-charname) · [Deutsch](DE-UO-Topic-character#uo-charname) · [Français](FR-UO-Topic-character#uo-charname) · [Italiano](IT-UO-Topic-character#uo-charname) · [Español](ES-UO-Topic-character#uo-charname) · [繁體中文](ZH-TW-UO-Topic-character#uo-charname) · [日本語](JA-UO-Topic-character#uo-charname) · [한국어](KO-UO-Topic-character#uo-charname)

<a name="uo-charname-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.CharName();
```

Reads the character's name.

<a name="uo-charname-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-charname-return-value"></a>
### Return value

string is a name known to the client. An empty string means an empty/unknown value or no object. This is not serial or a profile path. The game name/title is not translated by language IDE.

<a name="uo-charname-behavior"></a>
### Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-charname-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-charname-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.CharName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-charname-1-show-text-after-login---direct-script"></a>
#### 1. Show text after login - direct script

**Parameters and execution flow:**

- There are no parameters: self is read.
- The empty string is handled explicitly; this is not the text "0".

```csharp
var text = UO.CharName();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-charname-2-add-text-to-log-message---script-function"></a>
#### 2. Add text to log message - script function

**Parameters and execution flow:**

- Your character is read, the value is stored as a line.
- The + operator joins strings; Convert.ToString is not needed for this result.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.CharName();
    UO.Print("Player имя: " + text);
    return null;
}
```

<a name="uo-charname-3-compare-two-snapshots---scenario-class"></a>
#### 3. Compare two snapshots - scenario class

**Parameters and execution flow:**

- Both calls refer to self; UO.Wait sets the pause 1000 ms.
- The difference may mean updating data or leaving the world. The example does not change the name or title.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var previous = UO.CharName();
        await Delay(1000);
        var current = UO.CharName();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-charname-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-charname-uocharname--uocharname"></a>
#### `UO.CharName()` — `UO.CharName()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-B#helper-b325dfd5b1521cd1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](EN-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getname":

                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-chartitle"></a>
## UO.CharTitle

[Українська](UO-Topic-character#uo-chartitle) · [Русский](RU-UO-Topic-character#uo-chartitle) · [English](EN-UO-Topic-character#uo-chartitle) · [Deutsch](DE-UO-Topic-character#uo-chartitle) · [Français](FR-UO-Topic-character#uo-chartitle) · [Italiano](IT-UO-Topic-character#uo-chartitle) · [Español](ES-UO-Topic-character#uo-chartitle) · [繁體中文](ZH-TW-UO-Topic-character#uo-chartitle) · [日本語](JA-UO-Topic-character#uo-chartitle) · [한국어](KO-UO-Topic-character#uo-chartitle)

<a name="uo-chartitle-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.CharTitle();
```

Reads the character's title.

<a name="uo-chartitle-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-chartitle-return-value"></a>
### Return value

string is a title known to the client. An empty string means an empty/unknown value or no object. This is not serial or a profile path. The game name/title is not translated by language IDE.

<a name="uo-chartitle-behavior"></a>
### Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-chartitle-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-chartitle-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.CharTitle();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-chartitle-1-show-text-after-login---direct-script"></a>
#### 1. Show text after login - direct script

**Parameters and execution flow:**

- There are no parameters: self is read.
- The empty string is handled explicitly; this is not the text "0".

```csharp
var text = UO.CharTitle();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-chartitle-2-add-text-to-log-message---script-function"></a>
#### 2. Add text to log message - script function

**Parameters and execution flow:**

- Your character is read, the value is stored as a line.
- The + operator joins strings; Convert.ToString is not needed for this result.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.CharTitle();
    UO.Print("Player титул: " + text);
    return null;
}
```

<a name="uo-chartitle-3-compare-two-snapshots---scenario-class"></a>
#### 3. Compare two snapshots - scenario class

**Parameters and execution flow:**

- Both calls refer to self; UO.Wait sets the pause 1000 ms.
- The difference may mean updating data or leaving the world. The example does not change the name or title.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var previous = UO.CharTitle();
        await Delay(1000);
        var current = UO.CharTitle();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-chartitle-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-chartitle-uochartitle--uochartitle"></a>
#### `UO.CharTitle()` — `UO.CharTitle()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-A#helper-abdb35ebecf059ca).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`](EN-Runtime-Helpers-A#helper-a99463f681371ae4): `bridge.CharacterTitle`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "chartitle": return new InjectionValue(bridge.CharacterTitle);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-charactertitle"></a>
## UO.CharacterTitle

[Українська](UO-Topic-character#uo-charactertitle) · [Русский](RU-UO-Topic-character#uo-charactertitle) · [English](EN-UO-Topic-character#uo-charactertitle) · [Deutsch](DE-UO-Topic-character#uo-charactertitle) · [Français](FR-UO-Topic-character#uo-charactertitle) · [Italiano](IT-UO-Topic-character#uo-charactertitle) · [Español](ES-UO-Topic-character#uo-charactertitle) · [繁體中文](ZH-TW-UO-Topic-character#uo-charactertitle) · [日本語](JA-UO-Topic-character#uo-charactertitle) · [한국어](KO-UO-Topic-character#uo-charactertitle)

<a name="uo-charactertitle-c-signatures"></a>
### C# signatures

```csharp
string UO.CharacterTitle();
```

Reads the character's title.

<a name="uo-charactertitle-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-charactertitle-return-value"></a>
### Return value

string is a title known to the client. An empty string means an empty/unknown value or no object. This is not serial or a profile path. The game name/title is not translated by language IDE.

<a name="uo-charactertitle-behavior"></a>
### Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-charactertitle-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-charactertitle-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.CharacterTitle();
UO.Print("CharacterTitle: " + Convert.ToString(result));
```

<a name="uo-charactertitle-1-show-text-after-login---direct-script"></a>
#### 1. Show text after login - direct script

**Parameters and execution flow:**

- There are no parameters: self is read.
- The empty string is handled explicitly; this is not the text "0".

```csharp
var text = UO.CharacterTitle();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-charactertitle-2-add-text-to-log-message---script-function"></a>
#### 2. Add text to log message - script function

**Parameters and execution flow:**

- Your character is read, the value is stored as a line.
- The + operator joins strings; Convert.ToString is not needed for this result.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.CharacterTitle();
    UO.Print("Player титул: " + text);
    return null;
}
```

<a name="uo-charactertitle-3-compare-two-snapshots---scenario-class"></a>
#### 3. Compare two snapshots - scenario class

**Parameters and execution flow:**

- Both calls refer to self; UO.Wait sets the pause 1000 ms.
- The difference may mean updating data or leaving the world. The example does not change the name or title.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var previous = UO.CharacterTitle();
        await Delay(1000);
        var current = UO.CharacterTitle();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-charactertitle-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-charactertitle-uocharactertitle--uocharactertitle"></a>
#### `UO.CharacterTitle()` — `UO.CharacterTitle()`

**Parameters:** No parameters.

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [CharacterTitle]`](EN-Runtime-Helpers-2#helper-25f1a82d3cec42ab).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`](EN-Runtime-Helpers-A#helper-a99463f681371ae4): `bridge.CharacterTitle`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.CharacterTitle
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddText`](EN-Runtime-Helpers-6#helper-69230d5b0add3341).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-coldresist"></a>
## UO.ColdResist

[Українська](UO-Topic-character#uo-coldresist) · [Русский](RU-UO-Topic-character#uo-coldresist) · [English](EN-UO-Topic-character#uo-coldresist) · [Deutsch](DE-UO-Topic-character#uo-coldresist) · [Français](FR-UO-Topic-character#uo-coldresist) · [Italiano](IT-UO-Topic-character#uo-coldresist) · [Español](ES-UO-Topic-character#uo-coldresist) · [繁體中文](ZH-TW-UO-Topic-character#uo-coldresist) · [日本語](JA-UO-Topic-character#uo-coldresist) · [한국어](KO-UO-Topic-character#uo-coldresist)

<a name="uo-coldresist-c-signatures"></a>
### C# signatures

```csharp
int UO.ColdResist();
```

Reads the current character's resistance field: cold.

<a name="uo-coldresist-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-coldresist-return-value"></a>
### Return value

int — signed status value, -32768..32767 in the client model. The negative value is retained. 0 can be real resistance, lack of data or missing/destroyed Player; GetResist also gives 0 for an unknown selector. This is not a bool, ID, skill or resistance limit. 1 means one point, not success.

<a name="uo-coldresist-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reading on the game thread takes Player.ColdResistance if the current Player exists and has not been destroyed; otherwise 0. Equipment is not sorted, bonuses are not recalculated, status is not requested, and there is no waiting for updates. A present ghost is not equal to a destroyed Player.
- Elemental fields come in extended CharacterStatus (0x11), type >= 4. The command itself does not check the server epoch. Compact/old status without these fields leaves the previous cache; The new Player is originally 0. Poison Resistance is not a Poisoned flag; It's also not a Resisting Spells skill.
- CharacterStatus checks the required body before changing the name, health and own characteristics, then translates each resistance word into a signed Int16. A trimmed mandatory body does not change the previous data. The optional tail type 6 retains the same rules; resistance commands do not read maximum limits from it.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- These functions register the API. They do not run again for every command call. C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-coldresist-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-coldresist-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.ColdResist();
UO.Print("ColdResist: " + Convert.ToString(result));
```

<a name="uo-coldresist-1-print-saved-value---direct-script"></a>
#### 1. Print saved value - direct script

**Parameters and execution flow:**

- value stores the result of one call. Convert.ToString formats the number for the log. There are no arguments: you can read your own character.

```csharp
var value = UO.ColdResist();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="uo-coldresist-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- Between before and after there are UO.Wait(500) milliseconds; difference can be negative. Interim updates may be missed. The pause refers to the example, not the delay API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ColdResist();
    await Delay(500);
    var after = UO.ColdResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-coldresist-3-complete-minimum-resistance-test-function---script-class"></a>
#### 3. Complete Minimum Resistance Test Function - Script Class

**Parameters and execution flow:**

- minimum=50 is an example of a requirement, not a client limit. ResistanceAtLeast rejects the missing Player, reads one value and returns bool: true or false if value >= minimum. The resistance itself is not bool. The function is fully declared below.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.ColdResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-coldresist-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-coldresist-uocoldresist--uocoldresist"></a>
#### `UO.ColdResist()` — `UO.ColdResist()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-5#helper-54c7b278180982ba).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](EN-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "coldresist": return new InjectionValue(bridge.ColdResistance);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dead"></a>
## UO.Dead

[Українська](UO-Topic-character#uo-dead) · [Русский](RU-UO-Topic-character#uo-dead) · [English](EN-UO-Topic-character#uo-dead) · [Deutsch](DE-UO-Topic-character#uo-dead) · [Français](FR-UO-Topic-character#uo-dead) · [Italiano](IT-UO-Topic-character#uo-dead) · [Español](ES-UO-Topic-character#uo-dead) · [繁體中文](ZH-TW-UO-Topic-character#uo-dead) · [日本語](JA-UO-Topic-character#uo-dead) · [한국어](KO-UO-Topic-character#uo-dead)

<a name="uo-dead-c-signatures"></a>
### C# signatures

```csharp
int UO.Dead();
int UO.Dead(object? id);
```

Checks character death.

<a name="uo-dead-parameters"></a>
### Parameters

- `id` — Optional object in the forms shown: serial number/hex string, self, lasttarget, or registered name AddObject. This is not type. Without an argument, self is read. Unknown text in some forms causes a conversion error; check the name before calling.

<a name="uo-dead-return-value"></a>
### Return value

Numeric flag int: 1 (condition met), 0 (condition not met). This is a numeric flag: in C# check result != 0 or result == 0. Direct comparison of int with true/false and if (result) is not allowed. 1 - mobile has IsDead, 0 has no sign or mobile is absent. HP=0 by itself does not mean death.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-dead-behavior"></a>
### Behavior

- Reads the local model: does not open target, does not request status, does not change the flag, and does not send the packet. A destroyed object is considered missing even before the entry is deleted from the dictionary.
- The result is a separate reading. The world can change between Exists and the next challenge; multiple queries do not form an atomic snapshot.

<a name="uo-dead-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-dead-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Dead();
UO.Print("Dead: " + Convert.ToString(result));
```

<a name="uo-dead-1-check-your-own-state---direct-script"></a>
#### 1. Check your own state - direct script

**Parameters and execution flow:**

- Empty parentheses read self. active saves the result once; true and false define two branches. Print only displays an example message.

```csharp
var active = UO.Dead();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dead-2-selected-object-and-full-function-readstate---script-function"></a>
#### 2. Selected object and full function ReadState - script function

**Parameters and execution flow:**

- lasttarget - previously selected object. Exists checks for its presence. obj is the only parameter ReadState; the function returns the result of the command without modification. Its definition is included in the copied code.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.Dead(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dead-3-notice-a-change-in-half-a-second---script-class"></a>
#### 3. Notice a change in half a second - script class

**Parameters and execution flow:**

- Two calls without arguments read self, UO.Wait(500) sets 500 milliseconds. Two images are compared; intermediate transitions may be skipped. There is no endless waiting.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.Dead();
        await Delay(500);
        var after = UO.Dead();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dead-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-dead-uodead--uodead"></a>
#### `UO.Dead()` — `UO.Dead()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Dead`](EN-Runtime-Helpers-0#helper-073c12548d615b55).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](EN-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Dead() => bridge.Dead();
```

<a name="uo-dead-uodeadid--uodeadany"></a>
#### `UO.Dead(id)` — `UO.Dead(Any)`

**Parameters:** `id` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Dead`](EN-Runtime-Helpers-F#helper-fdb6ac45845269ee).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.Dead`](EN-Runtime-Helpers-0#helper-073c12548d615b55): `Dead()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`](EN-Runtime-Helpers-C#helper-cb32827cbd39bb26): `bridge.IsDead(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Dead(InjectionValue id)

        {

            int serial = GetObject(id);

            if (serial == bridge.Self)

                return Dead();

            return serial > 0 ? bridge.IsDead(serial) : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dex"></a>
## UO.Dex

[Українська](UO-Topic-character#uo-dex) · [Русский](RU-UO-Topic-character#uo-dex) · [English](EN-UO-Topic-character#uo-dex) · [Deutsch](DE-UO-Topic-character#uo-dex) · [Français](FR-UO-Topic-character#uo-dex) · [Italiano](IT-UO-Topic-character#uo-dex) · [Español](ES-UO-Topic-character#uo-dex) · [繁體中文](ZH-TW-UO-Topic-character#uo-dex) · [日本語](JA-UO-Topic-character#uo-dex) · [한국어](KO-UO-Topic-character#uo-dex)

<a name="uo-dex-c-signatures"></a>
### C# signatures

```csharp
int UO.Dex();
```

Reads the character's current Dexterity, DEX.

<a name="uo-dex-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-dex-return-value"></a>
### Return value

int — current stat points, 0..65535 in the client model; not percentage, ID, skill, lock mode or bool. 0 also means missing/deleted character or inaccessible object. Compare with the numerical requirement, not == true. This is not a stat cap or a guaranteed base value without modifiers.

<a name="uo-dex-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reads Player.Dexterity if Player exists and has not been destroyed; otherwise 0. A dead character present is not a removed object. The stat is not calculated from HP, mana, or stamina.
- GetStr/GetInt/GetDex accept ObjID. Data PlayerMobile is only available for self; for another serial - 0, even for loaded mobile. Someone else's characteristics are not substituted or guessed.
- Invoke reads on the game thread with the ability to cancel the wait by script. Does not query status, does not open target, does not send a packet, does not change the characteristic and does not add delay.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool. `UO.Dex()`, `UO.Dexterity()`, `UO.GetDex()`, `UO.GetDexterity()`.

<a name="uo-dex-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-dex-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Dex();
UO.Print("Dex: " + Convert.ToString(result));
```

<a name="uo-dex-1-read-and-display-points---direct-script"></a>
#### 1. Read and display points - direct script

**Parameters and execution flow:**

- value stores the numeric result; Convert.ToString just formats it for the journal. There are no arguments or character actions.

```csharp
var value = UO.Dex();
UO.Print("Dexterity: " + Convert.ToString(value));
```

<a name="uo-dex-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- before and after separate 1000 ms; UO.Wait added to the example. change=after-before can be positive, zero or negative. By itself, it does not distinguish between all intermediate updates and exit from the world.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Dex();
    await Delay(1000);
    var after = UO.Dex();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-dex-3-complete-requirement-validation-function---script-class"></a>
#### 3. Complete Requirement Validation Function - Script Class

**Parameters and execution flow:**

- minimum=80 is an example of a requirement, not a client limit. AttributeAtLeast(minimum) rejects the missing character, reads the characteristic once and returns bool: true or false if >= minimum. The logical meaning is given by the comparison, not the characteristic itself.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Dex();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dex-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-dex-uodex--uodex"></a>
#### `UO.Dex()` — `UO.Dex()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-3#helper-370b10fb1e8f9df6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](EN-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dex": return new InjectionValue(bridge.Dexterity);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dexterity"></a>
## UO.Dexterity

[Українська](UO-Topic-character#uo-dexterity) · [Русский](RU-UO-Topic-character#uo-dexterity) · [English](EN-UO-Topic-character#uo-dexterity) · [Deutsch](DE-UO-Topic-character#uo-dexterity) · [Français](FR-UO-Topic-character#uo-dexterity) · [Italiano](IT-UO-Topic-character#uo-dexterity) · [Español](ES-UO-Topic-character#uo-dexterity) · [繁體中文](ZH-TW-UO-Topic-character#uo-dexterity) · [日本語](JA-UO-Topic-character#uo-dexterity) · [한국어](KO-UO-Topic-character#uo-dexterity)

<a name="uo-dexterity-c-signatures"></a>
### C# signatures

```csharp
int UO.Dexterity();
```

Reads the character's current Dexterity, DEX.

<a name="uo-dexterity-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-dexterity-return-value"></a>
### Return value

int — current stat points, 0..65535 in the client model; not percentage, ID, skill, lock mode or bool. 0 also means missing/deleted character or inaccessible object. Compare with the numerical requirement, not == true. This is not a stat cap or a guaranteed base value without modifiers.

<a name="uo-dexterity-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reads Player.Dexterity if Player exists and has not been destroyed; otherwise 0. A dead character present is not a removed object. The stat is not calculated from HP, mana, or stamina.
- GetStr/GetInt/GetDex accept ObjID. Data PlayerMobile is only available for self; for another serial - 0, even for loaded mobile. Someone else's characteristics are not substituted or guessed.
- Invoke reads on the game thread with the ability to cancel the wait by script. Does not query status, does not open target, does not send a packet, does not change the characteristic and does not add delay.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool. `UO.Dex()`, `UO.Dexterity()`, `UO.GetDex()`, `UO.GetDexterity()`.

<a name="uo-dexterity-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-dexterity-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Dexterity();
UO.Print("Dexterity: " + Convert.ToString(result));
```

<a name="uo-dexterity-1-read-and-display-points---direct-script"></a>
#### 1. Read and display points - direct script

**Parameters and execution flow:**

- value stores the numeric result; Convert.ToString just formats it for the journal. There are no arguments or character actions.

```csharp
var value = UO.Dexterity();
UO.Print("Dexterity: " + Convert.ToString(value));
```

<a name="uo-dexterity-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- before and after separate 1000 ms; UO.Wait added to the example. change=after-before can be positive, zero or negative. By itself, it does not distinguish between all intermediate updates and exit from the world.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Dexterity();
    await Delay(1000);
    var after = UO.Dexterity();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-dexterity-3-complete-requirement-validation-function---script-class"></a>
#### 3. Complete Requirement Validation Function - Script Class

**Parameters and execution flow:**

- minimum=80 is an example of a requirement, not a client limit. AttributeAtLeast(minimum) rejects the missing character, reads the characteristic once and returns bool: true or false if >= minimum. The logical meaning is given by the comparison, not the characteristic itself.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Dexterity();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dexterity-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-dexterity-uodexterity--uodexterity"></a>
#### `UO.Dexterity()` — `UO.Dexterity()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Dexterity]`](EN-Runtime-Helpers-1#helper-15de8bcbcf0cc470).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](EN-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.Dexterity
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](EN-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-disarm"></a>
## UO.Disarm

[Українська](UO-Topic-character#uo-disarm) · [Русский](RU-UO-Topic-character#uo-disarm) · [English](EN-UO-Topic-character#uo-disarm) · [Deutsch](DE-UO-Topic-character#uo-disarm) · [Français](FR-UO-Topic-character#uo-disarm) · [Italiano](IT-UO-Topic-character#uo-disarm) · [Español](ES-UO-Topic-character#uo-disarm) · [繁體中文](ZH-TW-UO-Topic-character#uo-disarm) · [日本語](JA-UO-Topic-character#uo-disarm) · [한국어](KO-UO-Topic-character#uo-disarm)

<a name="uo-disarm-c-signatures"></a>
### C# signatures

```csharp
int UO.Disarm();
```

Removes weapons and shields from hands: layers 1 and 2. Does not affect clothing.

<a name="uo-disarm-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-disarm-return-value"></a>
### Return value

Numerical flag int: 1 (condition met) - local operation accepted, 0 (condition not met) - refusal. This is not a server confirmation, not ID, and not a quantity. The server may fail later; check the actual equipment after answering.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-disarm-behavior"></a>
### Behavior

- Need loaded items and free hand dragging. When removed, a real self backpack is required: the spare GrabBag is not used. Unknown, destroyed and unsuitable items are rejected. Other people's items cannot be removed via UnequipItems. A set is not an atomic transaction.
- EquipItems/UnequipItems apply DressSpeed after the accepted operation before the next element; Disarm/Undress - after each occupied layer. The withdrawal additionally respects DropDelay when the carry is accepted. The same settings of other runtimes do not change; acceleration does not override server limitations.
- An incorrect call form, an unknown layer name, or a value that is not convertible to a number may cause a script error instead of 0. The equipment snapshot only contains data that has already been loaded. In the assistant, ChangeAndConfirm layer=1 is the right hand: for another thing, pass its real layer.
- For an array, 1 means that all listed operations are accepted; in case of any refusal, 0 is returned. The remaining elements are still processed, there is no rollback. An empty array produces 1 with no action. Disarm/Undress give 1 also when the required layers are already empty; partial failure gives 0.
- [UO.EquipItems](EN-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](EN-UO-Topic-character-Part-5#uo-unequipitems) · [UO.DressSpeed](EN-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](EN-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](EN-UO-Topic-character-Part-4#uo-objatlayerex)

<a name="uo-disarm-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-disarm-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Disarm();
UO.Print("Disarm: " + Convert.ToString(result));
```

<a name="uo-disarm-1-disarm---one-selected-item-or-layer---direct-script"></a>
#### 1. Disarm - One selected item or layer - direct script

**Parameters and execution flow:**

- First, select the appropriate item in the game: lasttarget - its ID. In the Equip/WearItem example, the 1 layer requires an off-hand weapon. Unequip(1) removes the right hand; Disarm/Undress work with their own fixed layers. There are no automatic replays after a refusal.

```csharp
return UO.Disarm();
```

<a name="uo-disarm-2-disarm---two-items-and-saved-id---script-function"></a>
#### 2. Disarm - Two items and saved ID - script function

**Parameters and execution flow:**

- To equip, 0x0F5E is an example of a sword, 0x1B76 is an example of a shield. FindType looks for them among the loaded items of the backpack, ASC converts the returned hex-ID. For removal, the own current layers are read. If the required item is not available, the script ends. The array stores two ID; Each item is transferred entirely.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = UO.ObjAtLayerEx(1, UO.Self());
    var second = UO.ObjAtLayerEx(2, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    return UO.Disarm();
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-disarm-3-disarm---full-function-with-limited-wait---script-class"></a>
#### 3. Disarm - Full function with limited wait - script class

**Parameters and execution flow:**

- ChangeAndConfirm executes the command once. Then checks the actual state up to 20 times with a pause of 100 ms. 1 - the check saw the expected state, 0 - failure or expired wait. This is the result of our helper, not a new built-in command. Calling the operation itself may also take time.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        return ChangeAndConfirm();
        return null;
    }

    dynamic ChangeAndConfirm()
    {
        if (!(Truth(UO.Disarm())))
        {
            return 0;
        }

        dynamic[] layers = new dynamic[checked((int)(1) + 1)];
        layers[0] = 1;
        layers[1] = 2;
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            dynamic empty = true;
            for (int i = (int)(0); i <= ArrayLength(layers) - 1; i += (int)(1))
            {
                if (Truth(UO.ObjAtLayerEx(layers[i], UO.Self()) != 0))
                {
                    empty = false;
                }
            }

            if (Truth(empty))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-disarm-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-disarm-uodisarm--uodisarm"></a>
#### `UO.Disarm()` — `UO.Disarm()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Disarm`](EN-Runtime-Helpers-B#helper-b6fdeabdeb9dfb7a).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](EN-Runtime-Helpers-6#helper-656f4979bb61a402): `Unequip(weaponLayers, "Weapons disarmed.")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Disarm()

            => Unequip(weaponLayers, "Weapons disarmed.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dismount"></a>
## UO.Dismount

[Українська](UO-Topic-character#uo-dismount) · [Русский](RU-UO-Topic-character#uo-dismount) · [English](EN-UO-Topic-character#uo-dismount) · [Deutsch](DE-UO-Topic-character#uo-dismount) · [Français](FR-UO-Topic-character#uo-dismount) · [Italiano](IT-UO-Topic-character#uo-dismount) · [Español](ES-UO-Topic-character#uo-dismount) · [繁體中文](ZH-TW-UO-Topic-character#uo-dismount) · [日本語](JA-UO-Topic-character#uo-dismount) · [한국어](KO-UO-Topic-character#uo-dismount)

<a name="uo-dismount-c-signatures"></a>
### C# signatures

```csharp
void UO.Dismount();
```

Requests dismounting if the character is currently mounted.

<a name="uo-dismount-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-dismount-return-value"></a>
### Return value

void - no return value. Call as a separate line, do not compare the result with 1/true. Check the 25 layer after the server responds.

<a name="uo-dismount-behavior"></a>
### Behavior

- The command sends a request to use the protocol object UO (0x06), without mouse emulation. It bypasses the interface's common double-click handler: in war mode, the request is not replaced by an attack.
- The state of the mount is read from the layer 25. It changes after the server data; returning from the command does not confirm the completion of the landing/dismounting.
- Repeated mount/dismount requests are temporarily merged: no new request is sent until a layer change, character change, or 5 seconds have passed. This protects against duplication between scripts.
- If the character is absent, out of game or for a dead character, the request is not sent. The final rules for ownership, availability and seating are determined by the server.
- If layer 25 is empty, there is no prompt and paperdoll does not open. A service boat item with the graphic 0x3E96 does not count as a normal mount for that team.
- UO.Exec("dismount") calls the same handler and uses the same replay protection. You cannot pass parameters in the dismount line: an extra argument causes an error and does not send the request.

<a name="uo-dismount-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-dismount-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Dismount");
UO.Dismount();
```

<a name="uo-dismount-1-request-dismounting---direct-script"></a>
#### 1. Request dismounting - direct script

**Parameters and execution flow:**

- There are no parameters. There is no return value either.

```csharp
UO.Dismount();
```

<a name="uo-dismount-2-check-for-presence-of-mounted-item-before-request---script-function"></a>
#### 2. Check for presence of mounted item before request - script function

**Parameters and execution flow:**

- ridden — ID of the layer item, not the target for calling Mount again. Dismount takes zero arguments.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ridden = UO.ObjAtLayer(25);
    if (Truth(ridden == 0))
    {
        UO.Print("No loaded mount layer");
        return null;
    }

    UO.Print("Mounted item ID: " + Convert.ToString(ridden));
    UO.Dismount();
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dismount-3-complete-empty-layer-wait-function---script-class"></a>
#### 3. Complete Empty Layer Wait Function - Script Class

**Parameters and execution flow:**

- Helper returns true if the layer is already empty or became empty within the expectation. It sends no more than one request.
- This is a check of the client state after the server response, not the return value of UO.Dismount.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var dismounted = await TryDismount();
        UO.Print("Mount layer empty: " + Convert.ToString(dismounted));
        return null;
    }

    async Task<dynamic> TryDismount()
    {
        if (Truth(UO.ObjAtLayer(25) == 0))
        {
            return true;
        }

        UO.Dismount();
        var attempts = 0;
        while (Truth(attempts < 20))
        {
            if (Truth(UO.ObjAtLayer(25) == 0))
            {
                return true;
            }

            await Delay(50);
            attempts = attempts + 1;
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dismount-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-dismount-uodismount--uodismount"></a>
#### `UO.Dismount()` — `UO.Dismount()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-E#helper-e2f033803e88ec43).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dismount`](EN-Runtime-Helpers-2#helper-25c0883e925315b4): `bridge.Dismount()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dismount": bridge.Dismount(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dress"></a>
## UO.Dress

[Українська](UO-Topic-character#uo-dress) · [Русский](RU-UO-Topic-character#uo-dress) · [English](EN-UO-Topic-character#uo-dress) · [Deutsch](DE-UO-Topic-character#uo-dress) · [Français](FR-UO-Topic-character#uo-dress) · [Italiano](IT-UO-Topic-character#uo-dress) · [Español](ES-UO-Topic-character#uo-dress) · [繁體中文](ZH-TW-UO-Topic-character#uo-dress) · [日本語](JA-UO-Topic-character#uo-dress) · [한국어](KO-UO-Topic-character#uo-dress)

<a name="uo-dress-c-signatures"></a>
### C# signatures

```csharp
void UO.Dress(object? name);
```

Restores a previously saved named clothing set.

<a name="uo-dress-parameters"></a>
### Parameters

- `name` — String name of the set, such as "travel" or "battle". Names are case insensitive. Clothing and weapon sets are kept separately: the same name is allowed in both. This is not a ID thing or a filename. Only SetDress allows the absence of a name: then a separate set is recorded for DressSavedSet/EquipDressSet.

<a name="uo-dress-return-value"></a>
### Return value

void - no value. Call on a separate line; do not assign the result or compare it to true. Saving and deleting changes the entry, not the equipment.

<a name="uo-dress-behavior"></a>
### Behavior

- Clothing: layers 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Weapons: 1 and 2 only. Hair, beard, backpack, animal and bank are not included in these sets.
- Specific serial already loaded things are recorded in their own layers. Saving the same name again replaces the entry. Empty layers also make sense: when restored, the corresponding occupied layer will be released into its own backpack. Therefore, a saved completely empty set removes things from its layers.
- The set is stored in the runtime state. The call itself does not create a file and does not guarantee that the set will be transferred to another profile or a new runtime. First, save the desired set in its used state. Loading/saving the general state of the client is a separate mechanism.
- An exact match between the current and saved ID is skipped, without being used/raised again. A missing item is not replaced by a similar type. The failure of one operation does not cancel successful ones and does not interfere with the attempts of others; There is no automatic rollback. Need connection and loaded stuff. When removed, a real backpack is used.
- UO.Set("equipfordress", 0) selects the request to use the item (initial mode); non-zero value - pickup/equip. The desired wearable layer is checked in both modes. An item already worn cannot be switched by repeated use. DressSpeed is valid after the accepted request, withdrawal additionally respects DropDelay.
- Dress and Arm return void even on failure. The message that requests have been accepted does not mean confirmation by the server. For continuation dependent on donning, check actual layers with limited expectation.
- [UO.SetDress](EN-UO-Topic-character-Part-4#uo-setdress) · [UO.Dress](EN-UO-Topic-character#uo-dress) · [UO.DressSavedSet](EN-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](EN-UO-Topic-character-Part-4#uo-setarm) · [UO.Arm](EN-UO-Topic-character#uo-arm) · [UO.DressSpeed](EN-UO-Topic-character#uo-dressspeed)

<a name="uo-dress-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-dress-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Dress");
UO.Dress("travel");
```

<a name="uo-dress-1-direct-use---direct-script"></a>
#### 1. Direct use - direct script

**Parameters and execution flow:**

- The required set must be saved earlier in the same runtime state. Don't call SetDress/SetArm just before each restore: this will overwrite the target with the current items.

```csharp
UO.Dress("travel");
```

<a name="uo-dress-2-names-and-query-mode---script-function"></a>
#### 2. Names and Query Mode - Script Function

**Parameters and execution flow:**

- A non-zero equipfordress selects pickup/equip; 350 — milliseconds DressSpeed. These settings remain at runtime after the example. Removal and donning is decided by the server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    UO.Dress("travel");
    return null;
}
```

<a name="uo-dress-3-complete-helper-script---script-class"></a>
#### 3. Complete Helper Script - Script Class

**Parameters and execution flow:**

- lasttarget — ID things that should be included in a previously saved set. The control layer 3 means shoes, 1 means right hand. AwaitSlot makes up to 20 checks with a 100 ms pause and does not repeat the command. This confirms only the selected item, not the entire set.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        UO.Dress("travel");
        return AwaitSlot(3, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dress-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-dress-uodressname--uodressstring"></a>
#### `UO.Dress(name)` — `UO.Dress(String)`

**Parameters:** `name` (String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Dress`](EN-Runtime-Helpers-B#helper-b3be775c9379309e).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](EN-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip(name, dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Dress(string name)

            => Equip(name, dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dresssavedset"></a>
## UO.DressSavedSet

[Українська](UO-Topic-character#uo-dresssavedset) · [Русский](RU-UO-Topic-character#uo-dresssavedset) · [English](EN-UO-Topic-character#uo-dresssavedset) · [Deutsch](DE-UO-Topic-character#uo-dresssavedset) · [Français](FR-UO-Topic-character#uo-dresssavedset) · [Italiano](IT-UO-Topic-character#uo-dresssavedset) · [Español](ES-UO-Topic-character#uo-dresssavedset) · [繁體中文](ZH-TW-UO-Topic-character#uo-dresssavedset) · [日本語](JA-UO-Topic-character#uo-dresssavedset) · [한국어](KO-UO-Topic-character#uo-dresssavedset)

<a name="uo-dresssavedset-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.DressSavedSet();
```

Restores a set of clothes saved by calling UO.SetDress() without a name.

<a name="uo-dresssavedset-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-dresssavedset-return-value"></a>
### Return value

In fact, Numeric flag int: 1 (condition met) - all necessary requests are locally accepted or the necessary layers have already matched; 0 (condition not met) - no dialing, no connection, or at least one request was rejected. Registration object? allows this int. This is not ID, the number of items worn, or server confirmation.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-dresssavedset-behavior"></a>
### Behavior

- Clothing: layers 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Weapons: 1 and 2 only. Hair, beard, backpack, animal and bank are not included in these sets.
- Specific serial already loaded things are recorded in their own layers. Saving the same name again replaces the entry. Empty layers also make sense: when restored, the corresponding occupied layer will be released into its own backpack. Therefore, a saved completely empty set removes things from its layers.
- The set is stored in the runtime state. The call itself does not create a file and does not guarantee that the set will be transferred to another profile or a new runtime. First, save the desired set in its used state. Loading/saving the general state of the client is a separate mechanism.
- An exact match between the current and saved ID is skipped, without being used/raised again. A missing item is not replaced by a similar type. The failure of one operation does not cancel successful ones and does not interfere with the attempts of others; There is no automatic rollback. Need connection and loaded stuff. When removed, a real backpack is used.
- UO.Set("equipfordress", 0) selects the request to use the item (initial mode); non-zero value - pickup/equip. The desired wearable layer is checked in both modes. An item already worn cannot be switched by repeated use. DressSpeed is valid after the accepted request, withdrawal additionally respects DropDelay.
- Dress and Arm return null even on failure. The message that requests have been accepted does not mean confirmation by the server. For continuation dependent on donning, check actual layers with limited expectation.
- [UO.SetDress](EN-UO-Topic-character-Part-4#uo-setdress) · [UO.Dress](EN-UO-Topic-character#uo-dress) · [UO.DressSavedSet](EN-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](EN-UO-Topic-character-Part-4#uo-setarm) · [UO.Arm](EN-UO-Topic-character#uo-arm) · [UO.DressSpeed](EN-UO-Topic-character#uo-dressspeed)

<a name="uo-dresssavedset-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-dresssavedset-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.DressSavedSet();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dresssavedset-1-direct-use---direct-script"></a>
#### 1. Direct use - direct script

**Parameters and execution flow:**

- The required set must be saved earlier in the same runtime state. Don't call SetDress/SetArm just before each restore: this will overwrite the target with the current items.

```csharp
return UO.DressSavedSet();
```

<a name="uo-dresssavedset-2-names-and-query-mode---script-function"></a>
#### 2. Names and Query Mode - Script Function

**Parameters and execution flow:**

- A non-zero equipfordress selects pickup/equip; 350 — milliseconds DressSpeed. These settings remain at runtime after the example. Removal and donning is decided by the server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    return UO.DressSavedSet();
    return null;
}
```

<a name="uo-dresssavedset-3-complete-helper-script---script-class"></a>
#### 3. Complete Helper Script - Script Class

**Parameters and execution flow:**

- lasttarget — ID things that should be included in a previously saved set. The control layer 3 means shoes, 1 means right hand. AwaitSlot makes up to 20 checks with a 100 ms pause and does not repeat the command. This confirms only the selected item, not the entire set.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        if (!(Truth(UO.DressSavedSet())))
        {
            return 0;
        }

        return AwaitSlot(3, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dresssavedset-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-dresssavedset-uodresssavedset--uodresssavedset"></a>
#### `UO.DressSavedSet()` — `UO.DressSavedSet()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-5#helper-574baa3a98f5d093).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](EN-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dresssavedset":

                case "equipdressset": return new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dressspeed"></a>
## UO.DressSpeed

[Українська](UO-Topic-character#uo-dressspeed) · [Русский](RU-UO-Topic-character#uo-dressspeed) · [English](EN-UO-Topic-character#uo-dressspeed) · [Deutsch](DE-UO-Topic-character#uo-dressspeed) · [Français](FR-UO-Topic-character#uo-dressspeed) · [Italiano](IT-UO-Topic-character#uo-dressspeed) · [Español](ES-UO-Topic-character#uo-dressspeed) · [繁體中文](ZH-TW-UO-Topic-character#uo-dressspeed) · [日本語](JA-UO-Topic-character#uo-dressspeed) · [한국어](KO-UO-Topic-character#uo-dressspeed)

<a name="uo-dressspeed-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.DressSpeed();
dynamic UO.DressSpeed(object? value);
```

Reads or sets the pause between dressing/undressing operations in the current runtime. Helps to avoid sending a series of actions too quickly for server rules.

<a name="uo-dressspeed-parameters"></a>
### Parameters

- `value` - Optional milliseconds. Without argument - reading; with argument the value is limited to 10..10000. The initial value of runtime can be 0 if the delay has not yet been specified; You cannot write 0 using this command.

<a name="uo-dressspeed-return-value"></a>
### Return value

No argument: int, current milliseconds. With argument: null, there is no return value; then read UO.DressSpeed() separately. This is not bool.

<a name="uo-dressspeed-behavior"></a>
### Behavior

- EquipItems/UnequipItems apply DressSpeed after the accepted operation before the next element; Disarm/Undress - after each occupied layer. The withdrawal additionally respects DropDelay when the carry is accepted. The same settings of other runtimes do not change; acceleration does not override server limitations.
- [UO.EquipItems](EN-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](EN-UO-Topic-character-Part-5#uo-unequipitems) · [UO.DressSpeed](EN-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](EN-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](EN-UO-Topic-character-Part-4#uo-objatlayerex)

<a name="uo-dressspeed-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-dressspeed-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.DressSpeed();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dressspeed-1-dressspeed---1---direct-script"></a>
#### 1. DressSpeed - 1 - direct script

**Parameters and execution flow:**

- Read the current pause and select the minimum for the next set; 0 means a delay that has not yet been specified.

```csharp
var delay = UO.DressSpeed();
if (Truth(delay < 350))
{
    UO.DressSpeed(350);
}
return UO.DressSpeed();

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dressspeed-2-dressspeed--2--script-function"></a>
#### 2. DressSpeed — 2 — script function

**Parameters and execution flow:**

- Set 350 ms and check the stored value separately. You cannot assign the result of a setter to a variable: setter returns Unit.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.DressSpeed(350);
    return UO.DressSpeed();
    return null;
}
```

<a name="uo-dressspeed-3-dressspeed---3---scenario-class"></a>
#### 3. DressSpeed - 3 - scenario class

**Parameters and execution flow:**

- ConfigureDressDelay accepts the script setting. 15000 is limited to 10000 ms; The assistant returns the actual saved milliseconds.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        return ConfigureDressDelay(15000);
        return null;
    }

    dynamic ConfigureDressDelay(dynamic requested)
    {
        UO.DressSpeed(requested);
        return UO.DressSpeed();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dressspeed-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-dressspeed-uodressspeed--uodressspeed"></a>
#### `UO.DressSpeed()` — `UO.DressSpeed()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-1#helper-1a961101dc47b0c6).
- [`InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`](EN-Runtime-Helpers-C#helper-c1620738aec3f638): `SetDressSpeed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dressspeed":

                    if (arguments.Length > 0) { SetDressSpeed(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(state.DressSpeed);
```

<a name="uo-dressspeed-uodressspeedvalue--uodressspeedany"></a>
#### `UO.DressSpeed(value)` — `UO.DressSpeed(Any)`

**Parameters:** `value` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-1#helper-1a961101dc47b0c6).
- [`InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`](EN-Runtime-Helpers-C#helper-c1620738aec3f638): `SetDressSpeed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dressspeed":

                    if (arguments.Length > 0) { SetDressSpeed(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(state.DressSpeed);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-energyresist"></a>
## UO.EnergyResist

[Українська](UO-Topic-character#uo-energyresist) · [Русский](RU-UO-Topic-character#uo-energyresist) · [English](EN-UO-Topic-character#uo-energyresist) · [Deutsch](DE-UO-Topic-character#uo-energyresist) · [Français](FR-UO-Topic-character#uo-energyresist) · [Italiano](IT-UO-Topic-character#uo-energyresist) · [Español](ES-UO-Topic-character#uo-energyresist) · [繁體中文](ZH-TW-UO-Topic-character#uo-energyresist) · [日本語](JA-UO-Topic-character#uo-energyresist) · [한국어](KO-UO-Topic-character#uo-energyresist)

<a name="uo-energyresist-c-signatures"></a>
### C# signatures

```csharp
int UO.EnergyResist();
```

Reads the current character's resistance field: energy.

<a name="uo-energyresist-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-energyresist-return-value"></a>
### Return value

int — signed status value, -32768..32767 in the client model. The negative value is retained. 0 can be real resistance, lack of data or missing/destroyed Player; GetResist also gives 0 for an unknown selector. This is not a bool, ID, skill or resistance limit. 1 means one point, not success.

<a name="uo-energyresist-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reading on the game thread takes Player.EnergyResistance if the current Player exists and has not been destroyed; otherwise 0. Equipment is not sorted, bonuses are not recalculated, status is not requested, and there is no waiting for updates. A present ghost is not equal to a destroyed Player.
- Elemental fields come in extended CharacterStatus (0x11), type >= 4. The command itself does not check the server epoch. Compact/old status without these fields leaves the previous cache; The new Player is originally 0. Poison Resistance is not a Poisoned flag; It's also not a Resisting Spells skill.
- CharacterStatus checks the required body before changing the name, health and own characteristics, then translates each resistance word into a signed Int16. A trimmed mandatory body does not change the previous data. The optional tail type 6 retains the same rules; resistance commands do not read maximum limits from it.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- These functions register the API. They do not run again for every command call. C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-energyresist-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-energyresist-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.EnergyResist();
UO.Print("EnergyResist: " + Convert.ToString(result));
```

<a name="uo-energyresist-1-print-saved-value---direct-script"></a>
#### 1. Print saved value - direct script

**Parameters and execution flow:**

- value stores the result of one call. Convert.ToString formats the number for the log. There are no arguments: you can read your own character.

```csharp
var value = UO.EnergyResist();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="uo-energyresist-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- Between before and after there are UO.Wait(500) milliseconds; difference can be negative. Interim updates may be missed. The pause refers to the example, not the delay API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.EnergyResist();
    await Delay(500);
    var after = UO.EnergyResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-energyresist-3-complete-minimum-resistance-test-function---script-class"></a>
#### 3. Complete Minimum Resistance Test Function - Script Class

**Parameters and execution flow:**

- minimum=50 is an example of a requirement, not a client limit. ResistanceAtLeast rejects the missing Player, reads one value and returns bool: true or false if value >= minimum. The resistance itself is not bool. The function is fully declared below.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.EnergyResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-energyresist-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-energyresist-uoenergyresist--uoenergyresist"></a>
#### `UO.EnergyResist()` — `UO.EnergyResist()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-E#helper-eb80d9c1ba6cced9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](EN-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "energyresist": return new InjectionValue(bridge.EnergyResistance);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-equip"></a>
## UO.Equip

[Українська](UO-Topic-character#uo-equip) · [Русский](RU-UO-Topic-character#uo-equip) · [English](EN-UO-Topic-character#uo-equip) · [Deutsch](DE-UO-Topic-character#uo-equip) · [Français](FR-UO-Topic-character#uo-equip) · [Italiano](IT-UO-Topic-character#uo-equip) · [Español](ES-UO-Topic-character#uo-equip) · [繁體中文](ZH-TW-UO-Topic-character#uo-equip) · [日本語](JA-UO-Topic-character#uo-equip) · [한국어](KO-UO-Topic-character#uo-equip)

<a name="uo-equip-c-signatures"></a>
### C# signatures

```csharp
int UO.Equip(object? layer, object? id);
```

Equips the selected item to the specified layer of your character.

<a name="uo-equip-parameters"></a>
### Parameters

- `layer` - Layer number, for example 1 - right hand, 2 - left. Equip and Unequip also accept a layer name, such as "Rhand". WearItem uses a number layer. The layer must match the wearable layer of the item; it is not graphic and not ID.
- `id` - ID of the specific thing loaded: integer, hex string, "lasttarget" or name AddObject. This is not type. The example with 0x0F5E first looks for the sword of this graphic and gets it ID.

<a name="uo-equip-return-value"></a>
### Return value

Numerical flag int: 1 (condition met) - local operation accepted, 0 (condition not met) - refusal. This is not a server confirmation, not ID, and not a quantity. The server may fail later; check the actual equipment after answering.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-equip-behavior"></a>
### Behavior

- Need loaded items and free hand dragging. When removed, a real self backpack is required: the spare GrabBag is not used. Unknown, destroyed and unsuitable items are rejected. Other people's items cannot be removed via UnequipItems. A set is not an atomic transaction.
- EquipItems/UnequipItems apply DressSpeed after the accepted operation before the next element; Disarm/Undress - after each occupied layer. The withdrawal additionally respects DropDelay when the carry is accepted. The same settings of other runtimes do not change; acceleration does not override server limitations.
- An incorrect call form, an unknown layer name, or a value that is not convertible to a number may cause a script error instead of 0. The equipment snapshot only contains data that has already been loaded. In the assistant, ChangeAndConfirm layer=1 is the right hand: for another thing, pass its real layer.
- [UO.EquipItems](EN-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](EN-UO-Topic-character-Part-5#uo-unequipitems) · [UO.DressSpeed](EN-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](EN-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](EN-UO-Topic-character-Part-4#uo-objatlayerex)

<a name="uo-equip-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-equip-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

```csharp
int item = UO.LastTarget();
if (item != 0)
    UO.Print("Accepted flag: " + UO.Equip(1, item));
```

<a name="uo-equip-1-equip---one-selected-item-or-layer---direct-script"></a>
#### 1. Equip - One selected item or layer - direct script

**Parameters and execution flow:**

- First, select the appropriate item in the game: lasttarget - its ID. In the Equip/WearItem example, the 1 layer requires an off-hand weapon. Unequip(1) removes the right hand; Disarm/Undress work with their own fixed layers. There are no automatic replays after a refusal.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.Equip(1, item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-equip-2-equip---two-items-and-saved-id---script-function"></a>
#### 2. Equip - Two items and saved ID - script function

**Parameters and execution flow:**

- To equip, 0x0F5E is an example of a sword, 0x1B76 is an example of a shield. FindType looks for them among the loaded items of the backpack, ASC converts the returned hex-ID. For removal, the own current layers are read. If the required item is not available, the script ends. The array stores two ID; Each item is transferred entirely.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = Asc(UO.FindType(0x0F5E, -1, "backpack"), 0);
    var second = Asc(UO.FindType(0x1B76, -1, "backpack"), 0);
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    var firstOk = UO.Equip(1, first);
    var secondOk = UO.Equip(2, second);
    return firstOk != 0 && secondOk != 0;
    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-equip-3-equip---full-function-with-limited-wait---script-class"></a>
#### 3. Equip - Full function with limited wait - script class

**Parameters and execution flow:**

- ChangeAndConfirm executes the command once. Then checks the actual state up to 20 times with a pause of 100 ms. 1 - the check saw the expected state, 0 - failure or expired wait. This is the result of our helper, not a new built-in command. Calling the operation itself may also take time.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var item = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(item == 0))
        {
            return 0;
        }

        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (!(Truth(UO.Equip(layer, item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == item))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-equip-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-equip-uoequiplayer-id--uoequipanyany"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(Any,Any)`

**Parameters:** `layer` (Any/String), `id` (Any/Integer/String)

**Result:** `int` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-D#helper-de65dd14de7e6575).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](EN-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](EN-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(Arg(0), Arg(1))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "equip":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Equip(Text(0), Arg(1)) : bridge.Equip(Arg(0), Arg(1)));
```

<a name="uo-equip-uoequiplayer-id--uoequipstringinteger"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(String,Integer)`

**Parameters:** `layer` (Any/String), `id` (Any/Integer/String)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](EN-Runtime-Helpers-9#helper-9d5e9b97e85974f0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](EN-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(ConvertLayer(layer), id)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](EN-Runtime-Helpers-6#helper-690790caec713dac): `ConvertLayer(layer)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Equip(string layer, int id) => bridge.Equip(ConvertLayer(layer), id);
```

<a name="uo-equip-uoequiplayer-id--uoequipstringstring"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(String,String)`

**Parameters:** `layer` (Any/String), `id` (Any/Integer/String)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](EN-Runtime-Helpers-F#helper-fc00d50d9cab870e).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](EN-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(layer, GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Equip(string layer, string id) => Equip(layer, GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-equipdressset"></a>
## UO.EquipDressSet

[Українська](UO-Topic-character#uo-equipdressset) · [Русский](RU-UO-Topic-character#uo-equipdressset) · [English](EN-UO-Topic-character#uo-equipdressset) · [Deutsch](DE-UO-Topic-character#uo-equipdressset) · [Français](FR-UO-Topic-character#uo-equipdressset) · [Italiano](IT-UO-Topic-character#uo-equipdressset) · [Español](ES-UO-Topic-character#uo-equipdressset) · [繁體中文](ZH-TW-UO-Topic-character#uo-equipdressset) · [日本語](JA-UO-Topic-character#uo-equipdressset) · [한국어](KO-UO-Topic-character#uo-equipdressset)

<a name="uo-equipdressset-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.EquipDressSet();
```

Alternate name DressSavedSet: Restores the same unnamed set of clothes.

<a name="uo-equipdressset-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-equipdressset-return-value"></a>
### Return value

In fact, Numeric flag int: 1 (condition met) - all necessary requests are locally accepted or the necessary layers have already matched; 0 (condition not met) - no dialing, no connection, or at least one request was rejected. Registration object? allows this int. This is not ID, the number of items worn, or server confirmation.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-equipdressset-behavior"></a>
### Behavior

- Clothing: layers 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Weapons: 1 and 2 only. Hair, beard, backpack, animal and bank are not included in these sets.
- Specific serial already loaded things are recorded in their own layers. Saving the same name again replaces the entry. Empty layers also make sense: when restored, the corresponding occupied layer will be released into its own backpack. Therefore, a saved completely empty set removes things from its layers.
- The set is stored in the runtime state. The call itself does not create a file and does not guarantee that the set will be transferred to another profile or a new runtime. First, save the desired set in its used state. Loading/saving the general state of the client is a separate mechanism.
- An exact match between the current and saved ID is skipped, without being used/raised again. A missing item is not replaced by a similar type. The failure of one operation does not cancel successful ones and does not interfere with the attempts of others; There is no automatic rollback. Need connection and loaded stuff. When removed, a real backpack is used.
- UO.Set("equipfordress", 0) selects the request to use the item (initial mode); non-zero value - pickup/equip. The desired wearable layer is checked in both modes. An item already worn cannot be switched by repeated use. DressSpeed is valid after the accepted request, withdrawal additionally respects DropDelay.
- Dress and Arm return null even on failure. The message that requests have been accepted does not mean confirmation by the server. For continuation dependent on donning, check actual layers with limited expectation.
- [UO.SetDress](EN-UO-Topic-character-Part-4#uo-setdress) · [UO.Dress](EN-UO-Topic-character#uo-dress) · [UO.DressSavedSet](EN-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](EN-UO-Topic-character-Part-4#uo-setarm) · [UO.Arm](EN-UO-Topic-character#uo-arm) · [UO.DressSpeed](EN-UO-Topic-character#uo-dressspeed)

<a name="uo-equipdressset-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-equipdressset-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.EquipDressSet();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-equipdressset-1-direct-use---direct-script"></a>
#### 1. Direct use - direct script

**Parameters and execution flow:**

- The required set must be saved earlier in the same runtime state. Don't call SetDress/SetArm just before each restore: this will overwrite the target with the current items.

```csharp
return UO.EquipDressSet();
```

<a name="uo-equipdressset-2-names-and-query-mode---script-function"></a>
#### 2. Names and Query Mode - Script Function

**Parameters and execution flow:**

- A non-zero equipfordress selects pickup/equip; 350 — milliseconds DressSpeed. These settings remain at runtime after the example. Removal and donning is decided by the server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    return UO.EquipDressSet();
    return null;
}
```

<a name="uo-equipdressset-3-complete-helper-script---script-class"></a>
#### 3. Complete Helper Script - Script Class

**Parameters and execution flow:**

- lasttarget — ID things that should be included in a previously saved set. The control layer 3 means shoes, 1 means right hand. AwaitSlot makes up to 20 checks with a 100 ms pause and does not repeat the command. This confirms only the selected item, not the entire set.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        if (!(Truth(UO.EquipDressSet())))
        {
            return 0;
        }

        return AwaitSlot(3, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-equipdressset-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-equipdressset-uoequipdressset--uoequipdressset"></a>
#### `UO.EquipDressSet()` — `UO.EquipDressSet()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-2#helper-2cda8d429a6a3bed).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](EN-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dresssavedset":

                case "equipdressset": return new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-equipitems"></a>
## UO.EquipItems

[Українська](UO-Topic-character#uo-equipitems) · [Русский](RU-UO-Topic-character#uo-equipitems) · [English](EN-UO-Topic-character#uo-equipitems) · [Deutsch](DE-UO-Topic-character#uo-equipitems) · [Français](FR-UO-Topic-character#uo-equipitems) · [Italiano](IT-UO-Topic-character#uo-equipitems) · [Español](ES-UO-Topic-character#uo-equipitems) · [繁體中文](ZH-TW-UO-Topic-character#uo-equipitems) · [日本語](JA-UO-Topic-character#uo-equipitems) · [한국어](KO-UO-Topic-character#uo-equipitems)

<a name="uo-equipitems-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.EquipItems(object? items);
```

Equip one item or an array of items. The layer of each item is determined by its wearable data, so the item can be put on from a backpack.

<a name="uo-equipitems-parameters"></a>
### Parameters

- `items` - Required ID or array ID of items. Array elements are numbers or numeric hex strings. The single argument also accepts "lasttarget"/name AddObject. For an array, use the variable declaration items[1] for two elements at indexes 0 and 1. Things are transmitted, not layer numbers and not type.

<a name="uo-equipitems-return-value"></a>
### Return value

Numerical flag int: 1 (condition met) - local operation accepted, 0 (condition not met) - refusal. This is not a server confirmation, not ID, and not a quantity. The server may fail later; check the actual equipment after answering.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-equipitems-behavior"></a>
### Behavior

- Need loaded items and free hand dragging. When removed, a real self backpack is required: the spare GrabBag is not used. Unknown, destroyed and unsuitable items are rejected. Other people's items cannot be removed via UnequipItems. A set is not an atomic transaction.
- EquipItems/UnequipItems apply DressSpeed after the accepted operation before the next element; Disarm/Undress - after each occupied layer. The withdrawal additionally respects DropDelay when the carry is accepted. The same settings of other runtimes do not change; acceleration does not override server limitations.
- An incorrect call form, an unknown layer name, or a value that is not convertible to a number may cause a script error instead of 0. The equipment snapshot only contains data that has already been loaded. In the assistant, ChangeAndConfirm layer=1 is the right hand: for another thing, pass its real layer.
- For an array, 1 means that all listed operations are accepted; in case of any refusal, 0 is returned. The remaining elements are still processed, there is no rollback. An empty array produces 1 with no action. Disarm/Undress give 1 also when the required layers are already empty; partial failure gives 0.
- [UO.EquipItems](EN-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](EN-UO-Topic-character-Part-5#uo-unequipitems) · [UO.DressSpeed](EN-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](EN-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](EN-UO-Topic-character-Part-4#uo-objatlayerex)

<a name="uo-equipitems-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-equipitems-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.EquipItems(UO.LastTarget());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-equipitems-1-equipitems---one-selected-item-or-layer---direct-script"></a>
#### 1. EquipItems - One selected item or layer - direct script

**Parameters and execution flow:**

- First, select the appropriate item in the game: lasttarget - its ID. In the Equip/WearItem example, the 1 layer requires an off-hand weapon. Unequip(1) removes the right hand; Disarm/Undress work with their own fixed layers. There are no automatic replays after a refusal.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.EquipItems(item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-equipitems-2-equipitems---two-items-and-saved-id---script-function"></a>
#### 2. EquipItems - Two items and saved ID - script function

**Parameters and execution flow:**

- To equip, 0x0F5E is an example of a sword, 0x1B76 is an example of a shield. FindType looks for them among the loaded items of the backpack, ASC converts the returned hex-ID. For removal, the own current layers are read. If the required item is not available, the script ends. The array stores two ID; Each item is transferred entirely.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = Asc(UO.FindType(0x0F5E, -1, "backpack"), 0);
    var second = Asc(UO.FindType(0x1B76, -1, "backpack"), 0);
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    dynamic[] items = new dynamic[checked((int)(1) + 1)];
    items[0] = first;
    items[1] = second;
    return UO.EquipItems(items);
    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-equipitems-3-equipitems---full-function-with-limited-wait---script-class"></a>
#### 3. EquipItems - Full function with limited wait - script class

**Parameters and execution flow:**

- ChangeAndConfirm executes the command once. Then checks the actual state up to 20 times with a pause of 100 ms. 1 - the check saw the expected state, 0 - failure or expired wait. This is the result of our helper, not a new built-in command. Calling the operation itself may also take time.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var item = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(item == 0))
        {
            return 0;
        }

        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (!(Truth(UO.EquipItems(item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == item))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-equipitems-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-equipitems-uoequipitemsitems--uoequipitemsany"></a>
#### `UO.EquipItems(items)` — `UO.EquipItems(Any)`

**Parameters:** `items` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-6#helper-6abed0424b1dcdf9).
- [`InjectionScript.Runtime.InjectionApiUO.ChangeEquipmentItems`](EN-Runtime-Helpers-5#helper-5f5c00389279fed9): `ChangeEquipmentItems(ArrayArg(0), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](EN-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "equipitems":

                    return new InjectionValue(ChangeEquipmentItems(ArrayArg(0), true));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-equiplastweapon"></a>
## UO.EquipLastWeapon

[Українська](UO-Topic-character#uo-equiplastweapon) · [Русский](RU-UO-Topic-character#uo-equiplastweapon) · [English](EN-UO-Topic-character#uo-equiplastweapon) · [Deutsch](DE-UO-Topic-character#uo-equiplastweapon) · [Français](FR-UO-Topic-character#uo-equiplastweapon) · [Italiano](IT-UO-Topic-character#uo-equiplastweapon) · [Español](ES-UO-Topic-character#uo-equiplastweapon) · [繁體中文](ZH-TW-UO-Topic-character#uo-equiplastweapon) · [日本語](JA-UO-Topic-character#uo-equiplastweapon) · [한국어](KO-UO-Topic-character#uo-equiplastweapon)

<a name="uo-equiplastweapon-c-signatures"></a>
### C# signatures

```csharp
void UO.EquipLastWeapon();
```

Requests re-equipment of the last saved right and left hand items.

<a name="uo-equiplastweapon-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-equiplastweapon-return-value"></a>
### Return value

void - no return value.

<a name="uo-equiplastweapon-behavior"></a>
### Behavior

- Bridge stores _lastRightHand and _lastLeftHand. A non-zero right serial is transmitted Equip(OneHanded), a non-zero left - Equip(TwoHanded). Empty entries are skipped. These are two possible requests, not an atomic confirmed recovery by the server.

<a name="uo-equiplastweapon-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-equiplastweapon-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.EquipLastWeapon");
UO.EquipLastWeapon();
```

<a name="uo-equiplastweapon-1-restore-weapon---direct-script"></a>
#### 1. Restore weapon - direct script

**Parameters and execution flow:**

- Only saved bridge serial hands are used.

```csharp
UO.EquipLastWeapon();
```

<a name="uo-equiplastweapon-2-if-there-is-a-connection---script-function"></a>
#### 2. If there is a connection - script function

**Parameters and execution flow:**

- Connection testing is performed before requests are sent.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.EquipLastWeapon();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-equiplastweapon-3-recovery-procedure---script-class"></a>
#### 3. Recovery Procedure - Script Class

**Parameters and execution flow:**

- A fully declared helper causes one set of hands to be restored.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        RestoreWeapons();
        return null;
    }

    void RestoreWeapons()
    {
        UO.EquipLastWeapon();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-equiplastweapon-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-equiplastweapon-uoequiplastweapon--uoequiplastweapon"></a>
#### `UO.EquipLastWeapon()` — `UO.EquipLastWeapon()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-D#helper-defb9d7b84fbdaf5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EquipLastWeapon`](EN-Runtime-Helpers-2#helper-21164259d1e26d57): `bridge.EquipLastWeapon()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "equiplastweapon": bridge.EquipLastWeapon(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-equipt"></a>
## UO.EquipT

[Українська](UO-Topic-character#uo-equipt) · [Русский](RU-UO-Topic-character#uo-equipt) · [English](EN-UO-Topic-character#uo-equipt) · [Deutsch](DE-UO-Topic-character#uo-equipt) · [Français](FR-UO-Topic-character#uo-equipt) · [Italiano](IT-UO-Topic-character#uo-equipt) · [Español](ES-UO-Topic-character#uo-equipt) · [繁體中文](ZH-TW-UO-Topic-character#uo-equipt) · [日本語](JA-UO-Topic-character#uo-equipt) · [한국어](KO-UO-Topic-character#uo-equipt)

<a name="uo-equipt-c-signatures"></a>
### C# signatures

```csharp
void UO.EquipT(object? layer, object? @type);
```

<a name="uo-equipt-parameters"></a>
### Parameters

- `layer` — Equipment layer. The line "Rhand" is the right hand (1), "Lhand" is the left hand (2); a numeric number is also acceptable. All recognized names are listed in the layer table. The string "1" does not replace the number 1: an unknown string name causes an error. Select the actual layer of the thing itself: the command does not change its valid slot.
- `type` - One graphic item, for example 0x0F51 - dagger. This is not a serial of a specific thing and not a graphic of a mobile body. A number or numeric hex string. Color is not specified: any hue is searched; the search recursively includes the loaded subcontainers of the knapsack. -1/0xFFFF as wildcard searches here are practically useless for choosing weapons: the first thing that may not match the layer will be taken.

<a name="uo-equipt-return-value"></a>
### Return value

void: This C# form does not return a value. Don't assign its call to a variable and don't use it in if. To test for acceptance of a request with two integer arguments, use UO.Equipt. In both cases, check the actual equipment after the server responds via ObjAtLayer and GetType.

<a name="uo-equipt-behavior"></a>
### Behavior

- Both arguments are required. First, FindType looks for an item in the backpack, then Equip checks its suitability. The search updates the overall results FindItem/FindCount/GetFoundItems. If there are multiple matches, the first item suitable for the search is selected; There is no separate choice for quality, hue or name.
- The client checks the wearable flag, the actual layer of the item (1..29) and the ability to lift it. The item must be loaded. The server additionally decides whether it is allowed to be worn; an accepted local request does not prove success.
- If there is no item, the void form displays the message No item found; the numeric form returns 0. If you need to select a specific item by color/serial, use separate FindType and Equip. [UO.Equip](EN-UO-Topic-character#uo-equip) takes ID of the found item.
- While waiting for a response, do not start another item transfer at the same time. Check the layer changes rather than repeating the action endlessly.

<a name="uo-equipt-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-equipt-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.EquipT");
UO.EquipT("Rhand", 0x0F51);
```

<a name="uo-equipt-1-equip-dagger-by-string-layer-name---direct-script"></a>
#### 1. Equip dagger by string layer name - direct script

**Parameters and execution flow:**

- The Rhand line selects the right hand layer. The dagger must be accessible in a loaded backpack. Any color; the number of arguments is always two.

```csharp
if (Truth(UO.Connected()))
{
    UO.EquipT("Rhand", 0x0F51);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-equipt-2-handle-number-form-failure---script-function"></a>
#### 2. Handle Number Form Failure - Script Function

**Parameters and execution flow:**

- 1 - layer, 0x0F51 - type. The string C# form EquipT returns void; The acceptance of a request cannot be verified by its result. 300 ms - short wait for example; the absence of a thing after it does not prove definitive server failure.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EquipT("Rhand", 0x0F51);
    await Delay(300);
    var worn = UO.ObjAtLayer(1);
    if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
    {
        UO.AddObject("equipped_dagger", worn);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-equipt-3-full-function-put-on-and-wait-for-the-desired-type---script-class"></a>
#### 3. Full function: put on and wait for the desired type - script class

**Parameters and execution flow:**

- timeoutMs=2000 specifies the maximum wait in milliseconds. Checking every 50 ms does not send re-equipment. true of this custom function means that the client already sees the desired type on the layer; this is a stronger check than Equipt's acceptance of the request.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        if (Truth(UO.Connected()) && !(Truth(await EnsureDagger(2000))))
        {
            UO.Print("Dagger was not confirmed within the timeout");
        }

        return null;
    }

    async Task<dynamic> EnsureDagger(dynamic timeoutMs)
    {
        var worn = UO.ObjAtLayer(1);
        if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
        {
            return true;
        }

        UO.EquipT("Rhand", 0x0F51);
        var started = Now();
        while (Truth(Now() - started < timeoutMs))
        {
            await Delay(50);
            worn = UO.ObjAtLayer(1);
            if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
            {
                return true;
            }
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-equipt-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-equipt-uoequiptlayer-type--uoequiptanyany"></a>
#### `UO.EquipT(layer, type)` — `UO.EquipT(Any,Any)`

**Parameters:** `layer` (Any), `type` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.EquipT`](EN-Runtime-Helpers-1#helper-13b8a975b4fcde7d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](EN-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), -1, bridge.Backpack, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No item found.")`.
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](EN-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(layer.String, obj)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](EN-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(NumberConversions.ToInt(layer), obj)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(layer)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](EN-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void EquipT(InjectionValue layer, InjectionValue type)

        {

            var obj = bridge.FindType(ResolveType(type), -1, bridge.Backpack, -1, true);

            if (obj == 0)

            {

                SystemMessage("No item found.");

                return;

            }



            if (layer.Kind == InjectionValueKind.String)

                Equip(layer.String, obj);

            else

                bridge.Equip(NumberConversions.ToInt(layer), obj);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-equipt-integer"></a>
## UO.Equipt

[Українська](UO-Topic-character#uo-equipt-integer) · [Русский](RU-UO-Topic-character#uo-equipt-integer) · [English](EN-UO-Topic-character#uo-equipt-integer) · [Deutsch](DE-UO-Topic-character#uo-equipt-integer) · [Français](FR-UO-Topic-character#uo-equipt-integer) · [Italiano](IT-UO-Topic-character#uo-equipt-integer) · [Español](ES-UO-Topic-character#uo-equipt-integer) · [繁體中文](ZH-TW-UO-Topic-character#uo-equipt-integer) · [日本語](JA-UO-Topic-character#uo-equipt-integer) · [한국어](KO-UO-Topic-character#uo-equipt-integer)

<a name="uo-equipt-integer-c-signatures"></a>
### C# signatures

```csharp
int UO.Equipt(object? layer, object? @type);
```

<a name="uo-equipt-integer-parameters"></a>
### Parameters

- `layer` / layer - integer number of the equipment layer. Right hand - 1, left - 2. Choose a real item slot.
- `type` / type - a whole graphic of an item, for example 0x0F51 for a dagger. This is not serial. Searches for any hue in the loaded contents of the backpack and nested containers.

<a name="uo-equipt-integer-return-value"></a>
### Return value

This C# form returns int: 1 if the client accepted the outfit request, 0 otherwise. Pass two integers (layer number and graphic); string values ​​select a different runtime contract and are not suitable for this form. The call does not wait for server confirmation. For a string layer name, use [UO.EquipT](EN-UO-Topic-character#uo-equipt), which returns void.

<a name="uo-equipt-integer-behavior"></a>
### Behavior

- Both arguments are required. First, FindType looks for an item in the backpack, then Equip checks its suitability. The search updates the overall results FindItem/FindCount/GetFoundItems. If there are multiple matches, the first item suitable for the search is selected; There is no separate choice for quality, hue or name.
- The client checks the wearable flag, the actual layer of the item (1..29) and the ability to lift it. The item must be loaded. The server additionally decides whether it is allowed to be worn; an accepted local request does not prove success.
- If there is no item, the null form displays the message No item found; the numeric form returns 0. If you need to select a specific item by color/serial, use separate FindType and Equip. [UO.Equip](EN-UO-Topic-character#uo-equip) takes ID of the found item.
- While waiting for a response, do not start another item transfer at the same time. Check the layer changes rather than repeating the action endlessly.

<a name="uo-equipt-integer-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-equipt-integer-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Equipt(1, 0x0F51);
UO.Print("Equipt: " + Convert.ToString(result));
```

<a name="uo-equipt-integer-1-request-dagger-equipment-by-graphic---direct-script"></a>
#### 1. Request dagger equipment by graphic - direct script

**Parameters and execution flow:**

- Both arguments are integers: the layer 1 and the dagger graphic. The value 1 confirms that the request was accepted by the client rather than the server.

```csharp
int accepted = UO.Equipt(1, 0x0F51);
UO.Print(accepted != 0 ? "Equip request accepted locally" : "Equip request not accepted");
```

<a name="uo-equipt-integer-2-check-slot-after-request---script-function"></a>
#### 2. Check slot after request - script function

**Parameters and execution flow:**

- Waiting is not a substitute for checking: the actual thing on the layer is read. The script does not repeat the transfer endlessly.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int accepted = UO.Equipt(1, 0x0F51);
    if (accepted == 0)
        return false;
    await WaitAsync(300);
    int worn = UO.ObjAtLayer(1);
    return worn != 0 && UO.GetType(worn) == 0x0F51;
    return null;
}
```

<a name="uo-equipt-integer-3-wear-only-when-the-required-item-is-not-available---scenario-class"></a>
#### 3. Wear only when the required item is not available - scenario class

**Parameters and execution flow:**

- First, the current equipment is checked; After one request, verification is limited to twenty attempts.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        return await EnsureDagger();
        return null;
    }

    async Task<bool> EnsureDagger()
    {
        int current = UO.ObjAtLayer(1);
        if (current != 0 && UO.GetType(current) == 0x0F51)
            return true;
        if (UO.Equipt(1, 0x0F51) == 0)
            return false;
        for (int attempt = 0; attempt < 20; attempt++)
        {
            await WaitAsync(100);
            current = UO.ObjAtLayer(1);
            if (current != 0 && UO.GetType(current) == 0x0F51)
                return true;
        }

        return false;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-equipt-integer-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-equipt-integer-uoequiptlayer-type--uoequiptintegerinteger"></a>
#### `UO.Equipt(layer, type)` — `UO.Equipt(Integer,Integer)`

**Parameters:** `layer` (Integer), `type` (Integer)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Equipt`](EN-Runtime-Helpers-1#helper-1f0eda73e8f5ca13).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](EN-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(type, -1, bridge.Backpack, -1, true)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](EN-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(layer, item)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](EN-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Equipt(int layer, int type)

        {

            int item = bridge.FindType(type, -1, bridge.Backpack, -1, true);

            return item == 0 ? 0 : bridge.Equip(layer, item);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fireresist"></a>
## UO.FireResist

[Українська](UO-Topic-character#uo-fireresist) · [Русский](RU-UO-Topic-character#uo-fireresist) · [English](EN-UO-Topic-character#uo-fireresist) · [Deutsch](DE-UO-Topic-character#uo-fireresist) · [Français](FR-UO-Topic-character#uo-fireresist) · [Italiano](IT-UO-Topic-character#uo-fireresist) · [Español](ES-UO-Topic-character#uo-fireresist) · [繁體中文](ZH-TW-UO-Topic-character#uo-fireresist) · [日本語](JA-UO-Topic-character#uo-fireresist) · [한국어](KO-UO-Topic-character#uo-fireresist)

<a name="uo-fireresist-c-signatures"></a>
### C# signatures

```csharp
int UO.FireResist();
```

Reads the current character's resistance field: fire.

<a name="uo-fireresist-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-fireresist-return-value"></a>
### Return value

int — signed status value, -32768..32767 in the client model. The negative value is retained. 0 can be real resistance, lack of data or missing/destroyed Player; GetResist also gives 0 for an unknown selector. This is not a bool, ID, skill or resistance limit. 1 means one point, not success.

<a name="uo-fireresist-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reading on the game thread takes Player.FireResistance if the current Player exists and has not been destroyed; otherwise 0. Equipment is not sorted, bonuses are not recalculated, status is not requested, and there is no waiting for updates. A present ghost is not equal to a destroyed Player.
- Elemental fields come in extended CharacterStatus (0x11), type >= 4. The command itself does not check the server epoch. Compact/old status without these fields leaves the previous cache; The new Player is originally 0. Poison Resistance is not a Poisoned flag; It's also not a Resisting Spells skill.
- CharacterStatus checks the required body before changing the name, health and own characteristics, then translates each resistance word into a signed Int16. A trimmed mandatory body does not change the previous data. The optional tail type 6 retains the same rules; resistance commands do not read maximum limits from it.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- These functions register the API. They do not run again for every command call. C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-fireresist-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-fireresist-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.FireResist();
UO.Print("FireResist: " + Convert.ToString(result));
```

<a name="uo-fireresist-1-print-saved-value---direct-script"></a>
#### 1. Print saved value - direct script

**Parameters and execution flow:**

- value stores the result of one call. Convert.ToString formats the number for the log. There are no arguments: you can read your own character.

```csharp
var value = UO.FireResist();
UO.Print("FireResistance: " + Convert.ToString(value));
```

<a name="uo-fireresist-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- Between before and after there are UO.Wait(500) milliseconds; difference can be negative. Interim updates may be missed. The pause refers to the example, not the delay API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.FireResist();
    await Delay(500);
    var after = UO.FireResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-fireresist-3-complete-minimum-resistance-test-function---script-class"></a>
#### 3. Complete Minimum Resistance Test Function - Script Class

**Parameters and execution flow:**

- minimum=50 is an example of a requirement, not a client limit. ResistanceAtLeast rejects the missing Player, reads one value and returns bool: true or false if value >= minimum. The resistance itself is not bool. The function is fully declared below.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.FireResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fireresist-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-fireresist-uofireresist--uofireresist"></a>
#### `UO.FireResist()` — `UO.FireResist()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-F#helper-f10bb012b7c803ed).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](EN-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "fireresist": return new InjectionValue(bridge.FireResistance);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-flying"></a>
## UO.Flying

[Українська](UO-Topic-character#uo-flying) · [Русский](RU-UO-Topic-character#uo-flying) · [English](EN-UO-Topic-character#uo-flying) · [Deutsch](DE-UO-Topic-character#uo-flying) · [Français](FR-UO-Topic-character#uo-flying) · [Italiano](IT-UO-Topic-character#uo-flying) · [Español](ES-UO-Topic-character#uo-flying) · [繁體中文](ZH-TW-UO-Topic-character#uo-flying) · [日本語](JA-UO-Topic-character#uo-flying) · [한국어](KO-UO-Topic-character#uo-flying)

<a name="uo-flying-c-signatures"></a>
### C# signatures

```csharp
int UO.Flying();
int UO.Flying(object? id);
```

Checks if the character is currently flying. This is usually needed for Gargoyle: for example, before starting a route or before requesting to enable a flight. Answers the question “is my character flying now?” without argument. The command only reads the state: it does not enable flight, land or move the character.

<a name="uo-flying-parameters"></a>
### Parameters

- `id` - Optional character serial: number, hex string, self, lasttarget or name saved via UO.AddObject. Without argument, your character is used. This is the ID of a specific mobile, not the graphic/type and not the Z coordinate. An unknown name, missing/deleted mobile or item gives 0.

<a name="uo-flying-return-value"></a>
### Return value

Numeric flag int: 1 (condition met), 0 (condition not met). This is a numeric flag: in C# check result != 0 or result == 0. Direct comparison of int with true/false and if (result) is not allowed. 1 - mobile has IsFlying, 0 has no flag or mobile is missing. Altitude Z by itself does not mean flight.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-flying-behavior"></a>
### Behavior

- The main gaming application is the flight of Gargoyle. However, the getter does not check the race: in this client it reads the 0x04 bit of mobile with protocol version 7.0.0.0 and newer. On the old protocol it returns 0. Standing on a roof, high Z, wing animations, or the Gargoyle race itself are not proof of flight enabled.
- There is a separate UO.ToggleFly() for changing state: it sends a switch request rather than a "turn on" command. If you are already flying, a repeat call requests landing. The server may fail; after prompting, read Flying again with limited waiting. false is also possible without character/data available, so check Connected before playing the action.
- Reads the local model: does not open target, does not request status, does not change the flag, and does not send the packet. A destroyed object is considered missing even before the entry is deleted from the dictionary.
- The result is a separate reading. The world can change between Exists and the next challenge; multiple queries do not form an atomic snapshot.

<a name="uo-flying-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-flying-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Flying();
UO.Print("Flying: " + Convert.ToString(result));
```

<a name="uo-flying-1-check-mode-before-next-script-step---direct-script"></a>
#### 1. Check mode before next script step - direct script

**Parameters and execution flow:**

- Empty parentheses indicate self. true is equal to 1, false is equal to 0; if UO.Flying() { ... } is acceptable. This example doesn't switch anything.

```csharp
var active = UO.Flying();
if (Truth(Truth(active) == true))
{
    UO.Print("Flying mode active");
}
else
{
    UO.Print("Ground mode or character data unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-flying-2-check-previously-selected-character---script-function"></a>
#### 2. Check previously selected character - script function

**Parameters and execution flow:**

- ReadState(obj) accepts serial/alias and returns state. The full definition is below; the absence of an object is handled before reading. Someone else's character is also checked against the data already received by the client.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(target != 0) && Truth(UO.Exists(target)))
    {
        if (Truth(ReadState(target)))
        {
            UO.AddObject("flying_mobile", target);
        }
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    if (!(Truth(UO.Exists(obj))))
    {
        return false;
    }

    return UO.Flying(obj);
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-flying-3-request-a-flight-once-and-wait-for-the-result---scenario-class"></a>
#### 3. Request a flight once and wait for the result - scenario class

**Parameters and execution flow:**

- The example is for your Gargoyle on a flight-supporting server. EnsureFlight(timeoutMs) returns 1/true if flight is observed, otherwise 0/false. 2000 — waiting limit in milliseconds; checks every 50 ms. If you are already flying, ToggleFly is not called. At most one request is sent, then the response status is checked. Script pause/scheduler delay can increase real time.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        if (Truth(await EnsureFlight(2000)))
        {
            UO.Print("Flight confirmed; ready for the next stage");
        }
        else
        {
            UO.Print("Flight not confirmed; route was not started");
        }

        return null;
    }

    async Task<dynamic> EnsureFlight(dynamic timeoutMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        if (Truth(UO.Flying()))
        {
            return true;
        }

        UO.ToggleFly();
        var waited = 0;
        while (Truth(waited < timeoutMs))
        {
            if (!(Truth(UO.Connected())))
            {
                return false;
            }

            if (Truth(UO.Flying()))
            {
                return true;
            }

            await Delay(50);
            waited += 50;
        }

        return UO.Flying();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-flying-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-flying-uoflying--uoflying"></a>
#### `UO.Flying()` — `UO.Flying()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Flying`](EN-Runtime-Helpers-B#helper-ba1d4031a6773bc6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](EN-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Flying() => bridge.Flying(bridge.Self);
```

<a name="uo-flying-uoflyingid--uoflyingany"></a>
#### `UO.Flying(id)` — `UO.Flying(Any)`

**Parameters:** `id` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Flying`](EN-Runtime-Helpers-E#helper-e6eaa8d95ceee015).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](EN-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Flying(InjectionValue id) => bridge.Flying(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-frozen"></a>
## UO.Frozen

[Українська](UO-Topic-character#uo-frozen) · [Русский](RU-UO-Topic-character#uo-frozen) · [English](EN-UO-Topic-character#uo-frozen) · [Deutsch](DE-UO-Topic-character#uo-frozen) · [Français](FR-UO-Topic-character#uo-frozen) · [Italiano](IT-UO-Topic-character#uo-frozen) · [Español](ES-UO-Topic-character#uo-frozen) · [繁體中文](ZH-TW-UO-Topic-character#uo-frozen) · [日本語](JA-UO-Topic-character#uo-frozen) · [한국어](KO-UO-Topic-character#uo-frozen)

<a name="uo-frozen-c-signatures"></a>
### C# signatures

```csharp
int UO.Frozen();
int UO.Frozen(object? value);
```

Checks the character's paralysis flag known to the client.

<a name="uo-frozen-parameters"></a>
### Parameters

- `value` - Optional serial/ID mobile: number, hex string, self, lasttarget or other standard object name or AddObject name. This is not a graphic/type. Without an argument, self is used. Unknown name resolves to 0; target doesn't open.

<a name="uo-frozen-return-value"></a>
### Return value

Numeric flag int: 1 (condition met) - loaded mobile has flag IsParalyzed; 0 (condition not met) - no flag, mobile unknown, deleted, or the object is an item. This is not a time of paralysis and does not guarantee the ability to move with a result of 0.

<a name="uo-frozen-behavior"></a>
### Behavior

- Use Paralyzed to check the paralysis flag. The variants Is/Get, GetParalisa, Frozen and GetLocked read the same flag.
- The command only reads local data. It does not apply or remove paralysis, does not wait for it to end, and does not send an update request to the server.
- The result of this command is of type int: use if (value != 0) or if (value == 0). Direct comparisons with true/false and if (value) in C# are not allowed. The value preserves the meaning of the flag, not the quantity or ID.

<a name="uo-frozen-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-frozen-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Frozen();
UO.Print("Frozen: " + Convert.ToString(result));
```

<a name="uo-frozen-1-test-yourself-via-true---direct-script"></a>
#### 1. Test yourself via true - direct script

**Parameters and execution flow:**

- Empty parentheses select self. state stores one snapshot of the flag; true — numeric constant 1.
- A false result does not rule out a wall, lack of stamina, or other reason for stopping.

```csharp
var state = UO.Frozen();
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

<a name="uo-frozen-2-check-selected-mobile---script-function"></a>
#### 2. Check selected mobile - script function

**Parameters and execution flow:**

- target stores the hex string serial of the last target. IsNpc checks that this is a loaded mobile, including players.
- The command with the argument reads target. She doesn't select a new character or change lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.Frozen(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-frozen-3-limited-wait-for-paralysis-to-be-removed---scenario-class"></a>
#### 3. Limited wait for paralysis to be removed - scenario class

**Parameters and execution flow:**

- No more than 10 pauses for 100 ms. Each call without an argument reads self again.
- After the loop, the presence of self is checked separately. This is an observation for about a second plus the execution of commands, and not a guaranteed removal of paralysis.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var attempts = 0;
        while (Truth(Truth(UO.Frozen()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.Frozen()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-frozen-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-frozen-uofrozen--uofrozen"></a>
#### `UO.Frozen()` — `UO.Frozen()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Frozen]`](EN-Runtime-Helpers-4#helper-431cdec450491481).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](EN-Runtime-Helpers-0#helper-045fc96bd5074114).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](EN-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](EN-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="uo-frozen-uofrozenvalue--uofrozenany"></a>
#### `UO.Frozen(value)` — `UO.Frozen(Any)`

**Parameters:** `value` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Frozen]`](EN-Runtime-Helpers-4#helper-431cdec450491481).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](EN-Runtime-Helpers-A#helper-a062bbe7c25d344e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](EN-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](EN-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getarstatus"></a>
## UO.GetARStatus

[Українська](UO-Topic-character#uo-getarstatus) · [Русский](RU-UO-Topic-character#uo-getarstatus) · [English](EN-UO-Topic-character#uo-getarstatus) · [Deutsch](DE-UO-Topic-character#uo-getarstatus) · [Français](FR-UO-Topic-character#uo-getarstatus) · [Italiano](IT-UO-Topic-character#uo-getarstatus) · [Español](ES-UO-Topic-character#uo-getarstatus) · [繁體中文](ZH-TW-UO-Topic-character#uo-getarstatus) · [日本語](JA-UO-Topic-character#uo-getarstatus) · [한국어](KO-UO-Topic-character#uo-getarstatus)

<a name="uo-getarstatus-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetARStatus();
```

Reads the flag for automatic reconnection of the current manager session or global client.

<a name="uo-getarstatus-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getarstatus-return-value"></a>
### Return value

int 1 — automatic reconnect is enabled; 0 — disabled.

<a name="uo-getarstatus-behavior"></a>
### Behavior

- SessionControl.AutoReconnect has priority. If SessionControl is missing, Settings.GlobalSettings.Reconnect is used. This is a setting, not the state of the current connection or the number of attempts.

<a name="uo-getarstatus-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getarstatus-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetARStatus();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getarstatus-1-read-setting---direct-script"></a>
#### 1. Read setting - direct script

**Parameters and execution flow:**

- Read does not connect.

```csharp
var enabled = UO.GetARStatus();
UO.Print(Convert.ToString(enabled));
```

<a name="uo-getarstatus-2-map-to-connection---script-function"></a>
#### 2. Map to Connection - Script Function

**Parameters and execution flow:**

- The AR setting and the actual connection are two separate values.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var enabled = UO.GetARStatus();
    var online = UO.Connected();
    UO.Print(Convert.ToString(enabled) + " " + Convert.ToString(online));
    return null;
}
```

<a name="uo-getarstatus-3-manual-connection-when-ar-is-turned-off---scenario-class"></a>
#### 3. Manual connection when AR is turned off - scenario class

**Parameters and execution flow:**

- Connect manually allowed when automatic reconnect is disabled.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(UO.GetARStatus() == 0) && !(Truth(UO.Connected())))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getarstatus-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getarstatus-uogetarstatus--uogetarstatus"></a>
#### `UO.GetARStatus()` — `UO.GetARStatus()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-7#helper-75e69258751b6f16).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoReconnect`](EN-Runtime-Helpers-9#helper-9f6ecc1ff0f77a59): `bridge.GetAutoReconnect()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getarstatus": return new InjectionValue(bridge.GetAutoReconnect());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getalive"></a>
## UO.GetAlive

[Українська](UO-Topic-character#uo-getalive) · [Русский](RU-UO-Topic-character#uo-getalive) · [English](EN-UO-Topic-character#uo-getalive) · [Deutsch](DE-UO-Topic-character#uo-getalive) · [Français](FR-UO-Topic-character#uo-getalive) · [Italiano](IT-UO-Topic-character#uo-getalive) · [Español](ES-UO-Topic-character#uo-getalive) · [繁體中文](ZH-TW-UO-Topic-character#uo-getalive) · [日本語](JA-UO-Topic-character#uo-getalive) · [한국어](KO-UO-Topic-character#uo-getalive)

<a name="uo-getalive-c-signatures"></a>
### C# signatures

```csharp
int UO.GetAlive();
int UO.GetAlive(object? value);
```

Checks for the presence of an object without a sign of death.

<a name="uo-getalive-parameters"></a>
### Parameters

- `value` — Optional object in the forms shown: serial number/hex string, self, lasttarget, or registered name AddObject. This is not type. Without an argument, self is read. Unknown text in some forms causes a conversion error; check the name before calling.

<a name="uo-getalive-return-value"></a>
### Return value

Numeric flag int: 1 (condition met), 0 (condition not met). This is a numeric flag: in C# check result != 0 or result == 0. Direct comparison of int with true/false and if (result) is not allowed. 1 - positive serial exists and is not marked dead. The famous item also gives 1: this is not the mobile filter. A dead/missing object gives 0.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-getalive-behavior"></a>
### Behavior

- Reads the local model: does not open target, does not request status, does not change the flag, and does not send the packet. A destroyed object is considered missing even before the entry is deleted from the dictionary.
- The result is a separate reading. The world can change between Exists and the next challenge; multiple queries do not form an atomic snapshot.

<a name="uo-getalive-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getalive-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetAlive();
UO.Print("GetAlive: " + Convert.ToString(result));
```

<a name="uo-getalive-1-check-your-own-state---direct-script"></a>
#### 1. Check your own state - direct script

**Parameters and execution flow:**

- Empty parentheses read self. active saves the result once; true and false define two branches. Print only displays an example message.

```csharp
var active = UO.GetAlive();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getalive-2-selected-object-and-full-function-readstate---script-function"></a>
#### 2. Selected object and full function ReadState - script function

**Parameters and execution flow:**

- lasttarget - previously selected object. Exists checks for its presence. obj is the only parameter ReadState; the function returns the result of the command without modification. Its definition is included in the copied code.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.GetAlive(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getalive-3-notice-a-change-in-half-a-second---script-class"></a>
#### 3. Notice a change in half a second - script class

**Parameters and execution flow:**

- Two calls without arguments read self, UO.Wait(500) sets 500 milliseconds. Two images are compared; intermediate transitions may be skipped. There is no endless waiting.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.GetAlive();
        await Delay(500);
        var after = UO.GetAlive();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getalive-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getalive-uogetalive--uogetalive"></a>
#### `UO.GetAlive()` — `UO.GetAlive()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetAlive]`](EN-Runtime-Helpers-F#helper-f89966cadf85464b).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](EN-Runtime-Helpers-8#helper-8da1f65e2c8e3fd4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](EN-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](EN-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](EN-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="uo-getalive-uogetalivevalue--uogetaliveany"></a>
#### `UO.GetAlive(value)` — `UO.GetAlive(Any)`

**Parameters:** `value` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetAlive]`](EN-Runtime-Helpers-F#helper-f89966cadf85464b).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](EN-Runtime-Helpers-5#helper-5c52139ed5d02e16).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](EN-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](EN-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](EN-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getarmor"></a>
## UO.GetArmor

[Українська](UO-Topic-character#uo-getarmor) · [Русский](RU-UO-Topic-character#uo-getarmor) · [English](EN-UO-Topic-character#uo-getarmor) · [Deutsch](DE-UO-Topic-character#uo-getarmor) · [Français](FR-UO-Topic-character#uo-getarmor) · [Italiano](IT-UO-Topic-character#uo-getarmor) · [Español](ES-UO-Topic-character#uo-getarmor) · [繁體中文](ZH-TW-UO-Topic-character#uo-getarmor) · [日本語](JA-UO-Topic-character#uo-getarmor) · [한국어](KO-UO-Topic-character#uo-getarmor)

<a name="uo-getarmor-c-signatures"></a>
### C# signatures

```csharp
int UO.GetArmor();
```

Reads the current character's resistance field: physical armor/resistance.

<a name="uo-getarmor-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getarmor-return-value"></a>
### Return value

int — signed status value, -32768..32767 in the client model. The negative value is retained. 0 can be real resistance, lack of data or missing/destroyed Player; GetResist also gives 0 for an unknown selector. This is not a bool, ID, skill or resistance limit. 1 means one point, not success.

<a name="uo-getarmor-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reading on the game thread takes Player.PhysicalResistance if the current Player exists and has not been destroyed; otherwise 0. Equipment is not sorted, bonuses are not recalculated, status is not requested, and there is no waiting for updates. A present ghost is not equal to a destroyed Player.
- PhysicalResistance - server armor/status field: the classic server can transmit armor rating, and rules with resistances can transmit physical resistance. API does not convert from one to the other and does not calculate the percentage of damage reduction. Armor and physical aliases read the same field.
- CharacterStatus checks the required body before changing the name, health and own characteristics, then translates each resistance word into a signed Int16. A trimmed mandatory body does not change the previous data. The optional tail type 6 retains the same rules; resistance commands do not read maximum limits from it.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- These functions register the API. They do not run again for every command call. C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getarmor-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getarmor-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetArmor();
UO.Print("GetArmor: " + Convert.ToString(result));
```

<a name="uo-getarmor-1-print-saved-value---direct-script"></a>
#### 1. Print saved value - direct script

**Parameters and execution flow:**

- value stores the result of one call. Convert.ToString formats the number for the log. There are no arguments: you can read your own character.

```csharp
var value = UO.GetArmor();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="uo-getarmor-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- Between before and after there are UO.Wait(500) milliseconds; difference can be negative. Interim updates may be missed. The pause refers to the example, not the delay API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetArmor();
    await Delay(500);
    var after = UO.GetArmor();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getarmor-3-complete-minimum-resistance-test-function---script-class"></a>
#### 3. Complete Minimum Resistance Test Function - Script Class

**Parameters and execution flow:**

- minimum=50 is an example of a requirement, not a client limit. ResistanceAtLeast rejects the missing Player, reads one value and returns bool: true or false if value >= minimum. The resistance itself is not bool. The function is fully declared below.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetArmor();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getarmor-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getarmor-uogetarmor--uogetarmor"></a>
#### `UO.GetArmor()` — `UO.GetArmor()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetArmor]`](EN-Runtime-Helpers-C#helper-c5e273cf908a5395).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](EN-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](EN-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getcoldresist"></a>
## UO.GetColdResist

[Українська](UO-Topic-character#uo-getcoldresist) · [Русский](RU-UO-Topic-character#uo-getcoldresist) · [English](EN-UO-Topic-character#uo-getcoldresist) · [Deutsch](DE-UO-Topic-character#uo-getcoldresist) · [Français](FR-UO-Topic-character#uo-getcoldresist) · [Italiano](IT-UO-Topic-character#uo-getcoldresist) · [Español](ES-UO-Topic-character#uo-getcoldresist) · [繁體中文](ZH-TW-UO-Topic-character#uo-getcoldresist) · [日本語](JA-UO-Topic-character#uo-getcoldresist) · [한국어](KO-UO-Topic-character#uo-getcoldresist)

<a name="uo-getcoldresist-c-signatures"></a>
### C# signatures

```csharp
int UO.GetColdResist();
```

Reads the current character's resistance field: cold.

<a name="uo-getcoldresist-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getcoldresist-return-value"></a>
### Return value

int — signed status value, -32768..32767 in the client model. The negative value is retained. 0 can be real resistance, lack of data or missing/destroyed Player; GetResist also gives 0 for an unknown selector. This is not a bool, ID, skill or resistance limit. 1 means one point, not success.

<a name="uo-getcoldresist-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reading on the game thread takes Player.ColdResistance if the current Player exists and has not been destroyed; otherwise 0. Equipment is not sorted, bonuses are not recalculated, status is not requested, and there is no waiting for updates. A present ghost is not equal to a destroyed Player.
- Elemental fields come in extended CharacterStatus (0x11), type >= 4. The command itself does not check the server epoch. Compact/old status without these fields leaves the previous cache; The new Player is originally 0. Poison Resistance is not a Poisoned flag; It's also not a Resisting Spells skill.
- CharacterStatus checks the required body before changing the name, health and own characteristics, then translates each resistance word into a signed Int16. A trimmed mandatory body does not change the previous data. The optional tail type 6 retains the same rules; resistance commands do not read maximum limits from it.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- These functions register the API. They do not run again for every command call. C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getcoldresist-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getcoldresist-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetColdResist();
UO.Print("GetColdResist: " + Convert.ToString(result));
```

<a name="uo-getcoldresist-1-print-saved-value---direct-script"></a>
#### 1. Print saved value - direct script

**Parameters and execution flow:**

- value stores the result of one call. Convert.ToString formats the number for the log. There are no arguments: you can read your own character.

```csharp
var value = UO.GetColdResist();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="uo-getcoldresist-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- Between before and after there are UO.Wait(500) milliseconds; difference can be negative. Interim updates may be missed. The pause refers to the example, not the delay API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetColdResist();
    await Delay(500);
    var after = UO.GetColdResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getcoldresist-3-complete-minimum-resistance-test-function---script-class"></a>
#### 3. Complete Minimum Resistance Test Function - Script Class

**Parameters and execution flow:**

- minimum=50 is an example of a requirement, not a client limit. ResistanceAtLeast rejects the missing Player, reads one value and returns bool: true or false if value >= minimum. The resistance itself is not bool. The function is fully declared below.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetColdResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getcoldresist-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getcoldresist-uogetcoldresist--uogetcoldresist"></a>
#### `UO.GetColdResist()` — `UO.GetColdResist()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetColdResist]`](EN-Runtime-Helpers-3#helper-382e3a79cf31bede).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](EN-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.ColdResistance
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](EN-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getdead"></a>
## UO.GetDead

[Українська](UO-Topic-character#uo-getdead) · [Русский](RU-UO-Topic-character#uo-getdead) · [English](EN-UO-Topic-character#uo-getdead) · [Deutsch](DE-UO-Topic-character#uo-getdead) · [Français](FR-UO-Topic-character#uo-getdead) · [Italiano](IT-UO-Topic-character#uo-getdead) · [Español](ES-UO-Topic-character#uo-getdead) · [繁體中文](ZH-TW-UO-Topic-character#uo-getdead) · [日本語](JA-UO-Topic-character#uo-getdead) · [한국어](KO-UO-Topic-character#uo-getdead)

<a name="uo-getdead-c-signatures"></a>
### C# signatures

```csharp
int UO.GetDead();
int UO.GetDead(object? value);
```

Checks character death.

<a name="uo-getdead-parameters"></a>
### Parameters

- `value` — Optional object in the forms shown: serial number/hex string, self, lasttarget, or registered name AddObject. This is not type. Without an argument, self is read. Unknown text in some forms causes a conversion error; check the name before calling.

<a name="uo-getdead-return-value"></a>
### Return value

Numeric flag int: 1 (condition met), 0 (condition not met). This is a numeric flag: in C# check result != 0 or result == 0. Direct comparison of int with true/false and if (result) is not allowed. 1 - mobile has IsDead, 0 has no sign or mobile is absent. HP=0 by itself does not mean death.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-getdead-behavior"></a>
### Behavior

- Reads the local model: does not open target, does not request status, does not change the flag, and does not send the packet. A destroyed object is considered missing even before the entry is deleted from the dictionary.
- The result is a separate reading. The world can change between Exists and the next challenge; multiple queries do not form an atomic snapshot.

<a name="uo-getdead-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getdead-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetDead();
UO.Print("GetDead: " + Convert.ToString(result));
```

<a name="uo-getdead-1-check-your-own-state---direct-script"></a>
#### 1. Check your own state - direct script

**Parameters and execution flow:**

- Empty parentheses read self. active saves the result once; true and false define two branches. Print only displays an example message.

```csharp
var active = UO.GetDead();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getdead-2-selected-object-and-full-function-readstate---script-function"></a>
#### 2. Selected object and full function ReadState - script function

**Parameters and execution flow:**

- lasttarget - previously selected object. Exists checks for its presence. obj is the only parameter ReadState; the function returns the result of the command without modification. Its definition is included in the copied code.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.GetDead(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getdead-3-notice-a-change-in-half-a-second---script-class"></a>
#### 3. Notice a change in half a second - script class

**Parameters and execution flow:**

- Two calls without arguments read self, UO.Wait(500) sets 500 milliseconds. Two images are compared; intermediate transitions may be skipped. There is no endless waiting.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.GetDead();
        await Delay(500);
        var after = UO.GetDead();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getdead-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getdead-uogetdead--uogetdead"></a>
#### `UO.GetDead()` — `UO.GetDead()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDead]`](EN-Runtime-Helpers-1#helper-121f7cf3eb269d76).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](EN-Runtime-Helpers-2#helper-25b0ad81b2febc54).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
IsDeadState
```

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](EN-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="uo-getdead-uogetdeadvalue--uogetdeadany"></a>
#### `UO.GetDead(value)` — `UO.GetDead(Any)`

**Parameters:** `value` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDead]`](EN-Runtime-Helpers-1#helper-121f7cf3eb269d76).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](EN-Runtime-Helpers-8#helper-8711857b1baa1674).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
IsDeadState
```

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](EN-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getdex"></a>
## UO.GetDex

[Українська](UO-Topic-character#uo-getdex) · [Русский](RU-UO-Topic-character#uo-getdex) · [English](EN-UO-Topic-character#uo-getdex) · [Deutsch](DE-UO-Topic-character#uo-getdex) · [Français](FR-UO-Topic-character#uo-getdex) · [Italiano](IT-UO-Topic-character#uo-getdex) · [Español](ES-UO-Topic-character#uo-getdex) · [繁體中文](ZH-TW-UO-Topic-character#uo-getdex) · [日本語](JA-UO-Topic-character#uo-getdex) · [한국어](KO-UO-Topic-character#uo-getdex)

<a name="uo-getdex-c-signatures"></a>
### C# signatures

```csharp
int UO.GetDex();
int UO.GetDex(object? objID);
```

Reads the character's current Dexterity, DEX.

<a name="uo-getdex-parameters"></a>
### Parameters

- `objID` — ObjID only in the form shown with one argument: serial character number, decimal/0x hex string, "self", "lasttarget" or name AddObject. Selects an object, not a graphic/type. Without an argument, the current character is read.

<a name="uo-getdex-return-value"></a>
### Return value

int — current stat points, 0..65535 in the client model; not percentage, ID, skill, lock mode or bool. 0 also means missing/deleted character or inaccessible object. Compare with the numerical requirement, not == true. This is not a stat cap or a guaranteed base value without modifiers.

<a name="uo-getdex-behavior"></a>
### Behavior

- Supported are () for self and (ObjID) for an explicit object. There are no other optional arguments.
- Reads Player.Dexterity if Player exists and has not been destroyed; otherwise 0. A dead character present is not a removed object. The stat is not calculated from HP, mana, or stamina.
- GetStr/GetInt/GetDex accept ObjID. Data PlayerMobile is only available for self; for another serial - 0, even for loaded mobile. Someone else's characteristics are not substituted or guessed.
- Invoke reads on the game thread with the ability to cancel the wait by script. Does not query status, does not open target, does not send a packet, does not change the characteristic and does not add delay.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool. `UO.Dex()`, `UO.Dexterity()`, `UO.GetDex()`, `UO.GetDexterity()`.
- ExecuteClientApiCompatibility.Arg first resolves the object name, then converts the number. An unknown non-numeric string causes a conversion error, not a target. double is converted to int, Array/void is converted to 0. To select a character, use the correct serial, not such transformations.

<a name="uo-getdex-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getdex-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetDex();
UO.Print("GetDex: " + Convert.ToString(result));
```

<a name="uo-getdex-1-read-and-display-points---direct-script"></a>
#### 1. Read and display points - direct script

**Parameters and execution flow:**

- value stores the numeric result; Convert.ToString just formats it for the journal. There are no arguments or character actions.

```csharp
var value = UO.GetDex();
UO.Print("Dexterity: " + Convert.ToString(value));
```

<a name="uo-getdex-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- before and after separate 1000 ms; UO.Wait added to the example. change=after-before can be positive, zero or negative. By itself, it does not distinguish between all intermediate updates and exit from the world.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetDex();
    await Delay(1000);
    var after = UO.GetDex();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getdex-3-complete-requirement-validation-function---script-class"></a>
#### 3. Complete Requirement Validation Function - Script Class

**Parameters and execution flow:**

- minimum=80 is an example of a requirement, not a client limit. AttributeAtLeast(minimum) rejects the missing character, reads the characteristic once and returns bool: true or false if >= minimum. The logical meaning is given by the comparison, not the characteristic itself.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetDex();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-getdex-4-select-character-by-serial-and-object-name---direct-script"></a>
#### 4. Select character by serial and object name - direct script

**Parameters and execution flow:**

- id is the result of UO.Self(), not type. AddObject stores ID as statSubject without target cursor because the second argument is specified. Both calls select the same character, but the readings are not atomic.

```csharp
var id = UO.Self();
if (Truth(id != 0))
{
    UO.AddObject("statSubject", id);
    var direct = UO.GetDex(id);
    var byName = UO.GetDex("statSubject");
    UO.Print("Direct: " + Convert.ToString(direct) + "; alias: " + Convert.ToString(byName));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getdex-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getdex-uogetdex--uogetdex"></a>
#### `UO.GetDex()` — `UO.GetDex()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDex]`](EN-Runtime-Helpers-A#helper-ab10d4cba05146e0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](EN-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.Dexterity
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](EN-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="uo-getdex-uogetdexobjid--uogetdexany"></a>
#### `UO.GetDex(objID)` — `UO.GetDex(Any)`

**Parameters:** `objID` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-8#helper-8f87827c430449b2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDexterity`](EN-Runtime-Helpers-1#helper-12bac4ff36dd5626): `bridge.GetDexterity(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](EN-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getdex": return new InjectionValue(arguments.Length > 0 ? bridge.GetDexterity(Arg(0)) : bridge.Dexterity);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getdexterity"></a>
## UO.GetDexterity

[Українська](UO-Topic-character#uo-getdexterity) · [Русский](RU-UO-Topic-character#uo-getdexterity) · [English](EN-UO-Topic-character#uo-getdexterity) · [Deutsch](DE-UO-Topic-character#uo-getdexterity) · [Français](FR-UO-Topic-character#uo-getdexterity) · [Italiano](IT-UO-Topic-character#uo-getdexterity) · [Español](ES-UO-Topic-character#uo-getdexterity) · [繁體中文](ZH-TW-UO-Topic-character#uo-getdexterity) · [日本語](JA-UO-Topic-character#uo-getdexterity) · [한국어](KO-UO-Topic-character#uo-getdexterity)

<a name="uo-getdexterity-c-signatures"></a>
### C# signatures

```csharp
int UO.GetDexterity();
```

Reads the character's current Dexterity, DEX.

<a name="uo-getdexterity-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getdexterity-return-value"></a>
### Return value

int — current stat points, 0..65535 in the client model; not percentage, ID, skill, lock mode or bool. 0 also means missing/deleted character or inaccessible object. Compare with the numerical requirement, not == true. This is not a stat cap or a guaranteed base value without modifiers.

<a name="uo-getdexterity-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reads Player.Dexterity if Player exists and has not been destroyed; otherwise 0. A dead character present is not a removed object. The stat is not calculated from HP, mana, or stamina.
- GetStr/GetInt/GetDex accept ObjID. Data PlayerMobile is only available for self; for another serial - 0, even for loaded mobile. Someone else's characteristics are not substituted or guessed.
- Invoke reads on the game thread with the ability to cancel the wait by script. Does not query status, does not open target, does not send a packet, does not change the characteristic and does not add delay.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool. `UO.Dex()`, `UO.Dexterity()`, `UO.GetDex()`, `UO.GetDexterity()`.

<a name="uo-getdexterity-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getdexterity-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetDexterity();
UO.Print("GetDexterity: " + Convert.ToString(result));
```

<a name="uo-getdexterity-1-read-and-display-points---direct-script"></a>
#### 1. Read and display points - direct script

**Parameters and execution flow:**

- value stores the numeric result; Convert.ToString just formats it for the journal. There are no arguments or character actions.

```csharp
var value = UO.GetDexterity();
UO.Print("Dexterity: " + Convert.ToString(value));
```

<a name="uo-getdexterity-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- before and after separate 1000 ms; UO.Wait added to the example. change=after-before can be positive, zero or negative. By itself, it does not distinguish between all intermediate updates and exit from the world.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetDexterity();
    await Delay(1000);
    var after = UO.GetDexterity();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getdexterity-3-complete-requirement-validation-function---script-class"></a>
#### 3. Complete Requirement Validation Function - Script Class

**Parameters and execution flow:**

- minimum=80 is an example of a requirement, not a client limit. AttributeAtLeast(minimum) rejects the missing character, reads the characteristic once and returns bool: true or false if >= minimum. The logical meaning is given by the comparison, not the characteristic itself.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetDexterity();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getdexterity-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getdexterity-uogetdexterity--uogetdexterity"></a>
#### `UO.GetDexterity()` — `UO.GetDexterity()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDexterity]`](EN-Runtime-Helpers-8#helper-8cb3f404e4bef89a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](EN-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.Dexterity
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](EN-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getenergyresist"></a>
## UO.GetEnergyResist

[Українська](UO-Topic-character#uo-getenergyresist) · [Русский](RU-UO-Topic-character#uo-getenergyresist) · [English](EN-UO-Topic-character#uo-getenergyresist) · [Deutsch](DE-UO-Topic-character#uo-getenergyresist) · [Français](FR-UO-Topic-character#uo-getenergyresist) · [Italiano](IT-UO-Topic-character#uo-getenergyresist) · [Español](ES-UO-Topic-character#uo-getenergyresist) · [繁體中文](ZH-TW-UO-Topic-character#uo-getenergyresist) · [日本語](JA-UO-Topic-character#uo-getenergyresist) · [한국어](KO-UO-Topic-character#uo-getenergyresist)

<a name="uo-getenergyresist-c-signatures"></a>
### C# signatures

```csharp
int UO.GetEnergyResist();
```

Reads the current character's resistance field: energy.

<a name="uo-getenergyresist-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getenergyresist-return-value"></a>
### Return value

int — signed status value, -32768..32767 in the client model. The negative value is retained. 0 can be real resistance, lack of data or missing/destroyed Player; GetResist also gives 0 for an unknown selector. This is not a bool, ID, skill or resistance limit. 1 means one point, not success.

<a name="uo-getenergyresist-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reading on the game thread takes Player.EnergyResistance if the current Player exists and has not been destroyed; otherwise 0. Equipment is not sorted, bonuses are not recalculated, status is not requested, and there is no waiting for updates. A present ghost is not equal to a destroyed Player.
- Elemental fields come in extended CharacterStatus (0x11), type >= 4. The command itself does not check the server epoch. Compact/old status without these fields leaves the previous cache; The new Player is originally 0. Poison Resistance is not a Poisoned flag; It's also not a Resisting Spells skill.
- CharacterStatus checks the required body before changing the name, health and own characteristics, then translates each resistance word into a signed Int16. A trimmed mandatory body does not change the previous data. The optional tail type 6 retains the same rules; resistance commands do not read maximum limits from it.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- These functions register the API. They do not run again for every command call. C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getenergyresist-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getenergyresist-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetEnergyResist();
UO.Print("GetEnergyResist: " + Convert.ToString(result));
```

<a name="uo-getenergyresist-1-print-saved-value---direct-script"></a>
#### 1. Print saved value - direct script

**Parameters and execution flow:**

- value stores the result of one call. Convert.ToString formats the number for the log. There are no arguments: you can read your own character.

```csharp
var value = UO.GetEnergyResist();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="uo-getenergyresist-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- Between before and after there are UO.Wait(500) milliseconds; difference can be negative. Interim updates may be missed. The pause refers to the example, not the delay API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetEnergyResist();
    await Delay(500);
    var after = UO.GetEnergyResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getenergyresist-3-complete-minimum-resistance-test-function---script-class"></a>
#### 3. Complete Minimum Resistance Test Function - Script Class

**Parameters and execution flow:**

- minimum=50 is an example of a requirement, not a client limit. ResistanceAtLeast rejects the missing Player, reads one value and returns bool: true or false if value >= minimum. The resistance itself is not bool. The function is fully declared below.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetEnergyResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getenergyresist-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getenergyresist-uogetenergyresist--uogetenergyresist"></a>
#### `UO.GetEnergyResist()` — `UO.GetEnergyResist()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetEnergyResist]`](EN-Runtime-Helpers-0#helper-09d7118f6bce9dfb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](EN-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.EnergyResistance
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](EN-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
