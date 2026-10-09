# UO.FindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cerca gli elementi scaricati o mobiles su più type/hue. Restituisce il primo serial come stringa e memorizza l'intero risultato ordinato per FindItem, FindCount e GetFoundItems.

## Sintassi esatta

```text
UO.FindList(list:Any) -> String
UO.FindList(list:Any, container:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, includeIgnored:Any) -> String
```

## Parametri

- `list` — Nome insieme non vuoto AddFindList; o un array piatto di numerici type; o una stringa di tipi delimitati da |, virgola, punto e virgola o spazio, ad esempio "0x0EED|0x0F7A". I tipi di array/stringa utilizzano qualsiasi hue. Le coppie [type,hue] all'interno di un array non sono supportate; per hue, crea un set con nome. L'ordine delle voci determina la priorità. Il codice Graphic/type dell'articolo è body mobile e non serial. Solitamente Integer 0..65535, incluso 0x0EED; -1 o 0xFFFF significa qualsiasi type durante la ricerca. Fornire un valore per voce. Diversi tipi vengono aggiunti da chiamate separate.
- `container` — -1 predefinito: oggetti il cui contenitore principale è un personaggio (incluse borse e equipaggiamento annidati). "my" = -1. ground, "ground", UO.Ground(), numerico 0 o 1 selezionano il mondo: oggetti a terra e mobiles, eccetto self. Il contenitore "backpack" o serial >1 cerca solo il contenuto diretto, senza ricorsione. L'alias dell'oggetto si risolve in serial; un alias errato può dare 0, quindi verificalo preventivamente con GetSerial.
- `distance` — Raggio non negativo delle celle secondo max(abs(dx),abs(dy)); diagonale: una cella. Influisce sulla ricerca di ground; il contenuto diretto del contenitore non è limitato dalla distanza. Per impostazione predefinita e con un argomento negativo, viene utilizzato UO.FindDistance(). 0 - lo stesso X/Y.
- `notoriety` — -1 predefinito, qualsiasi codice. Un numero, una stringa "5|6" o un array semplice di numeri specifica i codici consentiti mobiles; Con questo filtro vengono esclusi Items. Codici: 0 sconosciuto, 1 innocent, 2 ally, 3 gray, 4 criminal, 5 enemy, 6 murderer, 7 invulnerable; il significato della relazione è determinato dal server. Una maschera vuota/any/-1 senza codici specifici non pone limiti. Quando si combinano wildcard e codici, i codici specifici rimangono una limitazione. I token non numerici vengono ignorati accanto a quelli validi; una maschera di soli token errati non trova nulla.
- `nearest` — L'impostazione predefinita è FALSE. FALSE/0: scrivi prima la priorità list, poi la priorità inferiore serial. TRUE/1: prima la distanza, poi la priorità di registrazione, quindi serial. Questo è un ordine, non un filtro aggiuntivo.
- `maxZ` — Differenza assoluta accettabile tra Z e il carattere compreso. Per impostazione predefinita o se l'argomento è negativo, viene utilizzato UO.FindVertical(); 0 consente solo lo stesso Z. Per un contenitore serial esplicito >1, prendi Z del contenitore caricato (se non ce n'è nessuno, cose Z); per altre modalità: candidato Z. Le coordinate della cosa in gump non sono l'altezza del mondo.
- `includeIgnored` — Per impostazione predefinita, FALSE: serial da Ignore di un dato runtime sono esclusi. TRUE/1 li include solo in questa ricerca e non cancella Ignore.

## Restituisce

String: hex-serial del primo risultato (ad esempio "0x40000011") oppure la stringa vuota "" se non ci sono corrispondenze. Questo è ID, non type, quantità e non Boolean: controlla result <> "", non result = TRUE. Con una normale richiesta non vuota, FindItem memorizza lo stesso ID come numero, FindCount() - il numero di oggetti distinct, GetFoundItems() - un array dei loro serial numerici.

## Comportamento

- Argomenti posizionali da 1 a 7; Puoi saltare solo la coda. Per specificare maxZ, passare esplicitamente gli argomenti precedenti. La ricerca è sincrona in base allo stato caricato localmente: non apre il contenitore, non carica il contenuto, non controlla la linea di vista/disponibilità e non attacca.
- Ogni oggetto viene incluso una volta, anche se soddisfa diverse regole. La sua priorità è la prima voce corrispondente. Il nome sconosciuto tenta di essere analizzato come una stringa di tipo; type/hue illeggibile provoca un errore di conversione.
- Una query non vuota cancella i precedenti FindItem/FindCount/GetFoundItems prima della selezione; nessuna corrispondenza lascia risultati vuoti. Eccezione: un array vuoto o una stringa vuota list restituisce "" PRIMA di chiamare la ricerca e conserva i risultati precedenti. Non considerare FindCount come un nuovo risultato dopo tale chiamata.
- La modifica delle definizioni di AddFindList/ClearFindList/DeleteFindList non modifica il set già trovato. Un'altra ricerca in questo runtime sostituisce FindItem e l'array complessivo, quindi salva GetFoundItems prima della ricerca nidificata.
- Le definizioni si trovano nello stato dello script specificato runtime. L'altro runtime indipendente ha il proprio set; La chiusura della finestra IDE non cancella queste regole. Questo non è un file di impostazioni o un elenco di oggetti di gioco globali.
- AddFindList aggiunge la voce alla fine; le ripetizioni non vengono cancellate. Per riapprovvigionare il tuo set, chiama prima ClearFindList ("nome"). La modifica delle definizioni non cancella i FindItem/FindCount/GetFoundItems già ricevuti.
- Il record memorizza i campi di testo. Il letterale numerico 0x0EED viene memorizzato come "3821", la stringa "0x0EED" viene memorizzata come "0x0EED". La ricerca converte entrambe le opzioni in un numero e DeleteFindList confronta esattamente il testo salvato. Utilizza lo stesso modulo per aggiungere ed eliminare.
- Il nome sconosciuto in FindList non è un set registrato vuoto: il motore tenta di analizzarlo come un elenco di tipi numerici. Un nome non numerico provoca un errore di conversione. Dopo aver eliminato l'ultima voce, crea un nuovo set prima di cercare quel nome.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. CompactFindList

Risolve un elenco denominato o analizza i tipi, sostituisce defaults; converte il contenitore e la maschera notoriety.

Trasferisce i singoli array type/hue e tutte le restrizioni su bridge.FindList; serial si trasforma in una stringa hex.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindList`.

#### 2. ParseIntMask

Raccoglie i codici consentiti; La maschera invalid-only riceve uno speciale contrassegno negativo.

Questo indicatore non dovrebbe indicare corrispondenze, né una ricerca illimitata.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 3. FindList

Reimposta i risultati precedenti, controlla type/hue, container, Ignore, distanza, Z e notoriety.

Seleziona solo gli oggetti caricati; La maschera invalid-only lascia immediatamente un risultato vuoto.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindList`.

#### 4. MatchesFindContainer

Distingue tra la radice del proprio inventario, il terreno e il contenuto diretto del contenitore specificato.

Il raggio viene applicato nella modalità ground.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MatchesFindContainer`.

#### 5. RegisterFound

Dopo l'ordinamento, scrive il serial corrispondente e il numero di unità nel risultato complessivo.

Il primo serial specifica il valore restituito; gli oggetti duplicati non vengono aggiunti.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RegisterFound`.

L'helper BASIC di seguito mostra la configurazione e l'utilizzo del risultato; l'attraversamento delle collezioni interne del mondo rimane a carico del cliente.


## Esempi

### Seleziona una risorsa per priorità e sposta una pila

```vb
SUB BuildLoot()
    # Cancellare solo il nostro set previene i duplicati quando vengono richiamati di nuovo.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    VAR item = UO.FindList("loot", ground, 2, -1, FALSE, 5)
    IF item = "" THEN
        RETURN
    END IF
    # count=0: l'intero stack selezionato. Il server verifica la possibilità di trasferimento.
    VAR accepted = UO.MoveItem(item, 0, "backpack")
    IF accepted = 0 THEN
        UO.Print("Move was not accepted")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- A FALSE l'oro ha la priorità sul secondo type, anche a distanza maggiore. Il raggio 2 e maxZ=5 limitano i candidati; non garantiscono il diritto di ritiro della cosa.
- Questa è una vera e propria azione di gioco: viene trasferito solo il primo oggetto trovato. Il risultato MoveItem non significa che il server ha confermato l'intera mossa.

### Salva lo mobile più vicino tra due notoriety

```vb
SUB Main()
    # Una stringa di tipi senza un elenco denominato, qualsiasi hue.
    VAR target = UO.FindList("0x0190|0x0191", ground, 12, "5|6", TRUE, 10, FALSE)
    IF target <> "" THEN
        UO.AddObject("candidate", target)
        UO.Print("Candidate: " + UO.GetName(target))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Sette parametri: due body, mondo, raggio 12, codici 5 o 6, il più vicino per primo, differenza Z non più di 10, ignorato escluso. C'è solo selezione e salvataggio; lo script attaccante deve verificare separatamente le condizioni adeguate.

### Contare azioni di diversi tipi da un array

```vb
SUB Main()
    DIM types[1]
    types[0] = 0x0EED
    types[1] = 0x0F7A
    VAR first = UO.FindList(types, "backpack")
    VAR total = 0
    IF first <> "" THEN
        VAR items = UO.GetFoundItems()
        FOR EACH item IN items
            # ID -> quantità di questo particolare stack.
            total += UO.FindCount(item)
        NEXT
    END IF
    IF total < 100 THEN
        UO.Print("Stock below limit: " + CStr(total))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- DIM types[1] crea gli indici 0 e 1 in questo motore. Vengono sommate le unità dei due tipi, non il numero di pile. backpack è limitato al contenuto diretto; Le borse inserite non sono incluse qui.

---

[ru](API-UO-FindList) · [en](API-UO-FindList-en) · [uk](API-UO-FindList-uk) · [de](API-UO-FindList-de) · [fr](API-UO-FindList-fr) · [it](API-UO-FindList-it) · [es](API-UO-FindList-es) · [zh-tw](API-UO-FindList-zh-tw) · [ja](API-UO-FindList-ja) · [ko](API-UO-FindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
