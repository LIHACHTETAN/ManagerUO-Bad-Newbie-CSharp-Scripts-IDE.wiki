# UO.FoundedParamId

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce il numero dell'alternativa del modello di ricerca corrispondente.

## Sintassi esatta

```text
UO.FoundedParamId() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer - indice da 0 nell'elenco delle alternative non vuote tramite |: success|failed dà 0 per success e 1 per failed. Se sono presenti più alternative adatte, viene presa la prima nel modello. Senza abbinamento o dopo Journal diretto anche 0. Questo non è serial dell'autore, non il numero di riga e non type del messaggio.

## Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- Per prima cosa controlla il risultato della ricerca > 0. Il valore 0 di per sé non conferma il successo. Gli spazi marginali e le alternative vuote vengono rimossi prima della numerazione.
- Directory primarie: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  . In questo adattamento, ID sta per alternativa, i campi autore e tipo sono disponibili separatamente tramite LineID/LineMsgType.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Restituisce il numero dell'alternativa del modello di ricerca corrispondente. Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituisce -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione. Per prima cosa controlla il risultato della ricerca > 0. Il valore 0 di per sé non conferma il successo. Gli spazi marginali e le alternative vuote vengono rimossi prima della numerazione. Directory primarie: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  . In questo adattamento, ID sta per alternativa, i campi autore e tipo sono disponibili separatamente tramite LineID/LineMsgType.

```csharp
case "foundedparamid":
                    return new InjectionValue(foundedTextId >= 0 ? foundedTextId : 0);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Risultato del comando esterno: Integer - indice da 0 nell'elenco delle alternative non vuote tramite |: success|failed dà 0 per success e 1 per failed. Se sono presenti più alternative adatte, viene presa la prima nel modello. Senza abbinamento o dopo Journal diretto anche 0. Questo non è serial dell'autore, non il numero di riga e non type del messaggio.


## Esempi

### Due risultati

```vb
# Due risultati
#
# Restituisce il numero dell'alternativa del modello di ricerca corrispondente.
#
# Integer - indice da 0 nell'elenco delle alternative non vuote tramite |: success|failed dà 0
# per success e 1 per failed. Se sono presenti più alternative adatte, viene presa la prima nel
# modello. Senza abbinamento o dopo Journal diretto anche 0. Questo non è serial dell'autore,
# non il numero di riga e non type del messaggio.

SUB Main()
    # success è un'alternativa a 0, failed è un'alternativa a 1. Il successo della ricerca viene
    # controllato separatamente.
    # Questa è un'analisi del testo, non la conferma di un'operazione di gioco da parte del server.

    # success è un'alternativa a 0, failed è un'alternativa a 1. Il successo della ricerca viene controllato separatamente.
    IF UO.InJournal('success|failed') > 0 THEN
        VAR outcome = UO.FoundedParamId()
        IF outcome = 0 THEN
            UO.Print('Success text')
        ELSE
            UO.Print('Failure text')
        END IF
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- success è un'alternativa a 0, failed è un'alternativa a 1. Il successo della ricerca viene controllato separatamente.
- Questa è un'analisi del testo, non la conferma di un'operazione di gioco da parte del server.

### Tre selezioni senza custodia

```vb
# Tre selezioni senza custodia
#
# Restituisce il numero dell'alternativa del modello di ricerca corrispondente.
#
# Integer - indice da 0 nell'elenco delle alternative non vuote tramite |: success|failed dà 0
# per success e 1 per failed. Se sono presenti più alternative adatte, viene presa la prima nel
# modello. Senza abbinamento o dopo Journal diretto anche 0. Questo non è serial dell'autore,
# non il numero di riga e non type del messaggio.

SUB Main()
    # -1 disabilita il registro. I risultati 0, 1, 2 corrispondono all'ordine delle alternative.
    # Se la stringa contiene più opzioni, viene restituito il primo modello corrispondente in
    # ordine.

    # -1 disabilita il registro. I risultati 0, 1, 2 corrispondono all'ordine delle alternative.
    IF UO.InJournal('mining|ore|empty', -1) > 0 THEN
        VAR kind = UO.FoundedParamId()
        UO.Print('Alternative: ' + STR(kind))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- -1 disabilita il registro. I risultati 0, 1, 2 corrispondono all'ordine delle alternative.
- Se la stringa contiene più opzioni, viene restituito il primo modello corrispondente in ordine.

### Salva il risultato prima di leggere un'altra riga

```vb
# Salva il risultato prima di leggere un'altra riga
#
# Restituisce il numero dell'alternativa del modello di ricerca corrispondente.
#
# Integer - indice da 0 nell'elenco delle alternative non vuote tramite |: success|failed dà 0
# per success e 1 per failed. Se sono presenti più alternative adatte, viene presa la prima nel
# modello. Senza abbinamento o dopo Journal diretto anche 0. Questo non è serial dell'autore,
# non il numero di riga e non type del messaggio.

SUB Main()
    # Journal(0) inverte la selezione e ripristina le alternative ID, quindi outcome viene
    # memorizzato in anticipo.
    # La nuova chiamata getter dopo Journal non descrive più il modello precedente.

    # Journal(0) inverte la selezione e ripristina le alternative ID, quindi outcome viene memorizzato in anticipo.
    IF UO.InJournal('success|failed') > 0 THEN
        VAR outcome = UO.FoundedParamId()
        VAR latest = UO.Journal(0)
        UO.Print('Saved outcome: ' + STR(outcome))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Journal(0) inverte la selezione e ripristina le alternative ID, quindi outcome viene memorizzato in anticipo.
- La nuova chiamata getter dopo Journal non descrive più il modello precedente.

---

[ru](API-UO-FoundedParamId) · [en](API-UO-FoundedParamId-en) · [uk](API-UO-FoundedParamId-uk) · [de](API-UO-FoundedParamId-de) · [fr](API-UO-FoundedParamId-fr) · [it](API-UO-FoundedParamId-it) · [es](API-UO-FoundedParamId-es) · [zh-tw](API-UO-FoundedParamId-zh-tw) · [ja](API-UO-FoundedParamId-ja) · [ko](API-UO-FoundedParamId-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
