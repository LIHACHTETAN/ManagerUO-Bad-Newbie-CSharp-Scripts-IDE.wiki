# UO.LastStepQUsedDoor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge o modifica manualmente l'indicatore del tentativo di apertura della porta con l'ultimo comando StepQ.

## Sintassi esatta

```text
UO.LastStepQUsedDoor() -> Any
UO.LastStepQUsedDoor(value:Any) -> Any
```

## Parametri

- `value` — Intero facoltativo. Esattamente questo numero viene memorizzato con l'argomento; senza argomenti, la lettura viene eseguita.

## Restituisce

Integer: contrassegno salvato. Il solito StepQ lo reimposta su 0 e, quando moveOpenDoor è abilitato, scrive il risultato di TryOpenDoorForStep: 1 se viene rilevato un tentativo, 0 altrimenti. Il modulo manuale consente altri numeri. Questa non è una porta serial o una conferma della sua apertura.

## Comportamento

- Il controllo non legge lo stato della porta dal server. La chiamata di fallback OpenDoor non modifica la tacca di zero.
- Se StepQ fallisce anticipatamente a causa della connessione/durata, il ripristino non è ancora stato eseguito, quindi il valore precedente potrebbe rimanere.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Legge o modifica manualmente l'indicatore del tentativo di apertura della porta con l'ultimo comando StepQ.

Moduli registrati:
```text
UO.LastStepQUsedDoor() -> Any
UO.LastStepQUsedDoor(value:Any) -> Any
```

Il controllo non legge lo stato della porta dal server. La chiamata di backup OpenDoor non modifica la tacca di zero.

Frammento testato C#:
```csharp
case "laststepquseddoor":
                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);
                    return new InjectionValue(state.LastStepUsedDoor);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Integer: contrassegno salvato. Il solito StepQ lo reimposta su 0 e, quando moveOpenDoor è abilitato, scrive il risultato di TryOpenDoorForStep: 1 se viene rilevato un tentativo, 0 altrimenti. Il modulo manuale consente altri numeri. Questa non è una porta serial o una conferma della sua apertura.


## Esempi

### Leggi Marco

```vb
# Leggi Marco
#
# Legge o modifica manualmente l'indicatore del tentativo di apertura della porta con l'ultimo comando StepQ.
#
# Integer: contrassegno salvato. Il solito StepQ lo reimposta su 0 e quando moveOpenDoor è acceso
# scrive il risultato TryOpenDoorForStep: 1 se viene rilevato un tentativo, 0 altrimenti. Modulo manuale
# consente altri numeri. Questa non è una porta serial o la conferma della sua apertura.

SUB Main()
    # Senza argomenti, viene letto il numero memorizzato.
    # Non utilizzarlo come ID per UseObject.

    UO.Print(STR(UO.LastStepQUsedDoor()))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Senza argomenti, viene letto il numero memorizzato.
- Non utilizzarlo come ID per UseObject.

### Reimpostare prima di tentare un passaggio

```vb
# Reimpostare prima di tentare un passaggio
#
# Legge o modifica manualmente l'indicatore del tentativo di apertura della porta con l'ultimo comando StepQ.
#
# Integer: contrassegno salvato. Il solito StepQ lo reimposta su 0 e quando moveOpenDoor è acceso
# scrive il risultato TryOpenDoorForStep: 1 se viene rilevato un tentativo, 0 altrimenti. Modulo manuale
# consente altri numeri. Questa non è una porta serial o la conferma della sua apertura.

SUB Main()
    # value=0 cancella il segno precedente. direction=2 - E; run=FALSE.
    # Il risultato StepQ e il segno della porta hanno significati diversi.

    UO.LastStepQUsedDoor(0)
    VAR status = UO.StepQ(2, FALSE)
    UO.Print(STR(UO.LastStepQUsedDoor()))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- value=0 cancella il segno precedente. direction=2 - E; run=FALSE.
- Il risultato StepQ e il segno della porta hanno significati diversi.

### Salva e ripristina il contrassegno

```vb
# Salva e ripristina il contrassegno
#
# Legge o modifica manualmente l'indicatore del tentativo di apertura della porta con l'ultimo comando StepQ.
#
# Integer: contrassegno salvato. Il solito StepQ lo reimposta su 0 e quando moveOpenDoor è acceso
# scrive il risultato TryOpenDoorForStep: 1 se viene rilevato un tentativo, 0 altrimenti. Modulo manuale
# consente altri numeri. Questa non è una porta serial o la conferma della sua apertura.

SUB Main()
    # previous: valore salvato.
    # Il ripristino manuale non esegue alcuna azione sulla porta.

    VAR previous = UO.LastStepQUsedDoor()
    UO.LastStepQUsedDoor(0)
    UO.Print(STR(UO.LastStepQUsedDoor()))
    UO.LastStepQUsedDoor(previous)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- previous: valore salvato.
- Il ripristino manuale non esegue alcuna azione sulla porta.

---

[ru](API-UO-LastStepQUsedDoor) · [en](API-UO-LastStepQUsedDoor-en) · [uk](API-UO-LastStepQUsedDoor-uk) · [de](API-UO-LastStepQUsedDoor-de) · [fr](API-UO-LastStepQUsedDoor-fr) · [it](API-UO-LastStepQUsedDoor-it) · [es](API-UO-LastStepQUsedDoor-es) · [zh-tw](API-UO-LastStepQUsedDoor-zh-tw) · [ja](API-UO-LastStepQUsedDoor-ja) · [ko](API-UO-LastStepQUsedDoor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
