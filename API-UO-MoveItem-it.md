# UO.MoveItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Trasferisce un oggetto/una pila specifica lungo serial: cattura e lascia cadere in un contenitore o a terra.

## Sintassi esatta

```text
UO.MoveItem(id:Any) -> Integer
UO.MoveItem(id:Any, amount:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any, x:Any, y:Any, z:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any, waitConfirmation:Any) -> Integer
```

## Parametri

- `id` — Serial di un elemento/carattere specifico: numero, hex/stringa decimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nome salvato AddObject. Questo non è type. L'oggetto deve essere caricato; Controllare Exists prima di procedere.
- `item` — Serial di un elemento/carattere specifico: numero, hex/stringa decimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nome salvato AddObject. Questo non è type. L'oggetto deve essere caricato; Controllare Exists prima di procedere.
- `amount` — Il numero di unità all'interno di uno stack. 0 o un valore negativo indica l'intero stack; il positivo è limitato dalla quantità disponibile. NON è il numero di stack che limita MassMove. 0 predefinito.
- `targetContainer` — Contenitore Serial o nome set AddObject; backpack/self/my scegli uno zaino, receiving/catchbag - SetCatchBag, e senza zaino. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sono validi se risolti nel contenitore corretto. ground o 0 seleziona chiaramente il terreno; -1 è il precedente selezionatore di zaini. Un nome sconosciuto o non specificato provoca un errore prima che l'elemento venga acquisito. Senza un argomento relativo alla destinazione, viene utilizzato lo zaino.
- `container` — Contenitore Serial o nome set AddObject; backpack/self/my scegli uno zaino, receiving/catchbag - SetCatchBag, e senza zaino. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sono validi se risolti nel contenitore corretto. ground o 0 seleziona chiaramente il terreno; -1 è il precedente selezionatore di zaini. Un nome sconosciuto o non specificato provoca un errore prima che l'elemento venga acquisito. Senza un argomento relativo alla destinazione, viene utilizzato lo zaino.
- `x` — Con un contenitore - X in gump, per impostazione predefinita 65535 (automaticamente). A terra: mondo X, carattere predefinito X.
- `y` — Y in un gump o nel mondo Y; carattere predefinito 65535 per container o carattere Y per terreno.
- `z` — Altezza, per impostazione predefinita 0 in un contenitore o Z di un personaggio a terra.
- `timeout` — Settimo argomento: attesa massima in ms, default 1000; un valore negativo è uguale a 0. Utilizzato solo con l'ottavo waitConfirmation=true.
- `waitConfirmation` — L'ottavo argomento: true/1 include l'aspettativa di un cambiamento osservato nel mondo; false/0 (predefinito) restituisce il risultato dell'invio di una richiesta.

## Restituisce

Integer 1 - il client ha accettato la richiesta di acquisizione e ripristino; 0 - Impossibile completare la richiesta. Quando waitConfirmation=true l'unità richiede inoltre un cambiamento osservabile nel contenitore/coordinate o una diminuzione nello stack originale. Questo non è lo serial del nuovo stack e non il numero di items trasferiti. Il server potrebbe rifiutarsi di funzionare.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Sono supportate tutte le lunghezze degli argomenti da 1 a 8. Quando viene specificato x è possibile omettere y/z: per essi valgono i valori di default descritti.
- Il nome di destinazione noto viene risolto prima dell'acquisizione. Per uso territoriale ground/0 esplicitamente; un errore di battitura nel nome non dovrebbe gettare l'oggetto sul pavimento.
- L'oggetto può trovarsi in un baule, in una borsa o in uno zaino: ground fissa la destinazione a terra indipendentemente dal contenitore originale. Il primo argomento specifica serial dell'oggetto stesso, non il baule o type. La squadra esegue il contrasto da sola; Non è necessario afferrare prima l'oggetto con il mouse.
- Quando DropCheckCoord è abilitato, lo scarico a terra oltre le due celle viene rifiutato. Il server controlla inoltre la disponibilità di spazio. X/Y - celle della mappa, non pixel Gump; Z — altezza della superficie selezionata, incluso il negativo. Per un contenitore, X/Y significa ancora un posto all'interno del suo gump.
- In attesa di conferma si utilizza lo stato del mondo del cliente: per una pila parziale - una diminuzione della quantità, per l'intero - un contenitore, per il terreno un altro X/Y/Z. All'interno del contenitore, la posizione esatta della gomma non è confermata da questa aspettativa; la scomparsa/unione dello stack può complicare la verifica.
- Questa non è una conferma del singolo transaction ID. Se l'oggetto era già nello stesso contenitore, la corrispondenza del contenitore non dimostra una nuova mossa all'interno del gump.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. MoveItem

Trasferisce un oggetto/una pila specifica lungo serial: cattura e lascia cadere in un contenitore o a terra.

Moduli registrati:
```text
UO.MoveItem(id:Any) -> Integer
UO.MoveItem(id:Any, amount:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any, x:Any, y:Any, z:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any, waitConfirmation:Any) -> Integer
```

Sono supportate tutte le lunghezze degli argomenti da 1 a 8. Quando viene specificato x è possibile omettere y/z: per essi valgono i valori di default descritti.

Frammento testato C#:
```csharp
public int MoveItem(InjectionValue id)
            => CompactMoveItem(new[] { id });
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `MoveItem`.

#### 2. MoveItem

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il nome di destinazione noto viene risolto prima dell'acquisizione. Per uso terrestre ground/0 esplicitamente; un errore di battitura nel nome non dovrebbe gettare l'oggetto sul pavimento.

Frammento testato C#:
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount)
            => CompactMoveItem(new[] { id, amount });
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `MoveItem`.

#### 3. MoveItem

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

L'oggetto può trovarsi in un baule, in una borsa o in uno zaino: ground fissa la destinazione a terra indipendentemente dal contenitore originale. Il primo argomento specifica serial dell'oggetto stesso, non il baule o type. La squadra esegue il contrasto da sola; Non è necessario afferrare prima l'oggetto con il mouse.

Frammento testato C#:
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer)
            => CompactMoveItem(new[] { id, amount, targetContainer });
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `MoveItem`.

#### 4. MoveItem

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Quando DropCheckCoord è acceso, lo scarico a terra oltre le due celle viene rifiutato. Il server controlla inoltre la disponibilità di spazio. X/Y - celle della mappa, non pixel gump; Z — altezza della superficie selezionata, incluso il negativo. Per un contenitore, X/Y significa ancora un posto all'interno del suo gump.

Frammento testato C#:
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z)
            => CompactMoveItem(new[] { id, amount, targetContainer, x, y, z });
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `MoveItem`.

#### 5. Register

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

In attesa di conferma si utilizza lo stato del mondo del cliente: per una pila parziale - una diminuzione della quantità, per l'intero - un contenitore, per il terreno un altro X/Y/Z. All'interno del contenitore, la posizione esatta della gomma non è confermata da questa aspettativa; la scomparsa/unione dello stack può complicare la verifica.

Frammento testato C#:
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Register`.

#### 6. Register

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Questa non è una conferma dei singoli transaction ID. Se l'oggetto era già nello stesso contenitore, la corrispondenza del contenitore non dimostra una nuova mossa all'interno del gump.

Frammento testato C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Register`.

#### 7. Register

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Questa non è una conferma dei singoli transaction ID. Se l'oggetto era già nello stesso contenitore, la corrispondenza del contenitore non dimostra una nuova mossa all'interno del gump.

Frammento testato C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
            // MoveItem(item,amount,container,x[,y[,z[,timeout[,waitConfirmation]]]])
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Register`.

#### 8. Register

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Questa non è una conferma dei singoli transaction ID. Se l'oggetto era già nello stesso contenitore, la corrispondenza del contenitore non dimostra una nuova mossa all'interno del gump.

Frammento testato C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
            // MoveItem(item,amount,container,x[,y[,z[,timeout[,waitConfirmation]]]])
            foreach (int arity in new[] { 4, 5, 7, 8 })
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Register`.

#### 9. Register

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Questa non è una conferma dei singoli transaction ID. Se l'oggetto era già nello stesso contenitore, la corrispondenza del contenitore non dimostra una nuova mossa all'interno del gump.

Frammento testato C#:
```csharp
                string[] names = { "item", "amount", "container", "x", "y", "z", "timeout", "waitConfirmation" };
                metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", capturedArity,
                    values => new InjectionValue(CompactMoveItem(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactMoveItem", names, capturedArity,
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Register`.

Integer 1 - il client ha accettato la richiesta di acquisizione e ripristino; 0 - Impossibile completare la richiesta. Quando waitConfirmation=true l'unità richiede inoltre un cambiamento osservabile nel contenitore/coordinate o una diminuzione nello stack originale. Questo non è lo serial del nuovo stack e non il numero di items trasferiti. Il server potrebbe rifiutarsi di funzionare.


## Esempi

### L'intero oggetto nello zaino

```vb
# L'intero oggetto nello zaino
#
# Trasferisce un oggetto/una pila specifica lungo serial: cattura e lascia cadere in un contenitore o a terra.
#
# Integer 1 - il client ha accettato la richiesta di acquisizione e ripristino; 0 - Impossibile completare la richiesta. Quando
# L'unità waitConfirmation=true richiede inoltre un cambiamento osservabile
# contenitore/coordinate o riducendo lo stack originale. Questo non è serial del nuovo stack e non è un numero
# trasferito items. Il server potrebbe rifiutarsi di funzionare.

SUB Main()
    # loot - nome AddObject; amount è assente e uguale a 0, scopo: zaino.
    # Viene trasferito un elemento/pila, non tutti gli elementi di un determinato tipo.

    VAR ok = UO.MoveItem('loot')
    UO.Print('Move request: ' + STR(ok))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- loot - nome AddObject; amount è assente e uguale a 0, scopo: zaino.
- Viene trasferito un elemento/pila, non tutti gli elementi di un determinato tipo.

### Parte dello stack in una posizione specifica del baule

```vb
# Parte dello stack in una posizione specifica del baule
#
# Trasferisce un oggetto/una pila specifica lungo serial: cattura e lascia cadere in un contenitore o a terra.
#
# Integer 1 - il client ha accettato la richiesta di acquisizione e ripristino; 0 - Impossibile completare la richiesta. Quando
# L'unità waitConfirmation=true richiede inoltre un cambiamento osservabile
# contenitore/coordinate o riducendo lo stack originale. Questo non è serial del nuovo stack e non è un numero
# trasferito items. Il server potrebbe rifiutarsi di funzionare.

SUB Main()
    # amount=10 unità di uno stack, chest - nome del contenitore, x/y=60/70 all'interno di un gump, z=0.
    # La quantità non ha il valore “dieci pile” adottato da MassMove.

    VAR ok = UO.MoveItem('loot', 10, 'chest', 60, 70, 0)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- amount=10 unità di uno stack, chest - nome del contenitore, x/y=60/70 all'interno di un gump, z=0.
- La quantità non ha il valore “dieci pile” adottato da MassMove.

### Il terreno sotto il personaggio

```vb
# Il terreno sotto il personaggio
#
# Trasferisce un oggetto/una pila specifica lungo serial: cattura e lascia cadere in un contenitore o a terra.
#
# Integer 1 - il client ha accettato la richiesta di acquisizione e ripristino; 0 - Impossibile completare la richiesta. Quando
# L'unità waitConfirmation=true richiede inoltre un cambiamento osservabile
# contenitore/coordinate o riducendo lo stack originale. Questo non è serial del nuovo stack e non è un numero
# trasferito items. Il server potrebbe rifiutarsi di funzionare.

SUB Main()
    # ground sceglie chiaramente la terra; X/Y/Z mancanti vengono presi dal personaggio.
    # Per un altro punto, passa le sue coordinate mondiali, tenendo conto della distanza e di DropCheckCoord.

    VAR ok = UO.MoveItem('loot', 0, 'ground')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ground sceglie chiaramente la terra; X/Y/Z mancanti vengono presi dal personaggio.
- Per un altro punto, passa le sue coordinate mondiali, tenendo conto della distanza e di DropCheckCoord.

### Dal petto a terra accanto al personaggio

```vb
# Dal petto a terra accanto al personaggio
#
# Trasferisce un oggetto/una pila specifica lungo serial: cattura e lascia cadere in un contenitore o a terra.
#
# Integer 1 - il client ha accettato la richiesta di acquisizione e ripristino; 0 - Impossibile completare la richiesta. Quando
# L'unità waitConfirmation=true richiede inoltre un cambiamento osservabile
# contenitore/coordinate o riducendo lo stack originale. Questo non è serial del nuovo stack e non è un numero
# trasferito items. Il server potrebbe rifiutarsi di funzionare.

SUB Main()
    # ground_item: serial salvato dell'oggetto selezionato in uno scrigno aperto. Cassapanca originale
    # non viene passato come parametro separato. amount=0 prende l'intero stack; ad esempio, 10 ne richiederà fino a dieci
    # unità di questo stack.
    # ground sceglie chiaramente la terra. x/y - coordinate assolute della cella per cella lungo X da
    # carattere; z è preso dal carattere ed è adatto se la superficie adiacente è alla stessa altezza. Su
    # scale, tavolo o altro pavimento, impostare l'effettiva Z della superficie desiderata.
    # sent=1 significa inviare una richiesta da parte del cliente; senza l'ottavo parametro la conferma del server non è possibile
    # previsto. Il valore 0 significa che la richiesta non è riuscita. Questo è un controllo di 1/0, quindi
    # valido sent = TRUE e sent = FALSE.
    # Per azzerarsi direttamente sotto i piedi basta UO.MoveItem('ground_item', 0, 'ground'): tutto
    # tre coordinate verranno prese dal personaggio. Per posizionare all'interno di un baule, invece di ground, specificare
    # serial/nome del baule e coordinate Gump.

    ' Select the item inside the open chest, not the chest itself.
    UO.AddObject('ground_item')
    ' World tile coordinates; use the actual height of the destination surface.
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    ' amount=0 moves the complete stack. No preceding Drag is needed.
    VAR sent = UO.MoveItem('ground_item', 0, 'ground', x, y, z)
    IF sent = 1 THEN
        UO.Print('Ground move request sent')
    ELSE
        UO.Print('Ground move request was not sent')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ground_item: serial salvato dell'oggetto selezionato in uno scrigno aperto. Il baule originale non viene passato come parametro separato. amount=0 prende l'intero stack; ad esempio, 10 richiederà fino a dieci unità di questo stack.
- ground sceglie chiaramente la terra. x/y - coordina la cella assoluta una cella lungo X dal carattere; z è preso dal carattere ed è adatto se la superficie adiacente è alla stessa altezza. Su una scala, un tavolo o un altro pavimento, impostare l'effettiva Z della superficie desiderata.
- sent=1 significa inviare una richiesta da parte del cliente; senza l'ottavo parametro non è prevista la conferma del server. Il valore 0 significa che la richiesta non è riuscita. Questo è un controllo 1/0, quindi sent = TRUE e sent = FALSE sono validi.
- Per cadere direttamente ai tuoi piedi, è sufficiente UO.MoveItem('ground_item', 0, 'ground'): tutte e tre le coordinate verranno prese dal personaggio. Per posizionarlo all'interno di uno scrigno, invece di ground, specifica serial/il nome dello scrigno e le coordinate del suo gump.

### Richiedi conferma osservabile

```vb
# Richiedi conferma osservabile
#
# Trasferisce un oggetto/una pila specifica lungo serial: cattura e lascia cadere in un contenitore o a terra.
#
# Integer 1 - il client ha accettato la richiesta di acquisizione e ripristino; 0 - Impossibile completare la richiesta. Quando
# L'unità waitConfirmation=true richiede inoltre un cambiamento osservabile
# contenitore/coordinate o riducendo lo stack originale. Questo non è serial del nuovo stack e non è un numero
# trasferito items. Il server potrebbe rifiutarsi di funzionare.

SUB Main()
    # timeout=1500 ms viene utilizzato perché waitConfirmation=TRUE. x/y=-1 - posizionamento automatico.
    # 0 potrebbe significare che una richiesta già inviata è scaduta. Non ripetere il trasferimento alla cieca; prima
    # controllare le condizioni attuali dell'articolo.

    VAR ok = UO.MoveItem('loot', 0, 'backpack', -1, -1, 0, 1500, TRUE)
    IF ok = 0 THEN
        UO.Print('Move was rejected or not confirmed')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- timeout=1500 ms viene utilizzato perché waitConfirmation=TRUE. x/y=-1 - posizionamento automatico.
- 0 potrebbe significare che una richiesta già inviata è scaduta. Non ripetere il trasferimento alla cieca; Si prega di verificare prima le condizioni attuali dell'articolo.

---

[ru](API-UO-MoveItem) · [en](API-UO-MoveItem-en) · [uk](API-UO-MoveItem-uk) · [de](API-UO-MoveItem-de) · [fr](API-UO-MoveItem-fr) · [it](API-UO-MoveItem-it) · [es](API-UO-MoveItem-es) · [zh-tw](API-UO-MoveItem-zh-tw) · [ja](API-UO-MoveItem-ja) · [ko](API-UO-MoveItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
