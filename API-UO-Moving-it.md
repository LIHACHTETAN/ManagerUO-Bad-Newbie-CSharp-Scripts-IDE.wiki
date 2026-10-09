# UO.Moving

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Controlla il movimento del tuo personaggio.

## Sintassi esatta

```text
UO.Moving() -> Integer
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

#### 1. RegisterCharacterGetterAliases

Controlla il movimento del tuo personaggio.

Moduli registrati:
```text
UO.Moving() -> Integer
```

I dati locali già ricevuti vengono letti. La richiesta non apre status e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.

Frammento testato C#:
```csharp
            AddState(serial => bridge.Flying(serial), "Flying", "IsFlying", "GetFlying");
            AddInteger(() => bridge.IsMoving(), "Moving", "IsMoving");
            AddInteger(() => bridge.IsOnline(), "Online", "Connected", "IsOnline");
            AddText(() => bridge.GetName(bridge.Self), "Name", "CharName", "GetName");
            AddText(() => bridge.CharacterTitle, "CharTitle", "CharacterTitle");
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `RegisterCharacterGetterAliases`.

#### 2. Dead

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

Frammento testato C#:
```csharp
public int Dead() => Invoke(() => _world.Player?.IsDead == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Dead`.

#### 3. IsDead

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

Frammento testato C#:
```csharp
public int IsDead(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsDead == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `IsDead`.

#### 4. GetHP

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

Frammento testato C#:
```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetHP`.

#### 5. GetMaxHP

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

Frammento testato C#:
```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetMaxHP`.

#### 6. GetX

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

Frammento testato C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetX`.

#### 7. GetY

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

Frammento testato C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetY`.

#### 8. GetZ

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

Frammento testato C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetZ`.

#### 9. GetDir

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

Frammento testato C#:
```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetDir`.

#### 10. GetNotoriety

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

Frammento testato C#:
```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetNotoriety`.

#### 11. Exists

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

Frammento testato C#:
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Exists`.

#### 12. Hidden

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

Frammento testato C#:
```csharp
public int Hidden(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Hidden`.

#### 13. Poisoned

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

Frammento testato C#:
```csharp
public int Poisoned(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsPoisoned == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Poisoned`.

#### 14. GetLocked

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

Frammento testato C#:
```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetLocked`.

#### 15. Flying

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

Frammento testato C#:
```csharp
public int Flying(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Flying`.

#### 16. IsMoving

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

Frammento testato C#:
```csharp
public int IsMoving() => Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `IsMoving`.

#### 17. IsOnline

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

Frammento testato C#:
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `IsOnline`.

#### 18. GetName

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

Frammento testato C#:
```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetName`.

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

    VAR active = UO.Moving()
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
        VAR state = UO.Moving()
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

    VAR before = UO.Moving()
    WAIT(500)
    VAR after = UO.Moving()
    IF before <> after THEN
        UO.Print('State changed from ' + STR(before) + ' to ' + STR(after))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Due chiamate senza argomenti leggono self; WAIT(500) - pausa per mezzo secondo.
- Vengono confrontate due istantanee di flag. Le transizioni tra le inquadrature possono essere saltate; non è un abbonamento a tutti gli eventi del server.

---

[ru](API-UO-Moving) · [en](API-UO-Moving-en) · [uk](API-UO-Moving-uk) · [de](API-UO-Moving-de) · [fr](API-UO-Moving-fr) · [it](API-UO-Moving-it) · [es](API-UO-Moving-es) · [zh-tw](API-UO-Moving-zh-tw) · [ja](API-UO-Moving-ja) · [ko](API-UO-Moving-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
