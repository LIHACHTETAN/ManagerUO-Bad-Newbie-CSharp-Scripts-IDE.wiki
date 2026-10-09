# UO.UsePrimaryAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Evoca l'abilità primaria dell'arma.

## Sintassi esatta

```text
UO.UsePrimaryAbility() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- UsePrimaryAbility trasmette GameActions.UsePrimaryAbility(_world) tramite Invoke. Non viene restituito alcun segno di accettazione; l'abilità attiva viene controllata separatamente.
- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.
- GameActions alterna il bit di selezione 0x80. Se l’abilità è già selezionata, invia ID 0 e la deseleziona; altrimenti cancella entrambi i bit, invia l’ID scelto e lo seleziona localmente. Una chiamata ripetuta può quindi disattivarla. Questa modifica locale non conferma un attacco riuscito né il server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Evoca l'abilità primaria dell'arma.

UsePrimaryAbility trasmette GameActions.UsePrimaryAbility(_world) tramite Invoke. Non viene restituito alcun segno di accettazione; l'abilità attiva viene controllata separatamente.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. UsePrimaryAbility

UsePrimaryAbility trasmette GameActions.UsePrimaryAbility(_world) tramite Invoke. Non viene restituito alcun segno di accettazione; l'abilità attiva viene controllata separatamente.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `UsePrimaryAbility`.

#### 3. UsePrimaryAbility

GameActions alterna il bit di selezione 0x80. Se l’abilità è già selezionata, invia ID 0 e la deseleziona; altrimenti cancella entrambi i bit, invia l’ID scelto e lo seleziona localmente. Una chiamata ripetuta può quindi disattivarla. Questa modifica locale non conferma un attacco riuscito né il server.

GameActions alterna il bit di selezione 0x80. Se l’abilità è già selezionata, invia ID 0 e la deseleziona; altrimenti cancella entrambi i bit, invia l’ID scelto e lo seleziona localmente. Una chiamata ripetuta può quindi disattivarla. Questa modifica locale non conferma un attacco riuscito né il server.

Fonte del progetto: `src/ClassicUO.Client/Game/GameActions.cs`; funzione `UsePrimaryAbility`.

Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Evoca l'abilità primaria dell'arma.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Evoca l'abilità primaria dell'arma.

    # Evoca l'abilità primaria dell'arma.
    UO.UsePrimaryAbility()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Evoca l'abilità primaria dell'arma.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Evoca l'abilità primaria dell'arma.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # UsePrimaryAbility trasmette GameActions.UsePrimaryAbility(_world) tramite Invoke. Restituibile
    # non c'è alcun segno di accettazione; l'abilità attiva viene controllata separatamente.

    # UsePrimaryAbility trasmette GameActions.UsePrimaryAbility(_world) tramite Invoke. Non viene restituito alcun segno di accettazione; l'abilità attiva viene controllata separatamente.
    UO.Print(UO.GetWeaponAbilities())
    UO.UsePrimaryAbility()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- UsePrimaryAbility trasmette GameActions.UsePrimaryAbility(_world) tramite Invoke. Non viene restituito alcun segno di accettazione; l'abilità attiva viene controllata separatamente.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Evoca l'abilità primaria dell'arma.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che la richiesta sia stata completata
    # servitore.

    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.
    UO.UsePrimaryAbility()
    UO.Print(UO.GetActiveAbility())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

---

[ru](API-UO-UsePrimaryAbility) · [en](API-UO-UsePrimaryAbility-en) · [uk](API-UO-UsePrimaryAbility-uk) · [de](API-UO-UsePrimaryAbility-de) · [fr](API-UO-UsePrimaryAbility-fr) · [it](API-UO-UsePrimaryAbility-it) · [es](API-UO-UsePrimaryAbility-es) · [zh-tw](API-UO-UsePrimaryAbility-zh-tw) · [ja](API-UO-UsePrimaryAbility-ja) · [ko](API-UO-UsePrimaryAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
