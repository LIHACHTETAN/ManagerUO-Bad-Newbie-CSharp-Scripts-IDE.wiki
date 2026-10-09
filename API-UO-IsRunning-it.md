# UO.IsRunning

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Controlla il flag di marcia nell'ultima direzione nota mobile.

## Sintassi esatta

```text
UO.IsRunning(ObjID:Any) -> Integer
```

## Parametri

- `id` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target. L'argomento è obbligatorio; per te, trasmetti self.
- `ObjID` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target. L'argomento è obbligatorio; per te, trasmetti self.
- `MobID` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target. L'argomento è obbligatorio; per te, trasmetti self.

## Restituisce

Integer 1 - mobile caricato ha l'attributo Direction.Running. Integer 0 - manca l'attributo, l'oggetto non è mobile, sconosciuto o cancellato. L'ultimo flag in esecuzione può essere mantenuto dopo l'arresto. Questa non è l'attività del percorso, non la velocità o il numero di passi rimanenti. Per spostare self utilizzare anche Moving().

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.
- L'ultimo flag in esecuzione può essere mantenuto dopo l'arresto. Questa non è l'attività del percorso, non la velocità o il numero di passi rimanenti. Per spostare self utilizzare anche Moving().

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Controlla il flag di marcia nell'ultima direzione nota mobile.

Moduli registrati:
```text
UO.IsRunning(ObjID:Any) -> Integer
```

Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.

Frammento testato C#:
```csharp
case "isrunning": return new InjectionValue(bridge.GetRun(Arg(0, bridge.Self)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetRun

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.

Frammento testato C#:
```csharp
public int GetRun(int id) => Invoke(() => _world.Get(unchecked((uint)id)) is Mobile m && (m.Direction & Direction.Running) != 0 ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetRun`.

Integer 1 - mobile caricato ha l'attributo Direction.Running. Integer 0 - manca l'attributo, l'oggetto non è mobile, sconosciuto o cancellato. L'ultimo flag in esecuzione può essere mantenuto dopo l'arresto. Questa non è l'attività del percorso, non la velocità o il numero di passi rimanenti. Per spostare self utilizzare anche Moving().


## Esempi

### Controlla la tua condizione

```vb
# Controlla la tua condizione
#
# Controlla il flag di marcia nell'ultima direzione nota mobile.
#
# Integer 1 - mobile caricato ha l'attributo Direction.Running. Integer 0 - sigla
# mancante, l'oggetto non è mobile, sconosciuto o cancellato. L'ultima bandiera della corsa può
# salvare dopo l'arresto. Non si tratta dell'attività del percorso, né della velocità o della quantità
# passaggi rimanenti. Per spostare self utilizzare anche Moving().

SUB Main()
    # L'argomento self sceglie chiaramente il suo carattere. state - solo 1/0.
    # L'ultimo flag in esecuzione può essere mantenuto dopo l'arresto. Questa non è l'attività del percorso, né la velocità
    # e non il numero di passi rimanenti. Per spostare self utilizzare anche Moving().

    VAR state = UO.IsRunning('self')
    VAR moving = UO.Moving()
    UO.Print('Running flag: ' + STR(state))
    UO.Print('Self movement active: ' + STR(moving))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'argomento self sceglie chiaramente il suo carattere. state - solo 1/0.
- L'ultimo flag in esecuzione può essere mantenuto dopo l'arresto. Questa non è l'attività del percorso, non la velocità o il numero di passi rimanenti. Per spostare self utilizzare anche Moving().

### Controlla mobile selezionato

```vb
# Controlla mobile selezionato
#
# Controlla il flag di marcia nell'ultima direzione nota mobile.
#
# Integer 1 - mobile caricato ha l'attributo Direction.Running. Integer 0 - sigla
# mancante, l'oggetto non è mobile, sconosciuto o cancellato. L'ultima bandiera della corsa può
# salvare dopo l'arresto. Non si tratta dell'attività del percorso, né della velocità o della quantità
# passaggi rimanenti. Per spostare self utilizzare anche Moving().

SUB Main()
    # IsNpc esclude articolo e oggetto sconosciuto. target salva uno serial, non un collegamento live
    # al mutevole lasttarget.
    # Il risultato si riferisce al campo Direction.Running. I dati vengono aggiornati solo dopo la ricezione
    # stato corrispondente da parte del cliente.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsRunning(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- IsNpc esclude articolo e oggetto sconosciuto. target memorizza uno serial, anziché un collegamento live a uno lasttarget che cambia.
- Il risultato si riferisce al campo Direction.Running. I dati vengono aggiornati solo dopo che il client ha ricevuto lo stato appropriato.

### Confronta lo stato prima e dopo la pausa

```vb
# Confronta lo stato prima e dopo la pausa
#
# Controlla il flag di marcia nell'ultima direzione nota mobile.
#
# Integer 1 - mobile caricato ha l'attributo Direction.Running. Integer 0 - sigla
# mancante, l'oggetto non è mobile, sconosciuto o cancellato. L'ultima bandiera della corsa può
# salvare dopo l'arresto. Non si tratta dell'attività del percorso, né della velocità o della quantità
# passaggi rimanenti. Per spostare self utilizzare anche Moving().

SUB Main()
    # WAIT(500) — pausa in millisecondi. Successivamente, viene controllato separatamente che mobile esista ancora.
    # Vengono confrontate due fotografie. I cambiamenti intermedi possono essere persi e non è continuo
    # iscrizione agli eventi del server.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsRunning(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsRunning(target)
            IF before <> after THEN
                UO.Print('Flag changed: ' + STR(before) + ' -> ' + STR(after))
            END IF
        ELSE
            UO.Print('Mobile left the local world')
        END IF
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- WAIT(500) — pausa in millisecondi. Successivamente, viene controllato separatamente che mobile esista ancora.
- Vengono confrontate due fotografie. Le modifiche intermedie potrebbero non essere perse e questa non è una sottoscrizione continua agli eventi del server.

---

[ru](API-UO-IsRunning) · [en](API-UO-IsRunning-en) · [uk](API-UO-IsRunning-uk) · [de](API-UO-IsRunning-de) · [fr](API-UO-IsRunning-fr) · [it](API-UO-IsRunning-it) · [es](API-UO-IsRunning-es) · [zh-tw](API-UO-IsRunning-zh-tw) · [ja](API-UO-IsRunning-ja) · [ko](API-UO-IsRunning-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
