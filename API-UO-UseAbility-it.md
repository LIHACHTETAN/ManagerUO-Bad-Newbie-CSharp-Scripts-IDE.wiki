# UO.UseAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede l'abilità disponibile per l'arma attuale.

## Sintassi esatta

```text
UO.UseAbility(abilityId:Integer) -> Integer
UO.UseAbility(abilityName:String) -> Integer
```

## Parametri

- `abilityName` — Il nome dell'abilità è Integer ID 1..AbilityData.Abilities.Length. I nomi sono normalizzati: solo le lettere/numeri vengono memorizzati e confrontati in maiuscolo. Il testo numerico significa ID.
- `abilityId` — Il nome dell'abilità è Integer ID 1..AbilityData.Abilities.Length. I nomi sono normalizzati: solo le lettere/numeri vengono memorizzati e confrontati in maiuscolo. Il testo numerico significa ID.

## Restituisce

Integer Boolean: 1 - ID corrisponde all'abilità principale/secondaria dell'attuale Player e viene evocato il corrispondente GameActions; 0 - no Player, ID/nome sconosciuto o l'abilità non appartiene all'arma corrente.

## Comportamento

- Il formato stringa utilizza ResolveAbility; numerico immediatamente bridge.UseAbility. Bridge maschera 0x80 da due abilità attuali e corrisponde a ID, quindi evoca UsePrimaryAbility o UseSecondaryAbility.
- Si tratta dell'accettazione di una richiesta locale, non della conferma di un successo, di una spesa mana o di un'attivazione da parte del server. ID disponibile leggi GetWeaponAbilities, il nome attivo è GetActiveAbility.
- GameActions alterna il bit di selezione 0x80. Se l’abilità è già selezionata, invia ID 0 e la deseleziona; altrimenti cancella entrambi i bit, invia l’ID scelto e lo seleziona localmente. Una chiamata ripetuta può quindi disattivarla. Questa modifica locale non conferma un attacco riuscito né il server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. UseAbility

Richiede l'abilità disponibile per l'arma attuale.

Il formato stringa utilizza ResolveAbility; numerico immediatamente bridge.UseAbility. Bridge maschera 0x80 da due abilità attuali e corrisponde a ID, quindi evoca UsePrimaryAbility o UseSecondaryAbility.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `UseAbility`.

#### 2. ResolveClassicUOAbilityId

Il formato stringa utilizza ResolveAbility; numerico immediatamente bridge.UseAbility. Bridge maschera 0x80 da due abilità attuali e corrisponde a ID, quindi evoca UsePrimaryAbility o UseSecondaryAbility.

Si tratta dell'accettazione di una richiesta locale, non della conferma di un successo, di una spesa mana o di un'attivazione da parte del server. ID disponibile leggi GetWeaponAbilities, il nome attivo è GetActiveAbility.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ResolveClassicUOAbilityId`.

#### 3. UseAbility

Si tratta dell'accettazione di una richiesta locale, non della conferma di un successo, di una spesa mana o di un'attivazione da parte del server. ID disponibile leggi GetWeaponAbilities, il nome attivo è GetActiveAbility.

Integer Boolean: 1 - ID corrisponde all'abilità principale/secondaria dell'attuale Player e viene evocato il corrispondente GameActions; 0 - no Player, ID/nome sconosciuto o l'abilità non appartiene all'arma corrente.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `UseAbility`.

#### 4. UsePrimaryAbility

GameActions alterna il bit di selezione 0x80. Se l’abilità è già selezionata, invia ID 0 e la deseleziona; altrimenti cancella entrambi i bit, invia l’ID scelto e lo seleziona localmente. Una chiamata ripetuta può quindi disattivarla. Questa modifica locale non conferma un attacco riuscito né il server.

GameActions alterna il bit di selezione 0x80. Se l’abilità è già selezionata, invia ID 0 e la deseleziona; altrimenti cancella entrambi i bit, invia l’ID scelto e lo seleziona localmente. Una chiamata ripetuta può quindi disattivarla. Questa modifica locale non conferma un attacco riuscito né il server.

Fonte del progetto: `src/ClassicUO.Client/Game/GameActions.cs`; funzione `UsePrimaryAbility`.

#### 5. UseSecondaryAbility

GameActions alterna il bit di selezione 0x80. Se l’abilità è già selezionata, invia ID 0 e la deseleziona; altrimenti cancella entrambi i bit, invia l’ID scelto e lo seleziona localmente. Una chiamata ripetuta può quindi disattivarla. Questa modifica locale non conferma un attacco riuscito né il server.

GameActions alterna il bit di selezione 0x80. Se l’abilità è già selezionata, invia ID 0 e la deseleziona; altrimenti cancella entrambi i bit, invia l’ID scelto e lo seleziona localmente. Una chiamata ripetuta può quindi disattivarla. Questa modifica locale non conferma un attacco riuscito né il server.

Fonte del progetto: `src/ClassicUO.Client/Game/GameActions.cs`; funzione `UseSecondaryAbility`.

Si tratta dell'accettazione di una richiesta locale, non della conferma di un successo, di una spesa mana o di un'attivazione da parte del server. ID disponibile leggi GetWeaponAbilities, il nome attivo è GetActiveAbility.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Richiede l'abilità disponibile per l'arma attuale.
#
# Integer Boolean: 1 - ID corrispondeva all'abilità principale/secondaria dell'attuale Player e
# viene chiamato il corrispondente GameActions; 0 - no Player, ID sconosciuto/nome o abilità no
# appartiene all'arma attuale.

Sub Main()
    # Richiede l'abilità disponibile per l'arma attuale.

    # Richiede l'abilità disponibile per l'arma attuale.
    UO.Print(UO.UseAbility("Armor Ignore"))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede l'abilità disponibile per l'arma attuale.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Richiede l'abilità disponibile per l'arma attuale.
#
# Integer Boolean: 1 - ID corrispondeva all'abilità principale/secondaria dell'attuale Player e
# viene chiamato il corrispondente GameActions; 0 - no Player, ID sconosciuto/nome o abilità no
# appartiene all'arma attuale.

Sub Main()
    # Il formato stringa utilizza ResolveAbility; numerico immediatamente bridge.UseAbility. Maschere Bridge
    # 0x80 su due abilità attuali e abbina ID, quindi chiama UsePrimaryAbility o
    # UseSecondaryAbility.

    # Il formato stringa utilizza ResolveAbility; numerico immediatamente bridge.UseAbility. Bridge maschera 0x80 da due abilità attuali e corrisponde a ID, quindi evoca UsePrimaryAbility o UseSecondaryAbility.
    Dim abilities = UO.GetWeaponAbilities()
    If UO.GetArrayLength(abilities) > 0 Then
        UO.Print(UO.UseAbility(abilities[0]))
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il formato stringa utilizza ResolveAbility; numerico immediatamente bridge.UseAbility. Bridge maschera 0x80 da due abilità attuali e corrisponde a ID, quindi evoca UsePrimaryAbility o UseSecondaryAbility.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Richiede l'abilità disponibile per l'arma attuale.
#
# Integer Boolean: 1 - ID corrispondeva all'abilità principale/secondaria dell'attuale Player e
# viene chiamato il corrispondente GameActions; 0 - no Player, ID sconosciuto/nome o abilità no
# appartiene all'arma attuale.

Sub Main()
    # Si tratta dell'accettazione di una richiesta locale, non della conferma di un successo, di una spesa mana o di un'attivazione
    # servitore. ID disponibile leggi GetWeaponAbilities, il nome attivo è GetActiveAbility.

    # Si tratta dell'accettazione di una richiesta locale, non della conferma di un successo, di una spesa mana o di un'attivazione da parte del server. ID disponibile leggi GetWeaponAbilities, il nome attivo è GetActiveAbility.
    Dim id = UO.GetAbilityID("Armor Ignore")
    If id > 0 Then
        Dim accepted = UO.UseAbility(id)
        UO.Print(accepted)
        UO.Print(UO.GetActiveAbility())
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Si tratta dell'accettazione di una richiesta locale, non della conferma di un successo, di una spesa mana o di un'attivazione da parte del server. ID disponibile leggi GetWeaponAbilities, il nome attivo è GetActiveAbility.

---

[ru](API-UO-UseAbility) · [en](API-UO-UseAbility-en) · [uk](API-UO-UseAbility-uk) · [de](API-UO-UseAbility-de) · [fr](API-UO-UseAbility-fr) · [it](API-UO-UseAbility-it) · [es](API-UO-UseAbility-es) · [zh-tw](API-UO-UseAbility-zh-tw) · [ja](API-UO-UseAbility-ja) · [ko](API-UO-UseAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
