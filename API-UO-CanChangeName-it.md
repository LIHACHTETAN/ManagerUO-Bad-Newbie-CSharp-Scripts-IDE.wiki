# UO.CanChangeName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Controlla il segno noto del client della capacità di rinominare mobile.

## Sintassi esatta

```text
UO.CanChangeName(id:Any) -> Integer
```

## Parametri

- `id` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target. L'argomento è obbligatorio; per te, trasmetti self.
- `ObjID` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target. L'argomento è obbligatorio; per te, trasmetti self.
- `MobID` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target. L'argomento è obbligatorio; per te, trasmetti self.

## Restituisce

Integer 1 - mobile caricato ha l'attributo IsRenamable. Integer 0 - manca l'attributo, l'oggetto non è mobile, sconosciuto o cancellato. Questa è l'ultima autorizzazione del server, ad esempio per un animale domestico. Il comando non rinomina l'oggetto e non garantisce che una successiva richiesta verrà accettata dal server.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.
- Questa è l'ultima autorizzazione del server, ad esempio per un animale domestico. Il comando non rinomina l'oggetto e non garantisce che una successiva richiesta verrà accettata dal server.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. CanChangeName

Controlla il segno noto del client della capacità di rinominare mobile. In questa fase vengono chiamati `CanChangeName`. Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento. Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare. Questa è l'ultima autorizzazione del server, ad esempio per un animale domestico. Il comando non rinomina l'oggetto e non garantisce che una successiva richiesta verrà accettata dal server.

```csharp
public int CanChangeName(InjectionValue id) => bridge.CanChangeName(GetObject(id));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `CanChangeName`.

#### 2. CanChangeName

Il metodo `CanChangeName` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `Get`.

```csharp
public int CanChangeName(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsRenamable == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `CanChangeName`.

Risultato del comando esterno: Integer 1 - mobile caricato ha l'attributo IsRenamable. Integer 0 - manca l'attributo, l'oggetto non è mobile, sconosciuto o cancellato. Questa è l'ultima autorizzazione del server, ad esempio per un animale domestico. Il comando non rinomina l'oggetto e non garantisce che una successiva richiesta verrà accettata dal server.


## Esempi

### Controlla la tua condizione

```vb
# Controlla la tua condizione
#
# Controlla il segno noto del client della capacità di rinominare mobile.
#
# Integer 1 - mobile caricato ha l'attributo IsRenamable. Integer 0 - manca l'attributo,
# l'oggetto non è mobile, sconosciuto o cancellato. Questa è l'ultima autorizzazione del server,
# ad esempio per un animale domestico. Il comando non rinomina l'oggetto e non garantisce che
# una successiva richiesta verrà accettata dal server.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # L'argomento self sceglie chiaramente il suo carattere. state - solo 1/0.
    # Questa è l'ultima autorizzazione del server, ad esempio per un animale domestico. Il comando
    # non rinomina l'oggetto e non garantisce che una successiva richiesta verrà accettata dal
    # server.

    # L'argomento self sceglie chiaramente il suo carattere. state - solo 1/0.
    VAR state = UO.CanChangeName('self')
    IF state THEN
        UO.Print('Rename permission flag is present')
    ELSE
        UO.Print('Rename permission flag is absent')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'argomento self sceglie chiaramente il suo carattere. state - solo 1/0.
- Questa è l'ultima autorizzazione del server, ad esempio per un animale domestico. Il comando non rinomina l'oggetto e non garantisce che una successiva richiesta verrà accettata dal server.

### Controlla mobile selezionato

```vb
# Controlla mobile selezionato
#
# Controlla il segno noto del client della capacità di rinominare mobile.
#
# Integer 1 - mobile caricato ha l'attributo IsRenamable. Integer 0 - manca l'attributo,
# l'oggetto non è mobile, sconosciuto o cancellato. Questa è l'ultima autorizzazione del server,
# ad esempio per un animale domestico. Il comando non rinomina l'oggetto e non garantisce che
# una successiva richiesta verrà accettata dal server.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # IsNpc esclude articolo e oggetto sconosciuto. target memorizza uno serial, anziché un
    # collegamento live a uno lasttarget che cambia.
    # Il risultato si riferisce al campo IsRenamable. I dati vengono aggiornati solo dopo che il
    # client ha ricevuto lo stato appropriato.

    # IsNpc esclude articolo e oggetto sconosciuto. target memorizza uno serial, anziché un collegamento live a uno lasttarget che cambia.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.CanChangeName(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- IsNpc esclude articolo e oggetto sconosciuto. target memorizza uno serial, anziché un collegamento live a uno lasttarget che cambia.
- Il risultato si riferisce al campo IsRenamable. I dati vengono aggiornati solo dopo che il client ha ricevuto lo stato appropriato.

### Confronta lo stato prima e dopo la pausa

```vb
# Confronta lo stato prima e dopo la pausa
#
# Controlla il segno noto del client della capacità di rinominare mobile.
#
# Integer 1 - mobile caricato ha l'attributo IsRenamable. Integer 0 - manca l'attributo,
# l'oggetto non è mobile, sconosciuto o cancellato. Questa è l'ultima autorizzazione del server,
# ad esempio per un animale domestico. Il comando non rinomina l'oggetto e non garantisce che
# una successiva richiesta verrà accettata dal server.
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
        VAR before = UO.CanChangeName(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.CanChangeName(target)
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

[ru](API-UO-CanChangeName) · [en](API-UO-CanChangeName-en) · [uk](API-UO-CanChangeName-uk) · [de](API-UO-CanChangeName-de) · [fr](API-UO-CanChangeName-fr) · [it](API-UO-CanChangeName-it) · [es](API-UO-CanChangeName-es) · [zh-tw](API-UO-CanChangeName-zh-tw) · [ja](API-UO-CanChangeName-ja) · [ko](API-UO-CanChangeName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
