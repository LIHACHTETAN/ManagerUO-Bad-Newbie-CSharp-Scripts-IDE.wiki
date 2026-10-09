# UO.UseType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Trova un elemento dello graphic/type desiderato e lo applica. Ad esempio, bevi una pozione da uno zaino, apri uno zaino vicino o usa un oggetto da un contenitore selezionato. Questo comando non cerca né sposta il personaggio. Se un elemento richiede un ambito, l'obiettivo deve essere preparato separatamente.

## Sintassi esatta

```text
UO.UseType(ObjType:Any, Color:Any) -> Any
UO.UseType(type:Any, color:Any, container:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any, nearest:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any, nearest:Any, maxZ:Any) -> Integer
UO.UseType(type:Integer) -> Integer
UO.UseType(type:Integer, color:Integer) -> Integer
UO.UseType(type:Integer, color:String) -> Integer
UO.UseType(type:String) -> Integer
UO.UseType(type:String, color:Integer) -> Integer
UO.UseType(type:String, color:String) -> Integer
```

## Parametri

- `type` — Articolo Graphic: numero o stringa hex; per esempio 0x0F0C è un tipo di pozione curativa, 0x0E75 è uno zaino. Questo non è un carattere serial o body. Un numero negativo o 0xFFFF consente qualsiasi type; per un'azione significativa, lo graphic accurato è migliore.
- `ObjType` — Articolo Graphic: numero o stringa hex; per esempio 0x0F0C è un tipo di pozione curativa, 0x0E75 è uno zaino. Questo non è un carattere serial o body. Un numero negativo o 0xFFFF consente qualsiasi type; per un'azione significativa, lo graphic accurato è migliore.
- `color` — Articolo Hue, predefinito -1 (qualsiasi). Qualsiasi numero negativo o 0xFFFF rimuove il filtro; 0 sceglie un oggetto non verniciato. Non notoriety e non il colore del testo.
- `Color` — Articolo Hue, predefinito -1 (qualsiasi). Qualsiasi numero negativo o 0xFFFF rimuove il filtro; 0 sceglie un oggetto non verniciato. Non notoriety e non il colore del testo.
- `container` — -1 predefinito: il tuo zaino e i sottocontenitori caricati. "my" significa lo stesso. "backpack" o lo serial esplicito del contenitore definisce la radice dell'attraversamento ricorsivo. ground/"ground"/UO.Ground(), i numerici 0/1 denotano solo oggetti del mondo. Self non è sinonimo di backpack; utilizzare uno zaino esplicito. Un alias di oggetto sconosciuto/nullo può essere risolto come uno zaino: controlla prima il contenitore trasferito tramite Exists.
- `distance` — Gamma geometrica massima X/Y, non lunghezza del percorso. Per impostazione predefinita o con un argomento negativo: FindDistance. 0 significa la stessa cella. Per gli oggetti in un contenitore, il cliente tiene conto della distanza dal proprietario.
- `nearest` — TRUE predefinito: seleziona la cosa più vicina, se uguale, quella più piccola è serial. FALSE: il primo trovato durante lo spostamento senza ordinamento. Non il numero di articoli o la modalità di esecuzione.
- `maxZ` — La massima differenza assoluta tra l'altezza del mondo Z e il personaggio. Per impostazione predefinita o con un argomento negativo: FindVertical. 0 richiede lo stesso Z. Per l'oggetto nel sacchetto viene utilizzata l'altezza del contenitore esterno a terra oppure il carattere del proprietario; le coordinate Gump interne non sono considerate coordinate mondiali. Questo è un filtro di altezza, non un controllo della pedonabilità o della linea di vista.

## Restituisce

Integer - serial dell'articolo per il quale viene chiamato UseObject; 0 se non ci sono corrispondenze. Anche la registrazione con ReturnKind Any restituisce in realtà un numero. Questo non è TRUE/FALSE o conferma dell'uso del server: controlla used <> 0, non used = TRUE. Affinché l'effetto abbia esito positivo, è necessario un controllo separato dello stato, del contenuto o del registro.

## Comportamento

- Dagli argomenti 1 a 6. Per impostare l'intervallo, specificare anche color e container. Per specificare maxZ, compilare tutte e sei le posizioni. Array type, maschera tramite | e obiettivi aggiuntivi non sono accettati da questo comando.
- Le forme regolari con Integer/String e le forme estese utilizzano CompactUseType: solo items, Ignore, distanza e altezza; i contenitori vengono attraversati in modo ricorsivo sul contenuto già caricato. Il contenitore di caricamento non si apre automaticamente. FindItem/FindCount/GetFoundItems non vengono aggiornati da questo ramo.
- L'altezza dei proprietari e dei contenitori condivisi viene calcolata una volta per chiamata per evitare di ripetere l'attraversamento per ogni stack. Una catena di contenitori circolare o eccessivamente profonda (collegamenti 128 senza radice trovata) non viene utilizzata per la corrispondenza dell'altezza.
- Viene mantenuta la registrazione compatibile condivisa dei due Any: instrada la chiamata a bridge.UseType utilizzando FindType sullo zaino, aggiornando Find* e selezionando il primo risultato. Per una forma prevedibile e compatta, utilizzare Integer/String anziché conversioni implicite di tipi di valore inappropriati.
- UseObject invia un'azione di cast, ma il comando non attende target, guarigione, bevuta, apertura di finestre o errore del server. L'intervallo di ricerca non estende l'intervallo di utilizzo consentito dal server.
- Se non c'è corrispondenza, il modulo compatto stampa un messaggio e restituisce 0. Se non è presente alcun carattere/collegamento, il risultato non deve essere considerato permesso di agire. Per ID esatto utilizzare [UO.UseObject](API-UO-UseObject-it).

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. CompactUseType

Converte parametri, ottiene elementi e applica filtri type/hue/Ignore/distance/Z.

Seleziona uno serial, chiama UseObject; Find* non compila.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactUseType`.

#### 2. EnumerateUseTypeItems

Prende GetWorldItems per ground o ignora GetContent della radice e degli elementi nidificati con protezione dalla riproduzione.

Solo dati del cliente; contents non richiede quelli mancanti.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `EnumerateUseTypeItems`.

#### 3. ResolveUseTypeWorldHeight

Sale ContainerOf sul contenitore esterno o mobile e legge il suo mondo Z.

La radice comune viene memorizzata nella cache per chiamata; non sono ammessi anelli e una catena troppo profonda.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ResolveUseTypeWorldHeight`.

#### 4. UseType

La forma compatibile generale Any/Any applica il primo risultato di FindType da backpack.

Restituisce serial/0 e aggiorna Find*.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseType`.

Gli esempi utilizzano argomenti numerici precisi in forma compatta. Selezionare un oggetto e confermare l'effetto del gioco sono fasi diverse.


## Esempi

### Usa una pozione curativa dallo zaino

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN
    END IF
    # L'unico parametro è type; Qualsiasi colore, la radice è uno zaino.
    VAR used = UO.UseType(0x0F0C)
    IF used = 0 THEN
        UO.Print("No matching healing potion in the loaded backpack")
    ELSE
        # used — ID dell'oggetto utilizzato, non della quantità di salute ripristinata.
        UO.Print("Potion use requested; check health and the game message")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x0F0C è un esempio di un tipo standard di pozione curativa. Il server può rifiutare l'azione a causa delle condizioni del carattere, della latenza o delle proprie regole. Colore e gamma non sono specificati separatamente: si applica defaults.

### Apri lo zaino più vicino a terra entro due celle

```vb
SUB Main()
    # type, hue, ground, radius, nearest, maxZ.
    VAR bag = UO.UseType(0x0E75, -1, ground, 2, TRUE, 4)
    IF bag <> 0 THEN
        UO.AddObject("nearby_bag", bag)
    ELSE
        UO.Print("No suitable ground backpack within the selected bounds")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x0E75 - zaino type, -1 - qualsiasi hue, ground - oggetti del mondo. 2 - celle X/Y, TRUE - più vicino, 4 - differenza Z. Ritorno bag - ID. L'accesso ai contenuti è determinato dal server; la squadra non ritira lo zaino.

### Usa un oggetto da un contenitore preselezionato

```vb
FUNCTION UseFromNamedSupply(itemType)
    VAR source = ASC(UO.GetSerial("supply"), 0)
    IF source = 0 OrElse NOT UO.Exists(source) THEN
        RETURN 0
    END IF
    # Il contenitore deve essere aperto preventivamente affinché il contenuto possa essere caricato.
    # 0 - hue esatto, 2 - raggio, FALSE - senza ordinamento, 16 - tolleranza Z.
    RETURN UO.UseType(itemType, 0, source, 2, FALSE, 16)
END FUNCTION

SUB Main()
    # Prima di iniziare, seleziona il contenitore desiderato e aprilo nel gioco.
    VAR source = ASC(UO.GetSerial("lasttarget"), 0)
    IF source = 0 OrElse NOT UO.Exists(source) THEN
        RETURN
    END IF
    UO.AddObject("supply", source)
    VAR used = UseFromNamedSupply(0x0F0C)
    IF used = 0 THEN
        UO.Print("Supply item was not found with these filters")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- itemType - Cose graphic, source - contenitore serial separato. L'aiutante restituisce serial/0 uguale a UseType. Anche un oggetto trovato può essere impedito dal server di essere utilizzato da qualcun altro o da un contenitore remoto.

---

[ru](API-UO-UseType) · [en](API-UO-UseType-en) · [uk](API-UO-UseType-uk) · [de](API-UO-UseType-de) · [fr](API-UO-UseType-fr) · [it](API-UO-UseType-it) · [es](API-UO-UseType-es) · [zh-tw](API-UO-UseType-zh-tw) · [ja](API-UO-UseType-ja) · [ko](API-UO-UseType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
