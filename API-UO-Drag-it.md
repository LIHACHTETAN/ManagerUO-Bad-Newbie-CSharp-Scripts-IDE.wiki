# UO.Drag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Solleva un elemento specifico sul cursore; un modulo separato a quattro argomenti trascina il mouse nella finestra Windows.

## Sintassi esatta

```text
UO.Drag(fromX:Integer, fromY:Integer, toX:Integer, toY:Integer) -> Unit
UO.Drag(id:Any) -> Integer
UO.Drag(id:Any, amount:Any) -> Integer
UO.Drag(id:Any, amount:Any, timeout:Any) -> Integer
```

## Parametri

- `id` — Serial di un elemento/carattere specifico: numero, hex/stringa decimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nome salvato AddObject. Questo non è type. L'oggetto deve essere caricato; Controllare Exists prima di procedere.
- `amount` — Il numero di unità all'interno di uno stack. 0 o un valore negativo indica l'intero stack; il positivo è limitato dalla quantità disponibile. NON è il numero di stack che limita MassMove. Se assente, uguale a 0.
- `timeout` — Terzo argomento facoltativo: attendere l'osservabile Picking fino al numero specificato di millisecondi; predefinito 0. Un valore negativo è uguale a 0.
- `fromX` — Solo la forma di quattro Integer: l'iniziale X del mouse nei pixel della finestra del client.
- `fromY` — Mouse iniziale Y nei pixel della finestra del client.
- `toX` — Lo X finale del mouse in pixel.
- `toY` — Lo Y finale del mouse in pixel.

## Restituisce

Con argomenti 1..3 Integer: 1 - la richiesta di sollevamento è stata accettata dal cliente (con timeout>0 è stato osservato anche un cursore occupato); 0 - sollevamento rifiutato o timeout scaduto. Con quattro argomenti Unit: nessun valore restituito. Questo non è un articolo ID.

## Comportamento

- Per il trasferimento del gioco, la forma preferita è id[,amount[,timeout]] e la successiva DropItem o un singolo MoveItem.
- Il modulo fromX/fromY/toX/toY utilizza gli eventi del mouse Windows: spostamento, pressione, spostamento, rilascio. Non ha alcuna conferma da parte del server e dipende dal contenuto/focus effettivo della finestra.
- Un cursore occupato non equivale a un trasferimento riuscito alla destinazione. La cattura e il rilascio sono azioni separate.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. Drag

Solleva un elemento specifico sul cursore; un modulo separato a quattro argomenti trascina il mouse nella finestra Windows. Per il trasferimento del gioco, la forma preferita è id[,amount[,timeout]] e la successiva DropItem oppure un singolo MoveItem. Il modulo fromX/fromY/toX/toY utilizza gli eventi del mouse Windows: spostamento, pressione, spostamento, rilascio. Non ha alcuna conferma da parte del server e dipende dal contenuto/focus effettivo della finestra. Un cursore occupato non equivale a un trasferimento riuscito alla destinazione. La cattura e il rilascio sono azioni separate.

```csharp
public int Drag(InjectionValue id) => Drag(id, InjectionValue.Zero, InjectionValue.Zero);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Drag`.

#### 2. Drag

Il metodo `Drag` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int Drag(InjectionValue id, InjectionValue amount) => Drag(id, amount, InjectionValue.Zero);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Drag`.

#### 3. Drag

Il metodo `Drag` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `DragItem`, `Picking`, `Wait`.

```csharp
public int Drag(InjectionValue id, InjectionValue amount, InjectionValue timeout)
        {
            int serial = GetObject(id);
            if (serial == 0)
                return 0;
            int requestedAmount = NumberConversions.ToInt(amount);
            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));
            int result = bridge.DragItem(serial, requestedAmount);
            if (result == 0 || timeoutMs <= 0)
                return result;

            DateTime deadline = DateTime.UtcNow.AddMilliseconds(timeoutMs);
            do
            {
                if (bridge.Picking() != 0)
                    return 1;
                if (DateTime.UtcNow >= deadline)
                    break;
                bridge.Wait(10);
            }
            while (true);

            SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.");
            return 0;
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Drag`.

#### 4. Drag

Il metodo `Drag` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `Drag`.

```csharp
public void Drag(int fromX, int fromY, int toX, int toY) => bridge.Drag(fromX, fromY, toX, toY);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Drag`.

#### 5. DragItem

Il metodo `DragItem` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int DragItem(int id, int amount)
        {
            bool picked = Invoke(() =>
            {
                Item item = _world.Items.Get((uint)id);
                if (item == null) return false;
                ushort moveAmount = amount <= 0 ? item.Amount : (ushort)Math.Min(item.Amount, amount);
                return GameActions.PickUp(_world, item.Serial, 0, 0, moveAmount);
            });
            _draggedItem = picked ? id : 0;
            return picked ? 1 : 0;
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `DragItem`.

#### 6. Picking

Il metodo `Picking` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int Picking() => Invoke(() => Client.UO.World.ItemHold.Enabled ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Picking`.

#### 7. Wait

Il metodo `Wait` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Wait`.

#### 8. Drag

Il metodo `Drag` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void Drag(int fromX, int fromY, int toX, int toY) => Invoke(() =>
        {
            WarpMouse(fromX, fromY);
            mouse_event(0x0002, 0, 0, 0, UIntPtr.Zero);
            try { WarpMouse(toX, toY); }
            finally { mouse_event(0x0004, 0, 0, 0, UIntPtr.Zero); }
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Drag`.

Risultato del comando esterno: Con argomenti 1..3 Integer: 1 - la richiesta di sollevamento è stata accettata dal client (con timeout>0 è stato osservato anche un cursore occupato); 0 - sollevamento rifiutato o timeout scaduto. Con quattro argomenti Unit: nessun valore restituito. Questo non è un articolo ID.


## Esempi

### Raccogli l'intera pila e mettila nello zaino

```vb
# Raccogli l'intera pila e mettila nello zaino
#
# Solleva un elemento specifico sul cursore; un modulo separato a quattro argomenti trascina il
# mouse nella finestra Windows.
#
# Con argomenti 1..3 Integer: 1 - la richiesta di sollevamento è stata accettata dal cliente
# (con timeout>0 è stato osservato anche un cursore occupato); 0 - sollevamento rifiutato o
# timeout scaduto. Con quattro argomenti Unit: nessun valore restituito. Questo non è un
# articolo ID.

SUB Main()
    # loot - serial tramite AddObject. amount=0 significa l'intero stack; -1/-1 imposta un posto
    # automatico nel gump.
    # DropItem completa la cattura dello stesso runtime. Uno significa che la richiesta è stata
    # inviata, non la conferma del server.

    # loot - serial tramite AddObject. amount=0 significa l'intero stack; -1/-1 imposta un posto automatico nel gump.
    IF UO.Drag('loot', 0) THEN
        VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        UO.Print('Drop request: ' + STR(dropped))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- loot - serial tramite AddObject. amount=0 significa l'intero stack; -1/-1 imposta un posto automatico nel gump.
- DropItem completa la cattura dello stesso runtime. Uno significa che la richiesta è stata inviata, non la conferma del server.

### Prendi parte allo stack con un'attesa limitata

```vb
# Prendi parte allo stack con un'attesa limitata
#
# Solleva un elemento specifico sul cursore; un modulo separato a quattro argomenti trascina il
# mouse nella finestra Windows.
#
# Con argomenti 1..3 Integer: 1 - la richiesta di sollevamento è stata accettata dal cliente
# (con timeout>0 è stato osservato anche un cursore occupato); 0 - sollevamento rifiutato o
# timeout scaduto. Con quattro argomenti Unit: nessun valore restituito. Questo non è un
# articolo ID.

SUB Main()
    # amount=10 - fino a dieci unità per pila; timeout=500ms.
    # 44/55 - coordinate all'interno dello zaino, non una mappa. Se l'oggetto non può essere preso,
    # DropItem non viene chiamato.

    # amount=10 - fino a dieci unità per pila; timeout=500ms.
    IF UO.Drag('loot', 10, 500) THEN
        VAR dropped = UO.DropItem('backpack', 44, 55, 0)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- amount=10 - fino a dieci unità per pila; timeout=500ms.
- 44/55 - coordinate all'interno dello zaino, non una mappa. Se l'oggetto non può essere preso, DropItem non viene chiamato.

### Controllare le mani occupate prima di afferrare

```vb
# Controllare le mani occupate prima di afferrare
#
# Solleva un elemento specifico sul cursore; un modulo separato a quattro argomenti trascina il
# mouse nella finestra Windows.
#
# Con argomenti 1..3 Integer: 1 - la richiesta di sollevamento è stata accettata dal cliente
# (con timeout>0 è stato osservato anche un cursore occupato); 0 - sollevamento rifiutato o
# timeout scaduto. Con quattro argomenti Unit: nessun valore restituito. Questo non è un
# articolo ID.

SUB Main()
    # Un argomento Drag indica l'intero stack e timeout=0.
    # Picking controlla il cursore condiviso del client. Non eseguire due migrazioni indipendenti
    # contemporaneamente.

    # Un argomento Drag indica l'intero stack e timeout=0.
    IF UO.Picking() = 0 THEN
        IF UO.Drag('loot') THEN
            VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        END IF
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Un argomento Drag indica l'intero stack e timeout=0.
- Picking controlla il cursore condiviso del client. Non eseguire due migrazioni indipendenti contemporaneamente.

### Quattro coordinate del mouse

```vb
# Quattro coordinate del mouse
#
# Solleva un elemento specifico sul cursore; un modulo separato a quattro argomenti trascina il
# mouse nella finestra Windows.
#
# Con argomenti 1..3 Integer: 1 - la richiesta di sollevamento è stata accettata dal cliente
# (con timeout>0 è stato osservato anche un cursore occupato); 0 - sollevamento rifiutato o
# timeout scaduto. Con quattro argomenti Unit: nessun valore restituito. Questo non è un
# articolo ID.

SUB Main()
    # Questi sono i pixel della finestra: inizio (100,120), fine (260,180). Non esiste serial,
    # amount o timeout.
    # Utilizzare solo quando gli elementi richiesti si trovano in questi luoghi; Per gli articoli,
    # l'indirizzamento tramite serial è più affidabile.

    # Questi sono i pixel della finestra: inizio (100,120), fine (260,180). Non esiste serial, amount o timeout.
    UO.Drag(100, 120, 260, 180)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Questi sono i pixel della finestra: inizio (100,120), fine (260,180). Non esiste serial, amount o timeout.
- Utilizzare solo quando gli elementi richiesti si trovano in questi luoghi; Per gli articoli, l'indirizzamento tramite serial è più affidabile.

---

[ru](API-UO-Drag) · [en](API-UO-Drag-en) · [uk](API-UO-Drag-uk) · [de](API-UO-Drag-de) · [fr](API-UO-Drag-fr) · [it](API-UO-Drag-it) · [es](API-UO-Drag-es) · [zh-tw](API-UO-Drag-zh-tw) · [ja](API-UO-Drag-ja) · [ko](API-UO-Drag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
