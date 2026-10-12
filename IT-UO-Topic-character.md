[Українська](UO-Topic-character) · [Русский](RU-UO-Topic-character) · [English](EN-UO-Topic-character) · [Deutsch](DE-UO-Topic-character) · [Français](FR-UO-Topic-character) · [Italiano](IT-UO-Topic-character) · [Español](ES-UO-Topic-character) · [繁體中文](ZH-TW-UO-Topic-character) · [日本語](JA-UO-Topic-character) · [한국어](KO-UO-Topic-character)

# Carattere

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Lo stato del tuo personaggio, caratteristiche, resistenze ed equipaggiamento. Per un'entità specifica, utilizzare un sovraccarico con serial se è nella scheda comando.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Identity | [UO.Self](IT-UO-Topic-character-Part-4#uo-self) · [UO.GetSerial](IT-UO-Topic-items#uo-getserial) · [UO.GetName](IT-UO-Topic-items#uo-getname) · [UO.GetTitle](IT-UO-Topic-character-Part-2#uo-gettitle) · [UO.GetSex](IT-UO-Topic-character-Part-2#uo-getsex) · [UO.GetRace](IT-UO-Topic-character-Part-2#uo-getrace) |
| Stats | [UO.HP](IT-UO-Topic-character-Part-2#uo-hp) · [UO.MaxHP](IT-UO-Topic-character-Part-3#uo-maxhp) · [UO.Mana](IT-UO-Topic-character-Part-3#uo-mana) · [UO.MaxMana](IT-UO-Topic-character-Part-3#uo-maxmana) · [UO.Stamina](IT-UO-Topic-character-Part-4#uo-stamina) · [UO.MaxStamina](IT-UO-Topic-character-Part-3#uo-maxstamina) · [UO.Str](IT-UO-Topic-character-Part-4#uo-str) · [UO.Dex](IT-UO-Topic-character#uo-dex) · [UO.Int](IT-UO-Topic-character-Part-2#uo-int) · [UO.Weight](IT-UO-Topic-character-Part-4#uo-weight) · [UO.MaxWeight](IT-UO-Topic-character-Part-3#uo-maxweight) · [UO.Luck](IT-UO-Topic-character-Part-3#uo-luck) · [UO.GetStatLockState](IT-UO-Topic-character-Part-2#uo-getstatlockstate) · [UO.SetStatLockState](IT-UO-Topic-character-Part-4#uo-setstatlockstate) |
| Status | [UO.Alive](IT-UO-Topic-character#uo-alive) · [UO.Dead](IT-UO-Topic-character#uo-dead) · [UO.Hidden](IT-UO-Topic-character-Part-2#uo-hidden) · [UO.Poisoned](IT-UO-Topic-character-Part-3#uo-poisoned) · [UO.Frozen](IT-UO-Topic-character#uo-frozen) · [UO.Paralyzed](IT-UO-Topic-character-Part-3#uo-paralyzed) · [UO.Flying](IT-UO-Topic-character#uo-flying) · [UO.WarMode](IT-UO-Topic-combat#uo-warmode) · [UO.IsYellowHits](IT-UO-Topic-character-Part-3#uo-isyellowhits) |
| Resists | [UO.PhysicalResist](IT-UO-Topic-character-Part-3#uo-physicalresist) · [UO.GetPhysicalResist](IT-UO-Topic-character-Part-2#uo-getphysicalresist) · [UO.ResistPhysical](IT-UO-Topic-character-Part-3#uo-resistphysical) · [UO.GetResistPhysical](IT-UO-Topic-character-Part-2#uo-getresistphysical) · [UO.FireResist](IT-UO-Topic-character#uo-fireresist) · [UO.GetFireResist](IT-UO-Topic-character#uo-getfireresist) · [UO.ResistFire](IT-UO-Topic-character-Part-3#uo-resistfire) · [UO.GetResistFire](IT-UO-Topic-character-Part-2#uo-getresistfire) · [UO.ColdResist](IT-UO-Topic-character#uo-coldresist) · [UO.GetColdResist](IT-UO-Topic-character#uo-getcoldresist) · [UO.ResistCold](IT-UO-Topic-character-Part-3#uo-resistcold) · [UO.GetResistCold](IT-UO-Topic-character-Part-2#uo-getresistcold) · [UO.PoisonResist](IT-UO-Topic-character-Part-3#uo-poisonresist) · [UO.GetPoisonResist](IT-UO-Topic-character-Part-2#uo-getpoisonresist) · [UO.ResistPoison](IT-UO-Topic-character-Part-4#uo-resistpoison) · [UO.GetResistPoison](IT-UO-Topic-character-Part-2#uo-getresistpoison) · [UO.EnergyResist](IT-UO-Topic-character#uo-energyresist) · [UO.GetEnergyResist](IT-UO-Topic-character#uo-getenergyresist) · [UO.ResistEnergy](IT-UO-Topic-character-Part-3#uo-resistenergy) · [UO.GetResistEnergy](IT-UO-Topic-character-Part-2#uo-getresistenergy) · [UO.GetResist](IT-UO-Topic-character-Part-2#uo-getresist) |
| Livelli di caratteri | [UO.ObjAtLayer](IT-UO-Topic-character-Part-3#uo-objatlayer) · [UO.ObjAtLayerEx](IT-UO-Topic-character-Part-3#uo-objatlayerex) · [UO.GetLayer](IT-UO-Topic-items#uo-getlayer) · [UO.GetEquipment](IT-UO-Topic-character#uo-getequipment) |
| Equipment | [UO.GetEquipment](IT-UO-Topic-character#uo-getequipment) · [UO.EquipItems](IT-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](IT-UO-Topic-character-Part-4#uo-unequipitems) · [UO.WearItem](IT-UO-Topic-character-Part-4#uo-wearitem) |
| Dress / Undress | [UO.SetDress](IT-UO-Topic-character-Part-4#uo-setdress) · [UO.Dress](IT-UO-Topic-character#uo-dress) · [UO.Undress](IT-UO-Topic-character-Part-4#uo-undress) · [UO.DressSavedSet](IT-UO-Topic-character#uo-dresssavedset) |
| Arm / Disarm | [UO.SetArm](IT-UO-Topic-character-Part-4#uo-setarm) · [UO.Arm](IT-UO-Topic-character#uo-arm) · [UO.Disarm](IT-UO-Topic-character#uo-disarm) |
| Mount / Dismount | [UO.Mount](IT-UO-Topic-character-Part-3#uo-mount) · [UO.Dismount](IT-UO-Topic-character#uo-dismount) |
| Paperdoll | [UO.UseSelfPaperdollScroll](IT-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [UO.UseOtherPaperdollScroll](IT-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Identità

[UO.Self](IT-UO-Topic-character-Part-4#uo-self) · [UO.CharacterTitle](IT-UO-Topic-character#uo-charactertitle) · [UO.CharName](IT-UO-Topic-character#uo-charname) · [UO.CharTitle](IT-UO-Topic-character#uo-chartitle) · [UO.GetRace](IT-UO-Topic-character-Part-2#uo-getrace) · [UO.GetSex](IT-UO-Topic-character-Part-2#uo-getsex) · [UO.Race](IT-UO-Topic-character-Part-3#uo-race) · [UO.Sex](IT-UO-Topic-character-Part-4#uo-sex) · [UO.IsFemale](IT-UO-Topic-character-Part-3#uo-isfemale) · [UO.GetTitle](IT-UO-Topic-character-Part-2#uo-gettitle)

### Statistiche

[UO.Armor](IT-UO-Topic-character#uo-armor) · [UO.GetArmor](IT-UO-Topic-character#uo-getarmor) · [UO.HP](IT-UO-Topic-character-Part-2#uo-hp) · [UO.GetHP](IT-UO-Topic-character#uo-gethp) · [UO.Life](IT-UO-Topic-character-Part-3#uo-life) · [UO.GetLife](IT-UO-Topic-character-Part-2#uo-getlife) · [UO.MaxHP](IT-UO-Topic-character-Part-3#uo-maxhp) · [UO.GetMaxHP](IT-UO-Topic-character-Part-2#uo-getmaxhp) · [UO.MaxLife](IT-UO-Topic-character-Part-3#uo-maxlife) · [UO.GetMaxLife](IT-UO-Topic-character-Part-2#uo-getmaxlife) · [UO.Mana](IT-UO-Topic-character-Part-3#uo-mana) · [UO.GetMana](IT-UO-Topic-character-Part-2#uo-getmana) · [UO.MaxMana](IT-UO-Topic-character-Part-3#uo-maxmana) · [UO.GetMaxMana](IT-UO-Topic-character-Part-2#uo-getmaxmana) · [UO.Stam](IT-UO-Topic-character-Part-4#uo-stam) · [UO.GetStam](IT-UO-Topic-character-Part-2#uo-getstam) · [UO.Stamina](IT-UO-Topic-character-Part-4#uo-stamina) · [UO.GetStamina](IT-UO-Topic-character-Part-2#uo-getstamina) · [UO.MaxStam](IT-UO-Topic-character-Part-3#uo-maxstam) · [UO.GetMaxStam](IT-UO-Topic-character-Part-2#uo-getmaxstam) · [UO.MaxStamina](IT-UO-Topic-character-Part-3#uo-maxstamina) · [UO.GetMaxStamina](IT-UO-Topic-character-Part-2#uo-getmaxstamina) · [UO.Str](IT-UO-Topic-character-Part-4#uo-str) · [UO.GetStr](IT-UO-Topic-character-Part-2#uo-getstr) · [UO.Strength](IT-UO-Topic-character-Part-4#uo-strength) · [UO.GetStrength](IT-UO-Topic-character-Part-2#uo-getstrength) · [UO.Dex](IT-UO-Topic-character#uo-dex) · [UO.GetDex](IT-UO-Topic-character#uo-getdex) · [UO.Dexterity](IT-UO-Topic-character#uo-dexterity) · [UO.GetDexterity](IT-UO-Topic-character#uo-getdexterity) · [UO.Int](IT-UO-Topic-character-Part-2#uo-int) · [UO.GetInt](IT-UO-Topic-character-Part-2#uo-getint) · [UO.Intelligence](IT-UO-Topic-character-Part-3#uo-intelligence) · [UO.GetIntelligence](IT-UO-Topic-character-Part-2#uo-getintelligence) · [UO.Weight](IT-UO-Topic-character-Part-4#uo-weight) · [UO.GetWeight](IT-UO-Topic-character-Part-2#uo-getweight) · [UO.MaxWeight](IT-UO-Topic-character-Part-3#uo-maxweight) · [UO.GetMaxWeight](IT-UO-Topic-character-Part-2#uo-getmaxweight) · [UO.Luck](IT-UO-Topic-character-Part-3#uo-luck) · [UO.GetLuck](IT-UO-Topic-character-Part-2#uo-getluck) · [UO.Gold](IT-UO-Topic-character-Part-2#uo-gold) · [UO.GetGold](IT-UO-Topic-character#uo-getgold) · [UO.GetStatLockState](IT-UO-Topic-character-Part-2#uo-getstatlockstate) · [UO.SetStatLockState](IT-UO-Topic-character-Part-4#uo-setstatlockstate) · [UO.SetStatState](IT-UO-Topic-character-Part-4#uo-setstatstate) · [UO.RequestStats](IT-UO-Topic-character-Part-3#uo-requeststats) · [UO.GetStatus](IT-UO-Topic-character-Part-2#uo-getstatus) · [UO.GetPlayerStatusText](IT-UO-Topic-character-Part-2#uo-getplayerstatustext) · [UO.LastStatus](IT-UO-Topic-character-Part-3#uo-laststatus) · [UO.LastStatusX](IT-UO-Topic-character-Part-3#uo-laststatusx) · [UO.LastStatusY](IT-UO-Topic-character-Part-3#uo-laststatusy) · [UO.GetARStatus](IT-UO-Topic-character#uo-getarstatus) · [UO.SetARStatus](IT-UO-Topic-character-Part-4#uo-setarstatus) · [UO.SetARExtParams](IT-UO-Topic-character-Part-4#uo-setarextparams)

### Stato

[UO.Alive](IT-UO-Topic-character#uo-alive) · [UO.GetAlive](IT-UO-Topic-character#uo-getalive) · [UO.IsAlive](IT-UO-Topic-character-Part-3#uo-isalive) · [UO.Dead](IT-UO-Topic-character#uo-dead) · [UO.GetDead](IT-UO-Topic-character#uo-getdead) · [UO.IsDead](IT-UO-Topic-character-Part-3#uo-isdead) · [UO.Hidden](IT-UO-Topic-character-Part-2#uo-hidden) · [UO.GetHidden](IT-UO-Topic-character-Part-2#uo-gethidden) · [UO.IsHidden](IT-UO-Topic-character-Part-3#uo-ishidden) · [UO.Poison](IT-UO-Topic-character-Part-3#uo-poison) · [UO.Poisoned](IT-UO-Topic-character-Part-3#uo-poisoned) · [UO.GetPoisoned](IT-UO-Topic-character-Part-2#uo-getpoisoned) · [UO.IsPoisoned](IT-UO-Topic-character-Part-3#uo-ispoisoned) · [UO.Frozen](IT-UO-Topic-character#uo-frozen) · [UO.GetFrozen](IT-UO-Topic-character#uo-getfrozen) · [UO.IsFrozen](IT-UO-Topic-character-Part-3#uo-isfrozen) · [UO.Paralyzed](IT-UO-Topic-character-Part-3#uo-paralyzed) · [UO.GetParalisa](IT-UO-Topic-character-Part-2#uo-getparalisa) · [UO.GetParalysed](IT-UO-Topic-character-Part-2#uo-getparalysed) · [UO.GetParalyzed](IT-UO-Topic-character-Part-2#uo-getparalyzed) · [UO.IsParalysed](IT-UO-Topic-character-Part-3#uo-isparalysed) · [UO.IsParalyzed](IT-UO-Topic-character-Part-3#uo-isparalyzed) · [UO.Flying](IT-UO-Topic-character#uo-flying) · [UO.GetFlying](IT-UO-Topic-character#uo-getflying) · [UO.IsFlying](IT-UO-Topic-character-Part-3#uo-isflying) · [UO.ToggleFly](IT-UO-Topic-character-Part-4#uo-togglefly) · [UO.GetYellowBar](IT-UO-Topic-character-Part-2#uo-getyellowbar) · [UO.IsYellowHits](IT-UO-Topic-character-Part-3#uo-isyellowhits) · [UO.TicksDead](IT-UO-Topic-character-Part-4#uo-ticksdead)

### Resiste

[UO.PhysicalResist](IT-UO-Topic-character-Part-3#uo-physicalresist) · [UO.GetPhysicalResist](IT-UO-Topic-character-Part-2#uo-getphysicalresist) · [UO.ResistPhysical](IT-UO-Topic-character-Part-3#uo-resistphysical) · [UO.GetResistPhysical](IT-UO-Topic-character-Part-2#uo-getresistphysical) · [UO.FireResist](IT-UO-Topic-character#uo-fireresist) · [UO.GetFireResist](IT-UO-Topic-character#uo-getfireresist) · [UO.ResistFire](IT-UO-Topic-character-Part-3#uo-resistfire) · [UO.GetResistFire](IT-UO-Topic-character-Part-2#uo-getresistfire) · [UO.ColdResist](IT-UO-Topic-character#uo-coldresist) · [UO.GetColdResist](IT-UO-Topic-character#uo-getcoldresist) · [UO.ResistCold](IT-UO-Topic-character-Part-3#uo-resistcold) · [UO.GetResistCold](IT-UO-Topic-character-Part-2#uo-getresistcold) · [UO.PoisonResist](IT-UO-Topic-character-Part-3#uo-poisonresist) · [UO.GetPoisonResist](IT-UO-Topic-character-Part-2#uo-getpoisonresist) · [UO.ResistPoison](IT-UO-Topic-character-Part-4#uo-resistpoison) · [UO.GetResistPoison](IT-UO-Topic-character-Part-2#uo-getresistpoison) · [UO.EnergyResist](IT-UO-Topic-character#uo-energyresist) · [UO.GetEnergyResist](IT-UO-Topic-character#uo-getenergyresist) · [UO.ResistEnergy](IT-UO-Topic-character-Part-3#uo-resistenergy) · [UO.GetResistEnergy](IT-UO-Topic-character-Part-2#uo-getresistenergy) · [UO.GetResist](IT-UO-Topic-character-Part-2#uo-getresist)

### Attrezzatura

[UO.GetEquipment](IT-UO-Topic-character#uo-getequipment) · [UO.ObjAtLayer](IT-UO-Topic-character-Part-3#uo-objatlayer) · [UO.ObjAtLayerEx](IT-UO-Topic-character-Part-3#uo-objatlayerex) · [UO.Equip](IT-UO-Topic-character#uo-equip) · [UO.EquipT](IT-UO-Topic-character#uo-equipt) · [UO.EquipItems](IT-UO-Topic-character#uo-equipitems) · [UO.Unequip](IT-UO-Topic-character-Part-4#uo-unequip) · [UO.UnequipItems](IT-UO-Topic-character-Part-4#uo-unequipitems) · [UO.WearItem](IT-UO-Topic-character-Part-4#uo-wearitem) · [UO.EquipLastWeapon](IT-UO-Topic-character#uo-equiplastweapon) · [UO.RemoveEarrings](IT-UO-Topic-character-Part-3#uo-removeearrings) · [UO.RemoveHat](IT-UO-Topic-character-Part-3#uo-removehat) · [UO.RemoveNeckless](IT-UO-Topic-character-Part-3#uo-removeneckless) · [UO.RemoveRing](IT-UO-Topic-character-Part-3#uo-removering)

### Dress / Undress

[UO.Dress](IT-UO-Topic-character#uo-dress) · [UO.Undress](IT-UO-Topic-character-Part-4#uo-undress) · [UO.SetDress](IT-UO-Topic-character-Part-4#uo-setdress) · [UO.UnsetDress](IT-UO-Topic-character-Part-4#uo-unsetdress) · [UO.DressSavedSet](IT-UO-Topic-character#uo-dresssavedset) · [UO.EquipDressSet](IT-UO-Topic-character#uo-equipdressset) · [UO.DressSpeed](IT-UO-Topic-character#uo-dressspeed) · [UO.SetDressSpeed](IT-UO-Topic-character-Part-4#uo-setdressspeed)

### Arm / Disarm

[UO.Arm](IT-UO-Topic-character#uo-arm) · [UO.Disarm](IT-UO-Topic-character#uo-disarm) · [UO.SetArm](IT-UO-Topic-character-Part-4#uo-setarm) · [UO.UnsetArm](IT-UO-Topic-character-Part-4#uo-unsetarm)

### Mount / Dismount

[UO.Mount](IT-UO-Topic-character-Part-3#uo-mount) · [UO.Dismount](IT-UO-Topic-character#uo-dismount)

### Bambola di carta

[UO.UseSelfPaperdollScroll](IT-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [UO.UseOtherPaperdollScroll](IT-UO-Topic-character-Part-4#uo-useotherpaperdollscroll)

### Livelli di caratteri

[Tutti i livelli: scopo, significati ed esempi](IT-UO-Topic-character-Part-3#uo-objatlayer). Il numero del livello, serial dell'oggetto equipaggiato e il suo graphic hanno valori diversi.

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.HP

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-character-Part-2#uo-hp)

```csharp
var value = UO.HP();
UO.Print("HP: " + Convert.ToString(value));
```

### UO.ObjAtLayer

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-character-Part-3#uo-objatlayer)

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

## Parti del riferimento

[1](IT-UO-Topic-character) · [2](IT-UO-Topic-character-Part-2) · [3](IT-UO-Topic-character-Part-3) · [4](IT-UO-Topic-character-Part-4)

## Riferimento completo dei comandi

---

<a name="uo-alive"></a>
## UO.Alive

[Українська](UO-Topic-character#uo-alive) · [Русский](RU-UO-Topic-character#uo-alive) · [English](EN-UO-Topic-character#uo-alive) · [Deutsch](DE-UO-Topic-character#uo-alive) · [Français](FR-UO-Topic-character#uo-alive) · [Italiano](IT-UO-Topic-character#uo-alive) · [Español](ES-UO-Topic-character#uo-alive) · [繁體中文](ZH-TW-UO-Topic-character#uo-alive) · [日本語](JA-UO-Topic-character#uo-alive) · [한국어](KO-UO-Topic-character#uo-alive)

<a name="uo-alive-firme-c"></a>
### Firme C#

```csharp
int UO.Alive();
int UO.Alive(object? arg0);
```

Verifica la presenza di un oggetto senza segno di morte.

<a name="uo-alive-parametri"></a>
### Parametri

- `value` — Oggetto opzionale nei moduli visualizzati: serial per numero/stringa esadecimale, self, lasttarget o nome registrato AddObject. Questo non è type. Senza discutere, leggi self. Il testo sconosciuto in alcuni moduli causa un errore di conversione; controlla il nome prima di chiamare.

<a name="uo-alive-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta), 0 (condizione non soddisfatta). Questo è un flag numerico: in C# controlla risultato != 0 o risultato == 0. Il confronto diretto di int con true/false e if (risultato) non è consentito. 1 - il positivo serial esiste e non è contrassegnato come morto. Il famoso elemento fornisce anche 1: questo non è il filtro mobile. Un oggetto morto/mancante dà 0.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-alive-comportamento"></a>
### Comportamento

- Legge il modello locale: non apre il target, non richiede lo stato, non cambia il flag e non invia il pacchetto. Un oggetto distrutto è considerato mancante anche prima che la voce venga cancellata dal dizionario.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.

<a name="uo-alive-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-alive-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Alive();
UO.Print("Alive: " + Convert.ToString(result));
```

<a name="uo-alive-1-controlla-il-tuo-stato---script-diretto"></a>
#### 1. Controlla il tuo stato - script diretto

**Parametri e flusso di esecuzione:**

- Le parentesi vuote leggono self. attivo salva il risultato una volta; true e false definiscono due rami. Print visualizza solo un messaggio di esempio.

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

<a name="uo-alive-2-oggetto-selezionato-e-funzione-completa-readstate---funzione-script"></a>
#### 2. Oggetto selezionato e funzione completa ReadState - funzione script

**Parametri e flusso di esecuzione:**

- lasttarget – oggetto precedentemente selezionato. Exists ne verifica la presenza. obj è l'unico parametro ReadState; la funzione restituisce il risultato del comando senza modifiche. La sua definizione è inclusa nel codice copiato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-alive-3-notare-un-cambiamento-in-mezzo-secondo-classe-di-script"></a>
#### 3. Notare un cambiamento in mezzo secondo: classe di script

**Parametri e flusso di esecuzione:**

- Due chiamate senza argomenti leggono self, UO.Wait(500) imposta 500 millisecondi. Vengono confrontate due immagini; le transizioni intermedie possono essere saltate. Non esiste un'attesa infinita.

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

---

<a name="uo-arm"></a>
## UO.Arm

[Українська](UO-Topic-character#uo-arm) · [Русский](RU-UO-Topic-character#uo-arm) · [English](EN-UO-Topic-character#uo-arm) · [Deutsch](DE-UO-Topic-character#uo-arm) · [Français](FR-UO-Topic-character#uo-arm) · [Italiano](IT-UO-Topic-character#uo-arm) · [Español](ES-UO-Topic-character#uo-arm) · [繁體中文](ZH-TW-UO-Topic-character#uo-arm) · [日本語](JA-UO-Topic-character#uo-arm) · [한국어](KO-UO-Topic-character#uo-arm)

<a name="uo-arm-firme-c"></a>
### Firme C#

```csharp
void UO.Arm(object? arg0);
```

Ripristina un set di armi e scudi con nome precedentemente salvato.

<a name="uo-arm-parametri"></a>
### Parametri

- `name` — Nome della stringa del set, ad esempio "viaggio" o "battaglia". I nomi non fanno distinzione tra maiuscole e minuscole. L'abbigliamento e i set di armi sono tenuti separatamente: in entrambi è consentito lo stesso nome. Questa non è una cosa ID o un nome file. Solo SetDress consente l'assenza di un nome: quindi viene registrato un set separato per DressSavedSet/EquipDressSet.

<a name="uo-arm-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; non assegnare il risultato né confrontarlo con true. Il salvataggio e l'eliminazione modificano la voce, non l'attrezzatura.

<a name="uo-arm-comportamento"></a>
### Comportamento

- Abbigliamento: strati 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Armi: solo 1 e 2. Capelli, barba, zaino, animale e banca non sono inclusi in questi set.
- Le cose specifiche serial già caricate vengono registrate nei propri livelli. Salvando nuovamente lo stesso nome si sostituisce la voce. Anche gli strati vuoti hanno senso: una volta ripristinati, il corrispondente strato occupato verrà rilasciato nel proprio zaino. Pertanto, un set completamente vuoto salvato rimuove gli elementi dai suoi livelli.
- Il set viene archiviato nello stato di runtime. La chiamata stessa non crea un file e non garantisce che il set verrà trasferito su un altro profilo o su un nuovo runtime. Innanzitutto, salva il set desiderato nel suo stato utilizzato. Il caricamento/salvataggio dello stato generale del client è un meccanismo separato.
- Una corrispondenza esatta tra il ID corrente e quello salvato viene saltata, senza essere utilizzata/rilanciata nuovamente. Un elemento mancante non viene sostituito da un type simile. Il fallimento di un'operazione non cancella quelle riuscite e non interferisce con i tentativi delle altre; Non esiste un rollback automatico. Hai bisogno di connessione e materiale caricato. Quando rimosso, viene utilizzato un vero zaino.
- UO.Set("equipfordress", 0) seleziona la richiesta di utilizzo dell'oggetto (modalità iniziale); valore diverso da zero: raccogli/equipaggia. Lo strato indossabile desiderato viene controllato in entrambe le modalità. Un capo già indossato non può essere cambiato con l'uso ripetuto. DressSpeed è valido dopo la richiesta accettata, il ritiro rispetta inoltre DropDelay.
- Dress e Arm restituiscono void anche in caso di guasto. Il messaggio che le richieste sono state accettate non significa conferma da parte del server. Per la continuazione dipendente dall'indossamento, controllare gli strati effettivi con aspettative limitate.
- [UO.SetDress](IT-UO-Topic-character-Part-4#uo-setdress) · [UO.Dress](IT-UO-Topic-character#uo-dress) · [UO.DressSavedSet](IT-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](IT-UO-Topic-character-Part-4#uo-setarm) · [UO.Arm](IT-UO-Topic-character#uo-arm) · [UO.DressSpeed](IT-UO-Topic-character#uo-dressspeed)

<a name="uo-arm-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-arm-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Arm");
UO.Arm("battle");
```

<a name="uo-arm-1-uso-diretto---script-diretto"></a>
#### 1. Uso diretto - script diretto

**Parametri e flusso di esecuzione:**

- Il set richiesto deve essere salvato in precedenza nello stesso stato di runtime. Non chiamare SetDress/SetArm subito prima di ogni ripristino: questo sovrascriverà la destinazione con gli elementi correnti.

```csharp
UO.Arm("battle");
```

<a name="uo-arm-2-nomi-e-modalità-query---funzione-script"></a>
#### 2. Nomi e modalità query - Funzione script

**Parametri e flusso di esecuzione:**

- Un equipfordress diverso da zero seleziona raccolta/equipaggiamento; 350 — millisecondi DressSpeed. Queste impostazioni rimangono in fase di esecuzione dopo l'esempio. La rimozione e l'indossamento vengono decisi dal server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    UO.Arm("battle");
    return null;
}
```

<a name="uo-arm-3-script-di-supporto-completo-classe-di-script"></a>
#### 3. Script di supporto completo: classe di script

**Parametri e flusso di esecuzione:**

- lasttarget — ID cose che dovrebbero essere incluse in un set precedentemente salvato. Lo strato di controllo 3 significa scarpe, 1 significa mano destra. AwaitSlot effettua controlli fino a 20 con una pausa di 100 ms e non ripete il comando. Ciò conferma solo l'elemento selezionato, non l'intero set.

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

---

<a name="uo-armor"></a>
## UO.Armor

[Українська](UO-Topic-character#uo-armor) · [Русский](RU-UO-Topic-character#uo-armor) · [English](EN-UO-Topic-character#uo-armor) · [Deutsch](DE-UO-Topic-character#uo-armor) · [Français](FR-UO-Topic-character#uo-armor) · [Italiano](IT-UO-Topic-character#uo-armor) · [Español](ES-UO-Topic-character#uo-armor) · [繁體中文](ZH-TW-UO-Topic-character#uo-armor) · [日本語](JA-UO-Topic-character#uo-armor) · [한국어](KO-UO-Topic-character#uo-armor)

<a name="uo-armor-firme-c"></a>
### Firme C#

```csharp
int UO.Armor();
```

Legge il campo di resistenza del personaggio attuale: armatura/resistenza fisica.

<a name="uo-armor-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-armor-valore-restituito"></a>
### Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

<a name="uo-armor-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.PhysicalResistance se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- PhysicalResistance - campo armatura/stato del server: il server classico può trasmettere il valore dell'armatura e le regole con resistenze possono trasmettere resistenza fisica. API non converte dall'uno all'altro e non calcola la percentuale di riduzione del danno. Armor e gli alias fisici leggono lo stesso campo.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- RegisterCharacterGetterAliases aggiunge funzioni senza argomenti mancanti e nomi in linea per il campo. I rami di compatibilità esistenti leggono lo stesso campo bridge. Il caso del nome non è importante; intrinseco senza parentesi viene riletto se non viene sovrascritto da una variabile.

<a name="uo-armor-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-armor-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Armor();
UO.Print("Armor: " + Convert.ToString(result));
```

<a name="uo-armor-1-stampa-valore-salvato---script-diretto"></a>
#### 1. Stampa valore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato di una chiamata. Convert.ToString formatta il numero per il registro. Non ci sono argomenti: puoi leggere il tuo personaggio.

```csharp
var value = UO.Armor();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="uo-armor-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- Tra prima e dopo ci sono UO.Wait(500) millisecondi; difference can be negative. Interim updates may be missed. La pausa si riferisce all'esempio, non al ritardo API.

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

<a name="uo-armor-3-funzione-completa-di-test-della-resistenza-minima---classe-di-script"></a>
#### 3. Funzione completa di test della resistenza minima - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=50 è un esempio di requisito, non di limite del cliente. ResistanceAtLeast rifiuta il Giocatore mancante, legge un valore e restituisce bool: true o false se valore >= minimo. La resistenza stessa non è bool. La funzione è completamente dichiarata di seguito.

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

---

<a name="uo-charname"></a>
## UO.CharName

[Українська](UO-Topic-character#uo-charname) · [Русский](RU-UO-Topic-character#uo-charname) · [English](EN-UO-Topic-character#uo-charname) · [Deutsch](DE-UO-Topic-character#uo-charname) · [Français](FR-UO-Topic-character#uo-charname) · [Italiano](IT-UO-Topic-character#uo-charname) · [Español](ES-UO-Topic-character#uo-charname) · [繁體中文](ZH-TW-UO-Topic-character#uo-charname) · [日本語](JA-UO-Topic-character#uo-charname) · [한국어](KO-UO-Topic-character#uo-charname)

<a name="uo-charname-firme-c"></a>
### Firme C#

```csharp
dynamic UO.CharName();
```

Legge il nome del personaggio.

<a name="uo-charname-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-charname-valore-restituito"></a>
### Valore restituito

string è un nome noto al cliente. Una stringa vuota indica un valore vuoto/sconosciuto o nessun oggetto. Questo non è serial o un percorso del profilo. Il nome/titolo del gioco non è tradotto dalla lingua IDE.

<a name="uo-charname-comportamento"></a>
### Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

<a name="uo-charname-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-charname-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.CharName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-charname-1-mostra-testo-dopo-il-login---script-diretto"></a>
#### 1. Mostra testo dopo il login - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono parametri: viene letto self.
- La stringa vuota viene gestita in modo esplicito; questo non è il testo "0".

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

<a name="uo-charname-2-aggiungi-testo-al-messaggio-di-registro---funzione-script"></a>
#### 2. Aggiungi testo al messaggio di registro - funzione script

**Parametri e flusso di esecuzione:**

- Il tuo carattere viene letto, il valore viene memorizzato come una linea.
- L'operatore + unisce le stringhe; Convert.ToString non è necessario per questo risultato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.CharName();
    UO.Print("Player имя: " + text);
    return null;
}
```

<a name="uo-charname-3-confronta-due-istantanee-classe-scenario"></a>
#### 3. Confronta due istantanee: classe scenario

**Parametri e flusso di esecuzione:**

- Entrambi i bandi si riferiscono a self; UO.Wait imposta la pausa 1000 ms.
- La differenza potrebbe significare aggiornare i dati o lasciare il mondo. L'esempio non modifica il nome o il titolo.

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

---

<a name="uo-chartitle"></a>
## UO.CharTitle

[Українська](UO-Topic-character#uo-chartitle) · [Русский](RU-UO-Topic-character#uo-chartitle) · [English](EN-UO-Topic-character#uo-chartitle) · [Deutsch](DE-UO-Topic-character#uo-chartitle) · [Français](FR-UO-Topic-character#uo-chartitle) · [Italiano](IT-UO-Topic-character#uo-chartitle) · [Español](ES-UO-Topic-character#uo-chartitle) · [繁體中文](ZH-TW-UO-Topic-character#uo-chartitle) · [日本語](JA-UO-Topic-character#uo-chartitle) · [한국어](KO-UO-Topic-character#uo-chartitle)

<a name="uo-chartitle-firme-c"></a>
### Firme C#

```csharp
dynamic UO.CharTitle();
```

Legge il titolo del personaggio.

<a name="uo-chartitle-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-chartitle-valore-restituito"></a>
### Valore restituito

string è un titolo noto al cliente. Una stringa vuota indica un valore vuoto/sconosciuto o nessun oggetto. Questo non è serial o un percorso del profilo. Il nome/titolo del gioco non è tradotto dalla lingua IDE.

<a name="uo-chartitle-comportamento"></a>
### Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

<a name="uo-chartitle-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-chartitle-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.CharTitle();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-chartitle-1-mostra-testo-dopo-il-login---script-diretto"></a>
#### 1. Mostra testo dopo il login - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono parametri: viene letto self.
- La stringa vuota viene gestita in modo esplicito; questo non è il testo "0".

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

<a name="uo-chartitle-2-aggiungi-testo-al-messaggio-di-registro---funzione-script"></a>
#### 2. Aggiungi testo al messaggio di registro - funzione script

**Parametri e flusso di esecuzione:**

- Il tuo carattere viene letto, il valore viene memorizzato come una linea.
- L'operatore + unisce le stringhe; Convert.ToString non è necessario per questo risultato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.CharTitle();
    UO.Print("Player титул: " + text);
    return null;
}
```

<a name="uo-chartitle-3-confronta-due-istantanee-classe-scenario"></a>
#### 3. Confronta due istantanee: classe scenario

**Parametri e flusso di esecuzione:**

- Entrambi i bandi si riferiscono a self; UO.Wait imposta la pausa 1000 ms.
- La differenza potrebbe significare aggiornare i dati o lasciare il mondo. L'esempio non modifica il nome o il titolo.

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

---

<a name="uo-charactertitle"></a>
## UO.CharacterTitle

[Українська](UO-Topic-character#uo-charactertitle) · [Русский](RU-UO-Topic-character#uo-charactertitle) · [English](EN-UO-Topic-character#uo-charactertitle) · [Deutsch](DE-UO-Topic-character#uo-charactertitle) · [Français](FR-UO-Topic-character#uo-charactertitle) · [Italiano](IT-UO-Topic-character#uo-charactertitle) · [Español](ES-UO-Topic-character#uo-charactertitle) · [繁體中文](ZH-TW-UO-Topic-character#uo-charactertitle) · [日本語](JA-UO-Topic-character#uo-charactertitle) · [한국어](KO-UO-Topic-character#uo-charactertitle)

<a name="uo-charactertitle-firme-c"></a>
### Firme C#

```csharp
string UO.CharacterTitle();
```

Legge il titolo del personaggio.

<a name="uo-charactertitle-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-charactertitle-valore-restituito"></a>
### Valore restituito

string è un titolo noto al cliente. Una stringa vuota indica un valore vuoto/sconosciuto o nessun oggetto. Questo non è serial o un percorso del profilo. Il nome/titolo del gioco non è tradotto dalla lingua IDE.

<a name="uo-charactertitle-comportamento"></a>
### Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

<a name="uo-charactertitle-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-charactertitle-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.CharacterTitle();
UO.Print("CharacterTitle: " + Convert.ToString(result));
```

<a name="uo-charactertitle-1-mostra-testo-dopo-il-login---script-diretto"></a>
#### 1. Mostra testo dopo il login - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono parametri: viene letto self.
- La stringa vuota viene gestita in modo esplicito; questo non è il testo "0".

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

<a name="uo-charactertitle-2-aggiungi-testo-al-messaggio-di-registro---funzione-script"></a>
#### 2. Aggiungi testo al messaggio di registro - funzione script

**Parametri e flusso di esecuzione:**

- Il tuo carattere viene letto, il valore viene memorizzato come una linea.
- L'operatore + unisce le stringhe; Convert.ToString non è necessario per questo risultato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.CharacterTitle();
    UO.Print("Player титул: " + text);
    return null;
}
```

<a name="uo-charactertitle-3-confronta-due-istantanee-classe-scenario"></a>
#### 3. Confronta due istantanee: classe scenario

**Parametri e flusso di esecuzione:**

- Entrambi i bandi si riferiscono a self; UO.Wait imposta la pausa 1000 ms.
- La differenza potrebbe significare aggiornare i dati o lasciare il mondo. L'esempio non modifica il nome o il titolo.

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

---

<a name="uo-coldresist"></a>
## UO.ColdResist

[Українська](UO-Topic-character#uo-coldresist) · [Русский](RU-UO-Topic-character#uo-coldresist) · [English](EN-UO-Topic-character#uo-coldresist) · [Deutsch](DE-UO-Topic-character#uo-coldresist) · [Français](FR-UO-Topic-character#uo-coldresist) · [Italiano](IT-UO-Topic-character#uo-coldresist) · [Español](ES-UO-Topic-character#uo-coldresist) · [繁體中文](ZH-TW-UO-Topic-character#uo-coldresist) · [日本語](JA-UO-Topic-character#uo-coldresist) · [한국어](KO-UO-Topic-character#uo-coldresist)

<a name="uo-coldresist-firme-c"></a>
### Firme C#

```csharp
int UO.ColdResist();
```

Legge il campo di resistenza del personaggio attuale: freddo.

<a name="uo-coldresist-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-coldresist-valore-restituito"></a>
### Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

<a name="uo-coldresist-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.ColdResistance se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- I campi elementari sono estesi CharacterStatus (0x11), type >= 4. Il comando stesso non controlla l'epoca del server. Lo stato compatto/vecchio senza questi campi lascia la cache precedente; Il nuovo Giocatore è inizialmente 0. La Resistenza al Veleno non è una bandiera Poisoned; Inoltre non è un'abilità di resistenza agli incantesimi.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- RegisterCharacterGetterAliases aggiunge funzioni senza argomenti mancanti e nomi in linea per il campo. I rami di compatibilità esistenti leggono lo stesso campo bridge. Il caso del nome non è importante; intrinseco senza parentesi viene riletto se non viene sovrascritto da una variabile.

<a name="uo-coldresist-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-coldresist-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.ColdResist();
UO.Print("ColdResist: " + Convert.ToString(result));
```

<a name="uo-coldresist-1-stampa-valore-salvato---script-diretto"></a>
#### 1. Stampa valore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato di una chiamata. Convert.ToString formatta il numero per il registro. Non ci sono argomenti: puoi leggere il tuo personaggio.

```csharp
var value = UO.ColdResist();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="uo-coldresist-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- Tra prima e dopo ci sono UO.Wait(500) millisecondi; difference can be negative. Interim updates may be missed. La pausa si riferisce all'esempio, non al ritardo API.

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

<a name="uo-coldresist-3-funzione-completa-di-test-della-resistenza-minima---classe-di-script"></a>
#### 3. Funzione completa di test della resistenza minima - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=50 è un esempio di requisito, non di limite del cliente. ResistanceAtLeast rifiuta il Giocatore mancante, legge un valore e restituisce bool: true o false se valore >= minimo. La resistenza stessa non è bool. La funzione è completamente dichiarata di seguito.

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

---

<a name="uo-dead"></a>
## UO.Dead

[Українська](UO-Topic-character#uo-dead) · [Русский](RU-UO-Topic-character#uo-dead) · [English](EN-UO-Topic-character#uo-dead) · [Deutsch](DE-UO-Topic-character#uo-dead) · [Français](FR-UO-Topic-character#uo-dead) · [Italiano](IT-UO-Topic-character#uo-dead) · [Español](ES-UO-Topic-character#uo-dead) · [繁體中文](ZH-TW-UO-Topic-character#uo-dead) · [日本語](JA-UO-Topic-character#uo-dead) · [한국어](KO-UO-Topic-character#uo-dead)

<a name="uo-dead-firme-c"></a>
### Firme C#

```csharp
int UO.Dead();
int UO.Dead(object? arg0);
```

Controlla la morte del personaggio.

<a name="uo-dead-parametri"></a>
### Parametri

- `id` — Oggetto opzionale nei moduli visualizzati: serial per numero/stringa esadecimale, self, lasttarget o nome registrato AddObject. Questo non è type. Senza discutere, leggi self. Il testo sconosciuto in alcuni moduli causa un errore di conversione; controlla il nome prima di chiamare.

<a name="uo-dead-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta), 0 (condizione non soddisfatta). Questo è un flag numerico: in C# controlla risultato != 0 o risultato == 0. Il confronto diretto di int con true/false e if (risultato) non è consentito. 1 - mobile ha IsDead, 0 non ha segno o mobile è assente. HP=0 di per sé non significa morte.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-dead-comportamento"></a>
### Comportamento

- Legge il modello locale: non apre il target, non richiede lo stato, non cambia il flag e non invia il pacchetto. Un oggetto distrutto è considerato mancante anche prima che la voce venga cancellata dal dizionario.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.

<a name="uo-dead-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-dead-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Dead();
UO.Print("Dead: " + Convert.ToString(result));
```

<a name="uo-dead-1-controlla-il-tuo-stato---script-diretto"></a>
#### 1. Controlla il tuo stato - script diretto

**Parametri e flusso di esecuzione:**

- Le parentesi vuote leggono self. attivo salva il risultato una volta; true e false definiscono due rami. Print visualizza solo un messaggio di esempio.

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

<a name="uo-dead-2-oggetto-selezionato-e-funzione-completa-readstate---funzione-script"></a>
#### 2. Oggetto selezionato e funzione completa ReadState - funzione script

**Parametri e flusso di esecuzione:**

- lasttarget – oggetto precedentemente selezionato. Exists ne verifica la presenza. obj è l'unico parametro ReadState; la funzione restituisce il risultato del comando senza modifiche. La sua definizione è inclusa nel codice copiato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-dead-3-notare-un-cambiamento-in-mezzo-secondo-classe-di-script"></a>
#### 3. Notare un cambiamento in mezzo secondo: classe di script

**Parametri e flusso di esecuzione:**

- Due chiamate senza argomenti leggono self, UO.Wait(500) imposta 500 millisecondi. Vengono confrontate due immagini; le transizioni intermedie possono essere saltate. Non esiste un'attesa infinita.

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

---

<a name="uo-dex"></a>
## UO.Dex

[Українська](UO-Topic-character#uo-dex) · [Русский](RU-UO-Topic-character#uo-dex) · [English](EN-UO-Topic-character#uo-dex) · [Deutsch](DE-UO-Topic-character#uo-dex) · [Français](FR-UO-Topic-character#uo-dex) · [Italiano](IT-UO-Topic-character#uo-dex) · [Español](ES-UO-Topic-character#uo-dex) · [繁體中文](ZH-TW-UO-Topic-character#uo-dex) · [日本語](JA-UO-Topic-character#uo-dex) · [한국어](KO-UO-Topic-character#uo-dex)

<a name="uo-dex-firme-c"></a>
### Firme C#

```csharp
int UO.Dex();
```

Legge l'agilità attuale (Dexterity, DEX) del personaggio.

<a name="uo-dex-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-dex-valore-restituito"></a>
### Valore restituito

int — punti statistici attuali, 0..65535 nel modello client; non percentuale, ID, abilità, modalità di blocco o bool. 0 significa anche carattere mancante/cancellato o oggetto inaccessibile. Confrontare con il requisito numerico, non == true. Questo non è un limite statistico o un valore base garantito senza modificatori.

<a name="uo-dex-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- Legge Player.Dexterity se Player esiste e non è stato distrutto; altrimenti 0. Un personaggio morto presente non è un oggetto rimosso. La statistica non viene calcolata da HP, mana o resistenza.
- GetStr/GetInt/GetDex accetta ObjID. I dati PlayerMobile sono disponibili solo per self; per un altro serial - 0, anche per mobile caricato. Le caratteristiche di qualcun altro non vengono sostituite o indovinate.
- Invoca letture sul flusso di gioco con la possibilità di annullare l'attesa tramite script. Non interroga lo stato, non apre il target, non invia un pacchetto, non cambia le caratteristiche e non aggiunge ritardo.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- Nomi caratteristici equivalenti con UO. e senza di essa, non fa distinzione tra maiuscole e minuscole: `Dex Dexterity GetDex GetDexterity`.

<a name="uo-dex-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-dex-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Dex();
UO.Print("Dex: " + Convert.ToString(result));
```

<a name="uo-dex-1-leggere-e-visualizzare-punti---script-diretto"></a>
#### 1. Leggere e visualizzare punti - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato numerico; Convert.ToString lo formatta semplicemente per la rivista. Non ci sono argomenti o azioni dei personaggi.

```csharp
var value = UO.Dex();
UO.Print("Dexterity: " + Convert.ToString(value));
```

<a name="uo-dex-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- prima e dopo 1000 ms separati; UO.Wait aggiunto all'esempio. change=after-before può essere positivo, zero o negativo. Di per sé, non distingue tra tutti gli aggiornamenti intermedi e l'uscita dal mondo.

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

<a name="uo-dex-3-funzione-di-convalida-dei-requisiti-completa---classe-di-script"></a>
#### 3. Funzione di convalida dei requisiti completa - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=80 è un esempio di requisito, non di limite del cliente. AttributeAtLeast(minimo) rifiuta il carattere mancante, legge la caratteristica una volta e restituisce bool: true o false se >= minimo. Il significato logico è dato dal confronto, non dalla caratteristica stessa.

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

---

<a name="uo-dexterity"></a>
## UO.Dexterity

[Українська](UO-Topic-character#uo-dexterity) · [Русский](RU-UO-Topic-character#uo-dexterity) · [English](EN-UO-Topic-character#uo-dexterity) · [Deutsch](DE-UO-Topic-character#uo-dexterity) · [Français](FR-UO-Topic-character#uo-dexterity) · [Italiano](IT-UO-Topic-character#uo-dexterity) · [Español](ES-UO-Topic-character#uo-dexterity) · [繁體中文](ZH-TW-UO-Topic-character#uo-dexterity) · [日本語](JA-UO-Topic-character#uo-dexterity) · [한국어](KO-UO-Topic-character#uo-dexterity)

<a name="uo-dexterity-firme-c"></a>
### Firme C#

```csharp
int UO.Dexterity();
```

Legge l'agilità attuale (Dexterity, DEX) del personaggio.

<a name="uo-dexterity-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-dexterity-valore-restituito"></a>
### Valore restituito

int — punti statistici attuali, 0..65535 nel modello client; non percentuale, ID, abilità, modalità di blocco o bool. 0 significa anche carattere mancante/cancellato o oggetto inaccessibile. Confrontare con il requisito numerico, non == true. Questo non è un limite statistico o un valore base garantito senza modificatori.

<a name="uo-dexterity-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- Legge Player.Dexterity se Player esiste e non è stato distrutto; altrimenti 0. Un personaggio morto presente non è un oggetto rimosso. La statistica non viene calcolata da HP, mana o resistenza.
- GetStr/GetInt/GetDex accetta ObjID. I dati PlayerMobile sono disponibili solo per self; per un altro serial - 0, anche per mobile caricato. Le caratteristiche di qualcun altro non vengono sostituite o indovinate.
- Invoca letture sul flusso di gioco con la possibilità di annullare l'attesa tramite script. Non interroga lo stato, non apre il target, non invia un pacchetto, non cambia le caratteristiche e non aggiunge ritardo.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- Nomi caratteristici equivalenti con UO. e senza di essa, non fa distinzione tra maiuscole e minuscole: `Dex Dexterity GetDex GetDexterity`.

<a name="uo-dexterity-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-dexterity-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Dexterity();
UO.Print("Dexterity: " + Convert.ToString(result));
```

<a name="uo-dexterity-1-leggere-e-visualizzare-punti---script-diretto"></a>
#### 1. Leggere e visualizzare punti - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato numerico; Convert.ToString lo formatta semplicemente per la rivista. Non ci sono argomenti o azioni dei personaggi.

```csharp
var value = UO.Dexterity();
UO.Print("Dexterity: " + Convert.ToString(value));
```

<a name="uo-dexterity-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- prima e dopo 1000 ms separati; UO.Wait aggiunto all'esempio. change=after-before può essere positivo, zero o negativo. Di per sé, non distingue tra tutti gli aggiornamenti intermedi e l'uscita dal mondo.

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

<a name="uo-dexterity-3-funzione-di-convalida-dei-requisiti-completa---classe-di-script"></a>
#### 3. Funzione di convalida dei requisiti completa - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=80 è un esempio di requisito, non di limite del cliente. AttributeAtLeast(minimo) rifiuta il carattere mancante, legge la caratteristica una volta e restituisce bool: true o false se >= minimo. Il significato logico è dato dal confronto, non dalla caratteristica stessa.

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

---

<a name="uo-disarm"></a>
## UO.Disarm

[Українська](UO-Topic-character#uo-disarm) · [Русский](RU-UO-Topic-character#uo-disarm) · [English](EN-UO-Topic-character#uo-disarm) · [Deutsch](DE-UO-Topic-character#uo-disarm) · [Français](FR-UO-Topic-character#uo-disarm) · [Italiano](IT-UO-Topic-character#uo-disarm) · [Español](ES-UO-Topic-character#uo-disarm) · [繁體中文](ZH-TW-UO-Topic-character#uo-disarm) · [日本語](JA-UO-Topic-character#uo-disarm) · [한국어](KO-UO-Topic-character#uo-disarm)

<a name="uo-disarm-firme-c"></a>
### Firme C#

```csharp
int UO.Disarm();
```

Rimuove armi e scudi dalle mani: livelli 1 e 2. Non influisce sugli indumenti.

<a name="uo-disarm-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-disarm-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta) - operazione locale accettata, 0 (condizione non soddisfatta) - rifiuto. Questa non è una conferma del server, né ID, né una quantità. Il server potrebbe fallire in seguito; controllare l'attrezzatura effettiva dopo aver risposto.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-disarm-comportamento"></a>
### Comportamento

- Sono necessari elementi caricati e trascinamento a mano libera. Una volta rimosso, è necessario lo zaino vero e proprio self: il GrabBag di riserva non viene utilizzato. Gli articoli sconosciuti, distrutti e non idonei vengono rifiutati. Gli oggetti di altre persone non possono essere rimossi tramite UnequipItems. Un insieme non è una transazione atomica.
- EquipItems/UnequipItems applica DressSpeed dopo l'operazione accettata prima dell'elemento successivo; Disarm/Undress - dopo ogni livello occupato. Il ritiro rispetta inoltre DropDelay quando il trasporto viene accettato. Le stesse impostazioni degli altri runtime non cambiano; l'accelerazione non prevale sulle limitazioni del server.
- Un modulo di chiamata errato, un nome di livello sconosciuto o un valore non convertibile in un numero possono causare un errore di script anziché 0. L'istantanea dell'attrezzatura contiene solo i dati che sono già stati caricati. Nell'assistente, ChangeAndConfirm layer=1 è la mano destra: per altro, passa il suo layer reale.
- Per un array, 1 significa che tutte le operazioni elencate sono accettate; in caso di eventuale rifiuto viene restituito 0. Gli elementi rimanenti vengono ancora elaborati, non è previsto alcun rollback. Un array vuoto produce 1 senza alcuna azione. Disarm/Undress dà 1 anche quando i layer richiesti sono già vuoti; il fallimento parziale dà 0.
- [UO.EquipItems](IT-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](IT-UO-Topic-character-Part-4#uo-unequipitems) · [UO.DressSpeed](IT-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](IT-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](IT-UO-Topic-character-Part-3#uo-objatlayerex)

<a name="uo-disarm-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-disarm-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Disarm();
UO.Print("Disarm: " + Convert.ToString(result));
```

<a name="uo-disarm-1-disarm---un-elemento-o-livello-selezionato---script-diretto"></a>
#### 1. Disarm - Un elemento o livello selezionato - script diretto

**Parametri e flusso di esecuzione:**

- Per prima cosa, seleziona l'oggetto appropriato nel gioco: lasttarget - è ID. Nell'esempio Equip/WearItem, il livello 1 richiede un'arma secondaria. Unequip(1) rimuove la mano destra; Disarm/Undress funzionano con i propri livelli fissi. Non ci sono replay automatici dopo un rifiuto.

```csharp
return UO.Disarm();
```

<a name="uo-disarm-2-disarm---due-elementi-e-salvato-id---funzione-script"></a>
#### 2. Disarm - Due elementi e salvato ID - funzione script

**Parametri e flusso di esecuzione:**

- Per equipaggiarlo, 0x0F5E è un esempio di spada, 0x1B76 è un esempio di scudo. FindType li cerca tra gli oggetti caricati nello zaino, ASC converte l'esadecimale restituito-ID. Per la rimozione vengono letti i propri livelli attuali. Se l'elemento richiesto non è disponibile, lo script termina. L'array memorizza due ID; Ogni elemento viene trasferito interamente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-disarm-3-disarm---funzione-completa-con-attesa-limitata---classe-script"></a>
#### 3. Disarm - Funzione completa con attesa limitata - classe script

**Parametri e flusso di esecuzione:**

- ChangeAndConfirm esegue il comando una volta. Quindi controlla lo stato attuale fino a 20 volte con una pausa di 100 ms. 1 - il controllo ha rilevato lo stato previsto, 0 - errore o attesa scaduta. Questo è il risultato del nostro helper, non un nuovo comando integrato. Anche richiamare l'operazione stessa potrebbe richiedere del tempo.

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

---

<a name="uo-dismount"></a>
## UO.Dismount

[Українська](UO-Topic-character#uo-dismount) · [Русский](RU-UO-Topic-character#uo-dismount) · [English](EN-UO-Topic-character#uo-dismount) · [Deutsch](DE-UO-Topic-character#uo-dismount) · [Français](FR-UO-Topic-character#uo-dismount) · [Italiano](IT-UO-Topic-character#uo-dismount) · [Español](ES-UO-Topic-character#uo-dismount) · [繁體中文](ZH-TW-UO-Topic-character#uo-dismount) · [日本語](JA-UO-Topic-character#uo-dismount) · [한국어](KO-UO-Topic-character#uo-dismount)

<a name="uo-dismount-firme-c"></a>
### Firme C#

```csharp
void UO.Dismount();
```

Richiede lo smontaggio se il personaggio è attualmente montato.

<a name="uo-dismount-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-dismount-valore-restituito"></a>
### Valore restituito

void - nessun valore restituito. Chiama come una linea separata, non confrontare il risultato con 1/true. Controlla il livello 25 dopo che il server ha risposto.

<a name="uo-dismount-comportamento"></a>
### Comportamento

- Il comando invia una richiesta per utilizzare l'oggetto protocollo UO (0x06), senza emulazione del mouse. Ignora il comune gestore double-click dell'interfaccia: in modalità guerra, la richiesta non viene sostituita da un attacco.
- Lo stato della montatura viene letto dal layer 25. Cambia dopo i dati del server; il rientro dal comando non conferma il completamento dell'atterraggio/discesa.
- Le richieste ripetute di montaggio/smontaggio vengono temporaneamente unite: nessuna nuova richiesta viene inviata finché non sono trascorsi un cambio di livello, un cambio di carattere o 5 secondi. Ciò protegge dalla duplicazione tra gli script.
- Se il personaggio è assente, fuori gioco o per un personaggio morto, la richiesta non viene inviata. Le regole finali per proprietà, disponibilità e posti a sedere sono determinate dal server.
- Se il livello 25 è vuoto, non viene visualizzato alcun messaggio e paperdoll non si apre. Una barca di servizio con graphic 0x3E96 non conta come una normale cavalcatura per quella squadra.
- UO.Exec("dismount") chiama lo stesso gestore e utilizza la stessa protezione da replay. Non è possibile passare parametri nella riga di smontaggio: un argomento aggiuntivo causa un errore e non invia la richiesta.

<a name="uo-dismount-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-dismount-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Dismount");
UO.Dismount();
```

<a name="uo-dismount-1-richiedi-smontaggio---script-diretto"></a>
#### 1. Richiedi smontaggio - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono parametri. Non esiste nemmeno un valore restituito.

```csharp
UO.Dismount();
```

<a name="uo-dismount-2-verifica-la-presenza-dellelemento-montato-prima-della-richiesta---funzione-script"></a>
#### 2. Verifica la presenza dell'elemento montato prima della richiesta - funzione script

**Parametri e flusso di esecuzione:**

- cavalcato — ID dell'elemento del livello, non il bersaglio per chiamare nuovamente Mount. Dismount accetta zero argomenti.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-dismount-3-completa-la-funzione-di-attesa-del-livello-vuoto---classe-di-script"></a>
#### 3. Completa la funzione di attesa del livello vuoto - Classe di script

**Parametri e flusso di esecuzione:**

- L'helper restituisce true se il livello è già vuoto o è diventato vuoto entro le aspettative. Non invia più di una richiesta.
- Questo è un controllo dello stato del client dopo la risposta del server, non del valore restituito di UO.Dismount.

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

---

<a name="uo-dress"></a>
## UO.Dress

[Українська](UO-Topic-character#uo-dress) · [Русский](RU-UO-Topic-character#uo-dress) · [English](EN-UO-Topic-character#uo-dress) · [Deutsch](DE-UO-Topic-character#uo-dress) · [Français](FR-UO-Topic-character#uo-dress) · [Italiano](IT-UO-Topic-character#uo-dress) · [Español](ES-UO-Topic-character#uo-dress) · [繁體中文](ZH-TW-UO-Topic-character#uo-dress) · [日本語](JA-UO-Topic-character#uo-dress) · [한국어](KO-UO-Topic-character#uo-dress)

<a name="uo-dress-firme-c"></a>
### Firme C#

```csharp
void UO.Dress(object? arg0);
```

Ripristina un set di vestiti con nome salvato in precedenza.

<a name="uo-dress-parametri"></a>
### Parametri

- `name` — Nome della stringa del set, ad esempio "viaggio" o "battaglia". I nomi non fanno distinzione tra maiuscole e minuscole. L'abbigliamento e i set di armi sono tenuti separatamente: in entrambi è consentito lo stesso nome. Questa non è una cosa ID o un nome file. Solo SetDress consente l'assenza di un nome: quindi viene registrato un set separato per DressSavedSet/EquipDressSet.

<a name="uo-dress-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; non assegnare il risultato né confrontarlo con true. Il salvataggio e l'eliminazione modificano la voce, non l'attrezzatura.

<a name="uo-dress-comportamento"></a>
### Comportamento

- Abbigliamento: strati 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Armi: solo 1 e 2. Capelli, barba, zaino, animale e banca non sono inclusi in questi set.
- Le cose specifiche serial già caricate vengono registrate nei propri livelli. Salvando nuovamente lo stesso nome si sostituisce la voce. Anche gli strati vuoti hanno senso: una volta ripristinati, il corrispondente strato occupato verrà rilasciato nel proprio zaino. Pertanto, un set completamente vuoto salvato rimuove gli elementi dai suoi livelli.
- Il set viene archiviato nello stato di runtime. La chiamata stessa non crea un file e non garantisce che il set verrà trasferito su un altro profilo o su un nuovo runtime. Innanzitutto, salva il set desiderato nel suo stato utilizzato. Il caricamento/salvataggio dello stato generale del client è un meccanismo separato.
- Una corrispondenza esatta tra il ID corrente e quello salvato viene saltata, senza essere utilizzata/rilanciata nuovamente. Un elemento mancante non viene sostituito da un type simile. Il fallimento di un'operazione non cancella quelle riuscite e non interferisce con i tentativi delle altre; Non esiste un rollback automatico. Hai bisogno di connessione e materiale caricato. Quando rimosso, viene utilizzato un vero zaino.
- UO.Set("equipfordress", 0) seleziona la richiesta di utilizzo dell'oggetto (modalità iniziale); valore diverso da zero: raccogli/equipaggia. Lo strato indossabile desiderato viene controllato in entrambe le modalità. Un capo già indossato non può essere cambiato con l'uso ripetuto. DressSpeed è valido dopo la richiesta accettata, il ritiro rispetta inoltre DropDelay.
- Dress e Arm restituiscono void anche in caso di guasto. Il messaggio che le richieste sono state accettate non significa conferma da parte del server. Per la continuazione dipendente dall'indossamento, controllare gli strati effettivi con aspettative limitate.
- [UO.SetDress](IT-UO-Topic-character-Part-4#uo-setdress) · [UO.Dress](IT-UO-Topic-character#uo-dress) · [UO.DressSavedSet](IT-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](IT-UO-Topic-character-Part-4#uo-setarm) · [UO.Arm](IT-UO-Topic-character#uo-arm) · [UO.DressSpeed](IT-UO-Topic-character#uo-dressspeed)

<a name="uo-dress-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-dress-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Dress");
UO.Dress("travel");
```

<a name="uo-dress-1-uso-diretto---script-diretto"></a>
#### 1. Uso diretto - script diretto

**Parametri e flusso di esecuzione:**

- Il set richiesto deve essere salvato in precedenza nello stesso stato di runtime. Non chiamare SetDress/SetArm subito prima di ogni ripristino: questo sovrascriverà la destinazione con gli elementi correnti.

```csharp
UO.Dress("travel");
```

<a name="uo-dress-2-nomi-e-modalità-query---funzione-script"></a>
#### 2. Nomi e modalità query - Funzione script

**Parametri e flusso di esecuzione:**

- Un equipfordress diverso da zero seleziona raccolta/equipaggiamento; 350 — millisecondi DressSpeed. Queste impostazioni rimangono in fase di esecuzione dopo l'esempio. La rimozione e l'indossamento vengono decisi dal server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    UO.Dress("travel");
    return null;
}
```

<a name="uo-dress-3-script-di-supporto-completo-classe-di-script"></a>
#### 3. Script di supporto completo: classe di script

**Parametri e flusso di esecuzione:**

- lasttarget — ID cose che dovrebbero essere incluse in un set precedentemente salvato. Lo strato di controllo 3 significa scarpe, 1 significa mano destra. AwaitSlot effettua controlli fino a 20 con una pausa di 100 ms e non ripete il comando. Ciò conferma solo l'elemento selezionato, non l'intero set.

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

---

<a name="uo-dresssavedset"></a>
## UO.DressSavedSet

[Українська](UO-Topic-character#uo-dresssavedset) · [Русский](RU-UO-Topic-character#uo-dresssavedset) · [English](EN-UO-Topic-character#uo-dresssavedset) · [Deutsch](DE-UO-Topic-character#uo-dresssavedset) · [Français](FR-UO-Topic-character#uo-dresssavedset) · [Italiano](IT-UO-Topic-character#uo-dresssavedset) · [Español](ES-UO-Topic-character#uo-dresssavedset) · [繁體中文](ZH-TW-UO-Topic-character#uo-dresssavedset) · [日本語](JA-UO-Topic-character#uo-dresssavedset) · [한국어](KO-UO-Topic-character#uo-dresssavedset)

<a name="uo-dresssavedset-firme-c"></a>
### Firme C#

```csharp
dynamic UO.DressSavedSet();
```

Ripristina un set di vestiti salvato chiamando UO.SetDress() senza nome.

<a name="uo-dresssavedset-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-dresssavedset-valore-restituito"></a>
### Valore restituito

Infatti, flag numerico int: 1 (condizione soddisfatta) - tutte le richieste necessarie sono accettate localmente o i livelli necessari sono già abbinati; 0 (condizione non soddisfatta) - nessuna composizione, nessuna connessione o almeno una richiesta è stata rifiutata. Registrazione object? lo consente int. Questo non è ID, il numero di articoli indossati o la conferma del server.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-dresssavedset-comportamento"></a>
### Comportamento

- Abbigliamento: strati 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Armi: solo 1 e 2. Capelli, barba, zaino, animale e banca non sono inclusi in questi set.
- Le cose specifiche serial già caricate vengono registrate nei propri livelli. Salvando nuovamente lo stesso nome si sostituisce la voce. Anche gli strati vuoti hanno senso: una volta ripristinati, il corrispondente strato occupato verrà rilasciato nel proprio zaino. Pertanto, un set completamente vuoto salvato rimuove gli elementi dai suoi livelli.
- Il set viene archiviato nello stato di runtime. La chiamata stessa non crea un file e non garantisce che il set verrà trasferito su un altro profilo o su un nuovo runtime. Innanzitutto, salva il set desiderato nel suo stato utilizzato. Il caricamento/salvataggio dello stato generale del client è un meccanismo separato.
- Una corrispondenza esatta tra il ID corrente e quello salvato viene saltata, senza essere utilizzata/rilanciata nuovamente. Un elemento mancante non viene sostituito da un type simile. Il fallimento di un'operazione non cancella quelle riuscite e non interferisce con i tentativi delle altre; Non esiste un rollback automatico. Hai bisogno di connessione e materiale caricato. Quando rimosso, viene utilizzato un vero zaino.
- UO.Set("equipfordress", 0) seleziona la richiesta di utilizzo dell'oggetto (modalità iniziale); valore diverso da zero: raccogli/equipaggia. Lo strato indossabile desiderato viene controllato in entrambe le modalità. Un capo già indossato non può essere cambiato con l'uso ripetuto. DressSpeed è valido dopo la richiesta accettata, il ritiro rispetta inoltre DropDelay.
- Dress e Arm restituiscono null anche in caso di guasto. Il messaggio che le richieste sono state accettate non significa conferma da parte del server. Per la continuazione dipendente dall'indossamento, controllare gli strati effettivi con aspettative limitate.
- [UO.SetDress](IT-UO-Topic-character-Part-4#uo-setdress) · [UO.Dress](IT-UO-Topic-character#uo-dress) · [UO.DressSavedSet](IT-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](IT-UO-Topic-character-Part-4#uo-setarm) · [UO.Arm](IT-UO-Topic-character#uo-arm) · [UO.DressSpeed](IT-UO-Topic-character#uo-dressspeed)

<a name="uo-dresssavedset-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-dresssavedset-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.DressSavedSet();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dresssavedset-1-uso-diretto---script-diretto"></a>
#### 1. Uso diretto - script diretto

**Parametri e flusso di esecuzione:**

- Il set richiesto deve essere salvato in precedenza nello stesso stato di runtime. Non chiamare SetDress/SetArm subito prima di ogni ripristino: questo sovrascriverà la destinazione con gli elementi correnti.

```csharp
return UO.DressSavedSet();
```

<a name="uo-dresssavedset-2-nomi-e-modalità-query---funzione-script"></a>
#### 2. Nomi e modalità query - Funzione script

**Parametri e flusso di esecuzione:**

- Un equipfordress diverso da zero seleziona raccolta/equipaggiamento; 350 — millisecondi DressSpeed. Queste impostazioni rimangono in fase di esecuzione dopo l'esempio. La rimozione e l'indossamento vengono decisi dal server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    return UO.DressSavedSet();
    return null;
}
```

<a name="uo-dresssavedset-3-script-di-supporto-completo-classe-di-script"></a>
#### 3. Script di supporto completo: classe di script

**Parametri e flusso di esecuzione:**

- lasttarget — ID cose che dovrebbero essere incluse in un set precedentemente salvato. Lo strato di controllo 3 significa scarpe, 1 significa mano destra. AwaitSlot effettua controlli fino a 20 con una pausa di 100 ms e non ripete il comando. Ciò conferma solo l'elemento selezionato, non l'intero set.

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

---

<a name="uo-dressspeed"></a>
## UO.DressSpeed

[Українська](UO-Topic-character#uo-dressspeed) · [Русский](RU-UO-Topic-character#uo-dressspeed) · [English](EN-UO-Topic-character#uo-dressspeed) · [Deutsch](DE-UO-Topic-character#uo-dressspeed) · [Français](FR-UO-Topic-character#uo-dressspeed) · [Italiano](IT-UO-Topic-character#uo-dressspeed) · [Español](ES-UO-Topic-character#uo-dressspeed) · [繁體中文](ZH-TW-UO-Topic-character#uo-dressspeed) · [日本語](JA-UO-Topic-character#uo-dressspeed) · [한국어](KO-UO-Topic-character#uo-dressspeed)

<a name="uo-dressspeed-firme-c"></a>
### Firme C#

```csharp
dynamic UO.DressSpeed();
dynamic UO.DressSpeed(object? arg0);
```

Legge o imposta la pausa tra le operazioni di vestizione/svestizione nel runtime corrente. Aiuta a evitare di inviare una serie di azioni troppo rapidamente per le regole del server.

<a name="uo-dressspeed-parametri"></a>
### Parametri

- `value` - Millisecondi opzionali. Senza discussione: lettura; con argomento il valore è limitato a 10..10000. Il valore iniziale del runtime può essere 0 se il ritardo non è stato ancora specificato; Non puoi scrivere 0 usando questo comando.

<a name="uo-dressspeed-valore-restituito"></a>
### Valore restituito

Nessun argomento: int, millisecondi attuali. Con argomento: null, non esiste alcun valore restituito; quindi leggere UO.DressSpeed() separatamente. Questo non è bool.

<a name="uo-dressspeed-comportamento"></a>
### Comportamento

- EquipItems/UnequipItems applica DressSpeed dopo l'operazione accettata prima dell'elemento successivo; Disarm/Undress - dopo ogni livello occupato. Il ritiro rispetta inoltre DropDelay quando il trasporto viene accettato. Le stesse impostazioni degli altri runtime non cambiano; l'accelerazione non prevale sulle limitazioni del server.
- [UO.EquipItems](IT-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](IT-UO-Topic-character-Part-4#uo-unequipitems) · [UO.DressSpeed](IT-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](IT-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](IT-UO-Topic-character-Part-3#uo-objatlayerex)

<a name="uo-dressspeed-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-dressspeed-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.DressSpeed();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dressspeed-1-dressspeed---1---sceneggiatura-diretta"></a>
#### 1. DressSpeed - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Leggere la pausa corrente e selezionare il minimo per la serie successiva; 0 indica un ritardo che non è stato ancora specificato.

```csharp
var delay = UO.DressSpeed();
if (Truth(delay < 350))
{
    UO.DressSpeed(350);
}
return UO.DressSpeed();

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dressspeed-2-dressspeed--2--funzione-di-script"></a>
#### 2. DressSpeed — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- Impostare 350 ms e controllare separatamente il valore memorizzato. Non è possibile assegnare il risultato di un setter a una variabile: setter restituisce Unit.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DressSpeed(350);
    return UO.DressSpeed();
    return null;
}
```

<a name="uo-dressspeed-3-dressspeed---3---classe-dello-scenario"></a>
#### 3. DressSpeed - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- ConfigureDressDelay accetta l'impostazione dello script. 15000 è limitato a 10000 ms; L'assistente restituisce i millisecondi effettivamente salvati.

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

---

<a name="uo-energyresist"></a>
## UO.EnergyResist

[Українська](UO-Topic-character#uo-energyresist) · [Русский](RU-UO-Topic-character#uo-energyresist) · [English](EN-UO-Topic-character#uo-energyresist) · [Deutsch](DE-UO-Topic-character#uo-energyresist) · [Français](FR-UO-Topic-character#uo-energyresist) · [Italiano](IT-UO-Topic-character#uo-energyresist) · [Español](ES-UO-Topic-character#uo-energyresist) · [繁體中文](ZH-TW-UO-Topic-character#uo-energyresist) · [日本語](JA-UO-Topic-character#uo-energyresist) · [한국어](KO-UO-Topic-character#uo-energyresist)

<a name="uo-energyresist-firme-c"></a>
### Firme C#

```csharp
int UO.EnergyResist();
```

Legge il campo di resistenza del personaggio attuale: energia.

<a name="uo-energyresist-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-energyresist-valore-restituito"></a>
### Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

<a name="uo-energyresist-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.EnergyResistance se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- I campi elementari sono estesi CharacterStatus (0x11), type >= 4. Il comando stesso non controlla l'epoca del server. Lo stato compatto/vecchio senza questi campi lascia la cache precedente; Il nuovo Giocatore è inizialmente 0. La Resistenza al Veleno non è una bandiera Poisoned; Inoltre non è un'abilità di resistenza agli incantesimi.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- RegisterCharacterGetterAliases aggiunge funzioni senza argomenti mancanti e nomi in linea per il campo. I rami di compatibilità esistenti leggono lo stesso campo bridge. Il caso del nome non è importante; intrinseco senza parentesi viene riletto se non viene sovrascritto da una variabile.

<a name="uo-energyresist-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-energyresist-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.EnergyResist();
UO.Print("EnergyResist: " + Convert.ToString(result));
```

<a name="uo-energyresist-1-stampa-valore-salvato---script-diretto"></a>
#### 1. Stampa valore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato di una chiamata. Convert.ToString formatta il numero per il registro. Non ci sono argomenti: puoi leggere il tuo personaggio.

```csharp
var value = UO.EnergyResist();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="uo-energyresist-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- Tra prima e dopo ci sono UO.Wait(500) millisecondi; difference can be negative. Interim updates may be missed. La pausa si riferisce all'esempio, non al ritardo API.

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

<a name="uo-energyresist-3-funzione-completa-di-test-della-resistenza-minima---classe-di-script"></a>
#### 3. Funzione completa di test della resistenza minima - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=50 è un esempio di requisito, non di limite del cliente. ResistanceAtLeast rifiuta il Giocatore mancante, legge un valore e restituisce bool: true o false se valore >= minimo. La resistenza stessa non è bool. La funzione è completamente dichiarata di seguito.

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

---

<a name="uo-equip"></a>
## UO.Equip

[Українська](UO-Topic-character#uo-equip) · [Русский](RU-UO-Topic-character#uo-equip) · [English](EN-UO-Topic-character#uo-equip) · [Deutsch](DE-UO-Topic-character#uo-equip) · [Français](FR-UO-Topic-character#uo-equip) · [Italiano](IT-UO-Topic-character#uo-equip) · [Español](ES-UO-Topic-character#uo-equip) · [繁體中文](ZH-TW-UO-Topic-character#uo-equip) · [日本語](JA-UO-Topic-character#uo-equip) · [한국어](KO-UO-Topic-character#uo-equip)

<a name="uo-equip-firme-c"></a>
### Firme C#

```csharp
int UO.Equip(object? arg0, object? arg1);
```

Equipaggia l'oggetto selezionato al livello specificato del tuo personaggio.

<a name="uo-equip-parametri"></a>
### Parametri

- `layer` - Numero del livello, ad esempio 1 - mano destra, 2 - sinistra. Equip e Unequip accettano anche un nome di livello, come "Rhand". WearItem utilizza un livello numerico. Lo strato deve corrispondere allo strato indossabile dell'articolo; non è graphic e non ID.
- `Layer` - Numero del livello, ad esempio 1 - mano destra, 2 - sinistra. Equip e Unequip accettano anche un nome di livello, come "Rhand". WearItem utilizza un livello numerico. Lo strato deve corrispondere allo strato indossabile dell'articolo; non è graphic e non ID.
- `id` - ID dell'oggetto specifico caricato: numero intero, stringa esadecimale, "lasttarget" o nome AddObject. Questo non è type. Esempio con 0x0F5E cercare prima la spada di graphic e ottenerla con ID.
- `ObjID` - ID dell'oggetto specifico caricato: numero intero, stringa esadecimale, "lasttarget" o nome AddObject. Questo non è type. Esempio con 0x0F5E cercare prima la spada di graphic e ottenerla con ID.

<a name="uo-equip-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta) - operazione locale accettata, 0 (condizione non soddisfatta) - rifiuto. Questa non è una conferma del server, né ID, né una quantità. Il server potrebbe fallire in seguito; controllare l'attrezzatura effettiva dopo aver risposto.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-equip-comportamento"></a>
### Comportamento

- Sono necessari elementi caricati e trascinamento a mano libera. Una volta rimosso, è necessario lo zaino vero e proprio self: il GrabBag di riserva non viene utilizzato. Gli articoli sconosciuti, distrutti e non idonei vengono rifiutati. Gli oggetti di altre persone non possono essere rimossi tramite UnequipItems. Un insieme non è una transazione atomica.
- EquipItems/UnequipItems applica DressSpeed dopo l'operazione accettata prima dell'elemento successivo; Disarm/Undress - dopo ogni livello occupato. Il ritiro rispetta inoltre DropDelay quando il trasporto viene accettato. Le stesse impostazioni degli altri runtime non cambiano; l'accelerazione non prevale sulle limitazioni del server.
- Un modulo di chiamata errato, un nome di livello sconosciuto o un valore non convertibile in un numero possono causare un errore di script anziché 0. L'istantanea dell'attrezzatura contiene solo i dati che sono già stati caricati. Nell'assistente, ChangeAndConfirm layer=1 è la mano destra: per altro, passa il suo layer reale.
- [UO.EquipItems](IT-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](IT-UO-Topic-character-Part-4#uo-unequipitems) · [UO.DressSpeed](IT-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](IT-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](IT-UO-Topic-character-Part-3#uo-objatlayerex)

<a name="uo-equip-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-equip-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

```csharp
int item = UO.LastTarget();
if (item != 0)
    UO.Print("Accepted flag: " + UO.Equip(1, item));
```

<a name="uo-equip-1-equip---un-elemento-o-livello-selezionato---script-diretto"></a>
#### 1. Equip - Un elemento o livello selezionato - script diretto

**Parametri e flusso di esecuzione:**

- Per prima cosa, seleziona l'oggetto appropriato nel gioco: lasttarget - è ID. Nell'esempio Equip/WearItem, il livello 1 richiede un'arma secondaria. Unequip(1) rimuove la mano destra; Disarm/Undress funzionano con i propri livelli fissi. Non ci sono replay automatici dopo un rifiuto.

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

<a name="uo-equip-2-equip---due-elementi-e-salvato-id---funzione-script"></a>
#### 2. Equip - Due elementi e salvato ID - funzione script

**Parametri e flusso di esecuzione:**

- Per equipaggiarlo, 0x0F5E è un esempio di spada, 0x1B76 è un esempio di scudo. FindType li cerca tra gli oggetti caricati nello zaino, ASC converte l'esadecimale restituito-ID. Per la rimozione vengono letti i propri livelli attuali. Se l'elemento richiesto non è disponibile, lo script termina. L'array memorizza due ID; Ogni elemento viene trasferito interamente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-equip-3-equip---funzione-completa-con-attesa-limitata---classe-script"></a>
#### 3. Equip - Funzione completa con attesa limitata - classe script

**Parametri e flusso di esecuzione:**

- ChangeAndConfirm esegue il comando una volta. Quindi controlla lo stato attuale fino a 20 volte con una pausa di 100 ms. 1 - il controllo ha rilevato lo stato previsto, 0 - errore o attesa scaduta. Questo è il risultato del nostro helper, non un nuovo comando integrato. Anche richiamare l'operazione stessa potrebbe richiedere del tempo.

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

---

<a name="uo-equipdressset"></a>
## UO.EquipDressSet

[Українська](UO-Topic-character#uo-equipdressset) · [Русский](RU-UO-Topic-character#uo-equipdressset) · [English](EN-UO-Topic-character#uo-equipdressset) · [Deutsch](DE-UO-Topic-character#uo-equipdressset) · [Français](FR-UO-Topic-character#uo-equipdressset) · [Italiano](IT-UO-Topic-character#uo-equipdressset) · [Español](ES-UO-Topic-character#uo-equipdressset) · [繁體中文](ZH-TW-UO-Topic-character#uo-equipdressset) · [日本語](JA-UO-Topic-character#uo-equipdressset) · [한국어](KO-UO-Topic-character#uo-equipdressset)

<a name="uo-equipdressset-firme-c"></a>
### Firme C#

```csharp
dynamic UO.EquipDressSet();
```

Nome alternativo DressSavedSet: ripristina lo stesso set di vestiti senza nome.

<a name="uo-equipdressset-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-equipdressset-valore-restituito"></a>
### Valore restituito

Infatti, flag numerico int: 1 (condizione soddisfatta) - tutte le richieste necessarie sono accettate localmente o i livelli necessari sono già abbinati; 0 (condizione non soddisfatta) - nessuna composizione, nessuna connessione o almeno una richiesta è stata rifiutata. Registrazione object? lo consente int. Questo non è ID, il numero di articoli indossati o la conferma del server.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-equipdressset-comportamento"></a>
### Comportamento

- Abbigliamento: strati 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Armi: solo 1 e 2. Capelli, barba, zaino, animale e banca non sono inclusi in questi set.
- Le cose specifiche serial già caricate vengono registrate nei propri livelli. Salvando nuovamente lo stesso nome si sostituisce la voce. Anche gli strati vuoti hanno senso: una volta ripristinati, il corrispondente strato occupato verrà rilasciato nel proprio zaino. Pertanto, un set completamente vuoto salvato rimuove gli elementi dai suoi livelli.
- Il set viene archiviato nello stato di runtime. La chiamata stessa non crea un file e non garantisce che il set verrà trasferito su un altro profilo o su un nuovo runtime. Innanzitutto, salva il set desiderato nel suo stato utilizzato. Il caricamento/salvataggio dello stato generale del client è un meccanismo separato.
- Una corrispondenza esatta tra il ID corrente e quello salvato viene saltata, senza essere utilizzata/rilanciata nuovamente. Un elemento mancante non viene sostituito da un type simile. Il fallimento di un'operazione non cancella quelle riuscite e non interferisce con i tentativi delle altre; Non esiste un rollback automatico. Hai bisogno di connessione e materiale caricato. Quando rimosso, viene utilizzato un vero zaino.
- UO.Set("equipfordress", 0) seleziona la richiesta di utilizzo dell'oggetto (modalità iniziale); valore diverso da zero: raccogli/equipaggia. Lo strato indossabile desiderato viene controllato in entrambe le modalità. Un capo già indossato non può essere cambiato con l'uso ripetuto. DressSpeed è valido dopo la richiesta accettata, il ritiro rispetta inoltre DropDelay.
- Dress e Arm restituiscono null anche in caso di guasto. Il messaggio che le richieste sono state accettate non significa conferma da parte del server. Per la continuazione dipendente dall'indossamento, controllare gli strati effettivi con aspettative limitate.
- [UO.SetDress](IT-UO-Topic-character-Part-4#uo-setdress) · [UO.Dress](IT-UO-Topic-character#uo-dress) · [UO.DressSavedSet](IT-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](IT-UO-Topic-character-Part-4#uo-setarm) · [UO.Arm](IT-UO-Topic-character#uo-arm) · [UO.DressSpeed](IT-UO-Topic-character#uo-dressspeed)

<a name="uo-equipdressset-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-equipdressset-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.EquipDressSet();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-equipdressset-1-uso-diretto---script-diretto"></a>
#### 1. Uso diretto - script diretto

**Parametri e flusso di esecuzione:**

- Il set richiesto deve essere salvato in precedenza nello stesso stato di runtime. Non chiamare SetDress/SetArm subito prima di ogni ripristino: questo sovrascriverà la destinazione con gli elementi correnti.

```csharp
return UO.EquipDressSet();
```

<a name="uo-equipdressset-2-nomi-e-modalità-query---funzione-script"></a>
#### 2. Nomi e modalità query - Funzione script

**Parametri e flusso di esecuzione:**

- Un equipfordress diverso da zero seleziona raccolta/equipaggiamento; 350 — millisecondi DressSpeed. Queste impostazioni rimangono in fase di esecuzione dopo l'esempio. La rimozione e l'indossamento vengono decisi dal server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    return UO.EquipDressSet();
    return null;
}
```

<a name="uo-equipdressset-3-script-di-supporto-completo-classe-di-script"></a>
#### 3. Script di supporto completo: classe di script

**Parametri e flusso di esecuzione:**

- lasttarget — ID cose che dovrebbero essere incluse in un set precedentemente salvato. Lo strato di controllo 3 significa scarpe, 1 significa mano destra. AwaitSlot effettua controlli fino a 20 con una pausa di 100 ms e non ripete il comando. Ciò conferma solo l'elemento selezionato, non l'intero set.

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

---

<a name="uo-equipitems"></a>
## UO.EquipItems

[Українська](UO-Topic-character#uo-equipitems) · [Русский](RU-UO-Topic-character#uo-equipitems) · [English](EN-UO-Topic-character#uo-equipitems) · [Deutsch](DE-UO-Topic-character#uo-equipitems) · [Français](FR-UO-Topic-character#uo-equipitems) · [Italiano](IT-UO-Topic-character#uo-equipitems) · [Español](ES-UO-Topic-character#uo-equipitems) · [繁體中文](ZH-TW-UO-Topic-character#uo-equipitems) · [日本語](JA-UO-Topic-character#uo-equipitems) · [한국어](KO-UO-Topic-character#uo-equipitems)

<a name="uo-equipitems-firme-c"></a>
### Firme C#

```csharp
dynamic UO.EquipItems(object? arg0);
```

Equipaggia un oggetto o una serie di oggetti. Lo strato di ogni articolo è determinato dai suoi dati indossabili, quindi l'articolo può essere indossato da uno zaino.

<a name="uo-equipitems-parametri"></a>
### Parametri

- `Items` - Richiesto ID o array ID di elementi. Gli elementi dell'array sono numeri o stringhe esadecimali numeriche. Il singolo argomento accetta anche "lasttarget"/nome AddObject. Per un array, utilizzare la dichiarazione di variabile items[1] per due elementi agli indici 0 e 1. Vengono trasmesse cose, non numeri di livello e non type.

<a name="uo-equipitems-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta) - operazione locale accettata, 0 (condizione non soddisfatta) - rifiuto. Questa non è una conferma del server, né ID, né una quantità. Il server potrebbe fallire in seguito; controllare l'attrezzatura effettiva dopo aver risposto.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-equipitems-comportamento"></a>
### Comportamento

- Sono necessari elementi caricati e trascinamento a mano libera. Una volta rimosso, è necessario lo zaino vero e proprio self: il GrabBag di riserva non viene utilizzato. Gli articoli sconosciuti, distrutti e non idonei vengono rifiutati. Gli oggetti di altre persone non possono essere rimossi tramite UnequipItems. Un insieme non è una transazione atomica.
- EquipItems/UnequipItems applica DressSpeed dopo l'operazione accettata prima dell'elemento successivo; Disarm/Undress - dopo ogni livello occupato. Il ritiro rispetta inoltre DropDelay quando il trasporto viene accettato. Le stesse impostazioni degli altri runtime non cambiano; l'accelerazione non prevale sulle limitazioni del server.
- Un modulo di chiamata errato, un nome di livello sconosciuto o un valore non convertibile in un numero possono causare un errore di script anziché 0. L'istantanea dell'attrezzatura contiene solo i dati che sono già stati caricati. Nell'assistente, ChangeAndConfirm layer=1 è la mano destra: per altro, passa il suo layer reale.
- Per un array, 1 significa che tutte le operazioni elencate sono accettate; in caso di eventuale rifiuto viene restituito 0. Gli elementi rimanenti vengono ancora elaborati, non è previsto alcun rollback. Un array vuoto produce 1 senza alcuna azione. Disarm/Undress dà 1 anche quando i layer richiesti sono già vuoti; il fallimento parziale dà 0.
- [UO.EquipItems](IT-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](IT-UO-Topic-character-Part-4#uo-unequipitems) · [UO.DressSpeed](IT-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](IT-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](IT-UO-Topic-character-Part-3#uo-objatlayerex)

<a name="uo-equipitems-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-equipitems-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.EquipItems(UO.LastTarget());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-equipitems-1-equipitems---un-elemento-o-livello-selezionato---script-diretto"></a>
#### 1. EquipItems - Un elemento o livello selezionato - script diretto

**Parametri e flusso di esecuzione:**

- Per prima cosa, seleziona l'oggetto appropriato nel gioco: lasttarget - è ID. Nell'esempio Equip/WearItem, il livello 1 richiede un'arma secondaria. Unequip(1) rimuove la mano destra; Disarm/Undress funzionano con i propri livelli fissi. Non ci sono replay automatici dopo un rifiuto.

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

<a name="uo-equipitems-2-equipitems---due-elementi-e-salvati-id---funzione-script"></a>
#### 2. EquipItems - Due elementi e salvati ID - funzione script

**Parametri e flusso di esecuzione:**

- Per equipaggiarlo, 0x0F5E è un esempio di spada, 0x1B76 è un esempio di scudo. FindType li cerca tra gli oggetti caricati nello zaino, ASC converte l'esadecimale restituito-ID. Per la rimozione vengono letti i propri livelli attuali. Se l'elemento richiesto non è disponibile, lo script termina. L'array memorizza due ID; Ogni elemento viene trasferito interamente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-equipitems-3-equipitems---funzione-completa-con-attesa-limitata---classe-script"></a>
#### 3. EquipItems - Funzione completa con attesa limitata - classe script

**Parametri e flusso di esecuzione:**

- ChangeAndConfirm esegue il comando una volta. Quindi controlla lo stato attuale fino a 20 volte con una pausa di 100 ms. 1 - il controllo ha rilevato lo stato previsto, 0 - errore o attesa scaduta. Questo è il risultato del nostro helper, non un nuovo comando integrato. Anche richiamare l'operazione stessa potrebbe richiedere del tempo.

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

---

<a name="uo-equiplastweapon"></a>
## UO.EquipLastWeapon

[Українська](UO-Topic-character#uo-equiplastweapon) · [Русский](RU-UO-Topic-character#uo-equiplastweapon) · [English](EN-UO-Topic-character#uo-equiplastweapon) · [Deutsch](DE-UO-Topic-character#uo-equiplastweapon) · [Français](FR-UO-Topic-character#uo-equiplastweapon) · [Italiano](IT-UO-Topic-character#uo-equiplastweapon) · [Español](ES-UO-Topic-character#uo-equiplastweapon) · [繁體中文](ZH-TW-UO-Topic-character#uo-equiplastweapon) · [日本語](JA-UO-Topic-character#uo-equiplastweapon) · [한국어](KO-UO-Topic-character#uo-equiplastweapon)

<a name="uo-equiplastweapon-firme-c"></a>
### Firme C#

```csharp
void UO.EquipLastWeapon();
```

Richiede il riequipaggiamento degli ultimi oggetti salvati per la mano destra e sinistra.

<a name="uo-equiplastweapon-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-equiplastweapon-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-equiplastweapon-comportamento"></a>
### Comportamento

- Bridge memorizza _lastRightHand e _lastLeftHand. Una destra diversa da zero serial viene trasmessa Equip(OneHanded), una sinistra diversa da zero - Equip(TwoHanded). Le voci vuote vengono saltate. Queste sono due possibili richieste, non un ripristino confermato atomicamente da parte del server.

<a name="uo-equiplastweapon-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-equiplastweapon-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.EquipLastWeapon");
UO.EquipLastWeapon();
```

<a name="uo-equiplastweapon-1-ripristina-arma---script-diretto"></a>
#### 1. Ripristina arma - script diretto

**Parametri e flusso di esecuzione:**

- Vengono utilizzate solo le mani del bridge serial salvate.

```csharp
UO.EquipLastWeapon();
```

<a name="uo-equiplastweapon-2-se-cè-una-connessione---funzione-script"></a>
#### 2. Se c'è una connessione - funzione script

**Parametri e flusso di esecuzione:**

- Il test della connessione viene eseguito prima dell'invio delle richieste.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.EquipLastWeapon();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-equiplastweapon-3-procedura-di-ripristino---classe-di-script"></a>
#### 3. Procedura di ripristino - Classe di script

**Parametri e flusso di esecuzione:**

- Un aiutante completamente dichiarato provoca il ripristino di un set di mani.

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
        RestoreWeapons();
        return null;
    }

    void RestoreWeapons()
    {
        UO.EquipLastWeapon();
    }
}
```

---

<a name="uo-equipt"></a>
## UO.EquipT

[Українська](UO-Topic-character#uo-equipt) · [Русский](RU-UO-Topic-character#uo-equipt) · [English](EN-UO-Topic-character#uo-equipt) · [Deutsch](DE-UO-Topic-character#uo-equipt) · [Français](FR-UO-Topic-character#uo-equipt) · [Italiano](IT-UO-Topic-character#uo-equipt) · [Español](ES-UO-Topic-character#uo-equipt) · [繁體中文](ZH-TW-UO-Topic-character#uo-equipt) · [日本語](JA-UO-Topic-character#uo-equipt) · [한국어](KO-UO-Topic-character#uo-equipt)

<a name="uo-equipt-firme-c"></a>
### Firme C#

```csharp
void UO.EquipT(object? arg0, object? arg1);
```

<a name="uo-equipt-parametri"></a>
### Parametri

- `layer` — Livello attrezzatura. La linea "Rhand" è la mano destra (1), "Lhand" è la mano sinistra (2); è accettabile anche un numero numerico. Tutti i nomi riconosciuti sono elencati nella tabella dei livelli. La stringa "1" non sostituisce il numero 1: un nome di stringa sconosciuto causa un errore. Seleziona il livello attuale dell'oggetto stesso: il comando non cambia il suo slot valido.
- `type` - Un oggetto graphic, ad esempio 0x0F51 - un pugnale. Non è serial di una cosa particolare e non graphic di un corpo mobile. Un numero o una stringa esadecimale numerica. Il colore non è specificato: viene cercato qualsiasi hue; la ricerca include ricorsivamente i sottocontenitori caricati nello zaino. -1/0xFFFF poiché le ricerche con caratteri jolly qui sono praticamente inutili per la scelta delle armi: verrà presa la prima cosa che potrebbe non corrispondere al layer.

<a name="uo-equipt-valore-restituito"></a>
### Valore restituito

void: questo modulo C# non restituisce un valore. Non assegnare la sua chiamata a una variabile e non usarla in if. Per verificare l'accettazione di una richiesta con due argomenti interi, utilizzare UO.Equipt. In entrambi i casi, controllare l'effettiva attrezzatura dopo che il server ha risposto tramite ObjAtLayer e GetType.

<a name="uo-equipt-comportamento"></a>
### Comportamento

- Entrambi gli argomenti sono obbligatori. Prima FindType cerca un oggetto nello zaino, poi Equip ne verifica l'idoneità. La ricerca aggiorna i risultati complessivi FindItem/FindCount/GetFoundItems. Se ci sono più corrispondenze viene selezionato il primo elemento idoneo alla ricerca; Non esiste una scelta separata per qualità, hue o nome.
- Il cliente controlla la bandiera indossabile, lo strato effettivo dell'oggetto (1..29) e la capacità di sollevarlo. L'articolo deve essere caricato. Il server decide inoltre se è consentito indossarlo; una richiesta locale accettata non dimostra il successo.
- Se manca un articolo, il modulo void visualizza il messaggio Nessun articolo trovato; la forma numerica restituisce 0. Se devi selezionare un elemento specifico per colore/serial, utilizza FindType e Equip separati. [UO.Equip](IT-UO-Topic-character#uo-equip) prende ID dell'oggetto trovato.
- Durante l'attesa di una risposta, non avviare contemporaneamente il trasferimento di un altro articolo. Controlla le modifiche al livello anziché ripetere l'azione all'infinito.

<a name="uo-equipt-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-equipt-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.EquipT");
UO.EquipT("Rhand", 0x0F51);
```

<a name="uo-equipt-1-equipaggia-il-pugnale-in-base-al-nome-del-livello-di-stringa-script-diretto"></a>
#### 1. Equipaggia il pugnale in base al nome del livello di stringa: script diretto

**Parametri e flusso di esecuzione:**

- La linea Rhand seleziona il livello di destra. Il pugnale deve essere accessibile in uno zaino carico. Qualsiasi colore; il numero di argomenti è sempre due.

```csharp
if (Truth(UO.Connected()))
{
    UO.EquipT("Rhand", 0x0F51);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-equipt-2-gestire-lerrore-del-modulo-numero-funzione-dello-script"></a>
#### 2. Gestire l'errore del modulo numero: funzione dello script

**Parametri e flusso di esecuzione:**

- 1 - livello, 0x0F51 - type. La stringa C# forma EquipT restituisce void; L'accettazione di una richiesta non può essere verificata dal suo esito. 300 ms - breve attesa ad esempio; l'assenza di qualcosa dopo non dimostra un guasto definitivo del server.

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

<a name="uo-equipt-3-funzione-completa-indossa-e-attendi-la-classe-di-scenario-type-desiderata"></a>
#### 3. Funzione completa: indossa e attendi la classe di scenario type desiderata

**Parametri e flusso di esecuzione:**

- timeoutMs=2000 specifica l'attesa massima in millisecondi. Il controllo ogni 50 ms non invia riequipaggiamento. Il true di questa funzione personalizzata significa che il cliente vede già il type desiderato sul livello; questo è un controllo più forte dell'accettazione della richiesta Equipt restituita.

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

---

<a name="uo-equipt-integer"></a>
## UO.Equipt

[Українська](UO-Topic-character#uo-equipt-integer) · [Русский](RU-UO-Topic-character#uo-equipt-integer) · [English](EN-UO-Topic-character#uo-equipt-integer) · [Deutsch](DE-UO-Topic-character#uo-equipt-integer) · [Français](FR-UO-Topic-character#uo-equipt-integer) · [Italiano](IT-UO-Topic-character#uo-equipt-integer) · [Español](ES-UO-Topic-character#uo-equipt-integer) · [繁體中文](ZH-TW-UO-Topic-character#uo-equipt-integer) · [日本語](JA-UO-Topic-character#uo-equipt-integer) · [한국어](KO-UO-Topic-character#uo-equipt-integer)

<a name="uo-equipt-integer-firme-c"></a>
### Firme C#

```csharp
int UO.Equipt(object? arg0, object? arg1);
```

<a name="uo-equipt-integer-parametri"></a>
### Parametri

- `arg0` / layer - numero intero del livello dell'apparecchiatura. Mano destra - 1, sinistra - 2. Scegli uno slot per oggetti reali.
- `arg1` / type - un intero graphic di un oggetto, ad esempio 0x0F51 per un pugnale. Questo non è serial. Cerca qualsiasi hue nel contenuto caricato dello zaino e nei contenitori nidificati.

<a name="uo-equipt-integer-valore-restituito"></a>
### Valore restituito

Questo modulo C# restituisce int: 1 se il cliente ha accettato la richiesta di outfit, 0 altrimenti. Passa due numeri interi (numero del livello e graphic); i valori stringa selezionano un contratto runtime diverso e non sono adatti a questo modulo. La chiamata non attende la conferma del server. Per il nome di un livello di stringa, utilizzare [UO.EquipT](IT-UO-Topic-character#uo-equipt), che restituisce void.

<a name="uo-equipt-integer-comportamento"></a>
### Comportamento

- Entrambi gli argomenti sono obbligatori. Prima FindType cerca un oggetto nello zaino, poi Equip ne verifica l'idoneità. La ricerca aggiorna i risultati complessivi FindItem/FindCount/GetFoundItems. Se ci sono più corrispondenze viene selezionato il primo elemento idoneo alla ricerca; Non esiste una scelta separata per qualità, hue o nome.
- Il cliente controlla la bandiera indossabile, lo strato effettivo dell'oggetto (1..29) e la capacità di sollevarlo. L'articolo deve essere caricato. Il server decide inoltre se è consentito indossarlo; una richiesta locale accettata non dimostra il successo.
- Se manca un articolo, il modulo null visualizza il messaggio Nessun articolo trovato; la forma numerica restituisce 0. Se devi selezionare un elemento specifico per colore/serial, utilizza FindType e Equip separati. [UO.Equip](IT-UO-Topic-character#uo-equip) prende ID dell'oggetto trovato.
- Durante l'attesa di una risposta, non avviare contemporaneamente il trasferimento di un altro articolo. Controlla le modifiche al livello anziché ripetere l'azione all'infinito.

<a name="uo-equipt-integer-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-equipt-integer-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Equipt(1, 0x0F51);
UO.Print("Equipt: " + Convert.ToString(result));
```

<a name="uo-equipt-integer-1-richiedi-lequipaggiamento-del-pugnale-tramite-graphic---script-diretto"></a>
#### 1. Richiedi l'equipaggiamento del pugnale tramite graphic - script diretto

**Parametri e flusso di esecuzione:**

- Entrambi gli argomenti sono numeri interi: strato 1 e graphic del pugnale. Il valore 1 conferma che la richiesta è stata accettata dal client anziché dal server.

```csharp
int accepted = UO.Equipt(1, 0x0F51);
UO.Print(accepted != 0 ? "Equip request accepted locally" : "Equip request not accepted");
```

<a name="uo-equipt-integer-2-controlla-lo-slot-dopo-la-richiesta---funzione-script"></a>
#### 2. Controlla lo slot dopo la richiesta - funzione script

**Parametri e flusso di esecuzione:**

- L'attesa non sostituisce il controllo: viene letto ciò che è effettivamente presente sul livello. Lo script non ripete il trasferimento all'infinito.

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

<a name="uo-equipt-integer-3-indossalo-solo-quando-larticolo-richiesto-non-è-disponibile---classe-scenario"></a>
#### 3. Indossalo solo quando l'articolo richiesto non è disponibile - classe scenario

**Parametri e flusso di esecuzione:**

- Innanzitutto viene controllata l'attrezzatura attuale; Dopo una richiesta, la verifica è limitata a venti tentativi.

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

---

<a name="uo-fireresist"></a>
## UO.FireResist

[Українська](UO-Topic-character#uo-fireresist) · [Русский](RU-UO-Topic-character#uo-fireresist) · [English](EN-UO-Topic-character#uo-fireresist) · [Deutsch](DE-UO-Topic-character#uo-fireresist) · [Français](FR-UO-Topic-character#uo-fireresist) · [Italiano](IT-UO-Topic-character#uo-fireresist) · [Español](ES-UO-Topic-character#uo-fireresist) · [繁體中文](ZH-TW-UO-Topic-character#uo-fireresist) · [日本語](JA-UO-Topic-character#uo-fireresist) · [한국어](KO-UO-Topic-character#uo-fireresist)

<a name="uo-fireresist-firme-c"></a>
### Firme C#

```csharp
int UO.FireResist();
```

Legge il campo di resistenza del personaggio attuale: fuoco.

<a name="uo-fireresist-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-fireresist-valore-restituito"></a>
### Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

<a name="uo-fireresist-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.FireResistance se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- I campi elementari sono estesi CharacterStatus (0x11), type >= 4. Il comando stesso non controlla l'epoca del server. Lo stato compatto/vecchio senza questi campi lascia la cache precedente; Il nuovo Giocatore è inizialmente 0. La Resistenza al Veleno non è una bandiera Poisoned; Inoltre non è un'abilità di resistenza agli incantesimi.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- RegisterCharacterGetterAliases aggiunge funzioni senza argomenti mancanti e nomi in linea per il campo. I rami di compatibilità esistenti leggono lo stesso campo bridge. Il caso del nome non è importante; intrinseco senza parentesi viene riletto se non viene sovrascritto da una variabile.

<a name="uo-fireresist-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-fireresist-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.FireResist();
UO.Print("FireResist: " + Convert.ToString(result));
```

<a name="uo-fireresist-1-stampa-valore-salvato---script-diretto"></a>
#### 1. Stampa valore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato di una chiamata. Convert.ToString formatta il numero per il registro. Non ci sono argomenti: puoi leggere il tuo personaggio.

```csharp
var value = UO.FireResist();
UO.Print("FireResistance: " + Convert.ToString(value));
```

<a name="uo-fireresist-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- Tra prima e dopo ci sono UO.Wait(500) millisecondi; difference can be negative. Interim updates may be missed. La pausa si riferisce all'esempio, non al ritardo API.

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

<a name="uo-fireresist-3-funzione-completa-di-test-della-resistenza-minima---classe-di-script"></a>
#### 3. Funzione completa di test della resistenza minima - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=50 è un esempio di requisito, non di limite del cliente. ResistanceAtLeast rifiuta il Giocatore mancante, legge un valore e restituisce bool: true o false se valore >= minimo. La resistenza stessa non è bool. La funzione è completamente dichiarata di seguito.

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

---

<a name="uo-flying"></a>
## UO.Flying

[Українська](UO-Topic-character#uo-flying) · [Русский](RU-UO-Topic-character#uo-flying) · [English](EN-UO-Topic-character#uo-flying) · [Deutsch](DE-UO-Topic-character#uo-flying) · [Français](FR-UO-Topic-character#uo-flying) · [Italiano](IT-UO-Topic-character#uo-flying) · [Español](ES-UO-Topic-character#uo-flying) · [繁體中文](ZH-TW-UO-Topic-character#uo-flying) · [日本語](JA-UO-Topic-character#uo-flying) · [한국어](KO-UO-Topic-character#uo-flying)

<a name="uo-flying-firme-c"></a>
### Firme C#

```csharp
int UO.Flying();
int UO.Flying(object? arg0);
```

Controlla se il personaggio sta attualmente volando. Questo di solito è necessario per Gargoyle: ad esempio prima di iniziare una rotta o prima di richiedere l'abilitazione di un volo. Risponde alla domanda "il mio personaggio sta volando adesso?" senza discussione. Il comando legge solo lo stato: non abilita il volo, l'atterraggio o il movimento del personaggio.

<a name="uo-flying-parametri"></a>
### Parametri

- `id` - Carattere serial opzionale: numero, stringa esadecimale, self, lasttarget o nome memorizzato tramite UO.AddObject. Senza discussione, il tuo personaggio viene utilizzato. Questo è ID dello specifico mobile, non graphic/type e non la coordinata di Z. Un nome sconosciuto, mancante/rimosso mobile o un elemento dà 0.

<a name="uo-flying-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta), 0 (condizione non soddisfatta). Questo è un flag numerico: in C# controlla risultato != 0 o risultato == 0. Il confronto diretto di int con true/false e if (risultato) non è consentito. 1 - mobile ha IsFlying, 0 non ha flag o mobile manca. L'altitudine Z di per sé non significa volo.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-flying-comportamento"></a>
### Comportamento

- La principale applicazione di gioco è il volo di Gargoyle. Il getter però non controlla la corsa: in questo client legge il bit 0x04 del mobile con versione del protocollo 7.0.0.0 e successive. Sul vecchio protocollo restituisce 0. Stare su un tetto, la Z alta, le animazioni delle ali o la stessa corsa dei Gargoyle non sono prova che il volo sia abilitato.
- C'è un UO.ToggleFly() separato per cambiare stato: invia una richiesta di commutazione anziché un comando di "accensione". Se stai già volando, una chiamata ripetuta richiede l'atterraggio. Il server potrebbe non funzionare; dopo la richiesta, leggere nuovamente Flying con un'attesa limitata. false è possibile anche senza personaggi/dati disponibili, quindi controlla Connected prima di giocare.
- Legge il modello locale: non apre il target, non richiede lo stato, non cambia il flag e non invia il pacchetto. Un oggetto distrutto è considerato mancante anche prima che la voce venga cancellata dal dizionario.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.

<a name="uo-flying-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-flying-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Flying();
UO.Print("Flying: " + Convert.ToString(result));
```

<a name="uo-flying-1-controlla-la-modalità-prima-della-successiva-istruzione-di-script-script-diretto"></a>
#### 1. Controlla la modalità prima della successiva istruzione di script: script diretto

**Parametri e flusso di esecuzione:**

- Le parentesi vuote indicano self. true è uguale a 1, false è uguale a 0; se UO.Flying() { ... } è accettabile. Questo esempio non cambia nulla.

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

<a name="uo-flying-2-controlla-il-carattere-precedentemente-selezionato---la-funzione-dello-script"></a>
#### 2. Controlla il carattere precedentemente selezionato - la funzione dello script

**Parametri e flusso di esecuzione:**

- ReadState(obj) prende serial/alias e restituisce lo stato. La definizione completa è riportata di seguito; l'assenza di un oggetto viene gestita prima della lettura. Anche il carattere di qualcun altro viene controllato rispetto ai dati già ricevuti dal client.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-flying-3-richiedi-un-volo-una-volta-e-attendi-il-risultato-lezione-di-scenario"></a>
#### 3. Richiedi un volo una volta e attendi il risultato: lezione di scenario

**Parametri e flusso di esecuzione:**

- L'esempio è per il tuo Gargoyle su un server che supporta il volo. EnsureFlight(timeoutMs) restituisce 1/true se si osserva il volo, altrimenti 0/false. 2000 — limite di attesa in millisecondi; controlla ogni 50 ms. Se stai già volando, ToggleFly non viene chiamato. Viene inviata al massimo una richiesta, poi viene controllato lo stato della risposta. La pausa dello script/il ritardo della pianificazione può aumentare il tempo reale.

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

---

<a name="uo-frozen"></a>
## UO.Frozen

[Українська](UO-Topic-character#uo-frozen) · [Русский](RU-UO-Topic-character#uo-frozen) · [English](EN-UO-Topic-character#uo-frozen) · [Deutsch](DE-UO-Topic-character#uo-frozen) · [Français](FR-UO-Topic-character#uo-frozen) · [Italiano](IT-UO-Topic-character#uo-frozen) · [Español](ES-UO-Topic-character#uo-frozen) · [繁體中文](ZH-TW-UO-Topic-character#uo-frozen) · [日本語](JA-UO-Topic-character#uo-frozen) · [한국어](KO-UO-Topic-character#uo-frozen)

<a name="uo-frozen-firme-c"></a>
### Firme C#

```csharp
int UO.Frozen();
int UO.Frozen(object? arg0);
```

Controlla il flag di paralisi del personaggio noto al client.

<a name="uo-frozen-parametri"></a>
### Parametri

- `value` - Opzionale serial/ID mobile: numero, stringa esadecimale, self, lasttarget o altro nome di oggetto standard o nome AddObject. Questo non è graphic/type. Senza argomento, viene utilizzato self. Il nome sconosciuto viene risolto in 0; l'obiettivo non si apre.

<a name="uo-frozen-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta) - caricato mobile ha flag IsParalyzed; 0 (condizione non soddisfatta) - nessun flag, mobile sconosciuto, eliminato o l'oggetto è un elemento. Questo non è un momento di paralisi e non garantisce la capacità di muoversi con un risultato di 0.

<a name="uo-frozen-comportamento"></a>
### Comportamento

- Usa Paralyzed per controllare la bandiera della paralisi. Le opzioni Is/Get, GetParalisa, Frozen e GetLocked leggono lo stesso flag.
- Il comando legge solo i dati locali. Non applica né rimuove la paralisi, non ne attende la fine e non invia una richiesta di aggiornamento al server.
- Il risultato di questo comando è di tipo int: usa if (valore != 0) o if (valore == 0). Non sono consentiti confronti diretti con true/false e if (valore) in C#. Il valore conserva il significato del flag, non la quantità o ID.

<a name="uo-frozen-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-frozen-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Frozen();
UO.Print("Frozen: " + Convert.ToString(result));
```

<a name="uo-frozen-1-mettiti-alla-prova-tramite-true---script-diretto"></a>
#### 1. Mettiti alla prova tramite true - script diretto

**Parametri e flusso di esecuzione:**

- Le parentesi vuote selezionano self. lo stato memorizza un'istantanea della bandiera; true è la costante numerica 1.
- Un risultato di false non esclude un muro, mancanza di resistenza o altro motivo per fermarsi.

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

<a name="uo-frozen-2-controlla-la-funzione-script-mobile-selezionata"></a>
#### 2. Controlla la funzione script mobile selezionata

**Parametri e flusso di esecuzione:**

- target memorizza la stringa esadecimale serial dell'ultimo target. IsNpc controlla che sia il mobile caricato, giocatori compresi.
- Il comando con l'argomento legge target. Non sceglie un nuovo personaggio né cambia lasttarget.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-frozen-3-attesa-limitata-per-la-rimozione-della-paralisi---classe-scenario"></a>
#### 3. Attesa limitata per la rimozione della paralisi - classe scenario

**Parametri e flusso di esecuzione:**

- Non più di 10 pause per 100 ms. Ogni chiamata senza argomento rilegge self.
- Dopo il ciclo, la presenza di self viene controllata separatamente. Questa è un'osservazione per circa un secondo più l'esecuzione dei comandi e non una rimozione garantita della paralisi.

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

---

<a name="uo-getarstatus"></a>
## UO.GetARStatus

[Українська](UO-Topic-character#uo-getarstatus) · [Русский](RU-UO-Topic-character#uo-getarstatus) · [English](EN-UO-Topic-character#uo-getarstatus) · [Deutsch](DE-UO-Topic-character#uo-getarstatus) · [Français](FR-UO-Topic-character#uo-getarstatus) · [Italiano](IT-UO-Topic-character#uo-getarstatus) · [Español](ES-UO-Topic-character#uo-getarstatus) · [繁體中文](ZH-TW-UO-Topic-character#uo-getarstatus) · [日本語](JA-UO-Topic-character#uo-getarstatus) · [한국어](KO-UO-Topic-character#uo-getarstatus)

<a name="uo-getarstatus-firme-c"></a>
### Firme C#

```csharp
dynamic UO.GetARStatus();
```

Legge il flag per la riconnessione automatica della sessione del gestore corrente o del client globale.

<a name="uo-getarstatus-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-getarstatus-valore-restituito"></a>
### Valore restituito

int 1 — la riconnessione automatica è abilitata; 0 — disabilitato.

<a name="uo-getarstatus-comportamento"></a>
### Comportamento

- SessionControl.AutoReconnect ha la priorità. Se manca SessionControl, viene utilizzato Impostazioni.GlobalSettings.Riconnetti. Si tratta di un'impostazione, non dello stato della connessione corrente o del numero di tentativi.

<a name="uo-getarstatus-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getarstatus-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetARStatus();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getarstatus-1-impostazioni-di-lettura-script-diretto"></a>
#### 1. Impostazioni di lettura: script diretto

**Parametri e flusso di esecuzione:**

- La lettura non si connette.

```csharp
var enabled = UO.GetARStatus();
UO.Print(Convert.ToString(enabled));
```

<a name="uo-getarstatus-2-mappa-su-connessione---funzione-script"></a>
#### 2. Mappa su connessione - Funzione script

**Parametri e flusso di esecuzione:**

- L'impostazione AR e la connessione effettiva sono due valori separati.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var enabled = UO.GetARStatus();
    var online = UO.Connected();
    UO.Print(Convert.ToString(enabled) + " " + Convert.ToString(online));
    return null;
}
```

<a name="uo-getarstatus-3-connessione-manuale-quando-ar-è-spento---classe-scenario"></a>
#### 3. Connessione manuale quando AR è spento - classe scenario

**Parametri e flusso di esecuzione:**

- Connect consentito manualmente quando la riconnessione automatica è disabilitata.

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
        if (Truth(UO.GetARStatus() == 0) && !(Truth(UO.Connected())))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getalive"></a>
## UO.GetAlive

[Українська](UO-Topic-character#uo-getalive) · [Русский](RU-UO-Topic-character#uo-getalive) · [English](EN-UO-Topic-character#uo-getalive) · [Deutsch](DE-UO-Topic-character#uo-getalive) · [Français](FR-UO-Topic-character#uo-getalive) · [Italiano](IT-UO-Topic-character#uo-getalive) · [Español](ES-UO-Topic-character#uo-getalive) · [繁體中文](ZH-TW-UO-Topic-character#uo-getalive) · [日本語](JA-UO-Topic-character#uo-getalive) · [한국어](KO-UO-Topic-character#uo-getalive)

<a name="uo-getalive-firme-c"></a>
### Firme C#

```csharp
int UO.GetAlive();
int UO.GetAlive(object? arg0);
```

Verifica la presenza di un oggetto senza segno di morte.

<a name="uo-getalive-parametri"></a>
### Parametri

- `value` — Oggetto opzionale nei moduli visualizzati: serial per numero/stringa esadecimale, self, lasttarget o nome registrato AddObject. Questo non è type. Senza discutere, leggi self. Il testo sconosciuto in alcuni moduli causa un errore di conversione; controlla il nome prima di chiamare.

<a name="uo-getalive-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta), 0 (condizione non soddisfatta). Questo è un flag numerico: in C# controlla risultato != 0 o risultato == 0. Il confronto diretto di int con true/false e if (risultato) non è consentito. 1 - il positivo serial esiste e non è contrassegnato come morto. Il famoso elemento fornisce anche 1: questo non è il filtro mobile. Un oggetto morto/mancante dà 0.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-getalive-comportamento"></a>
### Comportamento

- Legge il modello locale: non apre il target, non richiede lo stato, non cambia il flag e non invia il pacchetto. Un oggetto distrutto è considerato mancante anche prima che la voce venga cancellata dal dizionario.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.

<a name="uo-getalive-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getalive-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetAlive();
UO.Print("GetAlive: " + Convert.ToString(result));
```

<a name="uo-getalive-1-controlla-il-tuo-stato---script-diretto"></a>
#### 1. Controlla il tuo stato - script diretto

**Parametri e flusso di esecuzione:**

- Le parentesi vuote leggono self. attivo salva il risultato una volta; true e false definiscono due rami. Print visualizza solo un messaggio di esempio.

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

<a name="uo-getalive-2-oggetto-selezionato-e-funzione-completa-readstate---funzione-script"></a>
#### 2. Oggetto selezionato e funzione completa ReadState - funzione script

**Parametri e flusso di esecuzione:**

- lasttarget – oggetto precedentemente selezionato. Exists ne verifica la presenza. obj è l'unico parametro ReadState; la funzione restituisce il risultato del comando senza modifiche. La sua definizione è inclusa nel codice copiato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-getalive-3-notare-un-cambiamento-in-mezzo-secondo-classe-di-script"></a>
#### 3. Notare un cambiamento in mezzo secondo: classe di script

**Parametri e flusso di esecuzione:**

- Due chiamate senza argomenti leggono self, UO.Wait(500) imposta 500 millisecondi. Vengono confrontate due immagini; le transizioni intermedie possono essere saltate. Non esiste un'attesa infinita.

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

---

<a name="uo-getarmor"></a>
## UO.GetArmor

[Українська](UO-Topic-character#uo-getarmor) · [Русский](RU-UO-Topic-character#uo-getarmor) · [English](EN-UO-Topic-character#uo-getarmor) · [Deutsch](DE-UO-Topic-character#uo-getarmor) · [Français](FR-UO-Topic-character#uo-getarmor) · [Italiano](IT-UO-Topic-character#uo-getarmor) · [Español](ES-UO-Topic-character#uo-getarmor) · [繁體中文](ZH-TW-UO-Topic-character#uo-getarmor) · [日本語](JA-UO-Topic-character#uo-getarmor) · [한국어](KO-UO-Topic-character#uo-getarmor)

<a name="uo-getarmor-firme-c"></a>
### Firme C#

```csharp
int UO.GetArmor();
```

Legge il campo di resistenza del personaggio attuale: armatura/resistenza fisica.

<a name="uo-getarmor-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-getarmor-valore-restituito"></a>
### Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

<a name="uo-getarmor-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.PhysicalResistance se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- PhysicalResistance - campo armatura/stato del server: il server classico può trasmettere il valore dell'armatura e le regole con resistenze possono trasmettere resistenza fisica. API non converte dall'uno all'altro e non calcola la percentuale di riduzione del danno. Armor e gli alias fisici leggono lo stesso campo.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- RegisterCharacterGetterAliases aggiunge funzioni senza argomenti mancanti e nomi in linea per il campo. I rami di compatibilità esistenti leggono lo stesso campo bridge. Il caso del nome non è importante; intrinseco senza parentesi viene riletto se non viene sovrascritto da una variabile.

<a name="uo-getarmor-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getarmor-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetArmor();
UO.Print("GetArmor: " + Convert.ToString(result));
```

<a name="uo-getarmor-1-stampa-valore-salvato---script-diretto"></a>
#### 1. Stampa valore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato di una chiamata. Convert.ToString formatta il numero per il registro. Non ci sono argomenti: puoi leggere il tuo personaggio.

```csharp
var value = UO.GetArmor();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="uo-getarmor-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- Tra prima e dopo ci sono UO.Wait(500) millisecondi; difference can be negative. Interim updates may be missed. La pausa si riferisce all'esempio, non al ritardo API.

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

<a name="uo-getarmor-3-funzione-completa-di-test-della-resistenza-minima---classe-di-script"></a>
#### 3. Funzione completa di test della resistenza minima - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=50 è un esempio di requisito, non di limite del cliente. ResistanceAtLeast rifiuta il Giocatore mancante, legge un valore e restituisce bool: true o false se valore >= minimo. La resistenza stessa non è bool. La funzione è completamente dichiarata di seguito.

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

---

<a name="uo-getcoldresist"></a>
## UO.GetColdResist

[Українська](UO-Topic-character#uo-getcoldresist) · [Русский](RU-UO-Topic-character#uo-getcoldresist) · [English](EN-UO-Topic-character#uo-getcoldresist) · [Deutsch](DE-UO-Topic-character#uo-getcoldresist) · [Français](FR-UO-Topic-character#uo-getcoldresist) · [Italiano](IT-UO-Topic-character#uo-getcoldresist) · [Español](ES-UO-Topic-character#uo-getcoldresist) · [繁體中文](ZH-TW-UO-Topic-character#uo-getcoldresist) · [日本語](JA-UO-Topic-character#uo-getcoldresist) · [한국어](KO-UO-Topic-character#uo-getcoldresist)

<a name="uo-getcoldresist-firme-c"></a>
### Firme C#

```csharp
int UO.GetColdResist();
```

Legge il campo di resistenza del personaggio attuale: freddo.

<a name="uo-getcoldresist-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-getcoldresist-valore-restituito"></a>
### Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

<a name="uo-getcoldresist-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.ColdResistance se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- I campi elementari sono estesi CharacterStatus (0x11), type >= 4. Il comando stesso non controlla l'epoca del server. Lo stato compatto/vecchio senza questi campi lascia la cache precedente; Il nuovo Giocatore è inizialmente 0. La Resistenza al Veleno non è una bandiera Poisoned; Inoltre non è un'abilità di resistenza agli incantesimi.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- RegisterCharacterGetterAliases aggiunge funzioni senza argomenti mancanti e nomi in linea per il campo. I rami di compatibilità esistenti leggono lo stesso campo bridge. Il caso del nome non è importante; intrinseco senza parentesi viene riletto se non viene sovrascritto da una variabile.

<a name="uo-getcoldresist-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getcoldresist-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetColdResist();
UO.Print("GetColdResist: " + Convert.ToString(result));
```

<a name="uo-getcoldresist-1-stampa-valore-salvato---script-diretto"></a>
#### 1. Stampa valore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato di una chiamata. Convert.ToString formatta il numero per il registro. Non ci sono argomenti: puoi leggere il tuo personaggio.

```csharp
var value = UO.GetColdResist();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="uo-getcoldresist-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- Tra prima e dopo ci sono UO.Wait(500) millisecondi; difference can be negative. Interim updates may be missed. La pausa si riferisce all'esempio, non al ritardo API.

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

<a name="uo-getcoldresist-3-funzione-completa-di-test-della-resistenza-minima---classe-di-script"></a>
#### 3. Funzione completa di test della resistenza minima - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=50 è un esempio di requisito, non di limite del cliente. ResistanceAtLeast rifiuta il Giocatore mancante, legge un valore e restituisce bool: true o false se valore >= minimo. La resistenza stessa non è bool. La funzione è completamente dichiarata di seguito.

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

---

<a name="uo-getdead"></a>
## UO.GetDead

[Українська](UO-Topic-character#uo-getdead) · [Русский](RU-UO-Topic-character#uo-getdead) · [English](EN-UO-Topic-character#uo-getdead) · [Deutsch](DE-UO-Topic-character#uo-getdead) · [Français](FR-UO-Topic-character#uo-getdead) · [Italiano](IT-UO-Topic-character#uo-getdead) · [Español](ES-UO-Topic-character#uo-getdead) · [繁體中文](ZH-TW-UO-Topic-character#uo-getdead) · [日本語](JA-UO-Topic-character#uo-getdead) · [한국어](KO-UO-Topic-character#uo-getdead)

<a name="uo-getdead-firme-c"></a>
### Firme C#

```csharp
int UO.GetDead();
int UO.GetDead(object? arg0);
```

Controlla la morte del personaggio.

<a name="uo-getdead-parametri"></a>
### Parametri

- `value` — Oggetto opzionale nei moduli visualizzati: serial per numero/stringa esadecimale, self, lasttarget o nome registrato AddObject. Questo non è type. Senza discutere, leggi self. Il testo sconosciuto in alcuni moduli causa un errore di conversione; controlla il nome prima di chiamare.

<a name="uo-getdead-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta), 0 (condizione non soddisfatta). Questo è un flag numerico: in C# controlla risultato != 0 o risultato == 0. Il confronto diretto di int con true/false e if (risultato) non è consentito. 1 - mobile ha IsDead, 0 non ha segno o mobile è assente. HP=0 di per sé non significa morte.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-getdead-comportamento"></a>
### Comportamento

- Legge il modello locale: non apre il target, non richiede lo stato, non cambia il flag e non invia il pacchetto. Un oggetto distrutto è considerato mancante anche prima che la voce venga cancellata dal dizionario.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.

<a name="uo-getdead-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getdead-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetDead();
UO.Print("GetDead: " + Convert.ToString(result));
```

<a name="uo-getdead-1-controlla-il-tuo-stato---script-diretto"></a>
#### 1. Controlla il tuo stato - script diretto

**Parametri e flusso di esecuzione:**

- Le parentesi vuote leggono self. attivo salva il risultato una volta; true e false definiscono due rami. Print visualizza solo un messaggio di esempio.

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

<a name="uo-getdead-2-oggetto-selezionato-e-funzione-completa-readstate---funzione-script"></a>
#### 2. Oggetto selezionato e funzione completa ReadState - funzione script

**Parametri e flusso di esecuzione:**

- lasttarget – oggetto precedentemente selezionato. Exists ne verifica la presenza. obj è l'unico parametro ReadState; la funzione restituisce il risultato del comando senza modifiche. La sua definizione è inclusa nel codice copiato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-getdead-3-notare-un-cambiamento-in-mezzo-secondo-classe-di-script"></a>
#### 3. Notare un cambiamento in mezzo secondo: classe di script

**Parametri e flusso di esecuzione:**

- Due chiamate senza argomenti leggono self, UO.Wait(500) imposta 500 millisecondi. Vengono confrontate due immagini; le transizioni intermedie possono essere saltate. Non esiste un'attesa infinita.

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

---

<a name="uo-getdex"></a>
## UO.GetDex

[Українська](UO-Topic-character#uo-getdex) · [Русский](RU-UO-Topic-character#uo-getdex) · [English](EN-UO-Topic-character#uo-getdex) · [Deutsch](DE-UO-Topic-character#uo-getdex) · [Français](FR-UO-Topic-character#uo-getdex) · [Italiano](IT-UO-Topic-character#uo-getdex) · [Español](ES-UO-Topic-character#uo-getdex) · [繁體中文](ZH-TW-UO-Topic-character#uo-getdex) · [日本語](JA-UO-Topic-character#uo-getdex) · [한국어](KO-UO-Topic-character#uo-getdex)

<a name="uo-getdex-firme-c"></a>
### Firme C#

```csharp
int UO.GetDex();
int UO.GetDex(object? arg0);
```

Legge l'agilità attuale (Dexterity, DEX) del personaggio.

<a name="uo-getdex-parametri"></a>
### Parametri

- `ObjID` — ObjID solo nella forma mostrata, con un argomento: numero di carattere serial, stringa esadecimale decimale/0x, "self", "lasttarget" o nome AddObject. Seleziona un oggetto diverso da graphic/type. Senza argomenti, viene letto il carattere corrente.

<a name="uo-getdex-valore-restituito"></a>
### Valore restituito

int — punti statistici attuali, 0..65535 nel modello client; non percentuale, ID, abilità, modalità di blocco o bool. 0 significa anche carattere mancante/cancellato o oggetto inaccessibile. Confrontare con il requisito numerico, non == true. Questo non è un limite statistico o un valore base garantito senza modificatori.

<a name="uo-getdex-comportamento"></a>
### Comportamento

- Sono supportati () per self e (ObjID) per un oggetto esplicito. Non ci sono altri argomenti facoltativi.
- Legge Player.Dexterity se Player esiste e non è stato distrutto; altrimenti 0. Un personaggio morto presente non è un oggetto rimosso. La statistica non viene calcolata da HP, mana o resistenza.
- GetStr/GetInt/GetDex accetta ObjID. I dati PlayerMobile sono disponibili solo per self; per un altro serial - 0, anche per mobile caricato. Le caratteristiche di qualcun altro non vengono sostituite o indovinate.
- Invoca letture sul flusso di gioco con la possibilità di annullare l'attesa tramite script. Non interroga lo stato, non apre il target, non invia un pacchetto, non cambia le caratteristiche e non aggiunge ritardo.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- Nomi caratteristici equivalenti con UO. e senza di essa, non fa distinzione tra maiuscole e minuscole: `Dex Dexterity GetDex GetDexterity`.
- ExecuteClientApiCompatibility.Arg prima risolve il nome dell'oggetto, quindi converte il numero. Una stringa non numerica sconosciuta provoca un errore di conversione, non un obiettivo. double è ridotto a int, Array/void è ridotto a 0. Per selezionare un personaggio, usa il serial corretto, non tali trasformazioni.

<a name="uo-getdex-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getdex-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetDex();
UO.Print("GetDex: " + Convert.ToString(result));
```

<a name="uo-getdex-1-leggere-e-visualizzare-punti---script-diretto"></a>
#### 1. Leggere e visualizzare punti - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato numerico; Convert.ToString lo formatta semplicemente per la rivista. Non ci sono argomenti o azioni dei personaggi.

```csharp
var value = UO.GetDex();
UO.Print("Dexterity: " + Convert.ToString(value));
```

<a name="uo-getdex-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- prima e dopo 1000 ms separati; UO.Wait aggiunto all'esempio. change=after-before può essere positivo, zero o negativo. Di per sé, non distingue tra tutti gli aggiornamenti intermedi e l'uscita dal mondo.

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

<a name="uo-getdex-3-funzione-di-convalida-dei-requisiti-completa---classe-di-script"></a>
#### 3. Funzione di convalida dei requisiti completa - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=80 è un esempio di requisito, non di limite del cliente. AttributeAtLeast(minimo) rifiuta il carattere mancante, legge la caratteristica una volta e restituisce bool: true o false se >= minimo. Il significato logico è dato dal confronto, non dalla caratteristica stessa.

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

<a name="uo-getdex-4-seleziona-il-carattere-tramite-serial-e-il-nome-delloggetto---script-diretto"></a>
#### 4. Seleziona il carattere tramite serial e il nome dell'oggetto - script diretto

**Parametri e flusso di esecuzione:**

- id è il risultato di UO.Self(), non type. AddObject memorizza ID come statSubject senza ambito perché è specificato il secondo argomento. Entrambe le chiamate selezionano lo stesso carattere, ma le letture non sono atomiche.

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

---

<a name="uo-getdexterity"></a>
## UO.GetDexterity

[Українська](UO-Topic-character#uo-getdexterity) · [Русский](RU-UO-Topic-character#uo-getdexterity) · [English](EN-UO-Topic-character#uo-getdexterity) · [Deutsch](DE-UO-Topic-character#uo-getdexterity) · [Français](FR-UO-Topic-character#uo-getdexterity) · [Italiano](IT-UO-Topic-character#uo-getdexterity) · [Español](ES-UO-Topic-character#uo-getdexterity) · [繁體中文](ZH-TW-UO-Topic-character#uo-getdexterity) · [日本語](JA-UO-Topic-character#uo-getdexterity) · [한국어](KO-UO-Topic-character#uo-getdexterity)

<a name="uo-getdexterity-firme-c"></a>
### Firme C#

```csharp
int UO.GetDexterity();
```

Legge l'agilità attuale (Dexterity, DEX) del personaggio.

<a name="uo-getdexterity-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-getdexterity-valore-restituito"></a>
### Valore restituito

int — punti statistici attuali, 0..65535 nel modello client; non percentuale, ID, abilità, modalità di blocco o bool. 0 significa anche carattere mancante/cancellato o oggetto inaccessibile. Confrontare con il requisito numerico, non == true. Questo non è un limite statistico o un valore base garantito senza modificatori.

<a name="uo-getdexterity-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- Legge Player.Dexterity se Player esiste e non è stato distrutto; altrimenti 0. Un personaggio morto presente non è un oggetto rimosso. La statistica non viene calcolata da HP, mana o resistenza.
- GetStr/GetInt/GetDex accetta ObjID. I dati PlayerMobile sono disponibili solo per self; per un altro serial - 0, anche per mobile caricato. Le caratteristiche di qualcun altro non vengono sostituite o indovinate.
- Invoca letture sul flusso di gioco con la possibilità di annullare l'attesa tramite script. Non interroga lo stato, non apre il target, non invia un pacchetto, non cambia le caratteristiche e non aggiunge ritardo.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- Nomi caratteristici equivalenti con UO. e senza di essa, non fa distinzione tra maiuscole e minuscole: `Dex Dexterity GetDex GetDexterity`.

<a name="uo-getdexterity-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getdexterity-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetDexterity();
UO.Print("GetDexterity: " + Convert.ToString(result));
```

<a name="uo-getdexterity-1-leggere-e-visualizzare-punti---script-diretto"></a>
#### 1. Leggere e visualizzare punti - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato numerico; Convert.ToString lo formatta semplicemente per la rivista. Non ci sono argomenti o azioni dei personaggi.

```csharp
var value = UO.GetDexterity();
UO.Print("Dexterity: " + Convert.ToString(value));
```

<a name="uo-getdexterity-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- prima e dopo 1000 ms separati; UO.Wait aggiunto all'esempio. change=after-before può essere positivo, zero o negativo. Di per sé, non distingue tra tutti gli aggiornamenti intermedi e l'uscita dal mondo.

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

<a name="uo-getdexterity-3-funzione-di-convalida-dei-requisiti-completa---classe-di-script"></a>
#### 3. Funzione di convalida dei requisiti completa - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=80 è un esempio di requisito, non di limite del cliente. AttributeAtLeast(minimo) rifiuta il carattere mancante, legge la caratteristica una volta e restituisce bool: true o false se >= minimo. Il significato logico è dato dal confronto, non dalla caratteristica stessa.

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

---

<a name="uo-getenergyresist"></a>
## UO.GetEnergyResist

[Українська](UO-Topic-character#uo-getenergyresist) · [Русский](RU-UO-Topic-character#uo-getenergyresist) · [English](EN-UO-Topic-character#uo-getenergyresist) · [Deutsch](DE-UO-Topic-character#uo-getenergyresist) · [Français](FR-UO-Topic-character#uo-getenergyresist) · [Italiano](IT-UO-Topic-character#uo-getenergyresist) · [Español](ES-UO-Topic-character#uo-getenergyresist) · [繁體中文](ZH-TW-UO-Topic-character#uo-getenergyresist) · [日本語](JA-UO-Topic-character#uo-getenergyresist) · [한국어](KO-UO-Topic-character#uo-getenergyresist)

<a name="uo-getenergyresist-firme-c"></a>
### Firme C#

```csharp
int UO.GetEnergyResist();
```

Legge il campo di resistenza del personaggio attuale: energia.

<a name="uo-getenergyresist-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-getenergyresist-valore-restituito"></a>
### Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

<a name="uo-getenergyresist-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.EnergyResistance se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- I campi elementari sono estesi CharacterStatus (0x11), type >= 4. Il comando stesso non controlla l'epoca del server. Lo stato compatto/vecchio senza questi campi lascia la cache precedente; Il nuovo Giocatore è inizialmente 0. La Resistenza al Veleno non è una bandiera Poisoned; Inoltre non è un'abilità di resistenza agli incantesimi.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- RegisterCharacterGetterAliases aggiunge funzioni senza argomenti mancanti e nomi in linea per il campo. I rami di compatibilità esistenti leggono lo stesso campo bridge. Il caso del nome non è importante; intrinseco senza parentesi viene riletto se non viene sovrascritto da una variabile.

<a name="uo-getenergyresist-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getenergyresist-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetEnergyResist();
UO.Print("GetEnergyResist: " + Convert.ToString(result));
```

<a name="uo-getenergyresist-1-stampa-valore-salvato---script-diretto"></a>
#### 1. Stampa valore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato di una chiamata. Convert.ToString formatta il numero per il registro. Non ci sono argomenti: puoi leggere il tuo personaggio.

```csharp
var value = UO.GetEnergyResist();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="uo-getenergyresist-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- Tra prima e dopo ci sono UO.Wait(500) millisecondi; difference can be negative. Interim updates may be missed. La pausa si riferisce all'esempio, non al ritardo API.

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

<a name="uo-getenergyresist-3-funzione-completa-di-test-della-resistenza-minima---classe-di-script"></a>
#### 3. Funzione completa di test della resistenza minima - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=50 è un esempio di requisito, non di limite del cliente. ResistanceAtLeast rifiuta il Giocatore mancante, legge un valore e restituisce bool: true o false se valore >= minimo. La resistenza stessa non è bool. La funzione è completamente dichiarata di seguito.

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

---

<a name="uo-getequipment"></a>
## UO.GetEquipment

[Українська](UO-Topic-character#uo-getequipment) · [Русский](RU-UO-Topic-character#uo-getequipment) · [English](EN-UO-Topic-character#uo-getequipment) · [Deutsch](DE-UO-Topic-character#uo-getequipment) · [Français](FR-UO-Topic-character#uo-getequipment) · [Italiano](IT-UO-Topic-character#uo-getequipment) · [Español](ES-UO-Topic-character#uo-getequipment) · [繁體中文](ZH-TW-UO-Topic-character#uo-getequipment) · [日本語](JA-UO-Topic-character#uo-getequipment) · [한국어](KO-UO-Topic-character#uo-getequipment)

<a name="uo-getequipment-firme-c"></a>
### Firme C#

```csharp
dynamic UO.GetEquipment(object? arg0);
```

Legge l'elenco delle apparecchiature su livelli di oggetti diversi da zero.

<a name="uo-getequipment-parametri"></a>
### Parametri

- `ID` — Seriale/ID di un oggetto specifico: int, stringa decimale/esadecimale o set alias self, backpack, lasttarget, lastobject o nome AddObject. Questo non è graphic/type. Le righe my/backpack selezionano lo zaino. Seleziona solo il terreno esplicito 0, "0" o "ground". Un alias sconosciuto, uno zaino mancante, un ID negativo o un tipo di valore inappropriato risultano in un array vuoto.

<a name="uo-getequipment-valore-restituito"></a>
### Valore restituito

Array<int> - serial di ciascun elemento il cui contenitore è ID e il livello non è uguale a Non valido. Per ground/0 viene restituito un Array vuoto. Senza voci, viene restituito un Array vuoto. L'elenco contiene ID, non type e nessun livello.

<a name="uo-getequipment-comportamento"></a>
### Comportamento

- Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server.
- Array - array con indici a partire da 0. Salvalo in var, controlla ArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire.
- Non è previsto l'attraversamento ricorsivo di sacchetti annidati, l'ordinamento della distanza, il filtro Ignore o FindDistance/FindVertical. La normale istantanea FindType rimane invariata.
- GetEquipment(self) include lo zaino e altri strati noti diversi da zero; Il semplice fatto di uno strato non significa che si indossa un'arma o un'armatura. GetContent(self) può includere equipaggiamento perché il suo genitore è un personaggio.

<a name="uo-getequipment-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getequipment-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetEquipment("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getequipment-1-ottieni-la-dimensione-dellelenco-script-diretto"></a>
#### 1. Ottieni la dimensione dell'elenco: script diretto

**Parametri e flusso di esecuzione:**

- ID="self" - vengono selezionati il ​​personaggio corrente, i suoi oggetti diretti con un Livello diverso da zero.
- Lunghezza - numero di record/ID. Questo non è l'importo dell'importo in pile. L'elenco vuoto dà 0.

```csharp
var items = UO.GetEquipment("self");
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getequipment-2-attraversa-tutto-trovato-id---funzione-script"></a>
#### 2. Attraversa tutto trovato ID - funzione script

**Parametri e flusso di esecuzione:**

- ID="self" - vengono selezionati il ​​personaggio corrente, i suoi oggetti diretti con un Livello diverso da zero.
- elementi[i] — numerico serial. Hex viene utilizzato solo per l'output. Il ciclo non accede all'ultimo indice.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetEquipment("self");
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getequipment-3-controlla-il-primo-record-prima-di-leggere---classe-di-script"></a>
#### 3. Controlla il primo record prima di leggere - Classe di script

**Parametri e flusso di esecuzione:**

- ID="self" - vengono selezionati il ​​personaggio corrente, i suoi oggetti diretti con un Livello diverso da zero.
- Vengono controllate due cose diverse: il record nell'istantanea e l'esistenza dell'oggetto adesso. L'ordine senza una cernita esplicita non significa vicinanza.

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
        var items = UO.GetEquipment("self");
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getfireresist"></a>
## UO.GetFireResist

[Українська](UO-Topic-character#uo-getfireresist) · [Русский](RU-UO-Topic-character#uo-getfireresist) · [English](EN-UO-Topic-character#uo-getfireresist) · [Deutsch](DE-UO-Topic-character#uo-getfireresist) · [Français](FR-UO-Topic-character#uo-getfireresist) · [Italiano](IT-UO-Topic-character#uo-getfireresist) · [Español](ES-UO-Topic-character#uo-getfireresist) · [繁體中文](ZH-TW-UO-Topic-character#uo-getfireresist) · [日本語](JA-UO-Topic-character#uo-getfireresist) · [한국어](KO-UO-Topic-character#uo-getfireresist)

<a name="uo-getfireresist-firme-c"></a>
### Firme C#

```csharp
int UO.GetFireResist();
```

Legge il campo di resistenza del personaggio attuale: fuoco.

<a name="uo-getfireresist-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-getfireresist-valore-restituito"></a>
### Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

<a name="uo-getfireresist-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.FireResistance se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- I campi elementari sono estesi CharacterStatus (0x11), type >= 4. Il comando stesso non controlla l'epoca del server. Lo stato compatto/vecchio senza questi campi lascia la cache precedente; Il nuovo Giocatore è inizialmente 0. La Resistenza al Veleno non è una bandiera Poisoned; Inoltre non è un'abilità di resistenza agli incantesimi.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- RegisterCharacterGetterAliases aggiunge funzioni senza argomenti mancanti e nomi in linea per il campo. I rami di compatibilità esistenti leggono lo stesso campo bridge. Il caso del nome non è importante; intrinseco senza parentesi viene riletto se non viene sovrascritto da una variabile.

<a name="uo-getfireresist-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getfireresist-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetFireResist();
UO.Print("GetFireResist: " + Convert.ToString(result));
```

<a name="uo-getfireresist-1-stampa-valore-salvato---script-diretto"></a>
#### 1. Stampa valore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato di una chiamata. Convert.ToString formatta il numero per il registro. Non ci sono argomenti: puoi leggere il tuo personaggio.

```csharp
var value = UO.GetFireResist();
UO.Print("FireResistance: " + Convert.ToString(value));
```

<a name="uo-getfireresist-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- Tra prima e dopo ci sono UO.Wait(500) millisecondi; difference can be negative. Interim updates may be missed. La pausa si riferisce all'esempio, non al ritardo API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetFireResist();
    await Delay(500);
    var after = UO.GetFireResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getfireresist-3-funzione-completa-di-test-della-resistenza-minima---classe-di-script"></a>
#### 3. Funzione completa di test della resistenza minima - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=50 è un esempio di requisito, non di limite del cliente. ResistanceAtLeast rifiuta il Giocatore mancante, legge un valore e restituisce bool: true o false se valore >= minimo. La resistenza stessa non è bool. La funzione è completamente dichiarata di seguito.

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

        var value = UO.GetFireResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getflying"></a>
## UO.GetFlying

[Українська](UO-Topic-character#uo-getflying) · [Русский](RU-UO-Topic-character#uo-getflying) · [English](EN-UO-Topic-character#uo-getflying) · [Deutsch](DE-UO-Topic-character#uo-getflying) · [Français](FR-UO-Topic-character#uo-getflying) · [Italiano](IT-UO-Topic-character#uo-getflying) · [Español](ES-UO-Topic-character#uo-getflying) · [繁體中文](ZH-TW-UO-Topic-character#uo-getflying) · [日本語](JA-UO-Topic-character#uo-getflying) · [한국어](KO-UO-Topic-character#uo-getflying)

<a name="uo-getflying-firme-c"></a>
### Firme C#

```csharp
int UO.GetFlying();
int UO.GetFlying(object? arg0);
```

Controlla se il personaggio sta attualmente volando. Questo di solito è necessario per Gargoyle: ad esempio prima di iniziare una rotta o prima di richiedere l'abilitazione di un volo. Risponde alla domanda "il mio personaggio sta volando adesso?" senza discussione. Il comando legge solo lo stato: non abilita il volo, l'atterraggio o il movimento del personaggio.

<a name="uo-getflying-parametri"></a>
### Parametri

- `value` - Carattere serial opzionale: numero, stringa esadecimale, self, lasttarget o nome memorizzato tramite UO.AddObject. Senza discussione, il tuo personaggio viene utilizzato. Questo è ID dello specifico mobile, non graphic/type e non la coordinata di Z. Un nome sconosciuto, mancante/rimosso mobile o un elemento dà 0.

<a name="uo-getflying-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta), 0 (condizione non soddisfatta). Questo è un flag numerico: in C# controlla risultato != 0 o risultato == 0. Il confronto diretto di int con true/false e if (risultato) non è consentito. 1 - mobile ha IsFlying, 0 non ha flag o mobile manca. L'altitudine Z di per sé non significa volo.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-getflying-comportamento"></a>
### Comportamento

- La principale applicazione di gioco è il volo di Gargoyle. Il getter però non controlla la corsa: in questo client legge il bit 0x04 del mobile con versione del protocollo 7.0.0.0 e successive. Sul vecchio protocollo restituisce 0. Stare su un tetto, la Z alta, le animazioni delle ali o la stessa corsa dei Gargoyle non sono prova che il volo sia abilitato.
- C'è un UO.ToggleFly() separato per cambiare stato: invia una richiesta di commutazione anziché un comando di "accensione". Se stai già volando, una chiamata ripetuta richiede l'atterraggio. Il server potrebbe non funzionare; dopo la richiesta, leggere nuovamente Flying con un'attesa limitata. false è possibile anche senza personaggi/dati disponibili, quindi controlla Connected prima di giocare.
- Legge il modello locale: non apre il target, non richiede lo stato, non cambia il flag e non invia il pacchetto. Un oggetto distrutto è considerato mancante anche prima che la voce venga cancellata dal dizionario.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.

<a name="uo-getflying-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getflying-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetFlying();
UO.Print("GetFlying: " + Convert.ToString(result));
```

<a name="uo-getflying-1-controlla-la-modalità-prima-della-successiva-istruzione-di-script-script-diretto"></a>
#### 1. Controlla la modalità prima della successiva istruzione di script: script diretto

**Parametri e flusso di esecuzione:**

- Le parentesi vuote indicano self. true è uguale a 1, false è uguale a 0; se UO.Flying() { ... } è accettabile. Questo esempio non cambia nulla.

```csharp
var active = UO.GetFlying();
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

<a name="uo-getflying-2-controlla-il-carattere-precedentemente-selezionato---la-funzione-dello-script"></a>
#### 2. Controlla il carattere precedentemente selezionato - la funzione dello script

**Parametri e flusso di esecuzione:**

- ReadState(obj) prende serial/alias e restituisce lo stato. La definizione completa è riportata di seguito; l'assenza di un oggetto viene gestita prima della lettura. Anche il carattere di qualcun altro viene controllato rispetto ai dati già ricevuti dal client.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

    return UO.GetFlying(obj);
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

<a name="uo-getflying-3-richiedi-un-volo-una-volta-e-attendi-il-risultato-lezione-di-scenario"></a>
#### 3. Richiedi un volo una volta e attendi il risultato: lezione di scenario

**Parametri e flusso di esecuzione:**

- L'esempio è per il tuo Gargoyle su un server che supporta il volo. EnsureFlight(timeoutMs) restituisce 1/true se si osserva il volo, altrimenti 0/false. 2000 — limite di attesa in millisecondi; controlla ogni 50 ms. Se stai già volando, ToggleFly non viene chiamato. Viene inviata al massimo una richiesta, poi viene controllato lo stato della risposta. La pausa dello script/il ritardo della pianificazione può aumentare il tempo reale.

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

        if (Truth(UO.GetFlying()))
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

            if (Truth(UO.GetFlying()))
            {
                return true;
            }

            await Delay(50);
            waited += 50;
        }

        return UO.GetFlying();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getfrozen"></a>
## UO.GetFrozen

[Українська](UO-Topic-character#uo-getfrozen) · [Русский](RU-UO-Topic-character#uo-getfrozen) · [English](EN-UO-Topic-character#uo-getfrozen) · [Deutsch](DE-UO-Topic-character#uo-getfrozen) · [Français](FR-UO-Topic-character#uo-getfrozen) · [Italiano](IT-UO-Topic-character#uo-getfrozen) · [Español](ES-UO-Topic-character#uo-getfrozen) · [繁體中文](ZH-TW-UO-Topic-character#uo-getfrozen) · [日本語](JA-UO-Topic-character#uo-getfrozen) · [한국어](KO-UO-Topic-character#uo-getfrozen)

<a name="uo-getfrozen-firme-c"></a>
### Firme C#

```csharp
int UO.GetFrozen();
int UO.GetFrozen(object? arg0);
```

Controlla il flag di paralisi del personaggio noto al client.

<a name="uo-getfrozen-parametri"></a>
### Parametri

- `value` - Opzionale serial/ID mobile: numero, stringa esadecimale, self, lasttarget o altro nome di oggetto standard o nome AddObject. Questo non è graphic/type. Senza argomento, viene utilizzato self. Il nome sconosciuto viene risolto in 0; l'obiettivo non si apre.

<a name="uo-getfrozen-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta) - caricato mobile ha flag IsParalyzed; 0 (condizione non soddisfatta) - nessun flag, mobile sconosciuto, eliminato o l'oggetto è un elemento. Questo non è un momento di paralisi e non garantisce la capacità di muoversi con un risultato di 0.

<a name="uo-getfrozen-comportamento"></a>
### Comportamento

- Usa Paralyzed per controllare la bandiera della paralisi. Le opzioni Is/Get, GetParalisa, Frozen e GetLocked leggono lo stesso flag.
- Il comando legge solo i dati locali. Non applica né rimuove la paralisi, non ne attende la fine e non invia una richiesta di aggiornamento al server.
- Il risultato di questo comando è di tipo int: usa if (valore != 0) o if (valore == 0). Non sono consentiti confronti diretti con true/false e if (valore) in C#. Il valore conserva il significato del flag, non la quantità o ID.

<a name="uo-getfrozen-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getfrozen-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetFrozen();
UO.Print("GetFrozen: " + Convert.ToString(result));
```

<a name="uo-getfrozen-1-mettiti-alla-prova-tramite-true---script-diretto"></a>
#### 1. Mettiti alla prova tramite true - script diretto

**Parametri e flusso di esecuzione:**

- Le parentesi vuote selezionano self. lo stato memorizza un'istantanea della bandiera; true è la costante numerica 1.
- Un risultato di false non esclude un muro, mancanza di resistenza o altro motivo per fermarsi.

```csharp
var state = UO.GetFrozen();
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

<a name="uo-getfrozen-2-controlla-la-funzione-script-mobile-selezionata"></a>
#### 2. Controlla la funzione script mobile selezionata

**Parametri e flusso di esecuzione:**

- target memorizza la stringa esadecimale serial dell'ultimo target. IsNpc controlla che sia il mobile caricato, giocatori compresi.
- Il comando con l'argomento legge target. Non sceglie un nuovo personaggio né cambia lasttarget.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetFrozen(target);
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

<a name="uo-getfrozen-3-attesa-limitata-per-la-rimozione-della-paralisi---classe-scenario"></a>
#### 3. Attesa limitata per la rimozione della paralisi - classe scenario

**Parametri e flusso di esecuzione:**

- Non più di 10 pause per 100 ms. Ogni chiamata senza argomento rilegge self.
- Dopo il ciclo, la presenza di self viene controllata separatamente. Questa è un'osservazione per circa un secondo più l'esecuzione dei comandi e non una rimozione garantita della paralisi.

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
        while (Truth(Truth(UO.GetFrozen()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.GetFrozen()) == false))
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

---

<a name="uo-getgold"></a>
## UO.GetGold

[Українська](UO-Topic-character#uo-getgold) · [Русский](RU-UO-Topic-character#uo-getgold) · [English](EN-UO-Topic-character#uo-getgold) · [Deutsch](DE-UO-Topic-character#uo-getgold) · [Français](FR-UO-Topic-character#uo-getgold) · [Italiano](IT-UO-Topic-character#uo-getgold) · [Español](ES-UO-Topic-character#uo-getgold) · [繁體中文](ZH-TW-UO-Topic-character#uo-getgold) · [日本語](JA-UO-Topic-character#uo-getgold) · [한국어](KO-UO-Topic-character#uo-getgold)

<a name="uo-getgold-firme-c"></a>
### Firme C#

```csharp
dynamic UO.GetGold();
```

Legge la quantità di oro dallo stato attuale del personaggio.

<a name="uo-getgold-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-getgold-valore-restituito"></a>
### Valore restituito

int/double — somma non negativa 0..4294967295. Fino a 2147483647 compreso, viene restituito un int, sopra - un double (Double), che rappresenta esattamente qualsiasi intero senza segno 32 bit. 0 significa anche nessun giocatore attualmente non eliminato o importo ricevuto. Non è bool, ID, numero di stack o attraversamento di zaino/banca.

<a name="uo-getgold-comportamento"></a>
### Comportamento

- Non ci sono parametri. Legge la cache Player.Gold da CharacterStatus (0x11). Il server determina quale oro è incluso nel suo contatore; la squadra non fruga le borse né chiede saldi bancari. Nessun giocatore/giocatore distrutto - 0; un regalo fantasma può mantenere un importo di status.
- ReadGoldValue legge bridge.Gold una volta. Il vecchio bridge C# mantiene la firma Int32 e trasmette bit UInt32. la conversione non controllata ripristina la somma senza segno; una piccola quantità diventa int, una grande quantità diventa double. La parte più significativa non rende più il saldo negativo. La conversione è locale, non ci sono pacchetti.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.

<a name="uo-getgold-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getgold-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetGold();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgold-1-prelevare-limporto-ricevuto---script-diretto"></a>
#### 1. Prelevare l'importo ricevuto - script diretto

**Parametri e flusso di esecuzione:**

- importo memorizza un risultato; Convert.ToString lo formatta per la rivista. L’oro non viene cercato, trasportato o speso.

```csharp
var amount = UO.GetGold();
UO.Print("Status gold: " + Convert.ToString(amount));
```

<a name="uo-getgold-2-funzione-completa-canafford-con-un-prezzo-elevato---funzione-script"></a>
#### 2. Funzione completa CanAfford con un prezzo elevato - funzione script

**Parametri e flusso di esecuzione:**

- price=3000000000.0 è un esempio di prezzo, non di limite. CanAfford(prezzo) rifiuta un prezzo negativo o nessun giocatore, legge l'importo una volta e restituisce bool: true o false se importo >= prezzo. L'importo in sé non è bool. La funzione è completamente definita di seguito.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var price = 3000000000.0;
    if (Truth(Truth(CanAfford(price)) == true))
    {
        UO.Print("Local balance is sufficient");
    }
    else
    {
        UO.Print("Local check failed");
    }

    return null;
}

dynamic CanAfford(dynamic price)
{
    if (Truth(price < 0) || Truth(UO.Self() == 0))
    {
        return false;
    }

    var amount = UO.GetGold();
    return amount >= price;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgold-3-osserva-la-modifica-del-saldo---classe-di-script"></a>
#### 3. Osserva la modifica del saldo - Classe di script

**Parametri e flusso di esecuzione:**

- prima/dopo separa UO.Wait(500) millisecondi. differenza=dopo-prima può essere negativa quando il saldo diminuisce; Non si tratta di un overflow del contatore fisso senza segno. Potrebbero mancare aggiornamenti temporanei e modifiche ai personaggi.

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
        var before = UO.GetGold();
        await Delay(500);
        var after = UO.GetGold();
        var difference = after - before;
        UO.Print("Balance change: " + Convert.ToString(difference));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-gethp"></a>
## UO.GetHP

[Українська](UO-Topic-character#uo-gethp) · [Русский](RU-UO-Topic-character#uo-gethp) · [English](EN-UO-Topic-character#uo-gethp) · [Deutsch](DE-UO-Topic-character#uo-gethp) · [Français](FR-UO-Topic-character#uo-gethp) · [Italiano](IT-UO-Topic-character#uo-gethp) · [Español](ES-UO-Topic-character#uo-gethp) · [繁體中文](ZH-TW-UO-Topic-character#uo-gethp) · [日本語](JA-UO-Topic-character#uo-gethp) · [한국어](KO-UO-Topic-character#uo-gethp)

<a name="uo-gethp-firme-c"></a>
### Firme C#

```csharp
int UO.GetHP();
int UO.GetHP(object? arg0);
```

Legge l'integrità attuale dal modello locale.

<a name="uo-gethp-parametri"></a>
### Parametri

- `ObjID` — Oggetto opzionale nei moduli visualizzati: serial per numero/stringa esadecimale, self, lasttarget o nome registrato AddObject. Questo non è type. Senza discutere, leggi self. Il testo sconosciuto in alcuni moduli causa un errore di conversione; controlla il nome prima di chiamare.
- `id` — Oggetto opzionale nei moduli visualizzati: serial per numero/stringa esadecimale, self, lasttarget o nome registrato AddObject. Questo non è type. Senza discutere, leggi self. Il testo sconosciuto in alcuni moduli causa un errore di conversione; controlla il nome prima di chiamare.

<a name="uo-gethp-valore-restituito"></a>
### Valore restituito

int è il valore del campo Hits, non la percentuale e non bool. 0 può essere un valore reale o un'indicazione di dati mancanti. Il massimo zero non può essere utilizzato come divisore. Per mobile di qualcun altro i significati potrebbero essere sconosciuti. HP/HitsMax può contenere la scala relativa del server anziché i punti esatti. HP=0 non prova la morte; c'è Dead/IsDead per questo.

<a name="uo-gethp-comportamento"></a>
### Comportamento

- Il comando non apre lo stato e non richiede un aggiornamento del server. Il client legge solo i dati già caricati. Non cambia caratteristiche e non invia pacchetti.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.
- Durante la lettura di un oggetto, World.Get rifiuta l'o mancante o IsDestroyed e risulta in 0. HP/HitsMax vengono letti dall'Entità, inclusi gli elementi con questi campi; Mana/Stamina - solo per dispositivi mobili. Senza discutere, leggi self. La variante con lo stesso nome senza parametri non ha necessariamente una variante con ID: vedi firme.
- La lettura senza argomenti restituisce anche 0 per un giocatore scomparso o distrutto. Questo vale anche per Mana/Stamina diretti e i loro massimi, non solo per le forme World.Get. Un personaggio morto presente può conservare valori.

<a name="uo-gethp-esempio-csx"></a>
### Esempio .csx

```csharp
int hp = UO.GetHP();
UO.Print($"HP = {hp}");
```

<a name="uo-gethp-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-gethp-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetHP();
UO.Print("GetHP: " + Convert.ToString(result));
```

<a name="uo-gethp-1-stampa-il-valore-del-tuo-personaggio---sceneggiatura-diretta"></a>
#### 1. Stampa il valore del tuo personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti legge self. value memorizza un numero, Convert.ToString lo converte solo per il messaggio.

```csharp
var value = UO.GetHP();
UO.Print("GetHP: " + Convert.ToString(value));
```

<a name="uo-gethp-2-applica-valore-nel-controllo-o-nel-calcolo---funzione-script"></a>
#### 2. Applica valore nel controllo o nel calcolo - funzione script

**Parametri e flusso di esecuzione:**

- Viene visualizzata la soglia o il calcolo applicato per questo campo. I numeri nella condizione sono impostazioni di esempio, non limiti del server. Prima di dividere per il massimo se ne controlla la positività.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetHP();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gethp-3-funzione-di-supporto-completa-readvalue---classe-di-script"></a>
#### 3. Funzione di supporto completa ReadValue - Classe di script

**Parametri e flusso di esecuzione:**

- lasttarget — oggetto precedentemente selezionato; Exists verifica la disponibilità. obj è l'unico parametro di ReadValue. La funzione restituisce il numero del comando invariato e viene fornito nella sua interezza.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetHP(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
