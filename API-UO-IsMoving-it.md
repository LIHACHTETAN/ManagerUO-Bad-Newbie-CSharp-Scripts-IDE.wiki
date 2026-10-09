# UO.IsMoving

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Controlla il movimento del tuo personaggio.

## Sintassi esatta

```text
UO.IsMoving() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Integer Boolean (1/0): 1 - Pathfinder automatico è attivo o ci sono ancora passaggi nella coda del personaggio; 0 - mancano entrambi oppure il carattere non è caricato. Questa non è una conferma del raggiungimento di un obiettivo o del numero di passaggi.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre status e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. IsMoving

Controlla il movimento del tuo personaggio.

Moduli registrati:
```text
UO.IsMoving() -> Integer
```

I dati locali già ricevuti vengono letti. La richiesta non apre status e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.

Frammento testato C#:
```csharp
public int IsMoving() => bridge.IsMoving();
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `IsMoving`.

#### 2. IsMoving

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

Frammento testato C#:
```csharp
public int IsMoving() => Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `IsMoving`.

Integer Boolean (1/0): 1 - Pathfinder automatico è attivo o ci sono ancora passaggi nella coda del personaggio; 0 - mancano entrambi oppure il carattere non è caricato. Questa non è una conferma del raggiungimento di un obiettivo o del numero di passaggi.


## Esempi

### Controlla la tua condizione

```vb
# Controlla la tua condizione
#
# Controlla il movimento del tuo personaggio.
#
# Integer Boolean (1/0): 1 - Pathfinder automatico è attivo o c'è ancora un carattere in coda
# passaggi; 0 - mancano entrambi oppure il carattere non è caricato. Questa non è una conferma del raggiungimento dell'obiettivo e non lo fa
# numero di passi.

SUB Main()
    # Le parentesi vuote leggono self. active - numero 1 o 0; il testo del messaggio serve come esempio di elaborazione
    # rami.
    # 1 - Pathfinder automatico è attivo o ci sono ancora passaggi nella coda del personaggio; 0 - entrambi
    # mancano o il carattere non è caricato. Questa non è una conferma del raggiungimento dell'obiettivo o della quantità
    # passi.

    VAR active = UO.IsMoving()
    IF active THEN
        UO.Print('State is active')
    ELSE
        UO.Print('State is inactive or unavailable')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Le parentesi vuote leggono self. active - numero 1 o 0; Il testo del messaggio serve come esempio di elaborazione del ramo.
- 1 - Pathfinder automatico è attivo o ci sono ancora passaggi nella coda del personaggio; 0: mancano entrambi oppure il carattere non è caricato. Questa non è una conferma del raggiungimento di un obiettivo o del numero di passaggi.

### Controlla in base alla disponibilità dei personaggi

```vb
# Controlla in base alla disponibilità dei personaggi
#
# Controlla il movimento del tuo personaggio.
#
# Integer Boolean (1/0): 1 - Pathfinder automatico è attivo o c'è ancora un carattere in coda
# passaggi; 0 - mancano entrambi oppure il carattere non è caricato. Questa non è una conferma del raggiungimento dell'obiettivo e non lo fa
# numero di passi.

SUB Main()
    # Il comando non ha argomenti oggetto: anche dopo Exists(self) legge solo il proprio
    # condizione.
    # Exists(self) controlla il carico di lavoro del giocatore separatamente dal flag richiesto. Tra i controlli
    # il mondo può cambiare.

    IF UO.Exists('self') THEN
        VAR state = UO.IsMoving()
        UO.Print('State 1/0: ' + STR(state))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il comando non ha argomenti oggetto: anche dopo Exists(self) legge solo il proprio stato.
- Exists(self) controlla il carico di lavoro del giocatore separatamente dal flag richiesto. Il mondo può cambiare tra un controllo e l'altro.

### Nota il cambiamento di stato senza attese infinite

```vb
# Nota il cambiamento di stato senza attese infinite
#
# Controlla il movimento del tuo personaggio.
#
# Integer Boolean (1/0): 1 - Pathfinder automatico è attivo o c'è ancora un carattere in coda
# passaggi; 0 - mancano entrambi oppure il carattere non è caricato. Questa non è una conferma del raggiungimento dell'obiettivo e non lo fa
# numero di passi.

SUB Main()
    # Due chiamate senza argomenti leggono self; WAIT(500) - pausa per mezzo secondo.
    # Vengono confrontate due istantanee di flag. Le transizioni tra le inquadrature possono essere saltate; questo non è un abbonamento
    # per tutti gli eventi del server.

    VAR before = UO.IsMoving()
    WAIT(500)
    VAR after = UO.IsMoving()
    IF before <> after THEN
        UO.Print('State changed from ' + STR(before) + ' to ' + STR(after))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Due chiamate senza argomenti leggono self; WAIT(500) - pausa per mezzo secondo.
- Vengono confrontate due istantanee di flag. Le transizioni tra le inquadrature possono essere saltate; non è un abbonamento a tutti gli eventi del server.

---

[ru](API-UO-IsMoving) · [en](API-UO-IsMoving-en) · [uk](API-UO-IsMoving-uk) · [de](API-UO-IsMoving-de) · [fr](API-UO-IsMoving-fr) · [it](API-UO-IsMoving-it) · [es](API-UO-IsMoving-es) · [zh-tw](API-UO-IsMoving-zh-tw) · [ja](API-UO-IsMoving-ja) · [ko](API-UO-IsMoving-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
