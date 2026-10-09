# UO.InfoFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Gli output hanno salvato le definizioni AddFindList nel registro locale del client. Utile per controllare nome, ordine, type e hue dopo aver aggiunto o rimosso regole. Non mostra gli oggetti trovati nel mondo.

## Sintassi esatta

```text
UO.InfoFindList() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit: nessun valore restituito. Non assegnare la chiamata a una variabile e non testarla rispetto a TRUE/1. Lo stato delle definizioni può essere dedotto da UO.InfoFindList(); la ricerca stessa viene avviata separatamente tramite UO.FindList().

## Comportamento

- Non accetta argomenti; stampa tutti i set dell'attuale runtime su una riga.
- La voce list|type|color non ha colore se AddFindList è stato chiamato con due argomenti. " | " viene utilizzato tra i record. I valori letterali numerici vengono visualizzati in testo decimale; l'ordine corrisponde all'addizione.
- Non esegue FindList e non modifica FindItem/FindCount. Per un archivio vuoto, viene passata una stringa vuota al canale del messaggio; questo non è un messaggio esplicito "l'elenco è vuoto".
- Le definizioni si trovano nello stato dello script specificato runtime. L'altro runtime indipendente ha il proprio set; La chiusura della finestra IDE non cancella queste regole. Questo non è un file di impostazioni o un elenco di oggetti di gioco globali.
- AddFindList aggiunge la voce alla fine; le ripetizioni non vengono cancellate. Per riapprovvigionare il tuo set, chiama prima ClearFindList ("nome"). La modifica delle definizioni non cancella i FindItem/FindCount/GetFoundItems già ricevuti.
- Il record memorizza i campi di testo. Il letterale numerico 0x0EED viene memorizzato come "3821", la stringa "0x0EED" viene memorizzata come "0x0EED". La ricerca converte entrambe le opzioni in un numero e DeleteFindList confronta esattamente il testo salvato. Utilizza lo stesso modulo per aggiungere ed eliminare.
- Il nome sconosciuto in FindList non è un set registrato vuoto: il motore tenta di analizzarlo come un elenco di tipi numerici. Un nome non numerico provoca un errore di conversione. Dopo aver eliminato l'ultima voce, crea un nuovo set prima di cercare quel nome.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Collega le righe salvate del gruppo da AddFindList a " | ".

Il testo ricevuto viene inviato a SystemMessage.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. SystemMessage

Invia testo tramite bridge.Print con systemMessageColor.

FontColor è utilizzato da un altro comando, UO.UOAMessage.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SystemMessage`.

Per l'elaborazione automatica dei risultati della ricerca, utilizzare l'analisi del testo GetFoundItems anziché InfoFindList.


## Esempi

### Controlla le regole create

```vb
SUB BuildLoot()
    # Cancellare solo il nostro set previene i duplicati quando vengono richiamati di nuovo.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    UO.InfoFindList()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Per questo imposta la riga loot|3821|-1 | loot|3962|-1: 3821 = 0x0EED, 3962 = 0x0F7A. Questo è type, non serial dell'oggetto trovato.

### Confronta le definizioni prima e dopo la rimozione

```vb
SUB Main()
    UO.ClearFindList("check")
    UO.AddFindList("check", 0x0EED, 0)
    UO.AddFindList("check", 0x0EED, 0x0044)
    UO.Print("Before:")
    # Qui derivano le definizioni, anche se non esistono cose del genere al mondo.
    UO.InfoFindList()
    UO.DeleteFindList("check", 0x0EED, 0x0044)
    UO.Print("After:")
    UO.InfoFindList()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'uscita Before/After permette di vedere la rimozione di un solo colore; verranno visualizzati anche altri insiemi con nome, se esistenti.

### Distinguere tra le regole e l’effettiva esistenza delle cose

```vb
SUB Main()
    UO.ClearFindList("stock")
    UO.AddFindList("stock", 0x0EED)
    # Prima una descrizione delle regole, poi una ricerca separata nello zaino.
    UO.InfoFindList()
    VAR first = UO.FindList("stock", "backpack")
    IF first = "" THEN
        UO.Print("Rule exists, but no matching item is loaded")
    ELSE
        UO.Print("Objects: " + CStr(UO.FindCount()))
        UO.Print("Units: " + CStr(UO.FindFullQuantity()))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La presenza della linea stock|3821 conferma la regola, ma non la presenza dell'oro. La quantità serial e la somma delle unità vengono lette dopo una ricerca riuscita.

---

[ru](API-UO-InfoFindList) · [en](API-UO-InfoFindList-en) · [uk](API-UO-InfoFindList-uk) · [de](API-UO-InfoFindList-de) · [fr](API-UO-InfoFindList-fr) · [it](API-UO-InfoFindList-it) · [es](API-UO-InfoFindList-es) · [zh-tw](API-UO-InfoFindList-zh-tw) · [ja](API-UO-InfoFindList-ja) · [ko](API-UO-InfoFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
