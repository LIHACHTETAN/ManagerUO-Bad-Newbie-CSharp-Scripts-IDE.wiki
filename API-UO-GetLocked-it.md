# UO.GetLocked

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Controlla la paralisi di mobile.

## Sintassi esatta

```text
UO.GetLocked(id:Any) -> Integer
```

## Parametri

- `id` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target. L'argomento è obbligatorio; per te, trasmetti self.
- `ObjID` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target. L'argomento è obbligatorio; per te, trasmetti self.
- `MobID` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target. L'argomento è obbligatorio; per te, trasmetti self.

## Restituisce

Integer 1 - mobile caricato ha l'attributo IsParalyzed. Integer 0 - manca l'attributo, l'oggetto non è mobile, sconosciuto o cancellato. Nonostante il nome Locked, non si tratta di un blocco del torace, di un oggetto fissato o di qualsiasi motivo che ne impedisca il movimento. Viene letta la stessa bandiera di Paralyzed.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.
- Nonostante il nome Locked, non si tratta di una serratura per il torace, di un oggetto fissato o di qualsiasi motivo che ne impedisca il movimento. Viene letto lo stesso flag di Paralyzed.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetLocked

Controlla la paralisi mobile. In questa fase vengono chiamati `GetLocked`. Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento. Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare. Nonostante il nome Locked, non si tratta di un blocco del torace, di un oggetto fissato o di qualsiasi motivo che ne impedisca il movimento. Viene letto lo stesso flag di Paralyzed.

```csharp
public int GetLocked(InjectionValue id) => bridge.GetLocked(GetObject(id));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetLocked`.

#### 2. GetLocked

Il metodo `GetLocked` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `Get`.

```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetLocked`.

Risultato del comando esterno: Integer 1 - mobile caricato ha l'attributo IsParalyzed. Integer 0 - manca l'attributo, l'oggetto non è mobile, sconosciuto o cancellato. Nonostante il nome Locked, non si tratta di un blocco del torace, di un oggetto fissato o di qualsiasi motivo che ne impedisca il movimento. Viene letta la stessa bandiera di Paralyzed.


## Esempi

### Controlla la tua condizione

```vb
# Controlla la tua condizione
#
# Controlla la paralisi di mobile.
#
# Integer 1 - mobile caricato ha l'attributo IsParalyzed. Integer 0 - manca l'attributo,
# l'oggetto non è mobile, sconosciuto o cancellato. Nonostante il nome Locked, non si tratta di
# un blocco del torace, di un oggetto fissato o di qualsiasi motivo che ne impedisca il
# movimento. Viene letta la stessa bandiera di Paralyzed.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # L'argomento self sceglie chiaramente il suo carattere. state - solo 1/0.
    # Nonostante il nome Locked, non si tratta di una serratura per il torace, di un oggetto fissato
    # o di qualsiasi motivo che ne impedisca il movimento. Viene letto lo stesso flag di Paralyzed.

    # L'argomento self sceglie chiaramente il suo carattere. state - solo 1/0.
    VAR state = UO.GetLocked('self')
    VAR paralyzed = UO.Paralyzed()
    UO.Print('GetLocked: ' + STR(state))
    UO.Print('Paralyzed: ' + STR(paralyzed))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'argomento self sceglie chiaramente il suo carattere. state - solo 1/0.
- Nonostante il nome Locked, non si tratta di una serratura per il torace, di un oggetto fissato o di qualsiasi motivo che ne impedisca il movimento. Viene letto lo stesso flag di Paralyzed.

### Controlla mobile selezionato

```vb
# Controlla mobile selezionato
#
# Controlla la paralisi di mobile.
#
# Integer 1 - mobile caricato ha l'attributo IsParalyzed. Integer 0 - manca l'attributo,
# l'oggetto non è mobile, sconosciuto o cancellato. Nonostante il nome Locked, non si tratta di
# un blocco del torace, di un oggetto fissato o di qualsiasi motivo che ne impedisca il
# movimento. Viene letta la stessa bandiera di Paralyzed.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # IsNpc esclude articolo e oggetto sconosciuto. target memorizza uno serial, anziché un
    # collegamento live a uno lasttarget che cambia.
    # Il risultato si riferisce al campo IsParalyzed. I dati vengono aggiornati solo dopo che il
    # client ha ricevuto lo stato appropriato.

    # IsNpc esclude articolo e oggetto sconosciuto. target memorizza uno serial, anziché un collegamento live a uno lasttarget che cambia.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.GetLocked(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- IsNpc esclude articolo e oggetto sconosciuto. target memorizza uno serial, anziché un collegamento live a uno lasttarget che cambia.
- Il risultato si riferisce al campo IsParalyzed. I dati vengono aggiornati solo dopo che il client ha ricevuto lo stato appropriato.

### Confronta lo stato prima e dopo la pausa

```vb
# Confronta lo stato prima e dopo la pausa
#
# Controlla la paralisi di mobile.
#
# Integer 1 - mobile caricato ha l'attributo IsParalyzed. Integer 0 - manca l'attributo,
# l'oggetto non è mobile, sconosciuto o cancellato. Nonostante il nome Locked, non si tratta di
# un blocco del torace, di un oggetto fissato o di qualsiasi motivo che ne impedisca il
# movimento. Viene letta la stessa bandiera di Paralyzed.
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
        VAR before = UO.GetLocked(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.GetLocked(target)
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

[ru](API-UO-GetLocked) · [en](API-UO-GetLocked-en) · [uk](API-UO-GetLocked-uk) · [de](API-UO-GetLocked-de) · [fr](API-UO-GetLocked-fr) · [it](API-UO-GetLocked-it) · [es](API-UO-GetLocked-es) · [zh-tw](API-UO-GetLocked-zh-tw) · [ja](API-UO-GetLocked-ja) · [ko](API-UO-GetLocked-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
