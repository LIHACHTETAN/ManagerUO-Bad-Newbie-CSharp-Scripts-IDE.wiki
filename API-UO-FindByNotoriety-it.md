# UO.FindByNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Trova l'altro carattere/NPC più vicino con uno degli stati specificati notoriety. Utile quando è necessario selezionare prima un nemico, un alleato o un bersaglio osservato, e solo dopo decidere separatamente se attaccarlo o inseguirlo.

## Sintassi esatta

```text
UO.FindByNotoriety(distance:Any, notoriety:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any, notoriety30:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any, notoriety30:Any, notoriety31:Any) -> Integer
```

## Parametri

- `distance` — Raggio orizzontale nelle celle compreso: 5 consente la distanza 0..5. La distanza è max(abs(dx),abs(dy)), quindi anche la diagonale adiacente è 1. Per impostazione predefinita o se il numero è negativo, viene utilizzato UO.FindDistance() anziché la ricerca illimitata. 0 lascia la stessa cella X/Y. Non la lunghezza del percorso; gli ostacoli e i pavimenti non vengono controllati da questo parametro.
- `notoriety` — Stato della relazione del personaggio ricevuto dal server: 0 - sconosciuto, 1 - Innocent, 2 - Ally, 3 - Gray, 4 - Criminal, 5 - Enemy, 6 - Murderer, 7 - Invulnerable. Il numero indica uno stato; "5|6" o una serie di numeri: uno qualsiasi dei precedenti. Non è il colore dei vestiti o la classe. Un numero negativo (solitamente -1), 0xFFFF, "any", una stringa vuota o un array vuoto disabilitano separatamente questo filtro. Una stringa non valida senza numeri validi non trova nessuno. L'ordine degli stati non stabilisce la priorità. Il filtro 5 seleziona Enemy e non seleziona automaticamente alcun NPC/mostro; i valori effettivi dipendono dal server. Più valori vengono combinati come OR: il numero 5, la stringa "5|6" o un array semplice di numeri/stringhe numeriche. È possibile combinare array flat e argomenti individuali. L’ordine dei valori non dà priorità. Sono esclusi i token non numerici; una maschera completamente errata non trova nulla. Gli array nidificati non sono numeri e vengono ignorati come elementi non validi; le maschere multidimensionali non sono supportate.
- `notoriety2` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety3` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety4` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety5` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety6` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety7` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety8` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety9` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety10` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety11` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety12` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety13` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety14` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety15` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety16` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety17` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety18` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety19` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety20` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety21` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety22` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety23` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety24` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety25` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety26` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety27` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety28` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety29` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety30` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `notoriety31` — Maschera aggiuntiva opzionale notoriety; stesse forme di notoriety. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.

## Restituisce

Integer - serial dello mobile o 0 selezionato, se non ce n'è uno adatto. Questo è ID, non graphic/type, il numero di oggetti trovati o TRUE/FALSE: usa IF found <> 0 THEN, non found = TRUE. Una volta trovato, ID può essere passato a UO.AddObject, UO.Attack o UO.Follow, ma ogni azione di gioco viene chiamata separatamente.

## Comportamento

- La ricerca legge solo mobiles già scaricato dal client; Sono esclusi i record distrutti e Ignore. La chiamata in sé non apre target, non attacca, non raggiunge il bersaglio e non richiede oggetti remoti dal server.
- La distanza è geometrica max(abs(dx),abs(dy)), non la lunghezza del percorso. La vicinanza non garantisce l'assenza di un muro o l'accessibilità ad un altro piano. Le condizioni possono cambiare al momento della restituzione.
- La vita, la furtività e la linea di vista non vengono controllate automaticamente. Se sono importanti, usa GetMobiles con aliveOnly/visibleOnly o i tuoi assegni. Lo stato Enemy di un server non rende idoneo alcun NPC.
- Non cambia FindItem, FindCount o GetFoundItems. Questi campi possono contenere i risultati di un altro comando precedente: utilizzare direttamente lo ID restituito.
- Almeno due argomenti: distance, notoriety. 32 massimo: raggio e fino a 31 della maschera. Per più valori, passare l'array flat come argomento. Rimozione del filtro: -1/any/0xFFFF/stringa vuota o array vuoto separatamente. Se i codici specifici sono elencati uno accanto all'altro, mantengono la restrizione.
- Escluso self. Rispetta UO.FindVertical() come limite della differenza Z; non è presente alcun parametro maxZ in questo comando. Sceglie sempre quello più vicino, in caso di uguaglianza: quello più piccolo serial. L'argomento dopo notoriety è ancora notoriety, non nearest e non body.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. RegisterCompactSearchApi

Registra il numero esatto di argomenti e nomi di parametri.

Le opzioni non diventano opzioni per un altro comando con un nome simile.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. FindFilteredMobileSerial

Prepara la maschera di richiesta e i vincoli.

Restituisce il primo serial o Integer 0 corrispondente.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindFilteredMobileSerial`.

#### 3. ParseIntMask

Converte gli elementi scalari e della maschera piatta in un insieme di numeri interi.

Una maschera completamente errata riceve un indicatore di non corrispondenza; l'array nidificato non diventa 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. CombineMask

Concatena singoli argomenti ed elementi di array flat passati.

Il primo distance non è compreso nella maschera.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CombineMask`.

#### 5. FilterMobiles

Elimina self/Ignore, controlla la distanza, Z e consentito notoriety.

Il risultato viene ordinato per distanza, quindi serial; FindItem non è aggiornato.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

Gli esempi mostrano procedure già pronte e funzioni complete definite dall'utente; i metodi interni C# non vengono chiamati separatamente da BASIC.


## Esempi

### Seleziona il bersaglio più vicino e salva il suo nome

```vb
SUB Main()
    # 12 è il raggio, 5|6 è Enemy o Murderer, non body.
    VAR found = UO.FindByNotoriety(12, "5|6")
    IF found <> 0 THEN
        UO.AddObject("opponent", found)
        UO.Print("Selected: " + UO.GetName(found))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Lo opponent salvato può essere utilizzato successivamente; questo esempio non attacca. Si applica anche l'attuale FindVertical, anche se il bersaglio è vicino in X/Y.

### Elenco degli stati da un array più codice separato

```vb
SUB Main()
    DIM allowed[0]
    allowed[0] = 5
    VAR found = UO.FindByNotoriety(8, allowed, 6)
    # Questa è un'azione di gioco separata e non fa parte della ricerca.
    IF found <> 0 AndAlso NOT UO.IsDead(found) THEN
        UO.Attack(found)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- allowed contiene Enemy, uno 6 separato aggiunge Murderer. Gli stati vengono combinati anziché ordinati per priorità. L'esempio richiede un attacco contro uno mobile vivente trovato; le regole del server determinano cosa è accettabile.

### Funzione di ricerca completa alla stessa altezza

```vb
SUB Main()
    VAR found = FindOpponentAtSameLevel(10)
    IF found <> 0 THEN
        UO.AddObject("same_level", found)
    END IF
END SUB

FUNCTION FindOpponentAtSameLevel(radius)
    # Salviamo l'impostazione di questo runtime e la ripristiniamo dopo la ricerca.
    VAR previous = UO.FindVertical()
    TRY
        UO.FindVertical(0)
        RETURN UO.FindByNotoriety(radius, "5|6")
    FINALLY
        UO.FindVertical(previous)
    END TRY
END FUNCTION
```

**Spiegazione dei parametri e dell’esecuzione:**

- radius: raggio di X/Y nelle celle. FindVertical(0) richiede lo stesso Z; Questa non è un'ispezione del pavimento o delle pareti. La funzione restituisce ID/0 e Finally salva le impostazioni per altre parti dello script.

---

[ru](API-UO-FindByNotoriety) · [en](API-UO-FindByNotoriety-en) · [uk](API-UO-FindByNotoriety-uk) · [de](API-UO-FindByNotoriety-de) · [fr](API-UO-FindByNotoriety-fr) · [it](API-UO-FindByNotoriety-it) · [es](API-UO-FindByNotoriety-es) · [zh-tw](API-UO-FindByNotoriety-zh-tw) · [ja](API-UO-FindByNotoriety-ja) · [ko](API-UO-FindByNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
