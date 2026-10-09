# UO.ClientMarkChar

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Aggiorna le etichette client LastTarget e/o LastAttack.

## Sintassi esatta

```text
UO.ClientMarkChar(actionIndex:Any, id:Any) -> Unit
```

## Parametri

- `actionIndex` — Integer: 1 - LastTarget; 2-LastAttack; 3 - entrambi. Altri valori stampano un errore.
- `id` — Oggetto Serial o nome supportato self/backpack/lasttarget/oggetto salvato; stringhe numeriche e stringhe 0x sono consentite da runtime.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- ClientMarkChar modifica i bersagli salvati senza inviare un attacco o rispondere al server target. I comandi successivi possono utilizzare la nuova etichetta.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ClientMarkChar

Aggiorna le etichette client LastTarget e/o LastAttack. In questa fase vengono chiamati `ClientMarkChar`. ClientMarkChar modifica i bersagli salvati senza inviare un attacco o rispondere al server target. I comandi successivi possono utilizzare la nuova etichetta.

```csharp
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)
            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ClientMarkChar`.

#### 2. ClientMarkChar

Il metodo `ClientMarkChar` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void ClientMarkChar(int actionIndex, int id) => Invoke(() =>
        {
            if (actionIndex is 1 or 3)
            {
                _world.TargetManager.LastTargetInfo.SetEntity((uint)id);
            }
            if (actionIndex is 2 or 3)
            {
                _world.TargetManager.LastAttack = (uint)id;
            }
            if (actionIndex < 1 || actionIndex > 3)
            {
                Error("UO.ClientMarkChar: ActionIndex must be 1 (LastTarget), 2 (LastAttack), or 3 (both)");
            }
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ClientMarkChar`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Aggiorna LastTarget

```vb
# Aggiorna LastTarget
#
# Aggiorna le etichette client LastTarget e/o LastAttack.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Il bersaglio salvato diventa il tuo personaggio.

    # Il bersaglio salvato diventa il tuo personaggio.
    UO.ClientMarkChar(1,'self')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il bersaglio salvato diventa il tuo personaggio.

### Aggiorna entrambe le etichette

```vb
# Aggiorna entrambe le etichette
#
# Aggiorna le etichette client LastTarget e/o LastAttack.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Quest'ultimo target viene utilizzato per entrambi i tag client.

    # Quest'ultimo target viene utilizzato per entrambi i tag client.
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        UO.ClientMarkChar(3,target)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Quest'ultimo target viene utilizzato per entrambi i tag client.

### Azione sbagliata

```vb
# Azione sbagliata
#
# Aggiorna le etichette client LastTarget e/o LastAttack.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Zero non fa parte del set di azioni e genera un messaggio di errore.

    # Zero non fa parte del set di azioni e genera un messaggio di errore.
    UO.ClientMarkChar(0,'self')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Zero non fa parte del set di azioni e genera un messaggio di errore.

---

[ru](API-UO-ClientMarkChar) · [en](API-UO-ClientMarkChar-en) · [uk](API-UO-ClientMarkChar-uk) · [de](API-UO-ClientMarkChar-de) · [fr](API-UO-ClientMarkChar-fr) · [it](API-UO-ClientMarkChar-it) · [es](API-UO-ClientMarkChar-es) · [zh-tw](API-UO-ClientMarkChar-zh-tw) · [ja](API-UO-ClientMarkChar-ja) · [ko](API-UO-ClientMarkChar-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
