# UO.GetRun

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Controlla il flag di marcia nell'ultima direzione nota mobile.

## Sintassi esatta

```text
UO.GetRun() -> Integer
UO.GetRun(id:Any) -> Integer
```

## Parametri

- `id` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target. GetRun ha anche la forma GetRun() per self.
- `ObjID` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target. GetRun ha anche la forma GetRun() per self.
- `MobID` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target. GetRun ha anche la forma GetRun() per self.

## Restituisce

Integer 1 - mobile caricato ha l'attributo Direction.Running. Integer 0 - manca l'attributo, l'oggetto non è mobile, sconosciuto o cancellato. L'ultimo flag in esecuzione può essere mantenuto dopo l'arresto. Questa non è l'attività del percorso, non la velocità o il numero di passi rimanenti. Per spostare self utilizzare anche Moving().

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.
- L'ultimo flag in esecuzione può essere mantenuto dopo l'arresto. Questa non è l'attività del percorso, non la velocità o il numero di passi rimanenti. Per spostare self utilizzare anche Moving().

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetRun

Controlla il flag di marcia nell'ultima direzione nota mobile. In questa fase vengono chiamati `GetRun`. Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento. Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare. L'ultimo flag in esecuzione può essere mantenuto dopo l'arresto. Questa non è l'attività del percorso, non la velocità o il numero di passi rimanenti. Per spostare self utilizzare anche Moving().

```csharp
public int GetRun() => bridge.GetRun(bridge.Self);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetRun`.

#### 2. GetRun

Il metodo `GetRun` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `GetRun`.

```csharp
public int GetRun(InjectionValue id) => bridge.GetRun(GetObject(id));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetRun`.

#### 3. GetRun

Il metodo `GetRun` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `Get`.

```csharp
public int GetRun(int id) => Invoke(() => _world.Get(unchecked((uint)id)) is Mobile m && (m.Direction & Direction.Running) != 0 ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetRun`.

Risultato del comando esterno: Integer 1 - mobile caricato ha l'attributo Direction.Running. Integer 0 - manca l'attributo, l'oggetto non è mobile, sconosciuto o cancellato. L'ultimo flag in esecuzione può essere mantenuto dopo l'arresto. Questa non è l'attività del percorso, non la velocità o il numero di passi rimanenti. Per spostare self utilizzare anche Moving().


## Esempi

### Controlla la tua condizione

```vb
# Controlla la tua condizione
#
# Controlla il flag di marcia nell'ultima direzione nota mobile.
#
# Integer 1 - mobile caricato ha l'attributo Direction.Running. Integer 0 - manca l'attributo,
# l'oggetto non è mobile, sconosciuto o cancellato. L'ultimo flag in esecuzione può essere
# mantenuto dopo l'arresto. Questa non è l'attività del percorso, non la velocità o il numero di
# passi rimanenti. Per spostare self utilizzare anche Moving().
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # L'argomento self sceglie chiaramente il suo carattere. state - solo 1/0.
    # L'ultimo flag in esecuzione può essere mantenuto dopo l'arresto. Questa non è l'attività del
    # percorso, non la velocità o il numero di passi rimanenti. Per spostare self utilizzare anche
    # Moving().

    # L'argomento self sceglie chiaramente il suo carattere. state - solo 1/0.
    VAR state = UO.GetRun('self')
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
# Integer 1 - mobile caricato ha l'attributo Direction.Running. Integer 0 - manca l'attributo,
# l'oggetto non è mobile, sconosciuto o cancellato. L'ultimo flag in esecuzione può essere
# mantenuto dopo l'arresto. Questa non è l'attività del percorso, non la velocità o il numero di
# passi rimanenti. Per spostare self utilizzare anche Moving().
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # IsNpc esclude articolo e oggetto sconosciuto. target memorizza uno serial, anziché un
    # collegamento live a uno lasttarget che cambia.
    # Il risultato si riferisce al campo Direction.Running. I dati vengono aggiornati solo dopo che
    # il client ha ricevuto lo stato appropriato.

    # IsNpc esclude articolo e oggetto sconosciuto. target memorizza uno serial, anziché un collegamento live a uno lasttarget che cambia.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.GetRun(target)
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
# Integer 1 - mobile caricato ha l'attributo Direction.Running. Integer 0 - manca l'attributo,
# l'oggetto non è mobile, sconosciuto o cancellato. L'ultimo flag in esecuzione può essere
# mantenuto dopo l'arresto. Questa non è l'attività del percorso, non la velocità o il numero di
# passi rimanenti. Per spostare self utilizzare anche Moving().
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # WAIT(500) — pausa in millisecondi. Successivamente, viene controllato separatamente che mobile
    # esista ancora.
    # Vengono confrontate due fotografie. Le modifiche intermedie potrebbero non essere perse e
    # questa non è una sottoscrizione continua agli eventi del server.

    # WAIT(500) — pausa in millisecondi. Successivamente, viene controllato separatamente che mobile esista ancora.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.GetRun(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.GetRun(target)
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

[ru](API-UO-GetRun) · [en](API-UO-GetRun-en) · [uk](API-UO-GetRun-uk) · [de](API-UO-GetRun-de) · [fr](API-UO-GetRun-fr) · [it](API-UO-GetRun-it) · [es](API-UO-GetRun-es) · [zh-tw](API-UO-GetRun-zh-tw) · [ja](API-UO-GetRun-ja) · [ko](API-UO-GetRun-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
