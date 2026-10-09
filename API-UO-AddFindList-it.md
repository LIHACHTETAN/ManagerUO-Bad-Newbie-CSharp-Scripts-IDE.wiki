# UO.AddFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Aggiunge la regola type/hue all'insieme denominato per UO.FindList. Il set consente di cercare ripetutamente diversi tipi di oggetti o corpi mobiles e di impostare la priorità dei tipi in base all'ordine di aggiunta.

## Sintassi esatta

```text
UO.AddFindList(list:Any, type:Any) -> Unit
UO.AddFindList(list:Any, type:Any, color:Any) -> Unit
```

## Parametri

- `list` — Il nome del set di regole, ad esempio "loot". Passa la stringa senza |: questo carattere viene utilizzato come separatore all'interno del record. Il nome non fa distinzione tra maiuscole e minuscole. Questo non è un contenitore serial o un array di elementi trovati.
- `type` — Il codice Graphic/type di un articolo è body mobile anziché serial. Di solito Integer 0..65535, incluso 0x0EED; -1 o 0xFFFF significa qualsiasi type durante la ricerca. Fornire un valore per voce. Diversi tipi vengono aggiunti da chiamate separate.
- `color` — Hue di un oggetto/corpo, non RGB. Integer 0..65535; 0 - normale hue 0, -1 o 0xFFFF - qualsiasi. In AddFindList, omettere color significa qualsiasi hue durante la ricerca.

## Restituisce

Unit: nessun valore restituito. Non assegnare la chiamata a una variabile e non testarla rispetto a TRUE/1. Lo stato delle definizioni può essere dedotto da UO.InfoFindList(); la ricerca stessa viene avviata separatamente tramite UO.FindList().

## Comportamento

- Le definizioni si trovano nello stato dello script specificato runtime. L'altro runtime indipendente ha il proprio set; La chiusura della finestra IDE non cancella queste regole. Questo non è un file di impostazioni o un elenco di oggetti di gioco globali.
- AddFindList aggiunge la voce alla fine; le ripetizioni non vengono cancellate. Per riapprovvigionare il tuo set, chiama prima ClearFindList ("nome"). La modifica delle definizioni non cancella i FindItem/FindCount/GetFoundItems già ricevuti.
- Il record memorizza i campi di testo. Il letterale numerico 0x0EED viene memorizzato come "3821", la stringa "0x0EED" viene memorizzata come "0x0EED". La ricerca converte entrambe le opzioni in un numero e DeleteFindList confronta esattamente il testo salvato. Utilizza lo stesso modulo per aggiungere ed eliminare.
- Il nome sconosciuto in FindList non è un set registrato vuoto: il motore tenta di analizzarlo come un elenco di tipi numerici. Un nome non numerico provoca un errore di conversione. Dopo aver eliminato l'ultima voce, crea un nuovo set prima di cercare quel nome.
- Gli argomenti vengono memorizzati immediatamente; il numerico type/hue viene controllato in FindList. AddFindList non cerca, trasporta oggetti o aggiunge serial a Ignore.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. RegisterLegacyManualAliases

Registra il nome e il numero valido di argomenti.

Tutte le forme di questo comando restituiscono Unit.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterLegacyManualAliases`.

#### 2. ExecuteLegacyManualAlias

Nel ramo addfindlist collega i campi trasferiti tramite | e aggiunge la voce alla fine dell'elenco.

Funziona con il gruppo AddFindList nello state.LegacyLists dell'attuale runtime; non invia pacchetti di giochi.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

Gli esempi seguenti mostrano l'uso effettivo delle definizioni. I nomi interni C# non vengono chiamati da BASIC.


## Esempi

### Prepara il tuo set di bottino e ottieni risultati

```vb
SUB BuildLoot()
    # Cancellare solo il nostro set previene i duplicati quando vengono richiamati di nuovo.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    # ground: oggetti del mondo caricati; 2: raggio, -1: qualsiasi notoriety.
    # FALSE: primo oro, poi secondo type; maxZ=5; Ignore è valido.
    VAR first = UO.FindList("loot", ground, 2, -1, FALSE, 5, FALSE)
    IF first = "" THEN
        UO.Print("No matching loot nearby")
        RETURN
    END IF
    VAR items = UO.GetFoundItems()
    FOR EACH item IN items
        UO.Print(UO.GetName(item) + " | stack: " + CStr(UO.FindCount(item)))
    NEXT
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x0EED - oro, 0x0F7A - secondo graphic del set. Se i dati del server sono diversi, sostituire graphics. La procedura BuildLoot completa è riportata sopra.
- FindCount(item) legge il numero di unità di un particolare stack; GetFoundItems contiene distinct serial. Questo esempio non esegue alcun trasferimento.

### Cerca nello zaino solo un capo del colore desiderato

```vb
SUB Main()
    UO.ClearFindList("colored")
    # Sostituisci type e hue con i valori del tuo articolo.
    UO.AddFindList("colored", 0x0EED, 0x0044)
    VAR first = UO.FindList("colored", "backpack")
    IF first <> "" THEN
        UO.AddObject("colored_item", first)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Filtri 0x0044 hue; questo non è serial. backpack ricerca il contenuto diretto dello zaino. AddObject salva l'oggetto selezionato con un nome in questo runtime.

### Tipi di carrozzeria e valori multipli notoriety

```vb
SUB Main()
    UO.ClearFindList("watch")
    UO.AddFindList("watch", 0x0190)
    UO.AddFindList("watch", 0x0191)
    # TRUE: la distanza è più importante dell'ordine di due body.
    VAR nearby = UO.FindList("watch", ground, 12, "5|6", TRUE, 10)
    IF nearby <> "" THEN
        UO.AddObject("watched_mobile", nearby)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- In ciascuna voce, color mancante indica qualsiasi hue. La linea "5|6" ammette due codici notoriety; questo filtro esclude i soliti Item. La ricerca non attacca né avvia Follow.

---

[ru](API-UO-AddFindList) · [en](API-UO-AddFindList-en) · [uk](API-UO-AddFindList-uk) · [de](API-UO-AddFindList-de) · [fr](API-UO-AddFindList-fr) · [it](API-UO-AddFindList-it) · [es](API-UO-AddFindList-es) · [zh-tw](API-UO-AddFindList-zh-tw) · [ja](API-UO-AddFindList-ja) · [ko](API-UO-AddFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
