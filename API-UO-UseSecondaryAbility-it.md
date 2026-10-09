# UO.UseSecondaryAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Evoca un'abilità aggiuntiva dell'arma.

## Sintassi esatta

```text
UO.UseSecondaryAbility() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- UseSecondaryAbility trasmette GameActions.UseSecondaryAbility(_world) tramite Invoke. Non viene restituito alcun segno di accettazione; l'abilità attiva viene controllata separatamente.
- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.
- GameActions alterna il bit di selezione 0x80. Se l’abilità è già selezionata, invia ID 0 e la deseleziona; altrimenti cancella entrambi i bit, invia l’ID scelto e lo seleziona localmente. Una chiamata ripetuta può quindi disattivarla. Questa modifica locale non conferma un attacco riuscito né il server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Evoca un'abilità aggiuntiva dell'arma.

UseSecondaryAbility trasmette GameActions.UseSecondaryAbility(_world) tramite Invoke. Non viene restituito alcun segno di accettazione; l'abilità attiva viene controllata separatamente.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. UseSecondaryAbility

UseSecondaryAbility trasmette GameActions.UseSecondaryAbility(_world) tramite Invoke. Non viene restituito alcun segno di accettazione; l'abilità attiva viene controllata separatamente.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `UseSecondaryAbility`.

#### 3. UseSecondaryAbility

GameActions alterna il bit di selezione 0x80. Se l’abilità è già selezionata, invia ID 0 e la deseleziona; altrimenti cancella entrambi i bit, invia l’ID scelto e lo seleziona localmente. Una chiamata ripetuta può quindi disattivarla. Questa modifica locale non conferma un attacco riuscito né il server.

GameActions alterna il bit di selezione 0x80. Se l’abilità è già selezionata, invia ID 0 e la deseleziona; altrimenti cancella entrambi i bit, invia l’ID scelto e lo seleziona localmente. Una chiamata ripetuta può quindi disattivarla. Questa modifica locale non conferma un attacco riuscito né il server.

Fonte del progetto: `src/ClassicUO.Client/Game/GameActions.cs`; funzione `UseSecondaryAbility`.

Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Evoca un'abilità aggiuntiva dell'arma.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Evoca un'abilità aggiuntiva dell'arma.

    # Evoca un'abilità aggiuntiva dell'arma.
    UO.UseSecondaryAbility()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Evoca un'abilità aggiuntiva dell'arma.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Evoca un'abilità aggiuntiva dell'arma.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # UseSecondaryAbility trasmette GameActions.UseSecondaryAbility(_world) tramite Invoke.
    # Non viene restituito alcun segno di accettazione; l'abilità attiva viene controllata separatamente.

    # UseSecondaryAbility trasmette GameActions.UseSecondaryAbility(_world) tramite Invoke. Non viene restituito alcun segno di accettazione; l'abilità attiva viene controllata separatamente.
    UO.Print(UO.GetWeaponAbilities())
    UO.UseSecondaryAbility()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- UseSecondaryAbility trasmette GameActions.UseSecondaryAbility(_world) tramite Invoke. Non viene restituito alcun segno di accettazione; l'abilità attiva viene controllata separatamente.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Evoca un'abilità aggiuntiva dell'arma.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che la richiesta sia stata completata
    # servitore.

    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.
    UO.UseSecondaryAbility()
    UO.Print(UO.GetActiveAbility())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

---

[ru](API-UO-UseSecondaryAbility) · [en](API-UO-UseSecondaryAbility-en) · [uk](API-UO-UseSecondaryAbility-uk) · [de](API-UO-UseSecondaryAbility-de) · [fr](API-UO-UseSecondaryAbility-fr) · [it](API-UO-UseSecondaryAbility-it) · [es](API-UO-UseSecondaryAbility-es) · [zh-tw](API-UO-UseSecondaryAbility-zh-tw) · [ja](API-UO-UseSecondaryAbility-ja) · [ko](API-UO-UseSecondaryAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
