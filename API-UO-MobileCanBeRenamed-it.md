# UO.MobileCanBeRenamed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Controlla il segno noto del client della capacità di rinominare mobile.

## Sintassi esatta

```text
UO.MobileCanBeRenamed(MobID:Any) -> Integer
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

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Controlla il segno noto del client della capacità di rinominare mobile.

Moduli registrati:
```text
UO.MobileCanBeRenamed(MobID:Any) -> Integer
```

Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.

Frammento testato C#:
```csharp
case "mobilecanberenamed": return new InjectionValue(bridge.CanChangeName(Arg(0)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. CanChangeName

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.

Frammento testato C#:
```csharp
public int CanChangeName(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsRenamable == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `CanChangeName`.

Integer 1 - mobile caricato ha l'attributo IsRenamable. Integer 0 - manca l'attributo, l'oggetto non è mobile, sconosciuto o cancellato. Questa è l'ultima autorizzazione del server, ad esempio per un animale domestico. Il comando non rinomina l'oggetto e non garantisce che una successiva richiesta verrà accettata dal server.


## Esempi

### Controlla la tua condizione

```vb
# Controlla la tua condizione
#
# Controlla il segno noto del client della capacità di rinominare mobile.
#
# Integer 1 - mobile caricato ha l'attributo IsRenamable. Integer 0 - nessun segno,
# l'oggetto non è mobile, sconosciuto o eliminato. Questa è, ad esempio, l'ultima autorizzazione del server
# per un animale domestico. Il comando non rinomina l'oggetto e non garantisce che lo faccia una richiesta successiva
# accettato dal server.

SUB Main()
    # L'argomento self sceglie chiaramente il suo carattere. state - solo 1/0.
    # Questa è l'ultima autorizzazione del server, ad esempio per un animale domestico. Il comando non rinomina l'oggetto e
    # non garantisce che una successiva richiesta verrà accettata dal server.

    VAR state = UO.MobileCanBeRenamed('self')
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
# Integer 1 - mobile caricato ha l'attributo IsRenamable. Integer 0 - nessun segno,
# l'oggetto non è mobile, sconosciuto o eliminato. Questa è, ad esempio, l'ultima autorizzazione del server
# per un animale domestico. Il comando non rinomina l'oggetto e non garantisce che lo faccia una richiesta successiva
# accettato dal server.

SUB Main()
    # IsNpc esclude articolo e oggetto sconosciuto. target salva uno serial, non un collegamento live
    # al mutevole lasttarget.
    # Il risultato si riferisce al campo IsRenamable. I dati vengono aggiornati solo dopo la ricezione
    # stato corrispondente da parte del cliente.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.MobileCanBeRenamed(target)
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
# Integer 1 - mobile caricato ha l'attributo IsRenamable. Integer 0 - nessun segno,
# l'oggetto non è mobile, sconosciuto o eliminato. Questa è, ad esempio, l'ultima autorizzazione del server
# per un animale domestico. Il comando non rinomina l'oggetto e non garantisce che lo faccia una richiesta successiva
# accettato dal server.

SUB Main()
    # WAIT(500) — pausa in millisecondi. Successivamente, viene controllato separatamente che mobile esista ancora.
    # Vengono confrontate due fotografie. I cambiamenti intermedi possono essere persi e non è continuo
    # iscrizione agli eventi del server.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.MobileCanBeRenamed(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.MobileCanBeRenamed(target)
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

[ru](API-UO-MobileCanBeRenamed) · [en](API-UO-MobileCanBeRenamed-en) · [uk](API-UO-MobileCanBeRenamed-uk) · [de](API-UO-MobileCanBeRenamed-de) · [fr](API-UO-MobileCanBeRenamed-fr) · [it](API-UO-MobileCanBeRenamed-it) · [es](API-UO-MobileCanBeRenamed-es) · [zh-tw](API-UO-MobileCanBeRenamed-zh-tw) · [ja](API-UO-MobileCanBeRenamed-ja) · [ko](API-UO-MobileCanBeRenamed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
