# UO.Paralyzed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il flag di paralisi di un mobile noto al client.

## Sintassi esatta

```text
UO.Paralyzed() -> Integer
UO.Paralyzed(value:Any) -> Integer
```

## Parametri

- `value` — Serial/ID facoltativo del mobile: intero, stringa esadecimale, self, lasttarget, altro alias standard o nome AddObject. Non è graphic/type. Senza argomento viene scelto self. Un alias sconosciuto dà 0; non si apre un cursore di selezione.

## Restituisce

Integer Boolean: 1 = TRUE se un mobile caricato ha IsParalyzed; 0 = FALSE se il flag è assente, il mobile è sconosciuto o eliminato, oppure l’oggetto è un item. Non è la durata residua; 0 non garantisce la possibilità di muoversi.

## Comportamento

- Usa Paralyzed per controllare il flag di paralisi. Le varianti Is/Get, GetParalisa, Frozen e GetLocked leggono lo stesso flag.
- La lettura è locale. Non applica né cura la paralisi, non ne attende la fine e non chiede aggiornamenti al server.
- Per questa verifica, value = TRUE, value = 1 e IF value sono equivalenti. TRUE/FALSE si scrivono senza virgolette. Il risultato è un flag, non una quantità o un ID.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Controlla il flag di paralisi del personaggio noto al client.

Moduli registrati:
```text
UO.Paralyzed() -> Integer
UO.Paralyzed(value:Any) -> Integer
```

Usa Paralyzed per testare la bandiera della paralisi. Le varianti Is/Get, GetParalisa, Frozen e GetLocked leggono la stessa bandiera.

Frammento testato C#:
```csharp
case "paralyzed": return new InjectionValue(bridge.GetLocked(bridge.Self));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. RegisterCharacterGetterAliases

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il comando legge solo i dati locali. Non applica né rimuove la paralisi, non ne attende la fine e non invia una richiesta di aggiornamento al server.

Frammento testato C#:
```csharp
            AddState(serial => bridge.GetLocked(serial),
                "Paralyzed", "IsParalyzed", "GetParalyzed",
                "IsParalysed", "GetParalysed", "GetParalisa",
                "Frozen", "IsFrozen", "GetFrozen");
            AddState(serial => bridge.Flying(serial), "Flying", "IsFlying", "GetFlying");
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `RegisterCharacterGetterAliases`.

#### 3. GetLocked

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per il risultato di questo controllo, le condizioni value = TRUE, value = 1 e IF value sono equivalenti. TRUE/FALSE si scrivono senza virgolette. Il valore conserva il significato del flag, non la quantità o ID.

Frammento verificato C#:
```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetLocked`.

#### 4. Dead

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per il risultato di questo controllo, le condizioni value = TRUE, value = 1 e IF value sono equivalenti. TRUE/FALSE si scrivono senza virgolette. Il valore conserva il significato del flag, non la quantità o ID.

Frammento verificato C#:
```csharp
public int Dead() => Invoke(() => _world.Player?.IsDead == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Dead`.

#### 5. IsDead

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per il risultato di questo controllo, le condizioni value = TRUE, value = 1 e IF value sono equivalenti. TRUE/FALSE si scrivono senza virgolette. Il valore conserva il significato del flag, non la quantità o ID.

Frammento verificato C#:
```csharp
public int IsDead(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsDead == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `IsDead`.

#### 6. GetHP

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per il risultato di questo controllo, le condizioni value = TRUE, value = 1 e IF value sono equivalenti. TRUE/FALSE si scrivono senza virgolette. Il valore conserva il significato del flag, non la quantità o ID.

Frammento verificato C#:
```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetHP`.

#### 7. GetMaxHP

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per il risultato di questo controllo, le condizioni value = TRUE, value = 1 e IF value sono equivalenti. TRUE/FALSE si scrivono senza virgolette. Il valore conserva il significato del flag, non la quantità o ID.

Frammento verificato C#:
```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetMaxHP`.

#### 8. GetX

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per il risultato di questo controllo, le condizioni value = TRUE, value = 1 e IF value sono equivalenti. TRUE/FALSE si scrivono senza virgolette. Il valore conserva il significato del flag, non la quantità o ID.

Frammento verificato C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetX`.

#### 9. GetY

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per il risultato di questo controllo, le condizioni value = TRUE, value = 1 e IF value sono equivalenti. TRUE/FALSE si scrivono senza virgolette. Il valore conserva il significato del flag, non la quantità o ID.

Frammento verificato C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetY`.

#### 10. GetZ

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per il risultato di questo controllo, le condizioni value = TRUE, value = 1 e IF value sono equivalenti. TRUE/FALSE si scrivono senza virgolette. Il valore conserva il significato del flag, non la quantità o ID.

Frammento verificato C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetZ`.

#### 11. GetDir

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per il risultato di questo controllo, le condizioni value = TRUE, value = 1 e IF value sono equivalenti. TRUE/FALSE si scrivono senza virgolette. Il valore conserva il significato del flag, non la quantità o ID.

Frammento verificato C#:
```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetDir`.

#### 12. GetNotoriety

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per il risultato di questo controllo, le condizioni value = TRUE, value = 1 e IF value sono equivalenti. TRUE/FALSE si scrivono senza virgolette. Il valore conserva il significato del flag, non la quantità o ID.

Frammento verificato C#:
```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetNotoriety`.

#### 13. Exists

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per il risultato di questo controllo, le condizioni value = TRUE, value = 1 e IF value sono equivalenti. TRUE/FALSE si scrivono senza virgolette. Il valore conserva il significato del flag, non la quantità o ID.

Frammento verificato C#:
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Exists`.

#### 14. Hidden

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per il risultato di questo controllo, le condizioni value = TRUE, value = 1 e IF value sono equivalenti. TRUE/FALSE si scrivono senza virgolette. Il valore conserva il significato del flag, non la quantità o ID.

Frammento verificato C#:
```csharp
public int Hidden(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Hidden`.

#### 15. Poisoned

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per il risultato di questo controllo, le condizioni value = TRUE, value = 1 e IF value sono equivalenti. TRUE/FALSE si scrivono senza virgolette. Il valore conserva il significato del flag, non la quantità o ID.

Frammento verificato C#:
```csharp
public int Poisoned(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsPoisoned == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Poisoned`.

#### 16. Flying

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per il risultato di questo controllo, le condizioni value = TRUE, value = 1 e IF value sono equivalenti. TRUE/FALSE si scrivono senza virgolette. Il valore conserva il significato del flag, non la quantità o ID.

Frammento verificato C#:
```csharp
public int Flying(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Flying`.

#### 17. IsMoving

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per il risultato di questo controllo, le condizioni value = TRUE, value = 1 e IF value sono equivalenti. TRUE/FALSE si scrivono senza virgolette. Il valore conserva il significato del flag, non la quantità o ID.

Frammento verificato C#:
```csharp
public int IsMoving() => Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `IsMoving`.

#### 18. IsOnline

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per il risultato di questo controllo, le condizioni value = TRUE, value = 1 e IF value sono equivalenti. TRUE/FALSE si scrivono senza virgolette. Il valore conserva il significato del flag, non la quantità o ID.

Frammento verificato C#:
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `IsOnline`.

#### 19. GetName

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per il risultato di questo controllo, le condizioni value = TRUE, value = 1 e IF value sono equivalenti. TRUE/FALSE si scrivono senza virgolette. Il valore conserva il significato del flag, non la quantità o ID.

Frammento verificato C#:
```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetName`.

Integer Boolean: 1 = TRUE - mobile caricato ha il flag IsParalyzed; 0 = FALSE - nessun flag, mobile è sconosciuto, eliminato o l'oggetto è un elemento. Questo non è un momento di paralisi e non garantisce la capacità di muoversi con un risultato di 0.


## Esempi

### Verificare self con TRUE

```vb
# Verificare self con TRUE
#
# Legge il flag di paralisi di un mobile noto al client.
#
# Integer Boolean: 1 = TRUE se un mobile caricato ha IsParalyzed; 0 = FALSE se il flag è
# assente, il mobile è sconosciuto o eliminato, oppure l’oggetto è un item. Non è la durata
# residua; 0 non garantisce la possibilità di muoversi.

SUB Main()
    # Le parentesi vuote scelgono self. state conserva un’istantanea; TRUE è la costante numerica 1.
    # FALSE non esclude un muro, la stamina esaurita o un altro ostacolo al movimento.

    VAR state = UO.Paralyzed()
    IF state = TRUE THEN
        UO.Print('Paralysis flag is set')
    ELSE
        UO.Print('Paralysis flag is absent or unavailable')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Le parentesi vuote scelgono self. state conserva un’istantanea; TRUE è la costante numerica 1.
- FALSE non esclude un muro, la stamina esaurita o un altro ostacolo al movimento.

### Verificare il mobile selezionato

```vb
# Verificare il mobile selezionato
#
# Legge il flag di paralisi di un mobile noto al client.
#
# Integer Boolean: 1 = TRUE se un mobile caricato ha IsParalyzed; 0 = FALSE se il flag è
# assente, il mobile è sconosciuto o eliminato, oppure l’oggetto è un item. Non è la durata
# residua; 0 non garantisce la possibilità di muoversi.

SUB Main()
    # target conserva il serial dell’ultimo bersaglio come stringa esadecimale. IsNpc verifica un
    # mobile caricato, inclusi i giocatori.
    # L’argomento sceglie quel target salvato. Non apre un cursore e non modifica lasttarget.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.Paralyzed(target)
        UO.Print('Selected mobile paralysis 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- target conserva il serial dell’ultimo bersaglio come stringa esadecimale. IsNpc verifica un mobile caricato, inclusi i giocatori.
- L’argomento sceglie quel target salvato. Non apre un cursore e non modifica lasttarget.

### Attendere la fine con un limite

```vb
# Attendere la fine con un limite
#
# Legge il flag di paralisi di un mobile noto al client.
#
# Integer Boolean: 1 = TRUE se un mobile caricato ha IsParalyzed; 0 = FALSE se il flag è
# assente, il mobile è sconosciuto o eliminato, oppure l’oggetto è un item. Non è la durata
# residua; 0 non garantisce la possibilità di muoversi.

SUB Main()
    # Al massimo dieci attese di 100 ms. Ogni chiamata senza argomento rilegge self.
    # Dopo il ciclo si verifica separatamente la presenza di self. Si osserva per circa un secondo
    # più l’esecuzione; la guarigione non è garantita.

    VAR attempts = 0
    WHILE UO.Paralyzed() = TRUE AND attempts < 10
        WAIT(100)
        attempts = attempts + 1
    WEND
    IF UO.IsNpc('self') THEN
        IF UO.Paralyzed() = FALSE THEN
            UO.Print('Paralysis flag is clear')
        ELSE
            UO.Print('Still paralyzed')
        END IF
    ELSE
        UO.Print('Self is unavailable')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Al massimo dieci attese di 100 ms. Ogni chiamata senza argomento rilegge self.
- Dopo il ciclo si verifica separatamente la presenza di self. Si osserva per circa un secondo più l’esecuzione; la guarigione non è garantita.

---

[ru](API-UO-Paralyzed) · [en](API-UO-Paralyzed-en) · [uk](API-UO-Paralyzed-uk) · [de](API-UO-Paralyzed-de) · [fr](API-UO-Paralyzed-fr) · [it](API-UO-Paralyzed-it) · [es](API-UO-Paralyzed-es) · [zh-tw](API-UO-Paralyzed-zh-tw) · [ja](API-UO-Paralyzed-ja) · [ko](API-UO-Paralyzed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
