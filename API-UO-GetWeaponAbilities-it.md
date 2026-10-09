# UO.GetWeaponAbilities

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Bridge legge Player.Abilities, applica ((byte)value e 0x7F), memorizza il positivo ID nell'ordine originale.

## Sintassi esatta

```text
UO.GetWeaponAbilities() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Array abilità Integer ID positive dell'arma attuale. Il flag alto 0x80 viene rimosso; sono esclusi i valori zero. Senza Player: un array vuoto.

## Comportamento

- Bridge legge Player.Abilities, applica ((byte)value e 0x7F), memorizza il positivo ID nell'ordine originale. Restituisce lo ID disponibile, non il fatto della modalità attiva e non i nomi.
- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. GetWeaponAbilities

Bridge legge Player.Abilities, applica ((byte)value e 0x7F), memorizza il positivo ID nell'ordine originale.

Bridge legge Player.Abilities, applica ((byte)value e 0x7F), memorizza il positivo ID nell'ordine originale. Restituisce lo ID disponibile, non il fatto della modalità attiva e non i nomi.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetWeaponAbilities`.

#### 2. GetWeaponAbilities

Bridge legge Player.Abilities, applica ((byte)value e 0x7F), memorizza il positivo ID nell'ordine originale. Restituisce lo ID disponibile, non il fatto della modalità attiva e non i nomi.

Array abilità Integer ID positive dell'arma attuale. Il flag alto 0x80 viene rimosso; sono esclusi i valori zero. Senza Player: un array vuoto.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetWeaponAbilities`.

Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Bridge legge Player.Abilities, applica ((byte)value e 0x7F), memorizza il positivo ID in
# ordine originale.
#
# Array abilità Integer ID positive dell'arma attuale. Il flag alto 0x80 viene rimosso; zero
# valori esclusi. Senza Player: un array vuoto.

Sub Main()
    # Bridge legge Player.Abilities, applica ((byte)value e 0x7F), memorizza il positivo ID in
    # ordine originale.

    # Bridge legge Player.Abilities, applica ((byte)value e 0x7F), memorizza il positivo ID nell'ordine originale.
    Dim abilities = UO.GetWeaponAbilities()
    UO.Print(UO.GetArrayLength(abilities))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge legge Player.Abilities, applica ((byte)value e 0x7F), memorizza il positivo ID nell'ordine originale.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Bridge legge Player.Abilities, applica ((byte)value e 0x7F), memorizza il positivo ID in
# ordine originale.
#
# Array abilità Integer ID positive dell'arma attuale. Il flag alto 0x80 viene rimosso; zero
# valori esclusi. Senza Player: un array vuoto.

Sub Main()
    # Bridge legge Player.Abilities, applica ((byte)value e 0x7F), memorizza il positivo ID in
    # ordine originale. Restituisce lo ID disponibile, non il fatto della modalità attiva e non i nomi.

    # Bridge legge Player.Abilities, applica ((byte)value e 0x7F), memorizza il positivo ID nell'ordine originale. Restituisce lo ID disponibile, non il fatto della modalità attiva e non i nomi.
    Dim abilities = UO.GetWeaponAbilities()
    If UO.GetArrayLength(abilities) > 0 Then
        UO.Print(UO.GetAbilityName(abilities[0]))
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge legge Player.Abilities, applica ((byte)value e 0x7F), memorizza il positivo ID nell'ordine originale. Restituisce lo ID disponibile, non il fatto della modalità attiva e non i nomi.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Bridge legge Player.Abilities, applica ((byte)value e 0x7F), memorizza il positivo ID in
# ordine originale.
#
# Array abilità Integer ID positive dell'arma attuale. Il flag alto 0x80 viene rimosso; zero
# valori esclusi. Senza Player: un array vuoto.

Sub Main()
    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; separato
    # le letture possono vedere diversi stati.

    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.
    Dim before = UO.GetWeaponAbilities()
    UO.Wait(500)
    Dim after = UO.GetWeaponAbilities()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

---

[ru](API-UO-GetWeaponAbilities) · [en](API-UO-GetWeaponAbilities-en) · [uk](API-UO-GetWeaponAbilities-uk) · [de](API-UO-GetWeaponAbilities-de) · [fr](API-UO-GetWeaponAbilities-fr) · [it](API-UO-GetWeaponAbilities-it) · [es](API-UO-GetWeaponAbilities-es) · [zh-tw](API-UO-GetWeaponAbilities-zh-tw) · [ja](API-UO-GetWeaponAbilities-ja) · [ko](API-UO-GetWeaponAbilities-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
