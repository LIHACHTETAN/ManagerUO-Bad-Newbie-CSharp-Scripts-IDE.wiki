[Українська](UO-Topic-character) · [Русский](RU-UO-Topic-character) · [English](EN-UO-Topic-character) · [Deutsch](DE-UO-Topic-character) · [Français](FR-UO-Topic-character) · [Italiano](IT-UO-Topic-character) · [Español](ES-UO-Topic-character) · [繁體中文](ZH-TW-UO-Topic-character) · [日本語](JA-UO-Topic-character) · [한국어](KO-UO-Topic-character)

# Характер

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Состояние своего персонажа, характеристики, сопротивления и экипировка. Для конкретной сущности используйте перегрузку с serial, если она есть в карточке команды.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Identity | [UO.Self](RU-UO-Topic-character-Part-4#uo-self) · [UO.GetSerial](RU-UO-Topic-items#uo-getserial) · [UO.GetName](RU-UO-Topic-items#uo-getname) · [UO.GetTitle](RU-UO-Topic-character-Part-3#uo-gettitle) · [UO.GetSex](RU-UO-Topic-character-Part-3#uo-getsex) · [UO.GetRace](RU-UO-Topic-character-Part-2#uo-getrace) |
| Stats | [UO.HP](RU-UO-Topic-character-Part-3#uo-hp) · [UO.MaxHP](RU-UO-Topic-character-Part-3#uo-maxhp) · [UO.Mana](RU-UO-Topic-character-Part-3#uo-mana) · [UO.MaxMana](RU-UO-Topic-character-Part-3#uo-maxmana) · [UO.Stamina](RU-UO-Topic-character-Part-4#uo-stamina) · [UO.MaxStamina](RU-UO-Topic-character-Part-4#uo-maxstamina) · [UO.Str](RU-UO-Topic-character-Part-4#uo-str) · [UO.Dex](RU-UO-Topic-character#uo-dex) · [UO.Int](RU-UO-Topic-character-Part-3#uo-int) · [UO.Weight](RU-UO-Topic-character-Part-5#uo-weight) · [UO.MaxWeight](RU-UO-Topic-character-Part-4#uo-maxweight) · [UO.Luck](RU-UO-Topic-character-Part-3#uo-luck) · [UO.GetStatLockState](RU-UO-Topic-character-Part-3#uo-getstatlockstate) · [UO.SetStatLockState](RU-UO-Topic-character-Part-4#uo-setstatlockstate) |
| Status | [UO.Alive](RU-UO-Topic-character#uo-alive) · [UO.Dead](RU-UO-Topic-character#uo-dead) · [UO.Hidden](RU-UO-Topic-character-Part-3#uo-hidden) · [UO.Poisoned](RU-UO-Topic-character-Part-4#uo-poisoned) · [UO.Frozen](RU-UO-Topic-character#uo-frozen) · [UO.Paralyzed](RU-UO-Topic-character-Part-4#uo-paralyzed) · [UO.Flying](RU-UO-Topic-character#uo-flying) · [UO.WarMode](RU-UO-Topic-combat#uo-warmode) · [UO.IsYellowHits](RU-UO-Topic-character-Part-3#uo-isyellowhits) |
| Resists | [UO.PhysicalResist](RU-UO-Topic-character-Part-4#uo-physicalresist) · [UO.GetPhysicalResist](RU-UO-Topic-character-Part-2#uo-getphysicalresist) · [UO.ResistPhysical](RU-UO-Topic-character-Part-4#uo-resistphysical) · [UO.GetResistPhysical](RU-UO-Topic-character-Part-2#uo-getresistphysical) · [UO.FireResist](RU-UO-Topic-character#uo-fireresist) · [UO.GetFireResist](RU-UO-Topic-character-Part-2#uo-getfireresist) · [UO.ResistFire](RU-UO-Topic-character-Part-4#uo-resistfire) · [UO.GetResistFire](RU-UO-Topic-character-Part-2#uo-getresistfire) · [UO.ColdResist](RU-UO-Topic-character#uo-coldresist) · [UO.GetColdResist](RU-UO-Topic-character#uo-getcoldresist) · [UO.ResistCold](RU-UO-Topic-character-Part-4#uo-resistcold) · [UO.GetResistCold](RU-UO-Topic-character-Part-2#uo-getresistcold) · [UO.PoisonResist](RU-UO-Topic-character-Part-4#uo-poisonresist) · [UO.GetPoisonResist](RU-UO-Topic-character-Part-2#uo-getpoisonresist) · [UO.ResistPoison](RU-UO-Topic-character-Part-4#uo-resistpoison) · [UO.GetResistPoison](RU-UO-Topic-character-Part-2#uo-getresistpoison) · [UO.EnergyResist](RU-UO-Topic-character#uo-energyresist) · [UO.GetEnergyResist](RU-UO-Topic-character#uo-getenergyresist) · [UO.ResistEnergy](RU-UO-Topic-character-Part-4#uo-resistenergy) · [UO.GetResistEnergy](RU-UO-Topic-character-Part-2#uo-getresistenergy) · [UO.GetResist](RU-UO-Topic-character-Part-2#uo-getresist) |
| Слои персонажей | [UO.ObjAtLayer](RU-UO-Topic-character-Part-4#uo-objatlayer) · [UO.ObjAtLayerEx](RU-UO-Topic-character-Part-4#uo-objatlayerex) · [UO.GetLayer](RU-UO-Topic-items#uo-getlayer) · [UO.GetEquipment](RU-UO-Topic-character-Part-2#uo-getequipment) |
| Equipment | [UO.GetEquipment](RU-UO-Topic-character-Part-2#uo-getequipment) · [UO.EquipItems](RU-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](RU-UO-Topic-character-Part-5#uo-unequipitems) · [UO.WearItem](RU-UO-Topic-character-Part-5#uo-wearitem) |
| Dress / Undress | [UO.SetDress](RU-UO-Topic-character-Part-4#uo-setdress) · [UO.Dress](RU-UO-Topic-character#uo-dress) · [UO.Undress](RU-UO-Topic-character-Part-5#uo-undress) · [UO.DressSavedSet](RU-UO-Topic-character#uo-dresssavedset) |
| Arm / Disarm | [UO.SetArm](RU-UO-Topic-character-Part-4#uo-setarm) · [UO.Arm](RU-UO-Topic-character#uo-arm) · [UO.Disarm](RU-UO-Topic-character#uo-disarm) |
| Mount / Dismount | [UO.Mount](RU-UO-Topic-character-Part-4#uo-mount) · [UO.Dismount](RU-UO-Topic-character#uo-dismount) |
| Paperdoll | [UO.UseSelfPaperdollScroll](RU-UO-Topic-character-Part-5#uo-useselfpaperdollscroll) · [UO.UseOtherPaperdollScroll](RU-UO-Topic-character-Part-5#uo-useotherpaperdollscroll) |

<a id="все-команды-темы"></a>
## Все команды темы

### Личность

[UO.Self](RU-UO-Topic-character-Part-4#uo-self) · [UO.CharacterTitle](RU-UO-Topic-character#uo-charactertitle) · [UO.CharName](RU-UO-Topic-character#uo-charname) · [UO.CharTitle](RU-UO-Topic-character#uo-chartitle) · [UO.GetRace](RU-UO-Topic-character-Part-2#uo-getrace) · [UO.GetSex](RU-UO-Topic-character-Part-3#uo-getsex) · [UO.Race](RU-UO-Topic-character-Part-4#uo-race) · [UO.Sex](RU-UO-Topic-character-Part-4#uo-sex) · [UO.IsFemale](RU-UO-Topic-character-Part-3#uo-isfemale) · [UO.GetTitle](RU-UO-Topic-character-Part-3#uo-gettitle)

### Статистика

[UO.Armor](RU-UO-Topic-character#uo-armor) · [UO.GetArmor](RU-UO-Topic-character#uo-getarmor) · [UO.HP](RU-UO-Topic-character-Part-3#uo-hp) · [UO.GetHP](RU-UO-Topic-character-Part-2#uo-gethp) · [UO.Life](RU-UO-Topic-character-Part-3#uo-life) · [UO.GetLife](RU-UO-Topic-character-Part-2#uo-getlife) · [UO.MaxHP](RU-UO-Topic-character-Part-3#uo-maxhp) · [UO.GetMaxHP](RU-UO-Topic-character-Part-2#uo-getmaxhp) · [UO.MaxLife](RU-UO-Topic-character-Part-3#uo-maxlife) · [UO.GetMaxLife](RU-UO-Topic-character-Part-2#uo-getmaxlife) · [UO.Mana](RU-UO-Topic-character-Part-3#uo-mana) · [UO.GetMana](RU-UO-Topic-character-Part-2#uo-getmana) · [UO.MaxMana](RU-UO-Topic-character-Part-3#uo-maxmana) · [UO.GetMaxMana](RU-UO-Topic-character-Part-2#uo-getmaxmana) · [UO.Stam](RU-UO-Topic-character-Part-4#uo-stam) · [UO.GetStam](RU-UO-Topic-character-Part-3#uo-getstam) · [UO.Stamina](RU-UO-Topic-character-Part-4#uo-stamina) · [UO.GetStamina](RU-UO-Topic-character-Part-3#uo-getstamina) · [UO.MaxStam](RU-UO-Topic-character-Part-3#uo-maxstam) · [UO.GetMaxStam](RU-UO-Topic-character-Part-2#uo-getmaxstam) · [UO.MaxStamina](RU-UO-Topic-character-Part-4#uo-maxstamina) · [UO.GetMaxStamina](RU-UO-Topic-character-Part-2#uo-getmaxstamina) · [UO.Str](RU-UO-Topic-character-Part-4#uo-str) · [UO.GetStr](RU-UO-Topic-character-Part-3#uo-getstr) · [UO.Strength](RU-UO-Topic-character-Part-4#uo-strength) · [UO.GetStrength](RU-UO-Topic-character-Part-3#uo-getstrength) · [UO.Dex](RU-UO-Topic-character#uo-dex) · [UO.GetDex](RU-UO-Topic-character#uo-getdex) · [UO.Dexterity](RU-UO-Topic-character#uo-dexterity) · [UO.GetDexterity](RU-UO-Topic-character#uo-getdexterity) · [UO.Int](RU-UO-Topic-character-Part-3#uo-int) · [UO.GetInt](RU-UO-Topic-character-Part-2#uo-getint) · [UO.Intelligence](RU-UO-Topic-character-Part-3#uo-intelligence) · [UO.GetIntelligence](RU-UO-Topic-character-Part-2#uo-getintelligence) · [UO.Weight](RU-UO-Topic-character-Part-5#uo-weight) · [UO.GetWeight](RU-UO-Topic-character-Part-3#uo-getweight) · [UO.MaxWeight](RU-UO-Topic-character-Part-4#uo-maxweight) · [UO.GetMaxWeight](RU-UO-Topic-character-Part-2#uo-getmaxweight) · [UO.Luck](RU-UO-Topic-character-Part-3#uo-luck) · [UO.GetLuck](RU-UO-Topic-character-Part-2#uo-getluck) · [UO.Gold](RU-UO-Topic-character-Part-3#uo-gold) · [UO.GetGold](RU-UO-Topic-character-Part-2#uo-getgold) · [UO.GetStatLockState](RU-UO-Topic-character-Part-3#uo-getstatlockstate) · [UO.SetStatLockState](RU-UO-Topic-character-Part-4#uo-setstatlockstate) · [UO.SetStatState](RU-UO-Topic-character-Part-4#uo-setstatstate) · [UO.RequestStats](RU-UO-Topic-character-Part-4#uo-requeststats) · [UO.GetStatus](RU-UO-Topic-character-Part-3#uo-getstatus) · [UO.GetPlayerStatusText](RU-UO-Topic-character-Part-2#uo-getplayerstatustext) · [UO.LastStatus](RU-UO-Topic-character-Part-3#uo-laststatus) · [UO.LastStatusX](RU-UO-Topic-character-Part-3#uo-laststatusx) · [UO.LastStatusY](RU-UO-Topic-character-Part-3#uo-laststatusy) · [UO.GetARStatus](RU-UO-Topic-character#uo-getarstatus) · [UO.SetARStatus](RU-UO-Topic-character-Part-4#uo-setarstatus) · [UO.SetARExtParams](RU-UO-Topic-character-Part-4#uo-setarextparams)

### Статус

[UO.Alive](RU-UO-Topic-character#uo-alive) · [UO.GetAlive](RU-UO-Topic-character#uo-getalive) · [UO.IsAlive](RU-UO-Topic-character-Part-3#uo-isalive) · [UO.Dead](RU-UO-Topic-character#uo-dead) · [UO.GetDead](RU-UO-Topic-character#uo-getdead) · [UO.IsDead](RU-UO-Topic-character-Part-3#uo-isdead) · [UO.Hidden](RU-UO-Topic-character-Part-3#uo-hidden) · [UO.GetHidden](RU-UO-Topic-character-Part-2#uo-gethidden) · [UO.IsHidden](RU-UO-Topic-character-Part-3#uo-ishidden) · [UO.Poison](RU-UO-Topic-character-Part-4#uo-poison) · [UO.Poisoned](RU-UO-Topic-character-Part-4#uo-poisoned) · [UO.GetPoisoned](RU-UO-Topic-character-Part-2#uo-getpoisoned) · [UO.IsPoisoned](RU-UO-Topic-character-Part-3#uo-ispoisoned) · [UO.Frozen](RU-UO-Topic-character#uo-frozen) · [UO.GetFrozen](RU-UO-Topic-character-Part-2#uo-getfrozen) · [UO.IsFrozen](RU-UO-Topic-character-Part-3#uo-isfrozen) · [UO.Paralyzed](RU-UO-Topic-character-Part-4#uo-paralyzed) · [UO.GetParalisa](RU-UO-Topic-character-Part-2#uo-getparalisa) · [UO.GetParalysed](RU-UO-Topic-character-Part-2#uo-getparalysed) · [UO.GetParalyzed](RU-UO-Topic-character-Part-2#uo-getparalyzed) · [UO.IsParalysed](RU-UO-Topic-character-Part-3#uo-isparalysed) · [UO.IsParalyzed](RU-UO-Topic-character-Part-3#uo-isparalyzed) · [UO.Flying](RU-UO-Topic-character#uo-flying) · [UO.GetFlying](RU-UO-Topic-character-Part-2#uo-getflying) · [UO.IsFlying](RU-UO-Topic-character-Part-3#uo-isflying) · [UO.ToggleFly](RU-UO-Topic-character-Part-4#uo-togglefly) · [UO.GetYellowBar](RU-UO-Topic-character-Part-3#uo-getyellowbar) · [UO.IsYellowHits](RU-UO-Topic-character-Part-3#uo-isyellowhits) · [UO.TicksDead](RU-UO-Topic-character-Part-4#uo-ticksdead)

### Сопротивляется

[UO.PhysicalResist](RU-UO-Topic-character-Part-4#uo-physicalresist) · [UO.GetPhysicalResist](RU-UO-Topic-character-Part-2#uo-getphysicalresist) · [UO.ResistPhysical](RU-UO-Topic-character-Part-4#uo-resistphysical) · [UO.GetResistPhysical](RU-UO-Topic-character-Part-2#uo-getresistphysical) · [UO.FireResist](RU-UO-Topic-character#uo-fireresist) · [UO.GetFireResist](RU-UO-Topic-character-Part-2#uo-getfireresist) · [UO.ResistFire](RU-UO-Topic-character-Part-4#uo-resistfire) · [UO.GetResistFire](RU-UO-Topic-character-Part-2#uo-getresistfire) · [UO.ColdResist](RU-UO-Topic-character#uo-coldresist) · [UO.GetColdResist](RU-UO-Topic-character#uo-getcoldresist) · [UO.ResistCold](RU-UO-Topic-character-Part-4#uo-resistcold) · [UO.GetResistCold](RU-UO-Topic-character-Part-2#uo-getresistcold) · [UO.PoisonResist](RU-UO-Topic-character-Part-4#uo-poisonresist) · [UO.GetPoisonResist](RU-UO-Topic-character-Part-2#uo-getpoisonresist) · [UO.ResistPoison](RU-UO-Topic-character-Part-4#uo-resistpoison) · [UO.GetResistPoison](RU-UO-Topic-character-Part-2#uo-getresistpoison) · [UO.EnergyResist](RU-UO-Topic-character#uo-energyresist) · [UO.GetEnergyResist](RU-UO-Topic-character#uo-getenergyresist) · [UO.ResistEnergy](RU-UO-Topic-character-Part-4#uo-resistenergy) · [UO.GetResistEnergy](RU-UO-Topic-character-Part-2#uo-getresistenergy) · [UO.GetResist](RU-UO-Topic-character-Part-2#uo-getresist)

### Оборудование

[UO.GetEquipment](RU-UO-Topic-character-Part-2#uo-getequipment) · [UO.ObjAtLayer](RU-UO-Topic-character-Part-4#uo-objatlayer) · [UO.ObjAtLayerEx](RU-UO-Topic-character-Part-4#uo-objatlayerex) · [UO.Equip](RU-UO-Topic-character#uo-equip) · [UO.EquipT](RU-UO-Topic-character#uo-equipt) · [UO.EquipItems](RU-UO-Topic-character#uo-equipitems) · [UO.Unequip](RU-UO-Topic-character-Part-5#uo-unequip) · [UO.UnequipItems](RU-UO-Topic-character-Part-5#uo-unequipitems) · [UO.WearItem](RU-UO-Topic-character-Part-5#uo-wearitem) · [UO.EquipLastWeapon](RU-UO-Topic-character#uo-equiplastweapon) · [UO.RemoveEarrings](RU-UO-Topic-character-Part-4#uo-removeearrings) · [UO.RemoveHat](RU-UO-Topic-character-Part-4#uo-removehat) · [UO.RemoveNeckless](RU-UO-Topic-character-Part-4#uo-removeneckless) · [UO.RemoveRing](RU-UO-Topic-character-Part-4#uo-removering)

### Dress / Undress

[UO.Dress](RU-UO-Topic-character#uo-dress) · [UO.Undress](RU-UO-Topic-character-Part-5#uo-undress) · [UO.SetDress](RU-UO-Topic-character-Part-4#uo-setdress) · [UO.UnsetDress](RU-UO-Topic-character-Part-5#uo-unsetdress) · [UO.DressSavedSet](RU-UO-Topic-character#uo-dresssavedset) · [UO.EquipDressSet](RU-UO-Topic-character#uo-equipdressset) · [UO.DressSpeed](RU-UO-Topic-character#uo-dressspeed) · [UO.SetDressSpeed](RU-UO-Topic-character-Part-4#uo-setdressspeed)

### Arm / Disarm

[UO.Arm](RU-UO-Topic-character#uo-arm) · [UO.Disarm](RU-UO-Topic-character#uo-disarm) · [UO.SetArm](RU-UO-Topic-character-Part-4#uo-setarm) · [UO.UnsetArm](RU-UO-Topic-character-Part-5#uo-unsetarm)

### Mount / Dismount

[UO.Mount](RU-UO-Topic-character-Part-4#uo-mount) · [UO.Dismount](RU-UO-Topic-character#uo-dismount)

### Бумажная кукла

[UO.UseSelfPaperdollScroll](RU-UO-Topic-character-Part-5#uo-useselfpaperdollscroll) · [UO.UseOtherPaperdollScroll](RU-UO-Topic-character-Part-5#uo-useotherpaperdollscroll)

### Слои персонажей

[Все слои: назначение, значения и примеры](RU-UO-Topic-character-Part-4#uo-objatlayer). Номер слоя, serial надетого предмета и его graphic — разные значения.

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.HP

[Параметры, результат и все сценарии](RU-UO-Topic-character-Part-3#uo-hp)

```csharp
var value = UO.HP();
UO.Print("HP: " + Convert.ToString(value));
```

### UO.ObjAtLayer

[Параметры, результат и все сценарии](RU-UO-Topic-character-Part-4#uo-objatlayer)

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

## Части справочника

[1](RU-UO-Topic-character) · [2](RU-UO-Topic-character-Part-2) · [3](RU-UO-Topic-character-Part-3) · [4](RU-UO-Topic-character-Part-4) · [5](RU-UO-Topic-character-Part-5)

## Полное описание команд

---

<a name="uo-alive"></a>
## UO.Alive

[Українська](UO-Topic-character#uo-alive) · [Русский](RU-UO-Topic-character#uo-alive) · [English](EN-UO-Topic-character#uo-alive) · [Deutsch](DE-UO-Topic-character#uo-alive) · [Français](FR-UO-Topic-character#uo-alive) · [Italiano](IT-UO-Topic-character#uo-alive) · [Español](ES-UO-Topic-character#uo-alive) · [繁體中文](ZH-TW-UO-Topic-character#uo-alive) · [日本語](JA-UO-Topic-character#uo-alive) · [한국어](KO-UO-Topic-character#uo-alive)

<a name="uo-alive-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Alive();
int UO.Alive(object? value);
```

Проверяет наличие объекта без признака смерти.

<a name="uo-alive-параметры"></a>
### Параметры

- `value` — Необязательный объект в показанных формах: serial числом/hex-строкой, self, lasttarget или зарегистрированное имя AddObject. Это не type. Без аргумента читается self. Неизвестный текст в некоторых формах вызывает ошибку преобразования; проверяйте имя перед вызовом.

<a name="uo-alive-возвращает"></a>
### Возвращает

Числовой флаг int: 1 (условие выполнено), 0 (условие не выполнено). Это числовой флаг: в C# проверяйте result != 0 либо result == 0. Прямое сравнение int с true/false и if (result) недопустимо. 1 — положительный serial существует и не помечен мёртвым. Известный предмет тоже даёт 1: это не фильтр mobile. Мёртвый/отсутствующий объект даёт 0.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-alive-поведение"></a>
### Поведение

- Читает локальную модель: не открывает target, не запрашивает status, не меняет флаг и не отправляет пакет. Уничтоженный объект считается отсутствующим ещё до удаления записи из словаря.
- Результат — отдельное чтение. Мир может измениться между Exists и следующим вызовом; несколько запросов не образуют атомарный снимок.

<a name="uo-alive-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-alive-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Alive();
UO.Print("Alive: " + Convert.ToString(result));
```

<a name="uo-alive-1-проверить-собственное-состояние--прямой-скрипт"></a>
#### 1. Проверить собственное состояние — прямой скрипт

**Параметры и ход выполнения:**

- Пустые скобки читают self. active сохраняет результат один раз; true и false задают две ветви. Print только выводит пример сообщения.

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

<a name="uo-alive-2-выбранный-объект-и-полная-функция-readstate--функция-сценария"></a>
#### 2. Выбранный объект и полная функция ReadState — функция сценария

**Параметры и ход выполнения:**

- lasttarget — ранее выбранный объект. Exists проверяет его наличие. obj — единственный параметр ReadState; функция возвращает результат команды без изменения. Её определение входит в копируемый код.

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

<a name="uo-alive-3-заметить-изменение-за-полсекунды--класс-сценария"></a>
#### 3. Заметить изменение за полсекунды — класс сценария

**Параметры и ход выполнения:**

- Два вызова без аргументов читают self, UO.Wait(500) задаёт 500 миллисекунд. Сравниваются два снимка; промежуточные переходы могут быть пропущены. Бесконечного ожидания нет.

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
<a name="uo-alive-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-alive-uoalive--uoalive"></a>
#### `UO.Alive()` — `UO.Alive()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Alive]`](RU-Runtime-Helpers-A#helper-a8acc412a4772961).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](RU-Runtime-Helpers-7#helper-792afe6d25ddc95a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](RU-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](RU-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](RU-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="uo-alive-uoalivevalue--uoaliveany"></a>
#### `UO.Alive(value)` — `UO.Alive(Any)`

**Параметры:** `value` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Alive]`](RU-Runtime-Helpers-A#helper-a8acc412a4772961).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](RU-Runtime-Helpers-F#helper-fdd5f51c4afe19ee).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](RU-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](RU-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](RU-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-arm"></a>
## UO.Arm

[Українська](UO-Topic-character#uo-arm) · [Русский](RU-UO-Topic-character#uo-arm) · [English](EN-UO-Topic-character#uo-arm) · [Deutsch](DE-UO-Topic-character#uo-arm) · [Français](FR-UO-Topic-character#uo-arm) · [Italiano](IT-UO-Topic-character#uo-arm) · [Español](ES-UO-Topic-character#uo-arm) · [繁體中文](ZH-TW-UO-Topic-character#uo-arm) · [日本語](JA-UO-Topic-character#uo-arm) · [한국어](KO-UO-Topic-character#uo-arm)

<a name="uo-arm-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.Arm(object? name);
```

Восстанавливает ранее сохранённый именованный набор оружия и щита.

<a name="uo-arm-параметры"></a>
### Параметры

- `name` — Строковое имя набора, например "travel" или "battle". Имена нечувствительны к регистру. Наборы одежды и оружия хранятся отдельно: одинаковое имя допустимо в обоих. Это не ID вещи и не имя файла. Только SetDress допускает отсутствие имени: тогда записывается отдельный набор для DressSavedSet/EquipDressSet.

<a name="uo-arm-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; не присваивайте результат и не сравнивайте его с true. Сохранение и удаление меняют запись, а не экипировку.

<a name="uo-arm-поведение"></a>
### Поведение

- Одежда: слои 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Оружие: только 1 и 2. Волосы, борода, рюкзак, животное и банк в эти наборы не входят.
- Записываются конкретные serial уже загруженных вещей в своих слоях. Повторное сохранение того же имени заменяет запись. Пустые слои тоже имеют смысл: при восстановлении соответствующий занятый слой будет освобождён в собственный рюкзак. Поэтому сохранённый полностью пустой набор снимает вещи своих слоёв.
- Набор хранится в состоянии runtime. Сам вызов не создаёт файл и не гарантирует перенос набора в другой профиль или новый runtime. Сначала сохраните нужный набор в используемом состоянии. Загрузка/сохранение общего состояния клиента — отдельный механизм.
- Точное совпадение текущего и сохранённого ID пропускается, без повторного use/поднятия. Исчезнувшая вещь не заменяется похожим type. Ошибка одной операции не отменяет успешные и не мешает попыткам остальных; автоматического отката нет. Нужны соединение и загруженные вещи. При снятии используется настоящий рюкзак.
- UO.Set("equipfordress", 0) выбирает запрос использования предмета (исходный режим); ненулевое значение — pickup/equip. Нужный wearable-слой проверяется в обоих режимах. Уже надетая вещь не переключается повторным использованием. DressSpeed действует после принятого запроса, снятие дополнительно соблюдает DropDelay.
- Dress и Arm возвращают void даже при отказе. Сообщение о принятии запросов не означает подтверждения сервером. Для продолжения, зависящего от надевания, проверяйте фактические слои с ограниченным ожиданием.
- [UO.SetDress](RU-UO-Topic-character-Part-4#uo-setdress) · [UO.Dress](RU-UO-Topic-character#uo-dress) · [UO.DressSavedSet](RU-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](RU-UO-Topic-character-Part-4#uo-setarm) · [UO.Arm](RU-UO-Topic-character#uo-arm) · [UO.DressSpeed](RU-UO-Topic-character#uo-dressspeed)

<a name="uo-arm-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-arm-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.Arm");
UO.Arm("battle");
```

<a name="uo-arm-1-прямое-использование--прямой-скрипт"></a>
#### 1. Прямое использование — прямой скрипт

**Параметры и ход выполнения:**

- Нужный набор должен быть сохранён ранее в том же состоянии runtime. Не вызывайте SetDress/SetArm непосредственно перед каждым восстановлением: это перепишет цель текущими вещами.

```csharp
UO.Arm("battle");
```

<a name="uo-arm-2-имена-и-режим-запроса--функция-сценария"></a>
#### 2. Имена и режим запроса — функция сценария

**Параметры и ход выполнения:**

- Ненулевой equipfordress выбирает pickup/equip; 350 — миллисекунды DressSpeed. Эти настройки остаются в runtime после примера. Снятие и надевание решает сервер.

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

<a name="uo-arm-3-полный-вспомогательный-сценарий--класс-сценария"></a>
#### 3. Полный вспомогательный сценарий — класс сценария

**Параметры и ход выполнения:**

- lasttarget — ID вещи, которая должна входить в заранее сохранённый набор. Контрольный слой 3 означает обувь, 1 — правую руку. AwaitSlot делает до 20 проверок с паузой 100 мс и не повторяет команду. Это подтверждает только выбранную вещь, не весь набор.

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
<a name="uo-arm-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-arm-uoarmname--uoarmstring"></a>
#### `UO.Arm(name)` — `UO.Arm(String)`

**Параметры:** `name` (String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Arm`](RU-Runtime-Helpers-F#helper-f63ff3905cab5841).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](RU-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip(name, armSets, weaponLayers, "Weapon set requests processed.", "No weapons set with setarm.")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void Arm(string name)

            => Equip(name, armSets, weaponLayers, "Weapon set requests processed.", "No weapons set with setarm.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-armor"></a>
## UO.Armor

[Українська](UO-Topic-character#uo-armor) · [Русский](RU-UO-Topic-character#uo-armor) · [English](EN-UO-Topic-character#uo-armor) · [Deutsch](DE-UO-Topic-character#uo-armor) · [Français](FR-UO-Topic-character#uo-armor) · [Italiano](IT-UO-Topic-character#uo-armor) · [Español](ES-UO-Topic-character#uo-armor) · [繁體中文](ZH-TW-UO-Topic-character#uo-armor) · [日本語](JA-UO-Topic-character#uo-armor) · [한국어](KO-UO-Topic-character#uo-armor)

<a name="uo-armor-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Armor();
```

Читает поле сопротивления текущего персонажа: физическая броня/сопротивление.

<a name="uo-armor-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-armor-возвращает"></a>
### Возвращает

int — знаковое значение статуса, -32768..32767 в модели клиента. Отрицательное значение сохраняется. 0 бывает реальным сопротивлением, отсутствием данных либо отсутствующим/уничтоженным Player; GetResist также даёт 0 для неизвестного селектора. Это не bool, ID, навык или предел сопротивления. 1 означает один пункт, а не успешное выполнение.

<a name="uo-armor-поведение"></a>
### Поведение

- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Чтение в игровом потоке берёт Player.PhysicalResistance, если текущий Player существует и не уничтожен; иначе 0. Экипировка не перебирается, бонусы не пересчитываются, статус не запрашивается, ожидания обновления нет. Присутствующий призрак не равен уничтоженному Player.
- PhysicalResistance — серверное поле брони/статуса: классический сервер может передавать рейтинг брони, а правила с сопротивлениями — физическое сопротивление. API не переводит одно в другое и не вычисляет процент снижения урона. Armor и физические псевдонимы читают одно поле.
- CharacterStatus проверяет обязательное тело до изменения имени, здоровья и собственных характеристик, затем переводит каждое слово сопротивления в знаковый Int16. Обрезанное обязательное тело не меняет прежние данные. Необязательный хвост type 6 сохраняет прежние правила; команды сопротивлений не читают из него максимальные пределы.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.
- Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды. C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-armor-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-armor-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Armor();
UO.Print("Armor: " + Convert.ToString(result));
```

<a name="uo-armor-1-вывести-сохранённое-значение--прямой-скрипт"></a>
#### 1. Вывести сохранённое значение — прямой скрипт

**Параметры и ход выполнения:**

- value хранит результат одного вызова. Convert.ToString форматирует число для журнала. Аргументов нет: читается свой персонаж.

```csharp
var value = UO.Armor();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="uo-armor-2-сравнить-два-снимка--функция-сценария"></a>
#### 2. Сравнить два снимка — функция сценария

**Параметры и ход выполнения:**

- Между before и after стоит UO.Wait(500) миллисекунд; difference может быть отрицательной. Промежуточные обновления могут быть пропущены. Пауза относится к примеру, не к задержке API.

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

<a name="uo-armor-3-полная-функция-проверки-минимального-сопротивления--класс-сценария"></a>
#### 3. Полная функция проверки минимального сопротивления — класс сценария

**Параметры и ход выполнения:**

- minimum=50 — пример требования, не предел клиента. ResistanceAtLeast отвергает отсутствующий Player, читает одно значение и возвращает bool: true либо false по условию value >= minimum. Само сопротивление не bool. Функция полностью объявлена ниже.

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
<a name="uo-armor-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-armor-uoarmor--uoarmor"></a>
#### `UO.Armor()` — `UO.Armor()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-1#helper-122de3509b6c7202).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](RU-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "armor": return new InjectionValue(bridge.Armor);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-charname"></a>
## UO.CharName

[Українська](UO-Topic-character#uo-charname) · [Русский](RU-UO-Topic-character#uo-charname) · [English](EN-UO-Topic-character#uo-charname) · [Deutsch](DE-UO-Topic-character#uo-charname) · [Français](FR-UO-Topic-character#uo-charname) · [Italiano](IT-UO-Topic-character#uo-charname) · [Español](ES-UO-Topic-character#uo-charname) · [繁體中文](ZH-TW-UO-Topic-character#uo-charname) · [日本語](JA-UO-Topic-character#uo-charname) · [한국어](KO-UO-Topic-character#uo-charname)

<a name="uo-charname-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.CharName();
```

Читает имя персонажа.

<a name="uo-charname-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-charname-возвращает"></a>
### Возвращает

string — известное клиенту имя. Пустая строка означает пустое/неизвестное значение либо отсутствие объекта. Это не serial и не путь профиля. Игровое имя/титул не переводится по языку IDE.

<a name="uo-charname-поведение"></a>
### Поведение

- Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами.
- C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-charname-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-charname-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.CharName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-charname-1-показать-текст-после-входа--прямой-скрипт"></a>
#### 1. Показать текст после входа — прямой скрипт

**Параметры и ход выполнения:**

- Параметров нет: читается self.
- Пустая строка обрабатывается явно; это не текст "0".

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

<a name="uo-charname-2-добавить-текст-в-сообщение-журнала--функция-сценария"></a>
#### 2. Добавить текст в сообщение журнала — функция сценария

**Параметры и ход выполнения:**

- Читается свой персонаж, значение сохраняется строкой.
- Оператор + соединяет строки; Convert.ToString для этого результата не нужен.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.CharName();
    UO.Print("Player имя: " + text);
    return null;
}
```

<a name="uo-charname-3-сравнить-два-снимка--класс-сценария"></a>
#### 3. Сравнить два снимка — класс сценария

**Параметры и ход выполнения:**

- Оба вызова относятся к self; UO.Wait задаёт паузу 1000 мс.
- Различие может означать обновление данных либо выход из мира. Пример не меняет имя или титул.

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
<a name="uo-charname-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-charname-uocharname--uocharname"></a>
#### `UO.CharName()` — `UO.CharName()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-B#helper-b325dfd5b1521cd1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](RU-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getname":

                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-chartitle"></a>
## UO.CharTitle

[Українська](UO-Topic-character#uo-chartitle) · [Русский](RU-UO-Topic-character#uo-chartitle) · [English](EN-UO-Topic-character#uo-chartitle) · [Deutsch](DE-UO-Topic-character#uo-chartitle) · [Français](FR-UO-Topic-character#uo-chartitle) · [Italiano](IT-UO-Topic-character#uo-chartitle) · [Español](ES-UO-Topic-character#uo-chartitle) · [繁體中文](ZH-TW-UO-Topic-character#uo-chartitle) · [日本語](JA-UO-Topic-character#uo-chartitle) · [한국어](KO-UO-Topic-character#uo-chartitle)

<a name="uo-chartitle-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.CharTitle();
```

Читает титул персонажа.

<a name="uo-chartitle-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-chartitle-возвращает"></a>
### Возвращает

string — известное клиенту титул. Пустая строка означает пустое/неизвестное значение либо отсутствие объекта. Это не serial и не путь профиля. Игровое имя/титул не переводится по языку IDE.

<a name="uo-chartitle-поведение"></a>
### Поведение

- Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами.
- C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-chartitle-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-chartitle-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.CharTitle();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-chartitle-1-показать-текст-после-входа--прямой-скрипт"></a>
#### 1. Показать текст после входа — прямой скрипт

**Параметры и ход выполнения:**

- Параметров нет: читается self.
- Пустая строка обрабатывается явно; это не текст "0".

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

<a name="uo-chartitle-2-добавить-текст-в-сообщение-журнала--функция-сценария"></a>
#### 2. Добавить текст в сообщение журнала — функция сценария

**Параметры и ход выполнения:**

- Читается свой персонаж, значение сохраняется строкой.
- Оператор + соединяет строки; Convert.ToString для этого результата не нужен.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.CharTitle();
    UO.Print("Player титул: " + text);
    return null;
}
```

<a name="uo-chartitle-3-сравнить-два-снимка--класс-сценария"></a>
#### 3. Сравнить два снимка — класс сценария

**Параметры и ход выполнения:**

- Оба вызова относятся к self; UO.Wait задаёт паузу 1000 мс.
- Различие может означать обновление данных либо выход из мира. Пример не меняет имя или титул.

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
<a name="uo-chartitle-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-chartitle-uochartitle--uochartitle"></a>
#### `UO.CharTitle()` — `UO.CharTitle()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-A#helper-abdb35ebecf059ca).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`](RU-Runtime-Helpers-A#helper-a99463f681371ae4): `bridge.CharacterTitle`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "chartitle": return new InjectionValue(bridge.CharacterTitle);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-charactertitle"></a>
## UO.CharacterTitle

[Українська](UO-Topic-character#uo-charactertitle) · [Русский](RU-UO-Topic-character#uo-charactertitle) · [English](EN-UO-Topic-character#uo-charactertitle) · [Deutsch](DE-UO-Topic-character#uo-charactertitle) · [Français](FR-UO-Topic-character#uo-charactertitle) · [Italiano](IT-UO-Topic-character#uo-charactertitle) · [Español](ES-UO-Topic-character#uo-charactertitle) · [繁體中文](ZH-TW-UO-Topic-character#uo-charactertitle) · [日本語](JA-UO-Topic-character#uo-charactertitle) · [한국어](KO-UO-Topic-character#uo-charactertitle)

<a name="uo-charactertitle-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.CharacterTitle();
```

Читает титул персонажа.

<a name="uo-charactertitle-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-charactertitle-возвращает"></a>
### Возвращает

string — известное клиенту титул. Пустая строка означает пустое/неизвестное значение либо отсутствие объекта. Это не serial и не путь профиля. Игровое имя/титул не переводится по языку IDE.

<a name="uo-charactertitle-поведение"></a>
### Поведение

- Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами.
- C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-charactertitle-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-charactertitle-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.CharacterTitle();
UO.Print("CharacterTitle: " + Convert.ToString(result));
```

<a name="uo-charactertitle-1-показать-текст-после-входа--прямой-скрипт"></a>
#### 1. Показать текст после входа — прямой скрипт

**Параметры и ход выполнения:**

- Параметров нет: читается self.
- Пустая строка обрабатывается явно; это не текст "0".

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

<a name="uo-charactertitle-2-добавить-текст-в-сообщение-журнала--функция-сценария"></a>
#### 2. Добавить текст в сообщение журнала — функция сценария

**Параметры и ход выполнения:**

- Читается свой персонаж, значение сохраняется строкой.
- Оператор + соединяет строки; Convert.ToString для этого результата не нужен.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.CharacterTitle();
    UO.Print("Player титул: " + text);
    return null;
}
```

<a name="uo-charactertitle-3-сравнить-два-снимка--класс-сценария"></a>
#### 3. Сравнить два снимка — класс сценария

**Параметры и ход выполнения:**

- Оба вызова относятся к self; UO.Wait задаёт паузу 1000 мс.
- Различие может означать обновление данных либо выход из мира. Пример не меняет имя или титул.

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
<a name="uo-charactertitle-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-charactertitle-uocharactertitle--uocharactertitle"></a>
#### `UO.CharacterTitle()` — `UO.CharacterTitle()`

**Параметры:** Параметров нет.

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [CharacterTitle]`](RU-Runtime-Helpers-2#helper-25f1a82d3cec42ab).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`](RU-Runtime-Helpers-A#helper-a99463f681371ae4): `bridge.CharacterTitle`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.CharacterTitle
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddText`](RU-Runtime-Helpers-6#helper-69230d5b0add3341).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-coldresist"></a>
## UO.ColdResist

[Українська](UO-Topic-character#uo-coldresist) · [Русский](RU-UO-Topic-character#uo-coldresist) · [English](EN-UO-Topic-character#uo-coldresist) · [Deutsch](DE-UO-Topic-character#uo-coldresist) · [Français](FR-UO-Topic-character#uo-coldresist) · [Italiano](IT-UO-Topic-character#uo-coldresist) · [Español](ES-UO-Topic-character#uo-coldresist) · [繁體中文](ZH-TW-UO-Topic-character#uo-coldresist) · [日本語](JA-UO-Topic-character#uo-coldresist) · [한국어](KO-UO-Topic-character#uo-coldresist)

<a name="uo-coldresist-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.ColdResist();
```

Читает поле сопротивления текущего персонажа: холод.

<a name="uo-coldresist-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-coldresist-возвращает"></a>
### Возвращает

int — знаковое значение статуса, -32768..32767 в модели клиента. Отрицательное значение сохраняется. 0 бывает реальным сопротивлением, отсутствием данных либо отсутствующим/уничтоженным Player; GetResist также даёт 0 для неизвестного селектора. Это не bool, ID, навык или предел сопротивления. 1 означает один пункт, а не успешное выполнение.

<a name="uo-coldresist-поведение"></a>
### Поведение

- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Чтение в игровом потоке берёт Player.ColdResistance, если текущий Player существует и не уничтожен; иначе 0. Экипировка не перебирается, бонусы не пересчитываются, статус не запрашивается, ожидания обновления нет. Присутствующий призрак не равен уничтоженному Player.
- Стихийные поля приходят в расширенном CharacterStatus (0x11), type >= 4. Сама команда не проверяет эпоху сервера. Компактный/старый статус без этих полей оставляет предыдущий кэш; у нового Player исходно 0. Сопротивление яду не является флагом Poisoned; это также не навык Resisting Spells.
- CharacterStatus проверяет обязательное тело до изменения имени, здоровья и собственных характеристик, затем переводит каждое слово сопротивления в знаковый Int16. Обрезанное обязательное тело не меняет прежние данные. Необязательный хвост type 6 сохраняет прежние правила; команды сопротивлений не читают из него максимальные пределы.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.
- Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды. C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-coldresist-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-coldresist-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.ColdResist();
UO.Print("ColdResist: " + Convert.ToString(result));
```

<a name="uo-coldresist-1-вывести-сохранённое-значение--прямой-скрипт"></a>
#### 1. Вывести сохранённое значение — прямой скрипт

**Параметры и ход выполнения:**

- value хранит результат одного вызова. Convert.ToString форматирует число для журнала. Аргументов нет: читается свой персонаж.

```csharp
var value = UO.ColdResist();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="uo-coldresist-2-сравнить-два-снимка--функция-сценария"></a>
#### 2. Сравнить два снимка — функция сценария

**Параметры и ход выполнения:**

- Между before и after стоит UO.Wait(500) миллисекунд; difference может быть отрицательной. Промежуточные обновления могут быть пропущены. Пауза относится к примеру, не к задержке API.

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

<a name="uo-coldresist-3-полная-функция-проверки-минимального-сопротивления--класс-сценария"></a>
#### 3. Полная функция проверки минимального сопротивления — класс сценария

**Параметры и ход выполнения:**

- minimum=50 — пример требования, не предел клиента. ResistanceAtLeast отвергает отсутствующий Player, читает одно значение и возвращает bool: true либо false по условию value >= minimum. Само сопротивление не bool. Функция полностью объявлена ниже.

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
<a name="uo-coldresist-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-coldresist-uocoldresist--uocoldresist"></a>
#### `UO.ColdResist()` — `UO.ColdResist()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-5#helper-54c7b278180982ba).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](RU-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "coldresist": return new InjectionValue(bridge.ColdResistance);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dead"></a>
## UO.Dead

[Українська](UO-Topic-character#uo-dead) · [Русский](RU-UO-Topic-character#uo-dead) · [English](EN-UO-Topic-character#uo-dead) · [Deutsch](DE-UO-Topic-character#uo-dead) · [Français](FR-UO-Topic-character#uo-dead) · [Italiano](IT-UO-Topic-character#uo-dead) · [Español](ES-UO-Topic-character#uo-dead) · [繁體中文](ZH-TW-UO-Topic-character#uo-dead) · [日本語](JA-UO-Topic-character#uo-dead) · [한국어](KO-UO-Topic-character#uo-dead)

<a name="uo-dead-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Dead();
int UO.Dead(object? id);
```

Проверяет смерть персонажа.

<a name="uo-dead-параметры"></a>
### Параметры

- `id` — Необязательный объект в показанных формах: serial числом/hex-строкой, self, lasttarget или зарегистрированное имя AddObject. Это не type. Без аргумента читается self. Неизвестный текст в некоторых формах вызывает ошибку преобразования; проверяйте имя перед вызовом.

<a name="uo-dead-возвращает"></a>
### Возвращает

Числовой флаг int: 1 (условие выполнено), 0 (условие не выполнено). Это числовой флаг: в C# проверяйте result != 0 либо result == 0. Прямое сравнение int с true/false и if (result) недопустимо. 1 — mobile имеет IsDead, 0 — признака нет или mobile отсутствует. HP=0 само по себе не означает смерть.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-dead-поведение"></a>
### Поведение

- Читает локальную модель: не открывает target, не запрашивает status, не меняет флаг и не отправляет пакет. Уничтоженный объект считается отсутствующим ещё до удаления записи из словаря.
- Результат — отдельное чтение. Мир может измениться между Exists и следующим вызовом; несколько запросов не образуют атомарный снимок.

<a name="uo-dead-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-dead-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Dead();
UO.Print("Dead: " + Convert.ToString(result));
```

<a name="uo-dead-1-проверить-собственное-состояние--прямой-скрипт"></a>
#### 1. Проверить собственное состояние — прямой скрипт

**Параметры и ход выполнения:**

- Пустые скобки читают self. active сохраняет результат один раз; true и false задают две ветви. Print только выводит пример сообщения.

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

<a name="uo-dead-2-выбранный-объект-и-полная-функция-readstate--функция-сценария"></a>
#### 2. Выбранный объект и полная функция ReadState — функция сценария

**Параметры и ход выполнения:**

- lasttarget — ранее выбранный объект. Exists проверяет его наличие. obj — единственный параметр ReadState; функция возвращает результат команды без изменения. Её определение входит в копируемый код.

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

<a name="uo-dead-3-заметить-изменение-за-полсекунды--класс-сценария"></a>
#### 3. Заметить изменение за полсекунды — класс сценария

**Параметры и ход выполнения:**

- Два вызова без аргументов читают self, UO.Wait(500) задаёт 500 миллисекунд. Сравниваются два снимка; промежуточные переходы могут быть пропущены. Бесконечного ожидания нет.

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
<a name="uo-dead-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-dead-uodead--uodead"></a>
#### `UO.Dead()` — `UO.Dead()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Dead`](RU-Runtime-Helpers-0#helper-073c12548d615b55).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](RU-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Dead() => bridge.Dead();
```

<a name="uo-dead-uodeadid--uodeadany"></a>
#### `UO.Dead(id)` — `UO.Dead(Any)`

**Параметры:** `id` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Dead`](RU-Runtime-Helpers-F#helper-fdb6ac45845269ee).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.Dead`](RU-Runtime-Helpers-0#helper-073c12548d615b55): `Dead()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`](RU-Runtime-Helpers-C#helper-cb32827cbd39bb26): `bridge.IsDead(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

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

<a name="uo-dex-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Dex();
```

Читает текущую ловкость (Dexterity, DEX) персонажа.

<a name="uo-dex-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-dex-возвращает"></a>
### Возвращает

int — текущие очки характеристики, 0..65535 в модели клиента; не процент, ID, навык, режим блокировки или bool. 0 также означает отсутствие/удаление персонажа или недоступный объект. Сравнивайте с числовым требованием, не == true. Это не предел характеристики и не гарантированное базовое значение без модификаторов.

<a name="uo-dex-поведение"></a>
### Поведение

- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Читает Player.Dexterity, если Player существует и не уничтожен; иначе 0. Присутствующий мёртвый персонаж не является удалённым объектом. Характеристика не вычисляется из HP, маны или выносливости.
- GetStr/GetInt/GetDex принимают ObjID. Данные PlayerMobile доступны только для self; для другого serial — 0, даже для загруженного mobile. Чужая характеристика не подставляется и не угадывается.
- Invoke читает на игровом потоке с возможностью отменить ожидание скриптом. Не запрашивает status, не открывает target, не посылает пакет, не меняет характеристику и не добавляет задержку.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.
- C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool. `UO.Dex()`, `UO.Dexterity()`, `UO.GetDex()`, `UO.GetDexterity()`.

<a name="uo-dex-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-dex-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Dex();
UO.Print("Dex: " + Convert.ToString(result));
```

<a name="uo-dex-1-прочитать-и-вывести-очки--прямой-скрипт"></a>
#### 1. Прочитать и вывести очки — прямой скрипт

**Параметры и ход выполнения:**

- value сохраняет числовой результат; Convert.ToString лишь форматирует его для журнала. Аргументов и действия персонажа нет.

```csharp
var value = UO.Dex();
UO.Print("Dexterity: " + Convert.ToString(value));
```

<a name="uo-dex-2-сравнить-два-снимка--функция-сценария"></a>
#### 2. Сравнить два снимка — функция сценария

**Параметры и ход выполнения:**

- before и after разделяет 1000 мс; UO.Wait добавлен в пример. change=after-before бывает положительным, нулевым или отрицательным. Сам по себе он не различает все промежуточные обновления и выход из мира.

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

<a name="uo-dex-3-полная-функция-проверки-требования--класс-сценария"></a>
#### 3. Полная функция проверки требования — класс сценария

**Параметры и ход выполнения:**

- minimum=80 — пример требования, не предел клиента. AttributeAtLeast(minimum) отвергает отсутствующего персонажа, один раз читает характеристику и возвращает bool: true или false по условию >= minimum. Логическое значение даёт сравнение, не сама характеристика.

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
<a name="uo-dex-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-dex-uodex--uodex"></a>
#### `UO.Dex()` — `UO.Dex()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-3#helper-370b10fb1e8f9df6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](RU-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "dex": return new InjectionValue(bridge.Dexterity);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dexterity"></a>
## UO.Dexterity

[Українська](UO-Topic-character#uo-dexterity) · [Русский](RU-UO-Topic-character#uo-dexterity) · [English](EN-UO-Topic-character#uo-dexterity) · [Deutsch](DE-UO-Topic-character#uo-dexterity) · [Français](FR-UO-Topic-character#uo-dexterity) · [Italiano](IT-UO-Topic-character#uo-dexterity) · [Español](ES-UO-Topic-character#uo-dexterity) · [繁體中文](ZH-TW-UO-Topic-character#uo-dexterity) · [日本語](JA-UO-Topic-character#uo-dexterity) · [한국어](KO-UO-Topic-character#uo-dexterity)

<a name="uo-dexterity-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Dexterity();
```

Читает текущую ловкость (Dexterity, DEX) персонажа.

<a name="uo-dexterity-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-dexterity-возвращает"></a>
### Возвращает

int — текущие очки характеристики, 0..65535 в модели клиента; не процент, ID, навык, режим блокировки или bool. 0 также означает отсутствие/удаление персонажа или недоступный объект. Сравнивайте с числовым требованием, не == true. Это не предел характеристики и не гарантированное базовое значение без модификаторов.

<a name="uo-dexterity-поведение"></a>
### Поведение

- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Читает Player.Dexterity, если Player существует и не уничтожен; иначе 0. Присутствующий мёртвый персонаж не является удалённым объектом. Характеристика не вычисляется из HP, маны или выносливости.
- GetStr/GetInt/GetDex принимают ObjID. Данные PlayerMobile доступны только для self; для другого serial — 0, даже для загруженного mobile. Чужая характеристика не подставляется и не угадывается.
- Invoke читает на игровом потоке с возможностью отменить ожидание скриптом. Не запрашивает status, не открывает target, не посылает пакет, не меняет характеристику и не добавляет задержку.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.
- C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool. `UO.Dex()`, `UO.Dexterity()`, `UO.GetDex()`, `UO.GetDexterity()`.

<a name="uo-dexterity-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-dexterity-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Dexterity();
UO.Print("Dexterity: " + Convert.ToString(result));
```

<a name="uo-dexterity-1-прочитать-и-вывести-очки--прямой-скрипт"></a>
#### 1. Прочитать и вывести очки — прямой скрипт

**Параметры и ход выполнения:**

- value сохраняет числовой результат; Convert.ToString лишь форматирует его для журнала. Аргументов и действия персонажа нет.

```csharp
var value = UO.Dexterity();
UO.Print("Dexterity: " + Convert.ToString(value));
```

<a name="uo-dexterity-2-сравнить-два-снимка--функция-сценария"></a>
#### 2. Сравнить два снимка — функция сценария

**Параметры и ход выполнения:**

- before и after разделяет 1000 мс; UO.Wait добавлен в пример. change=after-before бывает положительным, нулевым или отрицательным. Сам по себе он не различает все промежуточные обновления и выход из мира.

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

<a name="uo-dexterity-3-полная-функция-проверки-требования--класс-сценария"></a>
#### 3. Полная функция проверки требования — класс сценария

**Параметры и ход выполнения:**

- minimum=80 — пример требования, не предел клиента. AttributeAtLeast(minimum) отвергает отсутствующего персонажа, один раз читает характеристику и возвращает bool: true или false по условию >= minimum. Логическое значение даёт сравнение, не сама характеристика.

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
<a name="uo-dexterity-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-dexterity-uodexterity--uodexterity"></a>
#### `UO.Dexterity()` — `UO.Dexterity()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Dexterity]`](RU-Runtime-Helpers-1#helper-15de8bcbcf0cc470).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](RU-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Dexterity
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-disarm"></a>
## UO.Disarm

[Українська](UO-Topic-character#uo-disarm) · [Русский](RU-UO-Topic-character#uo-disarm) · [English](EN-UO-Topic-character#uo-disarm) · [Deutsch](DE-UO-Topic-character#uo-disarm) · [Français](FR-UO-Topic-character#uo-disarm) · [Italiano](IT-UO-Topic-character#uo-disarm) · [Español](ES-UO-Topic-character#uo-disarm) · [繁體中文](ZH-TW-UO-Topic-character#uo-disarm) · [日本語](JA-UO-Topic-character#uo-disarm) · [한국어](KO-UO-Topic-character#uo-disarm)

<a name="uo-disarm-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Disarm();
```

Снимает оружие и щит из рук: слои 1 и 2. Одежду не затрагивает.

<a name="uo-disarm-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-disarm-возвращает"></a>
### Возвращает

Числовой флаг int: 1 (условие выполнено) — локальная операция принята, 0 (условие не выполнено) — отказ. Это не подтверждение сервера, не ID и не количество. Сервер может отказать позже; проверяйте фактическую экипировку после ответа.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-disarm-поведение"></a>
### Поведение

- Нужны загруженные предметы и свободная рука перетаскивания. При снятии требуется настоящий рюкзак self: запасной GrabBag не используется. Неизвестные, уничтоженные и неподходящие вещи дают отказ. Чужие предметы нельзя снять через UnequipItems. Набор не является атомарной транзакцией.
- EquipItems/UnequipItems применяют DressSpeed после принятой операции перед следующим элементом; Disarm/Undress — после каждого занятого слоя. Снятие дополнительно соблюдает DropDelay при принятом переносе. Одноимённые настройки других runtime не меняются; ускорение не отменяет ограничения сервера.
- Неверная форма вызова, неизвестное имя слоя или непереводимое в число значение могут вызвать ошибку скрипта вместо 0. Снимок экипировки содержит только уже загруженные данные. В помощнике ChangeAndConfirm layer=1 — правая рука: для другой вещи передайте её реальный слой.
- Для массива 1 означает, что приняты все перечисленные операции; при любом отказе возвращается 0. Остальные элементы всё равно обрабатываются, отката нет. Пустой массив даёт 1 без действий. Disarm/Undress дают 1 также при уже пустых нужных слоях; частичный отказ даёт 0.
- [UO.EquipItems](RU-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](RU-UO-Topic-character-Part-5#uo-unequipitems) · [UO.DressSpeed](RU-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](RU-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](RU-UO-Topic-character-Part-4#uo-objatlayerex)

<a name="uo-disarm-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-disarm-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Disarm();
UO.Print("Disarm: " + Convert.ToString(result));
```

<a name="uo-disarm-1-disarm--один-выбранный-предмет-или-слой--прямой-скрипт"></a>
#### 1. Disarm — Один выбранный предмет или слой — прямой скрипт

**Параметры и ход выполнения:**

- Сначала выберите подходящую вещь в игре: lasttarget — её ID. В примере Equip/WearItem слой 1 требует оружие правой руки. Unequip(1) снимает правую руку; Disarm/Undress работают со своими фиксированными слоями. После отказа нет автоматических повторов.

```csharp
return UO.Disarm();
```

<a name="uo-disarm-2-disarm--два-предмета-и-сохранённые-id--функция-сценария"></a>
#### 2. Disarm — Два предмета и сохранённые ID — функция сценария

**Параметры и ход выполнения:**

- Для надевания 0x0F5E — пример меча, 0x1B76 — пример щита. FindType ищет их среди загруженных вещей рюкзака, ASC преобразует возвращённый hex-ID. Для снятия читаются собственные текущие слои. Если нужной вещи нет, сценарий завершается. Массив хранит два ID; каждый предмет переносится целиком.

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

<a name="uo-disarm-3-disarm--полная-функция-с-ограниченным-ожиданием--класс-сценария"></a>
#### 3. Disarm — Полная функция с ограниченным ожиданием — класс сценария

**Параметры и ход выполнения:**

- ChangeAndConfirm выполняет команду один раз. Затем до 20 раз проверяет фактическое состояние с паузой 100 мс. 1 — проверка увидела ожидаемое состояние, 0 — отказ или истёкшее ожидание. Это результат нашего помощника, не новая встроенная команда. Сам вызов операции тоже может занять время.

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
<a name="uo-disarm-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-disarm-uodisarm--uodisarm"></a>
#### `UO.Disarm()` — `UO.Disarm()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Disarm`](RU-Runtime-Helpers-B#helper-b6fdeabdeb9dfb7a).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](RU-Runtime-Helpers-6#helper-656f4979bb61a402): `Unequip(weaponLayers, "Weapons disarmed.")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Disarm()

            => Unequip(weaponLayers, "Weapons disarmed.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dismount"></a>
## UO.Dismount

[Українська](UO-Topic-character#uo-dismount) · [Русский](RU-UO-Topic-character#uo-dismount) · [English](EN-UO-Topic-character#uo-dismount) · [Deutsch](DE-UO-Topic-character#uo-dismount) · [Français](FR-UO-Topic-character#uo-dismount) · [Italiano](IT-UO-Topic-character#uo-dismount) · [Español](ES-UO-Topic-character#uo-dismount) · [繁體中文](ZH-TW-UO-Topic-character#uo-dismount) · [日本語](JA-UO-Topic-character#uo-dismount) · [한국어](KO-UO-Topic-character#uo-dismount)

<a name="uo-dismount-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.Dismount();
```

Запрашивает спешивание, если персонаж сейчас верхом.

<a name="uo-dismount-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-dismount-возвращает"></a>
### Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой, не сравнивайте результат с 1/true. Проверяйте слой 25 после ответа сервера.

<a name="uo-dismount-поведение"></a>
### Поведение

- Команда отправляет запрос использования объекта протокола UO (0x06), без эмуляции мыши. Она обходит общий обработчик double-click интерфейса: в war mode запрос не заменяется атакой.
- Состояние верхового животного читается из слоя 25. Оно меняется после данных сервера; возврат из команды не подтверждает завершение посадки/спешивания.
- Повторные mount/dismount запросы временно объединяются: до изменения слоя, смены персонажа или истечения 5 секунд новый запрос не отправляется. Это защищает от дублирования между скриптами.
- При отсутствии персонажа, вне игры или для мёртвого персонажа запрос не отправляется. Окончательные правила владения, доступности и посадки определяет сервер.
- Если слой 25 пуст, запроса нет и paperdoll не открывается. Служебный boat item с graphic 0x3E96 не считается обычным верховым животным для этой команды.
- UO.Exec("dismount") вызывает тот же обработчик и использует ту же защиту от повторных запросов. В строке dismount нельзя передавать параметры: лишний аргумент вызывает ошибку и не отправляет запрос.

<a name="uo-dismount-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-dismount-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.Dismount");
UO.Dismount();
```

<a name="uo-dismount-1-запросить-спешивание--прямой-скрипт"></a>
#### 1. Запросить спешивание — прямой скрипт

**Параметры и ход выполнения:**

- Параметров нет. Возвращаемого значения тоже нет.

```csharp
UO.Dismount();
```

<a name="uo-dismount-2-проверить-наличие-верхового-предмета-до-запроса--функция-сценария"></a>
#### 2. Проверить наличие верхового предмета до запроса — функция сценария

**Параметры и ход выполнения:**

- ridden — ID предмета слоя, не цель для повторного вызова Mount. Dismount принимает ноль аргументов.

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

<a name="uo-dismount-3-полная-функция-ожидания-пустого-слоя--класс-сценария"></a>
#### 3. Полная функция ожидания пустого слоя — класс сценария

**Параметры и ход выполнения:**

- Helper возвращает true, если слой уже пуст или стал пустым в пределах ожидания. Он посылает не более одного запроса.
- Это проверка клиентского состояния после ответа сервера, а не возвращаемое значение UO.Dismount.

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
<a name="uo-dismount-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-dismount-uodismount--uodismount"></a>
#### `UO.Dismount()` — `UO.Dismount()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-E#helper-e2f033803e88ec43).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dismount`](RU-Runtime-Helpers-2#helper-25c0883e925315b4): `bridge.Dismount()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "dismount": bridge.Dismount(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dress"></a>
## UO.Dress

[Українська](UO-Topic-character#uo-dress) · [Русский](RU-UO-Topic-character#uo-dress) · [English](EN-UO-Topic-character#uo-dress) · [Deutsch](DE-UO-Topic-character#uo-dress) · [Français](FR-UO-Topic-character#uo-dress) · [Italiano](IT-UO-Topic-character#uo-dress) · [Español](ES-UO-Topic-character#uo-dress) · [繁體中文](ZH-TW-UO-Topic-character#uo-dress) · [日本語](JA-UO-Topic-character#uo-dress) · [한국어](KO-UO-Topic-character#uo-dress)

<a name="uo-dress-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.Dress(object? name);
```

Восстанавливает ранее сохранённый именованный набор одежды.

<a name="uo-dress-параметры"></a>
### Параметры

- `name` — Строковое имя набора, например "travel" или "battle". Имена нечувствительны к регистру. Наборы одежды и оружия хранятся отдельно: одинаковое имя допустимо в обоих. Это не ID вещи и не имя файла. Только SetDress допускает отсутствие имени: тогда записывается отдельный набор для DressSavedSet/EquipDressSet.

<a name="uo-dress-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; не присваивайте результат и не сравнивайте его с true. Сохранение и удаление меняют запись, а не экипировку.

<a name="uo-dress-поведение"></a>
### Поведение

- Одежда: слои 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Оружие: только 1 и 2. Волосы, борода, рюкзак, животное и банк в эти наборы не входят.
- Записываются конкретные serial уже загруженных вещей в своих слоях. Повторное сохранение того же имени заменяет запись. Пустые слои тоже имеют смысл: при восстановлении соответствующий занятый слой будет освобождён в собственный рюкзак. Поэтому сохранённый полностью пустой набор снимает вещи своих слоёв.
- Набор хранится в состоянии runtime. Сам вызов не создаёт файл и не гарантирует перенос набора в другой профиль или новый runtime. Сначала сохраните нужный набор в используемом состоянии. Загрузка/сохранение общего состояния клиента — отдельный механизм.
- Точное совпадение текущего и сохранённого ID пропускается, без повторного use/поднятия. Исчезнувшая вещь не заменяется похожим type. Ошибка одной операции не отменяет успешные и не мешает попыткам остальных; автоматического отката нет. Нужны соединение и загруженные вещи. При снятии используется настоящий рюкзак.
- UO.Set("equipfordress", 0) выбирает запрос использования предмета (исходный режим); ненулевое значение — pickup/equip. Нужный wearable-слой проверяется в обоих режимах. Уже надетая вещь не переключается повторным использованием. DressSpeed действует после принятого запроса, снятие дополнительно соблюдает DropDelay.
- Dress и Arm возвращают void даже при отказе. Сообщение о принятии запросов не означает подтверждения сервером. Для продолжения, зависящего от надевания, проверяйте фактические слои с ограниченным ожиданием.
- [UO.SetDress](RU-UO-Topic-character-Part-4#uo-setdress) · [UO.Dress](RU-UO-Topic-character#uo-dress) · [UO.DressSavedSet](RU-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](RU-UO-Topic-character-Part-4#uo-setarm) · [UO.Arm](RU-UO-Topic-character#uo-arm) · [UO.DressSpeed](RU-UO-Topic-character#uo-dressspeed)

<a name="uo-dress-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-dress-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.Dress");
UO.Dress("travel");
```

<a name="uo-dress-1-прямое-использование--прямой-скрипт"></a>
#### 1. Прямое использование — прямой скрипт

**Параметры и ход выполнения:**

- Нужный набор должен быть сохранён ранее в том же состоянии runtime. Не вызывайте SetDress/SetArm непосредственно перед каждым восстановлением: это перепишет цель текущими вещами.

```csharp
UO.Dress("travel");
```

<a name="uo-dress-2-имена-и-режим-запроса--функция-сценария"></a>
#### 2. Имена и режим запроса — функция сценария

**Параметры и ход выполнения:**

- Ненулевой equipfordress выбирает pickup/equip; 350 — миллисекунды DressSpeed. Эти настройки остаются в runtime после примера. Снятие и надевание решает сервер.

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

<a name="uo-dress-3-полный-вспомогательный-сценарий--класс-сценария"></a>
#### 3. Полный вспомогательный сценарий — класс сценария

**Параметры и ход выполнения:**

- lasttarget — ID вещи, которая должна входить в заранее сохранённый набор. Контрольный слой 3 означает обувь, 1 — правую руку. AwaitSlot делает до 20 проверок с паузой 100 мс и не повторяет команду. Это подтверждает только выбранную вещь, не весь набор.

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
<a name="uo-dress-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-dress-uodressname--uodressstring"></a>
#### `UO.Dress(name)` — `UO.Dress(String)`

**Параметры:** `name` (String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Dress`](RU-Runtime-Helpers-B#helper-b3be775c9379309e).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](RU-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip(name, dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void Dress(string name)

            => Equip(name, dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dresssavedset"></a>
## UO.DressSavedSet

[Українська](UO-Topic-character#uo-dresssavedset) · [Русский](RU-UO-Topic-character#uo-dresssavedset) · [English](EN-UO-Topic-character#uo-dresssavedset) · [Deutsch](DE-UO-Topic-character#uo-dresssavedset) · [Français](FR-UO-Topic-character#uo-dresssavedset) · [Italiano](IT-UO-Topic-character#uo-dresssavedset) · [Español](ES-UO-Topic-character#uo-dresssavedset) · [繁體中文](ZH-TW-UO-Topic-character#uo-dresssavedset) · [日本語](JA-UO-Topic-character#uo-dresssavedset) · [한국어](KO-UO-Topic-character#uo-dresssavedset)

<a name="uo-dresssavedset-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.DressSavedSet();
```

Восстанавливает набор одежды, сохранённый вызовом UO.SetDress() без имени.

<a name="uo-dresssavedset-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-dresssavedset-возвращает"></a>
### Возвращает

Фактически Числовой флаг int: 1 (условие выполнено) — все необходимые запросы локально приняты либо нужные слои уже совпали; 0 (условие не выполнено) — набора нет, соединения нет или хотя бы один запрос отклонён. Регистрация object? допускает этот int. Это не ID, не число надетых вещей и не подтверждение сервера.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-dresssavedset-поведение"></a>
### Поведение

- Одежда: слои 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Оружие: только 1 и 2. Волосы, борода, рюкзак, животное и банк в эти наборы не входят.
- Записываются конкретные serial уже загруженных вещей в своих слоях. Повторное сохранение того же имени заменяет запись. Пустые слои тоже имеют смысл: при восстановлении соответствующий занятый слой будет освобождён в собственный рюкзак. Поэтому сохранённый полностью пустой набор снимает вещи своих слоёв.
- Набор хранится в состоянии runtime. Сам вызов не создаёт файл и не гарантирует перенос набора в другой профиль или новый runtime. Сначала сохраните нужный набор в используемом состоянии. Загрузка/сохранение общего состояния клиента — отдельный механизм.
- Точное совпадение текущего и сохранённого ID пропускается, без повторного use/поднятия. Исчезнувшая вещь не заменяется похожим type. Ошибка одной операции не отменяет успешные и не мешает попыткам остальных; автоматического отката нет. Нужны соединение и загруженные вещи. При снятии используется настоящий рюкзак.
- UO.Set("equipfordress", 0) выбирает запрос использования предмета (исходный режим); ненулевое значение — pickup/equip. Нужный wearable-слой проверяется в обоих режимах. Уже надетая вещь не переключается повторным использованием. DressSpeed действует после принятого запроса, снятие дополнительно соблюдает DropDelay.
- Dress и Arm возвращают null даже при отказе. Сообщение о принятии запросов не означает подтверждения сервером. Для продолжения, зависящего от надевания, проверяйте фактические слои с ограниченным ожиданием.
- [UO.SetDress](RU-UO-Topic-character-Part-4#uo-setdress) · [UO.Dress](RU-UO-Topic-character#uo-dress) · [UO.DressSavedSet](RU-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](RU-UO-Topic-character-Part-4#uo-setarm) · [UO.Arm](RU-UO-Topic-character#uo-arm) · [UO.DressSpeed](RU-UO-Topic-character#uo-dressspeed)

<a name="uo-dresssavedset-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-dresssavedset-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.DressSavedSet();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dresssavedset-1-прямое-использование--прямой-скрипт"></a>
#### 1. Прямое использование — прямой скрипт

**Параметры и ход выполнения:**

- Нужный набор должен быть сохранён ранее в том же состоянии runtime. Не вызывайте SetDress/SetArm непосредственно перед каждым восстановлением: это перепишет цель текущими вещами.

```csharp
return UO.DressSavedSet();
```

<a name="uo-dresssavedset-2-имена-и-режим-запроса--функция-сценария"></a>
#### 2. Имена и режим запроса — функция сценария

**Параметры и ход выполнения:**

- Ненулевой equipfordress выбирает pickup/equip; 350 — миллисекунды DressSpeed. Эти настройки остаются в runtime после примера. Снятие и надевание решает сервер.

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

<a name="uo-dresssavedset-3-полный-вспомогательный-сценарий--класс-сценария"></a>
#### 3. Полный вспомогательный сценарий — класс сценария

**Параметры и ход выполнения:**

- lasttarget — ID вещи, которая должна входить в заранее сохранённый набор. Контрольный слой 3 означает обувь, 1 — правую руку. AwaitSlot делает до 20 проверок с паузой 100 мс и не повторяет команду. Это подтверждает только выбранную вещь, не весь набор.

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
<a name="uo-dresssavedset-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-dresssavedset-uodresssavedset--uodresssavedset"></a>
#### `UO.DressSavedSet()` — `UO.DressSavedSet()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-5#helper-574baa3a98f5d093).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](RU-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "dresssavedset":

                case "equipdressset": return new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dressspeed"></a>
## UO.DressSpeed

[Українська](UO-Topic-character#uo-dressspeed) · [Русский](RU-UO-Topic-character#uo-dressspeed) · [English](EN-UO-Topic-character#uo-dressspeed) · [Deutsch](DE-UO-Topic-character#uo-dressspeed) · [Français](FR-UO-Topic-character#uo-dressspeed) · [Italiano](IT-UO-Topic-character#uo-dressspeed) · [Español](ES-UO-Topic-character#uo-dressspeed) · [繁體中文](ZH-TW-UO-Topic-character#uo-dressspeed) · [日本語](JA-UO-Topic-character#uo-dressspeed) · [한국어](KO-UO-Topic-character#uo-dressspeed)

<a name="uo-dressspeed-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.DressSpeed();
dynamic UO.DressSpeed(object? value);
```

Читает или задаёт паузу между операциями одевания/раздевания в текущем runtime. Помогает не отправлять серию действий слишком быстро для правил сервера.

<a name="uo-dressspeed-параметры"></a>
### Параметры

- `value` — Необязательные миллисекунды. Без аргумента — чтение; с аргументом значение ограничивается 10..10000. Исходное значение runtime может быть 0, если задержка ещё не задавалась; записать 0 через эту команду нельзя.

<a name="uo-dressspeed-возвращает"></a>
### Возвращает

Без аргумента: int, текущие миллисекунды. С аргументом: null, возвращаемого значения нет; затем отдельно прочитайте UO.DressSpeed(). Это не bool.

<a name="uo-dressspeed-поведение"></a>
### Поведение

- EquipItems/UnequipItems применяют DressSpeed после принятой операции перед следующим элементом; Disarm/Undress — после каждого занятого слоя. Снятие дополнительно соблюдает DropDelay при принятом переносе. Одноимённые настройки других runtime не меняются; ускорение не отменяет ограничения сервера.
- [UO.EquipItems](RU-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](RU-UO-Topic-character-Part-5#uo-unequipitems) · [UO.DressSpeed](RU-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](RU-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](RU-UO-Topic-character-Part-4#uo-objatlayerex)

<a name="uo-dressspeed-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-dressspeed-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.DressSpeed();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dressspeed-1-dressspeed--1--прямой-скрипт"></a>
#### 1. DressSpeed — 1 — прямой скрипт

**Параметры и ход выполнения:**

- Прочитать текущую паузу и выбрать минимум для следующего набора; 0 означает ещё не заданную задержку.

```csharp
var delay = UO.DressSpeed();
if (Truth(delay < 350))
{
    UO.DressSpeed(350);
}
return UO.DressSpeed();

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dressspeed-2-dressspeed--2--функция-сценария"></a>
#### 2. DressSpeed — 2 — функция сценария

**Параметры и ход выполнения:**

- Задать 350 мс и отдельно проверить сохранённое значение. Присваивать результат setter переменной нельзя: setter возвращает Unit.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.DressSpeed(350);
    return UO.DressSpeed();
    return null;
}
```

<a name="uo-dressspeed-3-dressspeed--3--класс-сценария"></a>
#### 3. DressSpeed — 3 — класс сценария

**Параметры и ход выполнения:**

- ConfigureDressDelay принимает настройку скрипта. 15000 ограничивается до 10000 мс; помощник возвращает реально сохранённые миллисекунды.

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
<a name="uo-dressspeed-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-dressspeed-uodressspeed--uodressspeed"></a>
#### `UO.DressSpeed()` — `UO.DressSpeed()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-1#helper-1a961101dc47b0c6).
- [`InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`](RU-Runtime-Helpers-C#helper-c1620738aec3f638): `SetDressSpeed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "dressspeed":

                    if (arguments.Length > 0) { SetDressSpeed(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(state.DressSpeed);
```

<a name="uo-dressspeed-uodressspeedvalue--uodressspeedany"></a>
#### `UO.DressSpeed(value)` — `UO.DressSpeed(Any)`

**Параметры:** `value` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-1#helper-1a961101dc47b0c6).
- [`InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`](RU-Runtime-Helpers-C#helper-c1620738aec3f638): `SetDressSpeed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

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

<a name="uo-energyresist-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.EnergyResist();
```

Читает поле сопротивления текущего персонажа: энергия.

<a name="uo-energyresist-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-energyresist-возвращает"></a>
### Возвращает

int — знаковое значение статуса, -32768..32767 в модели клиента. Отрицательное значение сохраняется. 0 бывает реальным сопротивлением, отсутствием данных либо отсутствующим/уничтоженным Player; GetResist также даёт 0 для неизвестного селектора. Это не bool, ID, навык или предел сопротивления. 1 означает один пункт, а не успешное выполнение.

<a name="uo-energyresist-поведение"></a>
### Поведение

- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Чтение в игровом потоке берёт Player.EnergyResistance, если текущий Player существует и не уничтожен; иначе 0. Экипировка не перебирается, бонусы не пересчитываются, статус не запрашивается, ожидания обновления нет. Присутствующий призрак не равен уничтоженному Player.
- Стихийные поля приходят в расширенном CharacterStatus (0x11), type >= 4. Сама команда не проверяет эпоху сервера. Компактный/старый статус без этих полей оставляет предыдущий кэш; у нового Player исходно 0. Сопротивление яду не является флагом Poisoned; это также не навык Resisting Spells.
- CharacterStatus проверяет обязательное тело до изменения имени, здоровья и собственных характеристик, затем переводит каждое слово сопротивления в знаковый Int16. Обрезанное обязательное тело не меняет прежние данные. Необязательный хвост type 6 сохраняет прежние правила; команды сопротивлений не читают из него максимальные пределы.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.
- Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды. C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-energyresist-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-energyresist-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.EnergyResist();
UO.Print("EnergyResist: " + Convert.ToString(result));
```

<a name="uo-energyresist-1-вывести-сохранённое-значение--прямой-скрипт"></a>
#### 1. Вывести сохранённое значение — прямой скрипт

**Параметры и ход выполнения:**

- value хранит результат одного вызова. Convert.ToString форматирует число для журнала. Аргументов нет: читается свой персонаж.

```csharp
var value = UO.EnergyResist();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="uo-energyresist-2-сравнить-два-снимка--функция-сценария"></a>
#### 2. Сравнить два снимка — функция сценария

**Параметры и ход выполнения:**

- Между before и after стоит UO.Wait(500) миллисекунд; difference может быть отрицательной. Промежуточные обновления могут быть пропущены. Пауза относится к примеру, не к задержке API.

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

<a name="uo-energyresist-3-полная-функция-проверки-минимального-сопротивления--класс-сценария"></a>
#### 3. Полная функция проверки минимального сопротивления — класс сценария

**Параметры и ход выполнения:**

- minimum=50 — пример требования, не предел клиента. ResistanceAtLeast отвергает отсутствующий Player, читает одно значение и возвращает bool: true либо false по условию value >= minimum. Само сопротивление не bool. Функция полностью объявлена ниже.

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
<a name="uo-energyresist-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-energyresist-uoenergyresist--uoenergyresist"></a>
#### `UO.EnergyResist()` — `UO.EnergyResist()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-E#helper-eb80d9c1ba6cced9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](RU-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "energyresist": return new InjectionValue(bridge.EnergyResistance);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-equip"></a>
## UO.Equip

[Українська](UO-Topic-character#uo-equip) · [Русский](RU-UO-Topic-character#uo-equip) · [English](EN-UO-Topic-character#uo-equip) · [Deutsch](DE-UO-Topic-character#uo-equip) · [Français](FR-UO-Topic-character#uo-equip) · [Italiano](IT-UO-Topic-character#uo-equip) · [Español](ES-UO-Topic-character#uo-equip) · [繁體中文](ZH-TW-UO-Topic-character#uo-equip) · [日本語](JA-UO-Topic-character#uo-equip) · [한국어](KO-UO-Topic-character#uo-equip)

<a name="uo-equip-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Equip(object? layer, object? id);
```

Надевает выбранный предмет на указанный слой своего персонажа.

<a name="uo-equip-параметры"></a>
### Параметры

- `layer` — Номер слоя, например 1 — правая рука, 2 — левая. Equip и Unequip также принимают имя слоя, например "Rhand". WearItem использует числовой слой. Слой должен совпадать с wearable-слоем предмета; это не graphic и не ID.
- `id` — ID конкретной загруженной вещи: целое число, hex-строка, "lasttarget" или имя AddObject. Это не type. Пример с 0x0F5E сначала ищет меч этого graphic и получает его ID.

<a name="uo-equip-возвращает"></a>
### Возвращает

Числовой флаг int: 1 (условие выполнено) — локальная операция принята, 0 (условие не выполнено) — отказ. Это не подтверждение сервера, не ID и не количество. Сервер может отказать позже; проверяйте фактическую экипировку после ответа.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-equip-поведение"></a>
### Поведение

- Нужны загруженные предметы и свободная рука перетаскивания. При снятии требуется настоящий рюкзак self: запасной GrabBag не используется. Неизвестные, уничтоженные и неподходящие вещи дают отказ. Чужие предметы нельзя снять через UnequipItems. Набор не является атомарной транзакцией.
- EquipItems/UnequipItems применяют DressSpeed после принятой операции перед следующим элементом; Disarm/Undress — после каждого занятого слоя. Снятие дополнительно соблюдает DropDelay при принятом переносе. Одноимённые настройки других runtime не меняются; ускорение не отменяет ограничения сервера.
- Неверная форма вызова, неизвестное имя слоя или непереводимое в число значение могут вызвать ошибку скрипта вместо 0. Снимок экипировки содержит только уже загруженные данные. В помощнике ChangeAndConfirm layer=1 — правая рука: для другой вещи передайте её реальный слой.
- [UO.EquipItems](RU-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](RU-UO-Topic-character-Part-5#uo-unequipitems) · [UO.DressSpeed](RU-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](RU-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](RU-UO-Topic-character-Part-4#uo-objatlayerex)

<a name="uo-equip-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-equip-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

```csharp
int item = UO.LastTarget();
if (item != 0)
    UO.Print("Accepted flag: " + UO.Equip(1, item));
```

<a name="uo-equip-1-equip--один-выбранный-предмет-или-слой--прямой-скрипт"></a>
#### 1. Equip — Один выбранный предмет или слой — прямой скрипт

**Параметры и ход выполнения:**

- Сначала выберите подходящую вещь в игре: lasttarget — её ID. В примере Equip/WearItem слой 1 требует оружие правой руки. Unequip(1) снимает правую руку; Disarm/Undress работают со своими фиксированными слоями. После отказа нет автоматических повторов.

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

<a name="uo-equip-2-equip--два-предмета-и-сохранённые-id--функция-сценария"></a>
#### 2. Equip — Два предмета и сохранённые ID — функция сценария

**Параметры и ход выполнения:**

- Для надевания 0x0F5E — пример меча, 0x1B76 — пример щита. FindType ищет их среди загруженных вещей рюкзака, ASC преобразует возвращённый hex-ID. Для снятия читаются собственные текущие слои. Если нужной вещи нет, сценарий завершается. Массив хранит два ID; каждый предмет переносится целиком.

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

<a name="uo-equip-3-equip--полная-функция-с-ограниченным-ожиданием--класс-сценария"></a>
#### 3. Equip — Полная функция с ограниченным ожиданием — класс сценария

**Параметры и ход выполнения:**

- ChangeAndConfirm выполняет команду один раз. Затем до 20 раз проверяет фактическое состояние с паузой 100 мс. 1 — проверка увидела ожидаемое состояние, 0 — отказ или истёкшее ожидание. Это результат нашего помощника, не новая встроенная команда. Сам вызов операции тоже может занять время.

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
<a name="uo-equip-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-equip-uoequiplayer-id--uoequipanyany"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(Any,Any)`

**Параметры:** `layer` (Any/String), `id` (Any/Integer/String)

**Результат:** `int` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-D#helper-de65dd14de7e6575).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](RU-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](RU-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(Arg(0), Arg(1))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "equip":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Equip(Text(0), Arg(1)) : bridge.Equip(Arg(0), Arg(1)));
```

<a name="uo-equip-uoequiplayer-id--uoequipstringinteger"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(String,Integer)`

**Параметры:** `layer` (Any/String), `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](RU-Runtime-Helpers-9#helper-9d5e9b97e85974f0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](RU-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(ConvertLayer(layer), id)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](RU-Runtime-Helpers-6#helper-690790caec713dac): `ConvertLayer(layer)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Equip(string layer, int id) => bridge.Equip(ConvertLayer(layer), id);
```

<a name="uo-equip-uoequiplayer-id--uoequipstringstring"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(String,String)`

**Параметры:** `layer` (Any/String), `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](RU-Runtime-Helpers-F#helper-fc00d50d9cab870e).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](RU-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(layer, GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Equip(string layer, string id) => Equip(layer, GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-equipdressset"></a>
## UO.EquipDressSet

[Українська](UO-Topic-character#uo-equipdressset) · [Русский](RU-UO-Topic-character#uo-equipdressset) · [English](EN-UO-Topic-character#uo-equipdressset) · [Deutsch](DE-UO-Topic-character#uo-equipdressset) · [Français](FR-UO-Topic-character#uo-equipdressset) · [Italiano](IT-UO-Topic-character#uo-equipdressset) · [Español](ES-UO-Topic-character#uo-equipdressset) · [繁體中文](ZH-TW-UO-Topic-character#uo-equipdressset) · [日本語](JA-UO-Topic-character#uo-equipdressset) · [한국어](KO-UO-Topic-character#uo-equipdressset)

<a name="uo-equipdressset-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.EquipDressSet();
```

Альтернативное имя DressSavedSet: восстанавливает тот же безымянный набор одежды.

<a name="uo-equipdressset-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-equipdressset-возвращает"></a>
### Возвращает

Фактически Числовой флаг int: 1 (условие выполнено) — все необходимые запросы локально приняты либо нужные слои уже совпали; 0 (условие не выполнено) — набора нет, соединения нет или хотя бы один запрос отклонён. Регистрация object? допускает этот int. Это не ID, не число надетых вещей и не подтверждение сервера.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-equipdressset-поведение"></a>
### Поведение

- Одежда: слои 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Оружие: только 1 и 2. Волосы, борода, рюкзак, животное и банк в эти наборы не входят.
- Записываются конкретные serial уже загруженных вещей в своих слоях. Повторное сохранение того же имени заменяет запись. Пустые слои тоже имеют смысл: при восстановлении соответствующий занятый слой будет освобождён в собственный рюкзак. Поэтому сохранённый полностью пустой набор снимает вещи своих слоёв.
- Набор хранится в состоянии runtime. Сам вызов не создаёт файл и не гарантирует перенос набора в другой профиль или новый runtime. Сначала сохраните нужный набор в используемом состоянии. Загрузка/сохранение общего состояния клиента — отдельный механизм.
- Точное совпадение текущего и сохранённого ID пропускается, без повторного use/поднятия. Исчезнувшая вещь не заменяется похожим type. Ошибка одной операции не отменяет успешные и не мешает попыткам остальных; автоматического отката нет. Нужны соединение и загруженные вещи. При снятии используется настоящий рюкзак.
- UO.Set("equipfordress", 0) выбирает запрос использования предмета (исходный режим); ненулевое значение — pickup/equip. Нужный wearable-слой проверяется в обоих режимах. Уже надетая вещь не переключается повторным использованием. DressSpeed действует после принятого запроса, снятие дополнительно соблюдает DropDelay.
- Dress и Arm возвращают null даже при отказе. Сообщение о принятии запросов не означает подтверждения сервером. Для продолжения, зависящего от надевания, проверяйте фактические слои с ограниченным ожиданием.
- [UO.SetDress](RU-UO-Topic-character-Part-4#uo-setdress) · [UO.Dress](RU-UO-Topic-character#uo-dress) · [UO.DressSavedSet](RU-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](RU-UO-Topic-character-Part-4#uo-setarm) · [UO.Arm](RU-UO-Topic-character#uo-arm) · [UO.DressSpeed](RU-UO-Topic-character#uo-dressspeed)

<a name="uo-equipdressset-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-equipdressset-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.EquipDressSet();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-equipdressset-1-прямое-использование--прямой-скрипт"></a>
#### 1. Прямое использование — прямой скрипт

**Параметры и ход выполнения:**

- Нужный набор должен быть сохранён ранее в том же состоянии runtime. Не вызывайте SetDress/SetArm непосредственно перед каждым восстановлением: это перепишет цель текущими вещами.

```csharp
return UO.EquipDressSet();
```

<a name="uo-equipdressset-2-имена-и-режим-запроса--функция-сценария"></a>
#### 2. Имена и режим запроса — функция сценария

**Параметры и ход выполнения:**

- Ненулевой equipfordress выбирает pickup/equip; 350 — миллисекунды DressSpeed. Эти настройки остаются в runtime после примера. Снятие и надевание решает сервер.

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

<a name="uo-equipdressset-3-полный-вспомогательный-сценарий--класс-сценария"></a>
#### 3. Полный вспомогательный сценарий — класс сценария

**Параметры и ход выполнения:**

- lasttarget — ID вещи, которая должна входить в заранее сохранённый набор. Контрольный слой 3 означает обувь, 1 — правую руку. AwaitSlot делает до 20 проверок с паузой 100 мс и не повторяет команду. Это подтверждает только выбранную вещь, не весь набор.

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
<a name="uo-equipdressset-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-equipdressset-uoequipdressset--uoequipdressset"></a>
#### `UO.EquipDressSet()` — `UO.EquipDressSet()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-2#helper-2cda8d429a6a3bed).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](RU-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "dresssavedset":

                case "equipdressset": return new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-equipitems"></a>
## UO.EquipItems

[Українська](UO-Topic-character#uo-equipitems) · [Русский](RU-UO-Topic-character#uo-equipitems) · [English](EN-UO-Topic-character#uo-equipitems) · [Deutsch](DE-UO-Topic-character#uo-equipitems) · [Français](FR-UO-Topic-character#uo-equipitems) · [Italiano](IT-UO-Topic-character#uo-equipitems) · [Español](ES-UO-Topic-character#uo-equipitems) · [繁體中文](ZH-TW-UO-Topic-character#uo-equipitems) · [日本語](JA-UO-Topic-character#uo-equipitems) · [한국어](KO-UO-Topic-character#uo-equipitems)

<a name="uo-equipitems-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.EquipItems(object? items);
```

Надевает один предмет или массив предметов. Слой каждой вещи определяется по её wearable-данным, поэтому вещь можно надеть из рюкзака.

<a name="uo-equipitems-параметры"></a>
### Параметры

- `items` — Обязательный ID или массив ID предметов. Элементы массива — числа или числовые hex-строки. Одиночный аргумент также принимает "lasttarget"/имя AddObject. Для массива используйте объявление переменной items[1] для двух элементов с индексами 0 и 1. Передаются вещи, а не номера слоёв и не type.

<a name="uo-equipitems-возвращает"></a>
### Возвращает

Числовой флаг int: 1 (условие выполнено) — локальная операция принята, 0 (условие не выполнено) — отказ. Это не подтверждение сервера, не ID и не количество. Сервер может отказать позже; проверяйте фактическую экипировку после ответа.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-equipitems-поведение"></a>
### Поведение

- Нужны загруженные предметы и свободная рука перетаскивания. При снятии требуется настоящий рюкзак self: запасной GrabBag не используется. Неизвестные, уничтоженные и неподходящие вещи дают отказ. Чужие предметы нельзя снять через UnequipItems. Набор не является атомарной транзакцией.
- EquipItems/UnequipItems применяют DressSpeed после принятой операции перед следующим элементом; Disarm/Undress — после каждого занятого слоя. Снятие дополнительно соблюдает DropDelay при принятом переносе. Одноимённые настройки других runtime не меняются; ускорение не отменяет ограничения сервера.
- Неверная форма вызова, неизвестное имя слоя или непереводимое в число значение могут вызвать ошибку скрипта вместо 0. Снимок экипировки содержит только уже загруженные данные. В помощнике ChangeAndConfirm layer=1 — правая рука: для другой вещи передайте её реальный слой.
- Для массива 1 означает, что приняты все перечисленные операции; при любом отказе возвращается 0. Остальные элементы всё равно обрабатываются, отката нет. Пустой массив даёт 1 без действий. Disarm/Undress дают 1 также при уже пустых нужных слоях; частичный отказ даёт 0.
- [UO.EquipItems](RU-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](RU-UO-Topic-character-Part-5#uo-unequipitems) · [UO.DressSpeed](RU-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](RU-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](RU-UO-Topic-character-Part-4#uo-objatlayerex)

<a name="uo-equipitems-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-equipitems-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.EquipItems(UO.LastTarget());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-equipitems-1-equipitems--один-выбранный-предмет-или-слой--прямой-скрипт"></a>
#### 1. EquipItems — Один выбранный предмет или слой — прямой скрипт

**Параметры и ход выполнения:**

- Сначала выберите подходящую вещь в игре: lasttarget — её ID. В примере Equip/WearItem слой 1 требует оружие правой руки. Unequip(1) снимает правую руку; Disarm/Undress работают со своими фиксированными слоями. После отказа нет автоматических повторов.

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

<a name="uo-equipitems-2-equipitems--два-предмета-и-сохранённые-id--функция-сценария"></a>
#### 2. EquipItems — Два предмета и сохранённые ID — функция сценария

**Параметры и ход выполнения:**

- Для надевания 0x0F5E — пример меча, 0x1B76 — пример щита. FindType ищет их среди загруженных вещей рюкзака, ASC преобразует возвращённый hex-ID. Для снятия читаются собственные текущие слои. Если нужной вещи нет, сценарий завершается. Массив хранит два ID; каждый предмет переносится целиком.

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

<a name="uo-equipitems-3-equipitems--полная-функция-с-ограниченным-ожиданием--класс-сценария"></a>
#### 3. EquipItems — Полная функция с ограниченным ожиданием — класс сценария

**Параметры и ход выполнения:**

- ChangeAndConfirm выполняет команду один раз. Затем до 20 раз проверяет фактическое состояние с паузой 100 мс. 1 — проверка увидела ожидаемое состояние, 0 — отказ или истёкшее ожидание. Это результат нашего помощника, не новая встроенная команда. Сам вызов операции тоже может занять время.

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
<a name="uo-equipitems-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-equipitems-uoequipitemsitems--uoequipitemsany"></a>
#### `UO.EquipItems(items)` — `UO.EquipItems(Any)`

**Параметры:** `items` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-6#helper-6abed0424b1dcdf9).
- [`InjectionScript.Runtime.InjectionApiUO.ChangeEquipmentItems`](RU-Runtime-Helpers-5#helper-5f5c00389279fed9): `ChangeEquipmentItems(ArrayArg(0), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](RU-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "equipitems":

                    return new InjectionValue(ChangeEquipmentItems(ArrayArg(0), true));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-equiplastweapon"></a>
## UO.EquipLastWeapon

[Українська](UO-Topic-character#uo-equiplastweapon) · [Русский](RU-UO-Topic-character#uo-equiplastweapon) · [English](EN-UO-Topic-character#uo-equiplastweapon) · [Deutsch](DE-UO-Topic-character#uo-equiplastweapon) · [Français](FR-UO-Topic-character#uo-equiplastweapon) · [Italiano](IT-UO-Topic-character#uo-equiplastweapon) · [Español](ES-UO-Topic-character#uo-equiplastweapon) · [繁體中文](ZH-TW-UO-Topic-character#uo-equiplastweapon) · [日本語](JA-UO-Topic-character#uo-equiplastweapon) · [한국어](KO-UO-Topic-character#uo-equiplastweapon)

<a name="uo-equiplastweapon-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.EquipLastWeapon();
```

Запрашивает повторное экипирование последних сохранённых предметов правой и левой руки.

<a name="uo-equiplastweapon-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-equiplastweapon-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="uo-equiplastweapon-поведение"></a>
### Поведение

- Bridge хранит _lastRightHand и _lastLeftHand. Ненулевой правый serial передаётся Equip(OneHanded), ненулевой левый — Equip(TwoHanded). Пустые записи пропускаются. Это два возможных запроса, а не атомарное подтверждённое восстановление сервером.

<a name="uo-equiplastweapon-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-equiplastweapon-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.EquipLastWeapon");
UO.EquipLastWeapon();
```

<a name="uo-equiplastweapon-1-восстановить-оружие--прямой-скрипт"></a>
#### 1. Восстановить оружие — прямой скрипт

**Параметры и ход выполнения:**

- Используются только сохранённые bridge serial рук.

```csharp
UO.EquipLastWeapon();
```

<a name="uo-equiplastweapon-2-при-наличии-соединения--функция-сценария"></a>
#### 2. При наличии соединения — функция сценария

**Параметры и ход выполнения:**

- Проверка соединения выполняется перед отправкой запросов.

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

<a name="uo-equiplastweapon-3-процедура-восстановления--класс-сценария"></a>
#### 3. Процедура восстановления — класс сценария

**Параметры и ход выполнения:**

- Полностью объявленный helper вызывает одно восстановление набора рук.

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
<a name="uo-equiplastweapon-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-equiplastweapon-uoequiplastweapon--uoequiplastweapon"></a>
#### `UO.EquipLastWeapon()` — `UO.EquipLastWeapon()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-D#helper-defb9d7b84fbdaf5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EquipLastWeapon`](RU-Runtime-Helpers-2#helper-21164259d1e26d57): `bridge.EquipLastWeapon()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "equiplastweapon": bridge.EquipLastWeapon(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-equipt"></a>
## UO.EquipT

[Українська](UO-Topic-character#uo-equipt) · [Русский](RU-UO-Topic-character#uo-equipt) · [English](EN-UO-Topic-character#uo-equipt) · [Deutsch](DE-UO-Topic-character#uo-equipt) · [Français](FR-UO-Topic-character#uo-equipt) · [Italiano](IT-UO-Topic-character#uo-equipt) · [Español](ES-UO-Topic-character#uo-equipt) · [繁體中文](ZH-TW-UO-Topic-character#uo-equipt) · [日本語](JA-UO-Topic-character#uo-equipt) · [한국어](KO-UO-Topic-character#uo-equipt)

<a name="uo-equipt-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.EquipT(object? layer, object? @type);
```

<a name="uo-equipt-параметры"></a>
### Параметры

- `layer` — Слой экипировки. Строка "Rhand" — правая рука (1), "Lhand" — левая рука (2); числовой номер также допустим. Все распознаваемые имена приведены в таблице слоёв. Строка "1" не заменяет число 1: неизвестное строковое имя вызывает ошибку. Выбирайте реальный слой самой вещи: команда не меняет её допустимый слот.
- `type` — Один graphic предмета, например 0x0F51 — кинжал. Это не serial конкретной вещи и не graphic тела mobile. Число или числовая hex-строка. Цвет не задаётся: ищется любой hue; поиск рекурсивно включает загруженные вложенные контейнеры рюкзака. -1/0xFFFF как wildcard поиска здесь практически бесполезны для выбора оружия: будет взята первая вещь, которая может не соответствовать слою.

<a name="uo-equipt-возвращает"></a>
### Возвращает

void: эта C#-форма не возвращает значение. Не присваивайте её вызов переменной и не используйте его в if. Для проверки принятия запроса с двумя целыми аргументами используйте UO.Equipt. В обоих случаях фактическую экипировку после ответа сервера проверяйте через ObjAtLayer и GetType.

<a name="uo-equipt-поведение"></a>
### Поведение

- Оба аргумента обязательны. Сначала FindType ищет вещь в рюкзаке, затем Equip проверяет её пригодность. Поиск обновляет общие результаты FindItem/FindCount/GetFoundItems. При нескольких совпадениях выбирается первая подходящая для поиска вещь; отдельного выбора по качеству, hue или имени нет.
- Клиент проверяет wearable-флаг, фактический слой вещи (1..29) и возможность поднять её. Предмет должен быть загружен. Сервер дополнительно решает, разрешено ли его надеть; принятый локальный запрос не доказывает успех.
- При отсутствии вещи форма void выводит сообщение No item found; числовая форма возвращает 0. При необходимости подобрать конкретную вещь по цвету/serial используйте отдельные FindType и Equip. [UO.Equip](RU-UO-Topic-character#uo-equip) принимает ID найденной вещи.
- В ожидании ответа не запускайте одновременно другой перенос предметов. Проверяйте изменение слоя, а не повторяйте действие бесконечно.

<a name="uo-equipt-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-equipt-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.EquipT");
UO.EquipT("Rhand", 0x0F51);
```

<a name="uo-equipt-1-надеть-кинжал-по-строковому-имени-слоя--прямой-скрипт"></a>
#### 1. Надеть кинжал по строковому имени слоя — прямой скрипт

**Параметры и ход выполнения:**

- Строка Rhand выбирает слой правой руки. Кинжал должен быть доступен в загруженном рюкзаке. Цвет любой; количество аргументов всегда два.

```csharp
if (Truth(UO.Connected()))
{
    UO.EquipT("Rhand", 0x0F51);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-equipt-2-обработать-отказ-числовой-формы--функция-сценария"></a>
#### 2. Обработать отказ числовой формы — функция сценария

**Параметры и ход выполнения:**

- 1 — слой, 0x0F51 — type. Строковая C#-форма EquipT возвращает void; принятие запроса по её результату проверить нельзя. 300 мс — короткое ожидание примера; отсутствие вещи после него не доказывает окончательный отказ сервера.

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

<a name="uo-equipt-3-полная-функция-надеть-и-дождаться-нужного-type--класс-сценария"></a>
#### 3. Полная функция: надеть и дождаться нужного type — класс сценария

**Параметры и ход выполнения:**

- timeoutMs=2000 задаёт максимум ожидания в миллисекундах. Проверка каждые 50 мс не отправляет повторную экипировку. true этой пользовательской функции означает, что клиент уже видит нужный type на слое; это более сильная проверка, чем возвращаемое Equipt принятие запроса.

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
<a name="uo-equipt-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-equipt-uoequiptlayer-type--uoequiptanyany"></a>
#### `UO.EquipT(layer, type)` — `UO.EquipT(Any,Any)`

**Параметры:** `layer` (Any), `type` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.EquipT`](RU-Runtime-Helpers-1#helper-13b8a975b4fcde7d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](RU-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), -1, bridge.Backpack, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No item found.")`.
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](RU-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(layer.String, obj)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](RU-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(NumberConversions.ToInt(layer), obj)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(layer)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](RU-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Внутренний код реализации, не самостоятельный скрипт.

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

<a name="uo-equipt-integer-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Equipt(object? layer, object? @type);
```

<a name="uo-equipt-integer-параметры"></a>
### Параметры

- `layer` / layer — целый номер слоя экипировки. Правая рука — 1, левая — 2. Выбирайте реальный слот вещи.
- `type` / type — целый graphic предмета, например 0x0F51 для кинжала. Это не serial. Ищется любой hue в загруженном содержимом рюкзака и вложенных контейнеров.

<a name="uo-equipt-integer-возвращает"></a>
### Возвращает

Эта C#-форма возвращает int: 1, если клиент принял запрос экипировки, иначе 0. Передавайте два целых числа (номер слоя и graphic); строковые значения выбирают другой контракт runtime и не подходят для этой формы. Вызов не ждёт подтверждения сервера. Для строкового имени слоя используйте [UO.EquipT](RU-UO-Topic-character#uo-equipt), которая возвращает void.

<a name="uo-equipt-integer-поведение"></a>
### Поведение

- Оба аргумента обязательны. Сначала FindType ищет вещь в рюкзаке, затем Equip проверяет её пригодность. Поиск обновляет общие результаты FindItem/FindCount/GetFoundItems. При нескольких совпадениях выбирается первая подходящая для поиска вещь; отдельного выбора по качеству, hue или имени нет.
- Клиент проверяет wearable-флаг, фактический слой вещи (1..29) и возможность поднять её. Предмет должен быть загружен. Сервер дополнительно решает, разрешено ли его надеть; принятый локальный запрос не доказывает успех.
- При отсутствии вещи форма null выводит сообщение No item found; числовая форма возвращает 0. При необходимости подобрать конкретную вещь по цвету/serial используйте отдельные FindType и Equip. [UO.Equip](RU-UO-Topic-character#uo-equip) принимает ID найденной вещи.
- В ожидании ответа не запускайте одновременно другой перенос предметов. Проверяйте изменение слоя, а не повторяйте действие бесконечно.

<a name="uo-equipt-integer-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-equipt-integer-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Equipt(1, 0x0F51);
UO.Print("Equipt: " + Convert.ToString(result));
```

<a name="uo-equipt-integer-1-запросить-экипировку-кинжала-по-graphic--прямой-скрипт"></a>
#### 1. Запросить экипировку кинжала по graphic — прямой скрипт

**Параметры и ход выполнения:**

- Оба аргумента — целые числа: слой 1 и graphic кинжала. Значение 1 подтверждает принятие запроса клиентом, а не сервером.

```csharp
int accepted = UO.Equipt(1, 0x0F51);
UO.Print(accepted != 0 ? "Equip request accepted locally" : "Equip request not accepted");
```

<a name="uo-equipt-integer-2-проверить-слот-после-запроса--функция-сценария"></a>
#### 2. Проверить слот после запроса — функция сценария

**Параметры и ход выполнения:**

- Ожидание не заменяет проверку: читается фактическая вещь на слое. Скрипт не повторяет перенос бесконечно.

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

<a name="uo-equipt-integer-3-надеть-только-при-отсутствии-нужного-предмета--класс-сценария"></a>
#### 3. Надеть только при отсутствии нужного предмета — класс сценария

**Параметры и ход выполнения:**

- Сначала проверяется текущая экипировка; после одного запроса проверка ограничена двадцатью попытками.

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
<a name="uo-equipt-integer-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-equipt-integer-uoequiptlayer-type--uoequiptintegerinteger"></a>
#### `UO.Equipt(layer, type)` — `UO.Equipt(Integer,Integer)`

**Параметры:** `layer` (Integer), `type` (Integer)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Equipt`](RU-Runtime-Helpers-1#helper-1f0eda73e8f5ca13).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](RU-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(type, -1, bridge.Backpack, -1, true)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](RU-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(layer, item)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](RU-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Внутренний код реализации, не самостоятельный скрипт.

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

<a name="uo-fireresist-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.FireResist();
```

Читает поле сопротивления текущего персонажа: огонь.

<a name="uo-fireresist-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-fireresist-возвращает"></a>
### Возвращает

int — знаковое значение статуса, -32768..32767 в модели клиента. Отрицательное значение сохраняется. 0 бывает реальным сопротивлением, отсутствием данных либо отсутствующим/уничтоженным Player; GetResist также даёт 0 для неизвестного селектора. Это не bool, ID, навык или предел сопротивления. 1 означает один пункт, а не успешное выполнение.

<a name="uo-fireresist-поведение"></a>
### Поведение

- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Чтение в игровом потоке берёт Player.FireResistance, если текущий Player существует и не уничтожен; иначе 0. Экипировка не перебирается, бонусы не пересчитываются, статус не запрашивается, ожидания обновления нет. Присутствующий призрак не равен уничтоженному Player.
- Стихийные поля приходят в расширенном CharacterStatus (0x11), type >= 4. Сама команда не проверяет эпоху сервера. Компактный/старый статус без этих полей оставляет предыдущий кэш; у нового Player исходно 0. Сопротивление яду не является флагом Poisoned; это также не навык Resisting Spells.
- CharacterStatus проверяет обязательное тело до изменения имени, здоровья и собственных характеристик, затем переводит каждое слово сопротивления в знаковый Int16. Обрезанное обязательное тело не меняет прежние данные. Необязательный хвост type 6 сохраняет прежние правила; команды сопротивлений не читают из него максимальные пределы.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.
- Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды. C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-fireresist-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-fireresist-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.FireResist();
UO.Print("FireResist: " + Convert.ToString(result));
```

<a name="uo-fireresist-1-вывести-сохранённое-значение--прямой-скрипт"></a>
#### 1. Вывести сохранённое значение — прямой скрипт

**Параметры и ход выполнения:**

- value хранит результат одного вызова. Convert.ToString форматирует число для журнала. Аргументов нет: читается свой персонаж.

```csharp
var value = UO.FireResist();
UO.Print("FireResistance: " + Convert.ToString(value));
```

<a name="uo-fireresist-2-сравнить-два-снимка--функция-сценария"></a>
#### 2. Сравнить два снимка — функция сценария

**Параметры и ход выполнения:**

- Между before и after стоит UO.Wait(500) миллисекунд; difference может быть отрицательной. Промежуточные обновления могут быть пропущены. Пауза относится к примеру, не к задержке API.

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

<a name="uo-fireresist-3-полная-функция-проверки-минимального-сопротивления--класс-сценария"></a>
#### 3. Полная функция проверки минимального сопротивления — класс сценария

**Параметры и ход выполнения:**

- minimum=50 — пример требования, не предел клиента. ResistanceAtLeast отвергает отсутствующий Player, читает одно значение и возвращает bool: true либо false по условию value >= minimum. Само сопротивление не bool. Функция полностью объявлена ниже.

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
<a name="uo-fireresist-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-fireresist-uofireresist--uofireresist"></a>
#### `UO.FireResist()` — `UO.FireResist()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-F#helper-f10bb012b7c803ed).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](RU-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "fireresist": return new InjectionValue(bridge.FireResistance);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-flying"></a>
## UO.Flying

[Українська](UO-Topic-character#uo-flying) · [Русский](RU-UO-Topic-character#uo-flying) · [English](EN-UO-Topic-character#uo-flying) · [Deutsch](DE-UO-Topic-character#uo-flying) · [Français](FR-UO-Topic-character#uo-flying) · [Italiano](IT-UO-Topic-character#uo-flying) · [Español](ES-UO-Topic-character#uo-flying) · [繁體中文](ZH-TW-UO-Topic-character#uo-flying) · [日本語](JA-UO-Topic-character#uo-flying) · [한국어](KO-UO-Topic-character#uo-flying)

<a name="uo-flying-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Flying();
int UO.Flying(object? id);
```

Проверяет, летит ли сейчас персонаж. Обычно это нужно для Gargoyle: например, перед запуском маршрута или перед запросом включения полёта. Без аргумента отвечает на вопрос «мой персонаж сейчас летит?». Команда только читает состояние: она не включает полёт, не приземляет и не двигает персонажа.

<a name="uo-flying-параметры"></a>
### Параметры

- `id` — Необязательный serial персонажа: число, hex-строка, self, lasttarget или имя, сохранённое через UO.AddObject. Без аргумента используется свой персонаж. Это ID конкретного mobile, не graphic/type и не координата Z. Неизвестное имя, отсутствующий/удалённый mobile или предмет дают 0.

<a name="uo-flying-возвращает"></a>
### Возвращает

Числовой флаг int: 1 (условие выполнено), 0 (условие не выполнено). Это числовой флаг: в C# проверяйте result != 0 либо result == 0. Прямое сравнение int с true/false и if (result) недопустимо. 1 — mobile имеет IsFlying, 0 — флага нет или mobile отсутствует. Высота Z сама по себе не означает полёт.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-flying-поведение"></a>
### Поведение

- Основное игровое применение — полёт Gargoyle. Однако getter не проверяет расу: в этом клиенте читает бит 0x04 у mobile при версии протокола 7.0.0.0 и новее. На старом протоколе возвращает 0. Стояние на крыше, высокая Z, анимация крыльев или сама раса Gargoyle не являются доказательством включённого полёта.
- Для изменения состояния есть отдельная UO.ToggleFly(): она отправляет запрос переключения, а не команду «включить». Если уже летите, повторный вызов запрашивает посадку. Сервер может отказать; после запроса читайте Flying повторно с ограниченным ожиданием. false также возможен без персонажа/доступных данных, поэтому перед игровым действием проверьте Connected.
- Читает локальную модель: не открывает target, не запрашивает status, не меняет флаг и не отправляет пакет. Уничтоженный объект считается отсутствующим ещё до удаления записи из словаря.
- Результат — отдельное чтение. Мир может измениться между Exists и следующим вызовом; несколько запросов не образуют атомарный снимок.

<a name="uo-flying-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-flying-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Flying();
UO.Print("Flying: " + Convert.ToString(result));
```

<a name="uo-flying-1-проверить-режим-перед-следующим-этапом-скрипта--прямой-скрипт"></a>
#### 1. Проверить режим перед следующим этапом скрипта — прямой скрипт

**Параметры и ход выполнения:**

- Пустые скобки означают self. true равен 1, false равен 0; if UO.Flying() { ... } допустим. Этот пример ничего не переключает.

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

<a name="uo-flying-2-проверить-ранее-выбранного-персонажа--функция-сценария"></a>
#### 2. Проверить ранее выбранного персонажа — функция сценария

**Параметры и ход выполнения:**

- ReadState(obj) принимает serial/алиас и возвращает состояние. Полное определение приведено ниже; отсутствие объекта обрабатывается до чтения. Чужой персонаж тоже проверяется по данным, уже полученным клиентом.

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

<a name="uo-flying-3-запросить-полёт-один-раз-и-дождаться-результата--класс-сценария"></a>
#### 3. Запросить полёт один раз и дождаться результата — класс сценария

**Параметры и ход выполнения:**

- Пример предназначен для своего Gargoyle на поддерживающем полёт сервере. EnsureFlight(timeoutMs) возвращает 1/true, если наблюдён полёт, иначе 0/false. 2000 — предел ожидания в миллисекундах; проверки каждые 50 мс. Если уже летите, ToggleFly не вызывается. Отправляется не больше одного запроса, затем проверяется ответное состояние. Пауза скрипта/задержка планировщика могут увеличить реальное время.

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
<a name="uo-flying-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-flying-uoflying--uoflying"></a>
#### `UO.Flying()` — `UO.Flying()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Flying`](RU-Runtime-Helpers-B#helper-ba1d4031a6773bc6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](RU-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Flying() => bridge.Flying(bridge.Self);
```

<a name="uo-flying-uoflyingid--uoflyingany"></a>
#### `UO.Flying(id)` — `UO.Flying(Any)`

**Параметры:** `id` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Flying`](RU-Runtime-Helpers-E#helper-e6eaa8d95ceee015).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](RU-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Flying(InjectionValue id) => bridge.Flying(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-frozen"></a>
## UO.Frozen

[Українська](UO-Topic-character#uo-frozen) · [Русский](RU-UO-Topic-character#uo-frozen) · [English](EN-UO-Topic-character#uo-frozen) · [Deutsch](DE-UO-Topic-character#uo-frozen) · [Français](FR-UO-Topic-character#uo-frozen) · [Italiano](IT-UO-Topic-character#uo-frozen) · [Español](ES-UO-Topic-character#uo-frozen) · [繁體中文](ZH-TW-UO-Topic-character#uo-frozen) · [日本語](JA-UO-Topic-character#uo-frozen) · [한국어](KO-UO-Topic-character#uo-frozen)

<a name="uo-frozen-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Frozen();
int UO.Frozen(object? value);
```

Проверяет известный клиенту флаг паралича персонажа.

<a name="uo-frozen-параметры"></a>
### Параметры

- `value` — Необязательный serial/ID mobile: число, hex-строка, self, lasttarget либо другое стандартное имя объекта или имя AddObject. Это не graphic/type. Без аргумента используется self. Неизвестное имя разрешается в 0; target не открывается.

<a name="uo-frozen-возвращает"></a>
### Возвращает

Числовой флаг int: 1 (условие выполнено) — загруженный mobile имеет флаг IsParalyzed; 0 (условие не выполнено) — флага нет, mobile неизвестен, удалён либо объект является предметом. Это не время паралича и не гарантия возможности движения при результате 0.

<a name="uo-frozen-поведение"></a>
### Поведение

- Используйте Paralyzed для проверки флага паралича. Варианты Is/Get, GetParalisa, Frozen и GetLocked читают тот же флаг.
- Команда только читает локальные данные. Она не накладывает и не снимает паралич, не ждёт его окончания и не отправляет запрос обновления серверу.
- Результат этой команды имеет тип int: используйте if (value != 0) или if (value == 0). Прямое сравнение с true/false и if (value) в C# недопустимы. Значение сохраняет смысл флага, а не количества или ID.

<a name="uo-frozen-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-frozen-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Frozen();
UO.Print("Frozen: " + Convert.ToString(result));
```

<a name="uo-frozen-1-проверить-себя-через-true--прямой-скрипт"></a>
#### 1. Проверить себя через true — прямой скрипт

**Параметры и ход выполнения:**

- Пустые скобки выбирают self. state сохраняет один снимок флага; true — числовая константа 1.
- Результат false не исключает стену, отсутствие выносливости или другую причину остановки.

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

<a name="uo-frozen-2-проверить-выбранного-mobile--функция-сценария"></a>
#### 2. Проверить выбранного mobile — функция сценария

**Параметры и ход выполнения:**

- target сохраняет hex-строку serial последней цели. IsNpc проверяет, что это загруженный mobile, включая игроков.
- Команда с аргументом читает именно target. Она не выбирает нового персонажа и не меняет lasttarget.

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

<a name="uo-frozen-3-ограниченно-подождать-снятия-паралича--класс-сценария"></a>
#### 3. Ограниченно подождать снятия паралича — класс сценария

**Параметры и ход выполнения:**

- Не больше 10 пауз по 100 мс. Каждый вызов без аргумента заново читает self.
- После цикла отдельно проверяется наличие self. Это наблюдение примерно на секунду плюс исполнение команд, а не гарантированное снятие паралича.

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
<a name="uo-frozen-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-frozen-uofrozen--uofrozen"></a>
#### `UO.Frozen()` — `UO.Frozen()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Frozen]`](RU-Runtime-Helpers-4#helper-431cdec450491481).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](RU-Runtime-Helpers-0#helper-045fc96bd5074114).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](RU-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](RU-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="uo-frozen-uofrozenvalue--uofrozenany"></a>
#### `UO.Frozen(value)` — `UO.Frozen(Any)`

**Параметры:** `value` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Frozen]`](RU-Runtime-Helpers-4#helper-431cdec450491481).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](RU-Runtime-Helpers-A#helper-a062bbe7c25d344e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](RU-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](RU-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getarstatus"></a>
## UO.GetARStatus

[Українська](UO-Topic-character#uo-getarstatus) · [Русский](RU-UO-Topic-character#uo-getarstatus) · [English](EN-UO-Topic-character#uo-getarstatus) · [Deutsch](DE-UO-Topic-character#uo-getarstatus) · [Français](FR-UO-Topic-character#uo-getarstatus) · [Italiano](IT-UO-Topic-character#uo-getarstatus) · [Español](ES-UO-Topic-character#uo-getarstatus) · [繁體中文](ZH-TW-UO-Topic-character#uo-getarstatus) · [日本語](JA-UO-Topic-character#uo-getarstatus) · [한국어](KO-UO-Topic-character#uo-getarstatus)

<a name="uo-getarstatus-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetARStatus();
```

Читает флаг автоматического переподключения текущей менеджерской сессии или глобального клиента.

<a name="uo-getarstatus-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-getarstatus-возвращает"></a>
### Возвращает

int 1 — автоматический reconnect включён; 0 — выключен.

<a name="uo-getarstatus-поведение"></a>
### Поведение

- SessionControl.AutoReconnect имеет приоритет. При отсутствии SessionControl используется Settings.GlobalSettings.Reconnect. Это настройка, а не состояние текущего соединения или число попыток.

<a name="uo-getarstatus-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getarstatus-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetARStatus();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getarstatus-1-прочитать-настройку--прямой-скрипт"></a>
#### 1. Прочитать настройку — прямой скрипт

**Параметры и ход выполнения:**

- Чтение не выполняет подключение.

```csharp
var enabled = UO.GetARStatus();
UO.Print(Convert.ToString(enabled));
```

<a name="uo-getarstatus-2-сопоставить-с-соединением--функция-сценария"></a>
#### 2. Сопоставить с соединением — функция сценария

**Параметры и ход выполнения:**

- Настройка AR и фактическое соединение — два отдельных значения.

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

<a name="uo-getarstatus-3-подключение-вручную-при-выключенном-ar--класс-сценария"></a>
#### 3. Подключение вручную при выключенном AR — класс сценария

**Параметры и ход выполнения:**

- Connect вручную допускается при выключенном автоматическом reconnect.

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
<a name="uo-getarstatus-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getarstatus-uogetarstatus--uogetarstatus"></a>
#### `UO.GetARStatus()` — `UO.GetARStatus()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-7#helper-75e69258751b6f16).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoReconnect`](RU-Runtime-Helpers-9#helper-9f6ecc1ff0f77a59): `bridge.GetAutoReconnect()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getarstatus": return new InjectionValue(bridge.GetAutoReconnect());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getalive"></a>
## UO.GetAlive

[Українська](UO-Topic-character#uo-getalive) · [Русский](RU-UO-Topic-character#uo-getalive) · [English](EN-UO-Topic-character#uo-getalive) · [Deutsch](DE-UO-Topic-character#uo-getalive) · [Français](FR-UO-Topic-character#uo-getalive) · [Italiano](IT-UO-Topic-character#uo-getalive) · [Español](ES-UO-Topic-character#uo-getalive) · [繁體中文](ZH-TW-UO-Topic-character#uo-getalive) · [日本語](JA-UO-Topic-character#uo-getalive) · [한국어](KO-UO-Topic-character#uo-getalive)

<a name="uo-getalive-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetAlive();
int UO.GetAlive(object? value);
```

Проверяет наличие объекта без признака смерти.

<a name="uo-getalive-параметры"></a>
### Параметры

- `value` — Необязательный объект в показанных формах: serial числом/hex-строкой, self, lasttarget или зарегистрированное имя AddObject. Это не type. Без аргумента читается self. Неизвестный текст в некоторых формах вызывает ошибку преобразования; проверяйте имя перед вызовом.

<a name="uo-getalive-возвращает"></a>
### Возвращает

Числовой флаг int: 1 (условие выполнено), 0 (условие не выполнено). Это числовой флаг: в C# проверяйте result != 0 либо result == 0. Прямое сравнение int с true/false и if (result) недопустимо. 1 — положительный serial существует и не помечен мёртвым. Известный предмет тоже даёт 1: это не фильтр mobile. Мёртвый/отсутствующий объект даёт 0.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-getalive-поведение"></a>
### Поведение

- Читает локальную модель: не открывает target, не запрашивает status, не меняет флаг и не отправляет пакет. Уничтоженный объект считается отсутствующим ещё до удаления записи из словаря.
- Результат — отдельное чтение. Мир может измениться между Exists и следующим вызовом; несколько запросов не образуют атомарный снимок.

<a name="uo-getalive-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getalive-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetAlive();
UO.Print("GetAlive: " + Convert.ToString(result));
```

<a name="uo-getalive-1-проверить-собственное-состояние--прямой-скрипт"></a>
#### 1. Проверить собственное состояние — прямой скрипт

**Параметры и ход выполнения:**

- Пустые скобки читают self. active сохраняет результат один раз; true и false задают две ветви. Print только выводит пример сообщения.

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

<a name="uo-getalive-2-выбранный-объект-и-полная-функция-readstate--функция-сценария"></a>
#### 2. Выбранный объект и полная функция ReadState — функция сценария

**Параметры и ход выполнения:**

- lasttarget — ранее выбранный объект. Exists проверяет его наличие. obj — единственный параметр ReadState; функция возвращает результат команды без изменения. Её определение входит в копируемый код.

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

<a name="uo-getalive-3-заметить-изменение-за-полсекунды--класс-сценария"></a>
#### 3. Заметить изменение за полсекунды — класс сценария

**Параметры и ход выполнения:**

- Два вызова без аргументов читают self, UO.Wait(500) задаёт 500 миллисекунд. Сравниваются два снимка; промежуточные переходы могут быть пропущены. Бесконечного ожидания нет.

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
<a name="uo-getalive-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getalive-uogetalive--uogetalive"></a>
#### `UO.GetAlive()` — `UO.GetAlive()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetAlive]`](RU-Runtime-Helpers-F#helper-f89966cadf85464b).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](RU-Runtime-Helpers-8#helper-8da1f65e2c8e3fd4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](RU-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](RU-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](RU-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="uo-getalive-uogetalivevalue--uogetaliveany"></a>
#### `UO.GetAlive(value)` — `UO.GetAlive(Any)`

**Параметры:** `value` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetAlive]`](RU-Runtime-Helpers-F#helper-f89966cadf85464b).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](RU-Runtime-Helpers-5#helper-5c52139ed5d02e16).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](RU-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](RU-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](RU-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getarmor"></a>
## UO.GetArmor

[Українська](UO-Topic-character#uo-getarmor) · [Русский](RU-UO-Topic-character#uo-getarmor) · [English](EN-UO-Topic-character#uo-getarmor) · [Deutsch](DE-UO-Topic-character#uo-getarmor) · [Français](FR-UO-Topic-character#uo-getarmor) · [Italiano](IT-UO-Topic-character#uo-getarmor) · [Español](ES-UO-Topic-character#uo-getarmor) · [繁體中文](ZH-TW-UO-Topic-character#uo-getarmor) · [日本語](JA-UO-Topic-character#uo-getarmor) · [한국어](KO-UO-Topic-character#uo-getarmor)

<a name="uo-getarmor-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetArmor();
```

Читает поле сопротивления текущего персонажа: физическая броня/сопротивление.

<a name="uo-getarmor-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-getarmor-возвращает"></a>
### Возвращает

int — знаковое значение статуса, -32768..32767 в модели клиента. Отрицательное значение сохраняется. 0 бывает реальным сопротивлением, отсутствием данных либо отсутствующим/уничтоженным Player; GetResist также даёт 0 для неизвестного селектора. Это не bool, ID, навык или предел сопротивления. 1 означает один пункт, а не успешное выполнение.

<a name="uo-getarmor-поведение"></a>
### Поведение

- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Чтение в игровом потоке берёт Player.PhysicalResistance, если текущий Player существует и не уничтожен; иначе 0. Экипировка не перебирается, бонусы не пересчитываются, статус не запрашивается, ожидания обновления нет. Присутствующий призрак не равен уничтоженному Player.
- PhysicalResistance — серверное поле брони/статуса: классический сервер может передавать рейтинг брони, а правила с сопротивлениями — физическое сопротивление. API не переводит одно в другое и не вычисляет процент снижения урона. Armor и физические псевдонимы читают одно поле.
- CharacterStatus проверяет обязательное тело до изменения имени, здоровья и собственных характеристик, затем переводит каждое слово сопротивления в знаковый Int16. Обрезанное обязательное тело не меняет прежние данные. Необязательный хвост type 6 сохраняет прежние правила; команды сопротивлений не читают из него максимальные пределы.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.
- Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды. C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getarmor-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getarmor-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetArmor();
UO.Print("GetArmor: " + Convert.ToString(result));
```

<a name="uo-getarmor-1-вывести-сохранённое-значение--прямой-скрипт"></a>
#### 1. Вывести сохранённое значение — прямой скрипт

**Параметры и ход выполнения:**

- value хранит результат одного вызова. Convert.ToString форматирует число для журнала. Аргументов нет: читается свой персонаж.

```csharp
var value = UO.GetArmor();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="uo-getarmor-2-сравнить-два-снимка--функция-сценария"></a>
#### 2. Сравнить два снимка — функция сценария

**Параметры и ход выполнения:**

- Между before и after стоит UO.Wait(500) миллисекунд; difference может быть отрицательной. Промежуточные обновления могут быть пропущены. Пауза относится к примеру, не к задержке API.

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

<a name="uo-getarmor-3-полная-функция-проверки-минимального-сопротивления--класс-сценария"></a>
#### 3. Полная функция проверки минимального сопротивления — класс сценария

**Параметры и ход выполнения:**

- minimum=50 — пример требования, не предел клиента. ResistanceAtLeast отвергает отсутствующий Player, читает одно значение и возвращает bool: true либо false по условию value >= minimum. Само сопротивление не bool. Функция полностью объявлена ниже.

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
<a name="uo-getarmor-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getarmor-uogetarmor--uogetarmor"></a>
#### `UO.GetArmor()` — `UO.GetArmor()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetArmor]`](RU-Runtime-Helpers-C#helper-c5e273cf908a5395).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](RU-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getcoldresist"></a>
## UO.GetColdResist

[Українська](UO-Topic-character#uo-getcoldresist) · [Русский](RU-UO-Topic-character#uo-getcoldresist) · [English](EN-UO-Topic-character#uo-getcoldresist) · [Deutsch](DE-UO-Topic-character#uo-getcoldresist) · [Français](FR-UO-Topic-character#uo-getcoldresist) · [Italiano](IT-UO-Topic-character#uo-getcoldresist) · [Español](ES-UO-Topic-character#uo-getcoldresist) · [繁體中文](ZH-TW-UO-Topic-character#uo-getcoldresist) · [日本語](JA-UO-Topic-character#uo-getcoldresist) · [한국어](KO-UO-Topic-character#uo-getcoldresist)

<a name="uo-getcoldresist-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetColdResist();
```

Читает поле сопротивления текущего персонажа: холод.

<a name="uo-getcoldresist-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-getcoldresist-возвращает"></a>
### Возвращает

int — знаковое значение статуса, -32768..32767 в модели клиента. Отрицательное значение сохраняется. 0 бывает реальным сопротивлением, отсутствием данных либо отсутствующим/уничтоженным Player; GetResist также даёт 0 для неизвестного селектора. Это не bool, ID, навык или предел сопротивления. 1 означает один пункт, а не успешное выполнение.

<a name="uo-getcoldresist-поведение"></a>
### Поведение

- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Чтение в игровом потоке берёт Player.ColdResistance, если текущий Player существует и не уничтожен; иначе 0. Экипировка не перебирается, бонусы не пересчитываются, статус не запрашивается, ожидания обновления нет. Присутствующий призрак не равен уничтоженному Player.
- Стихийные поля приходят в расширенном CharacterStatus (0x11), type >= 4. Сама команда не проверяет эпоху сервера. Компактный/старый статус без этих полей оставляет предыдущий кэш; у нового Player исходно 0. Сопротивление яду не является флагом Poisoned; это также не навык Resisting Spells.
- CharacterStatus проверяет обязательное тело до изменения имени, здоровья и собственных характеристик, затем переводит каждое слово сопротивления в знаковый Int16. Обрезанное обязательное тело не меняет прежние данные. Необязательный хвост type 6 сохраняет прежние правила; команды сопротивлений не читают из него максимальные пределы.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.
- Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды. C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getcoldresist-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getcoldresist-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetColdResist();
UO.Print("GetColdResist: " + Convert.ToString(result));
```

<a name="uo-getcoldresist-1-вывести-сохранённое-значение--прямой-скрипт"></a>
#### 1. Вывести сохранённое значение — прямой скрипт

**Параметры и ход выполнения:**

- value хранит результат одного вызова. Convert.ToString форматирует число для журнала. Аргументов нет: читается свой персонаж.

```csharp
var value = UO.GetColdResist();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="uo-getcoldresist-2-сравнить-два-снимка--функция-сценария"></a>
#### 2. Сравнить два снимка — функция сценария

**Параметры и ход выполнения:**

- Между before и after стоит UO.Wait(500) миллисекунд; difference может быть отрицательной. Промежуточные обновления могут быть пропущены. Пауза относится к примеру, не к задержке API.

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

<a name="uo-getcoldresist-3-полная-функция-проверки-минимального-сопротивления--класс-сценария"></a>
#### 3. Полная функция проверки минимального сопротивления — класс сценария

**Параметры и ход выполнения:**

- minimum=50 — пример требования, не предел клиента. ResistanceAtLeast отвергает отсутствующий Player, читает одно значение и возвращает bool: true либо false по условию value >= minimum. Само сопротивление не bool. Функция полностью объявлена ниже.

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
<a name="uo-getcoldresist-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getcoldresist-uogetcoldresist--uogetcoldresist"></a>
#### `UO.GetColdResist()` — `UO.GetColdResist()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetColdResist]`](RU-Runtime-Helpers-3#helper-382e3a79cf31bede).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](RU-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.ColdResistance
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getdead"></a>
## UO.GetDead

[Українська](UO-Topic-character#uo-getdead) · [Русский](RU-UO-Topic-character#uo-getdead) · [English](EN-UO-Topic-character#uo-getdead) · [Deutsch](DE-UO-Topic-character#uo-getdead) · [Français](FR-UO-Topic-character#uo-getdead) · [Italiano](IT-UO-Topic-character#uo-getdead) · [Español](ES-UO-Topic-character#uo-getdead) · [繁體中文](ZH-TW-UO-Topic-character#uo-getdead) · [日本語](JA-UO-Topic-character#uo-getdead) · [한국어](KO-UO-Topic-character#uo-getdead)

<a name="uo-getdead-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetDead();
int UO.GetDead(object? value);
```

Проверяет смерть персонажа.

<a name="uo-getdead-параметры"></a>
### Параметры

- `value` — Необязательный объект в показанных формах: serial числом/hex-строкой, self, lasttarget или зарегистрированное имя AddObject. Это не type. Без аргумента читается self. Неизвестный текст в некоторых формах вызывает ошибку преобразования; проверяйте имя перед вызовом.

<a name="uo-getdead-возвращает"></a>
### Возвращает

Числовой флаг int: 1 (условие выполнено), 0 (условие не выполнено). Это числовой флаг: в C# проверяйте result != 0 либо result == 0. Прямое сравнение int с true/false и if (result) недопустимо. 1 — mobile имеет IsDead, 0 — признака нет или mobile отсутствует. HP=0 само по себе не означает смерть.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-getdead-поведение"></a>
### Поведение

- Читает локальную модель: не открывает target, не запрашивает status, не меняет флаг и не отправляет пакет. Уничтоженный объект считается отсутствующим ещё до удаления записи из словаря.
- Результат — отдельное чтение. Мир может измениться между Exists и следующим вызовом; несколько запросов не образуют атомарный снимок.

<a name="uo-getdead-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getdead-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetDead();
UO.Print("GetDead: " + Convert.ToString(result));
```

<a name="uo-getdead-1-проверить-собственное-состояние--прямой-скрипт"></a>
#### 1. Проверить собственное состояние — прямой скрипт

**Параметры и ход выполнения:**

- Пустые скобки читают self. active сохраняет результат один раз; true и false задают две ветви. Print только выводит пример сообщения.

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

<a name="uo-getdead-2-выбранный-объект-и-полная-функция-readstate--функция-сценария"></a>
#### 2. Выбранный объект и полная функция ReadState — функция сценария

**Параметры и ход выполнения:**

- lasttarget — ранее выбранный объект. Exists проверяет его наличие. obj — единственный параметр ReadState; функция возвращает результат команды без изменения. Её определение входит в копируемый код.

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

<a name="uo-getdead-3-заметить-изменение-за-полсекунды--класс-сценария"></a>
#### 3. Заметить изменение за полсекунды — класс сценария

**Параметры и ход выполнения:**

- Два вызова без аргументов читают self, UO.Wait(500) задаёт 500 миллисекунд. Сравниваются два снимка; промежуточные переходы могут быть пропущены. Бесконечного ожидания нет.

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
<a name="uo-getdead-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getdead-uogetdead--uogetdead"></a>
#### `UO.GetDead()` — `UO.GetDead()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDead]`](RU-Runtime-Helpers-1#helper-121f7cf3eb269d76).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](RU-Runtime-Helpers-2#helper-25b0ad81b2febc54).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
IsDeadState
```

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](RU-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="uo-getdead-uogetdeadvalue--uogetdeadany"></a>
#### `UO.GetDead(value)` — `UO.GetDead(Any)`

**Параметры:** `value` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDead]`](RU-Runtime-Helpers-1#helper-121f7cf3eb269d76).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](RU-Runtime-Helpers-8#helper-8711857b1baa1674).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
IsDeadState
```

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](RU-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getdex"></a>
## UO.GetDex

[Українська](UO-Topic-character#uo-getdex) · [Русский](RU-UO-Topic-character#uo-getdex) · [English](EN-UO-Topic-character#uo-getdex) · [Deutsch](DE-UO-Topic-character#uo-getdex) · [Français](FR-UO-Topic-character#uo-getdex) · [Italiano](IT-UO-Topic-character#uo-getdex) · [Español](ES-UO-Topic-character#uo-getdex) · [繁體中文](ZH-TW-UO-Topic-character#uo-getdex) · [日本語](JA-UO-Topic-character#uo-getdex) · [한국어](KO-UO-Topic-character#uo-getdex)

<a name="uo-getdex-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetDex();
int UO.GetDex(object? objID);
```

Читает текущую ловкость (Dexterity, DEX) персонажа.

<a name="uo-getdex-параметры"></a>
### Параметры

- `objID` — ObjID только в показанной форме с одним аргументом: serial персонажа числом, десятичной/0x hex-строкой, "self", "lasttarget" или именем AddObject. Выбирает объект, не graphic/type. Без аргумента читается текущий персонаж.

<a name="uo-getdex-возвращает"></a>
### Возвращает

int — текущие очки характеристики, 0..65535 в модели клиента; не процент, ID, навык, режим блокировки или bool. 0 также означает отсутствие/удаление персонажа или недоступный объект. Сравнивайте с числовым требованием, не == true. Это не предел характеристики и не гарантированное базовое значение без модификаторов.

<a name="uo-getdex-поведение"></a>
### Поведение

- Поддерживаются () для self и (ObjID) для явного объекта. Других необязательных аргументов нет.
- Читает Player.Dexterity, если Player существует и не уничтожен; иначе 0. Присутствующий мёртвый персонаж не является удалённым объектом. Характеристика не вычисляется из HP, маны или выносливости.
- GetStr/GetInt/GetDex принимают ObjID. Данные PlayerMobile доступны только для self; для другого serial — 0, даже для загруженного mobile. Чужая характеристика не подставляется и не угадывается.
- Invoke читает на игровом потоке с возможностью отменить ожидание скриптом. Не запрашивает status, не открывает target, не посылает пакет, не меняет характеристику и не добавляет задержку.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.
- C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool. `UO.Dex()`, `UO.Dexterity()`, `UO.GetDex()`, `UO.GetDexterity()`.
- ExecuteClientApiCompatibility.Arg сначала разрешает имя объекта, затем преобразует число. Неизвестная нечисловая строка вызывает ошибку преобразования, не прицел. double приводится к int, Array/void — к 0. Для выбора персонажа используйте корректный serial, не такие преобразования.

<a name="uo-getdex-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getdex-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetDex();
UO.Print("GetDex: " + Convert.ToString(result));
```

<a name="uo-getdex-1-прочитать-и-вывести-очки--прямой-скрипт"></a>
#### 1. Прочитать и вывести очки — прямой скрипт

**Параметры и ход выполнения:**

- value сохраняет числовой результат; Convert.ToString лишь форматирует его для журнала. Аргументов и действия персонажа нет.

```csharp
var value = UO.GetDex();
UO.Print("Dexterity: " + Convert.ToString(value));
```

<a name="uo-getdex-2-сравнить-два-снимка--функция-сценария"></a>
#### 2. Сравнить два снимка — функция сценария

**Параметры и ход выполнения:**

- before и after разделяет 1000 мс; UO.Wait добавлен в пример. change=after-before бывает положительным, нулевым или отрицательным. Сам по себе он не различает все промежуточные обновления и выход из мира.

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

<a name="uo-getdex-3-полная-функция-проверки-требования--класс-сценария"></a>
#### 3. Полная функция проверки требования — класс сценария

**Параметры и ход выполнения:**

- minimum=80 — пример требования, не предел клиента. AttributeAtLeast(minimum) отвергает отсутствующего персонажа, один раз читает характеристику и возвращает bool: true или false по условию >= minimum. Логическое значение даёт сравнение, не сама характеристика.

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

<a name="uo-getdex-4-выбрать-персонажа-по-serial-и-имени-объекта--прямой-скрипт"></a>
#### 4. Выбрать персонажа по serial и имени объекта — прямой скрипт

**Параметры и ход выполнения:**

- id — результат UO.Self(), не type. AddObject сохраняет ID под именем statSubject без прицела, поскольку второй аргумент указан. Оба вызова выбирают одного персонажа, но чтения не атомарны.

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
<a name="uo-getdex-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getdex-uogetdex--uogetdex"></a>
#### `UO.GetDex()` — `UO.GetDex()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDex]`](RU-Runtime-Helpers-A#helper-ab10d4cba05146e0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](RU-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Dexterity
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="uo-getdex-uogetdexobjid--uogetdexany"></a>
#### `UO.GetDex(objID)` — `UO.GetDex(Any)`

**Параметры:** `objID` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-8#helper-8f87827c430449b2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDexterity`](RU-Runtime-Helpers-1#helper-12bac4ff36dd5626): `bridge.GetDexterity(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](RU-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getdex": return new InjectionValue(arguments.Length > 0 ? bridge.GetDexterity(Arg(0)) : bridge.Dexterity);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getdexterity"></a>
## UO.GetDexterity

[Українська](UO-Topic-character#uo-getdexterity) · [Русский](RU-UO-Topic-character#uo-getdexterity) · [English](EN-UO-Topic-character#uo-getdexterity) · [Deutsch](DE-UO-Topic-character#uo-getdexterity) · [Français](FR-UO-Topic-character#uo-getdexterity) · [Italiano](IT-UO-Topic-character#uo-getdexterity) · [Español](ES-UO-Topic-character#uo-getdexterity) · [繁體中文](ZH-TW-UO-Topic-character#uo-getdexterity) · [日本語](JA-UO-Topic-character#uo-getdexterity) · [한국어](KO-UO-Topic-character#uo-getdexterity)

<a name="uo-getdexterity-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetDexterity();
```

Читает текущую ловкость (Dexterity, DEX) персонажа.

<a name="uo-getdexterity-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-getdexterity-возвращает"></a>
### Возвращает

int — текущие очки характеристики, 0..65535 в модели клиента; не процент, ID, навык, режим блокировки или bool. 0 также означает отсутствие/удаление персонажа или недоступный объект. Сравнивайте с числовым требованием, не == true. Это не предел характеристики и не гарантированное базовое значение без модификаторов.

<a name="uo-getdexterity-поведение"></a>
### Поведение

- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Читает Player.Dexterity, если Player существует и не уничтожен; иначе 0. Присутствующий мёртвый персонаж не является удалённым объектом. Характеристика не вычисляется из HP, маны или выносливости.
- GetStr/GetInt/GetDex принимают ObjID. Данные PlayerMobile доступны только для self; для другого serial — 0, даже для загруженного mobile. Чужая характеристика не подставляется и не угадывается.
- Invoke читает на игровом потоке с возможностью отменить ожидание скриптом. Не запрашивает status, не открывает target, не посылает пакет, не меняет характеристику и не добавляет задержку.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.
- C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool. `UO.Dex()`, `UO.Dexterity()`, `UO.GetDex()`, `UO.GetDexterity()`.

<a name="uo-getdexterity-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getdexterity-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetDexterity();
UO.Print("GetDexterity: " + Convert.ToString(result));
```

<a name="uo-getdexterity-1-прочитать-и-вывести-очки--прямой-скрипт"></a>
#### 1. Прочитать и вывести очки — прямой скрипт

**Параметры и ход выполнения:**

- value сохраняет числовой результат; Convert.ToString лишь форматирует его для журнала. Аргументов и действия персонажа нет.

```csharp
var value = UO.GetDexterity();
UO.Print("Dexterity: " + Convert.ToString(value));
```

<a name="uo-getdexterity-2-сравнить-два-снимка--функция-сценария"></a>
#### 2. Сравнить два снимка — функция сценария

**Параметры и ход выполнения:**

- before и after разделяет 1000 мс; UO.Wait добавлен в пример. change=after-before бывает положительным, нулевым или отрицательным. Сам по себе он не различает все промежуточные обновления и выход из мира.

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

<a name="uo-getdexterity-3-полная-функция-проверки-требования--класс-сценария"></a>
#### 3. Полная функция проверки требования — класс сценария

**Параметры и ход выполнения:**

- minimum=80 — пример требования, не предел клиента. AttributeAtLeast(minimum) отвергает отсутствующего персонажа, один раз читает характеристику и возвращает bool: true или false по условию >= minimum. Логическое значение даёт сравнение, не сама характеристика.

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
<a name="uo-getdexterity-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getdexterity-uogetdexterity--uogetdexterity"></a>
#### `UO.GetDexterity()` — `UO.GetDexterity()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDexterity]`](RU-Runtime-Helpers-8#helper-8cb3f404e4bef89a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](RU-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Dexterity
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getenergyresist"></a>
## UO.GetEnergyResist

[Українська](UO-Topic-character#uo-getenergyresist) · [Русский](RU-UO-Topic-character#uo-getenergyresist) · [English](EN-UO-Topic-character#uo-getenergyresist) · [Deutsch](DE-UO-Topic-character#uo-getenergyresist) · [Français](FR-UO-Topic-character#uo-getenergyresist) · [Italiano](IT-UO-Topic-character#uo-getenergyresist) · [Español](ES-UO-Topic-character#uo-getenergyresist) · [繁體中文](ZH-TW-UO-Topic-character#uo-getenergyresist) · [日本語](JA-UO-Topic-character#uo-getenergyresist) · [한국어](KO-UO-Topic-character#uo-getenergyresist)

<a name="uo-getenergyresist-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetEnergyResist();
```

Читает поле сопротивления текущего персонажа: энергия.

<a name="uo-getenergyresist-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-getenergyresist-возвращает"></a>
### Возвращает

int — знаковое значение статуса, -32768..32767 в модели клиента. Отрицательное значение сохраняется. 0 бывает реальным сопротивлением, отсутствием данных либо отсутствующим/уничтоженным Player; GetResist также даёт 0 для неизвестного селектора. Это не bool, ID, навык или предел сопротивления. 1 означает один пункт, а не успешное выполнение.

<a name="uo-getenergyresist-поведение"></a>
### Поведение

- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Чтение в игровом потоке берёт Player.EnergyResistance, если текущий Player существует и не уничтожен; иначе 0. Экипировка не перебирается, бонусы не пересчитываются, статус не запрашивается, ожидания обновления нет. Присутствующий призрак не равен уничтоженному Player.
- Стихийные поля приходят в расширенном CharacterStatus (0x11), type >= 4. Сама команда не проверяет эпоху сервера. Компактный/старый статус без этих полей оставляет предыдущий кэш; у нового Player исходно 0. Сопротивление яду не является флагом Poisoned; это также не навык Resisting Spells.
- CharacterStatus проверяет обязательное тело до изменения имени, здоровья и собственных характеристик, затем переводит каждое слово сопротивления в знаковый Int16. Обрезанное обязательное тело не меняет прежние данные. Необязательный хвост type 6 сохраняет прежние правила; команды сопротивлений не читают из него максимальные пределы.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.
- Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды. C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getenergyresist-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getenergyresist-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetEnergyResist();
UO.Print("GetEnergyResist: " + Convert.ToString(result));
```

<a name="uo-getenergyresist-1-вывести-сохранённое-значение--прямой-скрипт"></a>
#### 1. Вывести сохранённое значение — прямой скрипт

**Параметры и ход выполнения:**

- value хранит результат одного вызова. Convert.ToString форматирует число для журнала. Аргументов нет: читается свой персонаж.

```csharp
var value = UO.GetEnergyResist();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="uo-getenergyresist-2-сравнить-два-снимка--функция-сценария"></a>
#### 2. Сравнить два снимка — функция сценария

**Параметры и ход выполнения:**

- Между before и after стоит UO.Wait(500) миллисекунд; difference может быть отрицательной. Промежуточные обновления могут быть пропущены. Пауза относится к примеру, не к задержке API.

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

<a name="uo-getenergyresist-3-полная-функция-проверки-минимального-сопротивления--класс-сценария"></a>
#### 3. Полная функция проверки минимального сопротивления — класс сценария

**Параметры и ход выполнения:**

- minimum=50 — пример требования, не предел клиента. ResistanceAtLeast отвергает отсутствующий Player, читает одно значение и возвращает bool: true либо false по условию value >= minimum. Само сопротивление не bool. Функция полностью объявлена ниже.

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
<a name="uo-getenergyresist-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getenergyresist-uogetenergyresist--uogetenergyresist"></a>
#### `UO.GetEnergyResist()` — `UO.GetEnergyResist()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetEnergyResist]`](RU-Runtime-Helpers-0#helper-09d7118f6bce9dfb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](RU-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.EnergyResistance
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
