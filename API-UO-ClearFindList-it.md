# UO.ClearFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Rimuove le definizioni di un set di ricerca denominato o di tutti i set AddFindList dell'attuale runtime. Utilizzato prima di riconfigurare i filtri per evitare che le regole si accumulino.

## Sintassi esatta

```text
UO.ClearFindList() -> Unit
UO.ClearFindList(list:Any) -> Unit
```

## Parametri

- `list` — Il nome del set di regole, ad esempio "loot". Passa la stringa senza |: questo carattere viene utilizzato come separatore all'interno del record. Il nome non fa distinzione tra maiuscole e minuscole. Questo non è un contenitore serial o un array di elementi trovati. Se l'argomento manca, TUTTE le definizioni AddFindList in quel runtime vengono rimosse.

## Restituisce

Unit: nessun valore restituito. Non assegnare la chiamata a una variabile e non testarla rispetto a TRUE/1. Lo stato delle definizioni può essere dedotto da UO.InfoFindList(); la ricerca stessa viene avviata separatamente tramite UO.FindList().

## Comportamento

- Le definizioni si trovano nello stato dello script specificato runtime. L'altro runtime indipendente ha il proprio set; La chiusura della finestra IDE non cancella queste regole. Questo non è un file di impostazioni o un elenco di oggetti di gioco globali.
- AddFindList aggiunge la voce alla fine; le ripetizioni non vengono cancellate. Per riapprovvigionare il tuo set, chiama prima ClearFindList ("nome"). La modifica delle definizioni non cancella i FindItem/FindCount/GetFoundItems già ricevuti.
- Il record memorizza i campi di testo. Il letterale numerico 0x0EED viene memorizzato come "3821", la stringa "0x0EED" viene memorizzata come "0x0EED". La ricerca converte entrambe le opzioni in un numero e DeleteFindList confronta esattamente il testo salvato. Utilizza lo stesso modulo per aggiungere ed eliminare.
- Il nome sconosciuto in FindList non è un set registrato vuoto: il motore tenta di analizzarlo come un elenco di tipi numerici. Un nome non numerico provoca un errore di conversione. Dopo aver eliminato l'ultima voce, crea un nuovo set prima di cercare quel nome.
- Un nome inesistente è salvo: non si cancella nulla. Il comando non rimuove gli oggetti di gioco, cancella Ignore o annulla il movimento.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. RegisterLegacyManualAliases

Registra il nome e il numero valido di argomenti.

Tutte le forme di questo comando restituiscono Unit.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterLegacyManualAliases`.

#### 2. ExecuteLegacyManualAlias

Senza argomenti, esegue Clear dell'intero gruppo; con list cancella le righe con un primo campo corrispondente.

Funziona con il gruppo AddFindList nello state.LegacyLists dell'attuale runtime; non invia pacchetti di giochi.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

Gli esempi seguenti mostrano l'uso effettivo delle definizioni. I nomi interni C# non vengono chiamati da BASIC.


## Esempi

### Riconfigurazione di un set

```vb
SUB BuildLoot()
    # Cancellare solo il nostro set previene i duplicati quando vengono richiamati di nuovo.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    # La seconda chiamata sostituirà le stesse regole, anziché aggiungerne altre due.
    BuildLoot()
    UO.InfoFindList()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- All'interno di BuildLoot, viene cancellato solo loot. Altri insiemi denominati di questo script vengono conservati.

### Sostituisci il set stagionale e conservalo di riserva

```vb
SUB Main()
    UO.AddFindList("reserve", 0x0EED)
    UO.AddFindList("season", 0x0F7A)
    # Il nome viene confrontato senza distinzione tra maiuscole e minuscole; reserve viene salvato.
    UO.ClearFindList("SEASON")
    UO.AddFindList("season", 0x0EED, 0x0044)
    UO.InfoFindList()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il registro SEASON non è importante. reserve rimane; in season ora c'è solo il nuovo type/hue. Dopo la pulizia, il record viene prima aggiunto, quindi è consentita la ricerca per nome.

### Ripristino completo prima della nuova modalità script

```vb
SUB Main()
    UO.AddFindList("old_loot", 0x0EED)
    UO.AddFindList("old_watch", 0x0190)
    UO.AddFindList("old_watch", 0x0191)
    # Nessun argomento: rimuovere intenzionalmente entrambi i set.
    UO.ClearFindList()
    UO.AddFindList("current", 0x0F7A, -1)
    VAR found = UO.FindList("current", "backpack")
    IF found <> "" THEN
        UO.AddObject("current_supply", found)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ClearFindList() influenza tutte le definizioni dell'attuale runtime, quindi un modulo con nome proprio è solitamente migliore per una procedura di libreria.

---

[ru](API-UO-ClearFindList) · [en](API-UO-ClearFindList-en) · [uk](API-UO-ClearFindList-uk) · [de](API-UO-ClearFindList-de) · [fr](API-UO-ClearFindList-fr) · [it](API-UO-ClearFindList-it) · [es](API-UO-ClearFindList-es) · [zh-tw](API-UO-ClearFindList-zh-tw) · [ja](API-UO-ClearFindList-ja) · [ko](API-UO-ClearFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
