# UO.MoverStop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Interrompe il percorso automatico Pathfinder.

## Sintassi esatta

```text
UO.MoverStop() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non il numero di passi.

## Comportamento

- Rimuove il movimento automatico locale. I passaggi già inviati e le conferme del server non vengono richiamati.
- Questo non è TerminateAll: l'esecuzione delle rimanenti righe dello script e delle altre procedure continua.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Interrompe il percorso automatico Pathfinder.

Moduli registrati:
```text
UO.MoverStop() -> Unit
```

Rimuove il movimento automatico locale. I passaggi già inviati e le conferme del server non vengono richiamati.

Frammento testato C#:
```csharp
case "moverstop": bridge.StopMoving(); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. StopMoving

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Non si tratta di TerminateAll: l'esecuzione delle rimanenti righe dello script e delle altre procedure continua.

Frammento testato C#:
```csharp
public void StopMoving() => Invoke(() =>
        {
            _manager.StopFollowing();
            _world.Player?.Pathfinder.StopAutoWalk();
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `StopMoving`.

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non il numero di passi.


## Esempi

### Rimuovi percorso

```vb
# Rimuovi percorso
#
# Interrompe il percorso automatico Pathfinder.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non è un numero
# passi.

SUB Main()
    # Non ci sono argomenti.
    # Il comando non restituisce un codice di successo.

    UO.MoverStop()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti.
- Il comando non restituisce un codice di successo.

### Fermati solo quando il percorso è attivo

```vb
# Fermati solo quando il percorso è attivo
#
# Interrompe il percorso automatico Pathfinder.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non è un numero
# passi.

SUB Main()
    # Move() legge il movimento automatico.
    # Print: messaggio in script locale; non è una conferma del server.

    IF UO.Move() THEN
        UO.MoverStop()
        UO.Print('Route stopped')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Move() legge il movimento automatico.
- Print: messaggio in script locale; non è una conferma del server.

### Smettere di muoversi e controllare la posizione

```vb
# Smettere di muoversi e controllare la posizione
#
# Interrompe il percorso automatico Pathfinder.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non è un numero
# passi.

SUB Main()
    # WAIT=100 ms consente al client di elaborare gli eventi successivi.
    # Dopo l'arresto le coordinate vengono lette separatamente; il ritardo non garantisce la ricezione di tutta la rete
    # conferme.

    UO.MoverStop()
    WAIT(100)
    UO.Print(STR(UO.GetX()) + ',' + STR(UO.GetY()))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- WAIT=100 ms consente al client di elaborare gli eventi successivi.
- Dopo l'arresto le coordinate vengono lette separatamente; il ritardo non garantisce la ricezione di tutti i riconoscimenti di rete.

---

[ru](API-UO-MoverStop) · [en](API-UO-MoverStop-en) · [uk](API-UO-MoverStop-uk) · [de](API-UO-MoverStop-de) · [fr](API-UO-MoverStop-fr) · [it](API-UO-MoverStop-it) · [es](API-UO-MoverStop-es) · [zh-tw](API-UO-MoverStop-zh-tw) · [ja](API-UO-MoverStop-ja) · [ko](API-UO-MoverStop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
