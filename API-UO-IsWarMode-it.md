# UO.IsWarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Controlla la posizione di combattimento di mobile.

## Sintassi esatta

```text
UO.IsWarMode(ObjID:Any) -> Integer
```

## Parametri

- `id` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target. L'argomento è obbligatorio; per te, trasmetti self.
- `ObjID` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target. L'argomento è obbligatorio; per te, trasmetti self.
- `MobID` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target. L'argomento è obbligatorio; per te, trasmetti self.

## Restituisce

Integer 1 - mobile caricato ha l'attributo InWarMode. Integer 0 - manca l'attributo, l'oggetto non è mobile, sconosciuto o cancellato. Non ti dice chi il personaggio sta attaccando né attiva la modalità combattimento. La lettura della modalità straniera è limitata ai dati ricevuti dal server.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.
- Non ti dice chi il personaggio sta attaccando né attiva la modalità combattimento. La lettura della modalità straniera è limitata ai dati ricevuti dal server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Controlla la posizione di combattimento di mobile.

Moduli registrati:
```text
UO.IsWarMode(ObjID:Any) -> Integer
```

Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.

Frammento testato C#:
```csharp
case "iswarmode": return new InjectionValue(arguments.Length > 0 ? bridge.IsWarMode(Arg(0)) : WarMode());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. WarMode

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.

Frammento testato C#:
```csharp
public void WarMode(int mode) => bridge.WarMode(mode);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WarMode`.

#### 3. WarMode

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Non ti dice chi il personaggio sta attaccando né attiva la modalità combattimento. La lettura della modalità straniera è limitata ai dati ricevuti dal server.

Frammento testato C#:
```csharp
public int WarMode() => bridge.WarMode();
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WarMode`.

#### 4. IsWarMode

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Non ti dice chi il personaggio sta attaccando né attiva la modalità combattimento. La lettura della modalità straniera è limitata ai dati ricevuti dal server.

Frammento testato C#:
```csharp
public int IsWarMode(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.InWarMode == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `IsWarMode`.

#### 5. WarMode

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Non ti dice chi il personaggio sta attaccando né attiva la modalità combattimento. La lettura della modalità straniera è limitata ai dati ricevuti dal server.

Frammento testato C#:
```csharp
public void WarMode(int mode) => Invoke(() =>
        {
            if (_world.Player != null && _world.Player.InWarMode != (mode != 0))
            {
                GameActions.ToggleWarMode(_world.Player);
            }
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `WarMode`.

#### 6. WarMode

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Non ti dice chi il personaggio sta attaccando né attiva la modalità combattimento. La lettura della modalità straniera è limitata ai dati ricevuti dal server.

Frammento testato C#:
```csharp
public int WarMode() => Invoke(() => _world.Player?.InWarMode == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `WarMode`.

Integer 1 - mobile caricato ha l'attributo InWarMode. Integer 0 - manca l'attributo, l'oggetto non è mobile, sconosciuto o cancellato. Non ti dice chi il personaggio sta attaccando né attiva la modalità combattimento. La lettura della modalità straniera è limitata ai dati ricevuti dal server.


## Esempi

### Controlla la tua condizione

```vb
# Controlla la tua condizione
#
# Controlla la posizione di combattimento di mobile.
#
# Integer 1 - mobile caricato ha l'attributo InWarMode. Integer 0 - nessun segno,
# l'oggetto non è mobile, sconosciuto o eliminato. Non dice chi il personaggio sta attaccando o
# attiva la modalità combattimento. La lettura della modalità straniera è limitata ai dati ricevuti dal server.

SUB Main()
    # L'argomento self sceglie chiaramente il suo carattere. state - solo 1/0.
    # Non ti dice chi il personaggio sta attaccando né attiva la modalità combattimento. Leggere la modalità di qualcun altro
    # limitato dai dati ricevuti dal server.

    VAR state = UO.IsWarMode('self')
    IF state THEN
        UO.Print('Combat stance is active')
    ELSE
        UO.Print('Combat stance is inactive')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'argomento self sceglie chiaramente il suo carattere. state - solo 1/0.
- Non ti dice chi il personaggio sta attaccando né attiva la modalità combattimento. La lettura della modalità straniera è limitata ai dati ricevuti dal server.

### Controlla mobile selezionato

```vb
# Controlla mobile selezionato
#
# Controlla la posizione di combattimento di mobile.
#
# Integer 1 - mobile caricato ha l'attributo InWarMode. Integer 0 - nessun segno,
# l'oggetto non è mobile, sconosciuto o eliminato. Non dice chi il personaggio sta attaccando o
# attiva la modalità combattimento. La lettura della modalità straniera è limitata ai dati ricevuti dal server.

SUB Main()
    # IsNpc esclude articolo e oggetto sconosciuto. target salva uno serial, non un collegamento live
    # al mutevole lasttarget.
    # Il risultato si riferisce al campo InWarMode. I dati vengono aggiornati solo dopo la ricezione
    # stato corrispondente da parte del cliente.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsWarMode(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- IsNpc esclude articolo e oggetto sconosciuto. target memorizza uno serial, anziché un collegamento live a uno lasttarget che cambia.
- Il risultato si riferisce al campo InWarMode. I dati vengono aggiornati solo dopo che il client ha ricevuto lo stato appropriato.

### Confronta lo stato prima e dopo la pausa

```vb
# Confronta lo stato prima e dopo la pausa
#
# Controlla la posizione di combattimento di mobile.
#
# Integer 1 - mobile caricato ha l'attributo InWarMode. Integer 0 - nessun segno,
# l'oggetto non è mobile, sconosciuto o eliminato. Non dice chi il personaggio sta attaccando o
# attiva la modalità combattimento. La lettura della modalità straniera è limitata ai dati ricevuti dal server.

SUB Main()
    # WAIT(500) — pausa in millisecondi. Successivamente, viene controllato separatamente che mobile esista ancora.
    # Vengono confrontate due fotografie. I cambiamenti intermedi possono essere persi e non è continuo
    # iscrizione agli eventi del server.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsWarMode(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsWarMode(target)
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

[ru](API-UO-IsWarMode) · [en](API-UO-IsWarMode-en) · [uk](API-UO-IsWarMode-uk) · [de](API-UO-IsWarMode-de) · [fr](API-UO-IsWarMode-fr) · [it](API-UO-IsWarMode-it) · [es](API-UO-IsWarMode-es) · [zh-tw](API-UO-IsWarMode-zh-tw) · [ja](API-UO-IsWarMode-ja) · [ko](API-UO-IsWarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
