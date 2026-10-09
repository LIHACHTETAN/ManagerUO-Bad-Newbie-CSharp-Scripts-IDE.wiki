# UO.InJournalBetweenTimes

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cerca una stringa tra due timestamp di esecuzione e memorizza la voce corrispondente più recente.

## Sintassi esatta

```text
UO.InJournalBetweenTimes(pattern:String, startTime:Integer) -> Integer
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer) -> Integer
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer, limit:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any) -> Any
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any) -> Any
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any, maxLinesOrIgnoreCase:Any) -> Any
```

## Parametri

- `pattern` — La sottostringa cercata o più alternative tramite |, ad esempio success|failed. Gli spazi ai bordi di ciascuna alternativa vengono rimossi, le alternative vuote vengono saltate. Questo è testo semplice, non un'espressione regolare. Utilizza un modello non vuoto.
- `text` — La sottostringa cercata o più alternative tramite |, ad esempio success|failed. Gli spazi ai bordi di ciascuna alternativa vengono rimossi, le alternative vuote vengono saltate. Questo è testo semplice, non un'espressione regolare. Utilizza un modello non vuoto.
- `startTime` — Etichetta richiesta Now(): Integer millisecondi dall'inizio di runtime. 0 - inizio dell'esecuzione. Questa non è l'età del record o la data frazionaria LineTime.
- `endTime` — Etichetta finale opzionale Now(). Se omesso o non positivo, viene utilizzata l'ora corrente. I confini positivi possono essere trasmessi in ordine inverso; il confine futuro è limitato all'ora corrente.
- `limit` — Quarto argomento opzionale: -1 - nessun limite e senza distinzione tra maiuscole e minuscole; numero positivo: numero massimo di righe nell'intervallo, con distinzione tra maiuscole e minuscole; 0 e valori negativi tranne -1 - non controllare le righe.
- `maxLinesOrIgnoreCase` — Un altro nome per il quarto argomento di limit nella registrazione compatibile è: -1 disabilita il limite e la distinzione tra maiuscole e minuscole, altrimenti il limite di riga non negativo.

## Restituisce

Integer - 0, se non c'è corrispondenza; in caso contrario, l'indice corrente della riga corrispondente più recente più 1 (1 è la voce più recente, 2 è quella precedente). Questo non è il numero di corrispondenze o serial. Scopri result > 0. Per il testo utilizzare GetFoundedText(), per la quantità utilizzare LineCount(). Questo BASIC API utilizza l'indice più 1; zero significa nessuna corrispondenza.

## Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- I moduli con due o tre argomenti fanno distinzione tra maiuscole e minuscole. I confini sono inclusi. Il calcolo dell'intervallo non mette in pausa lo script.
- Qui, passa intere etichette a Now(). LineTime restituisce un'altra unità. Directory principale: 

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. InJournalBetweenTimes

Cerca una stringa tra due timestamp di esecuzione e memorizza la voce corrispondente più recente.

Moduli registrati:
```text
UO.InJournalBetweenTimes(pattern:String, startTime:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any) -> Any
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any) -> Any
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer, limit:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any, maxLinesOrIgnoreCase:Any) -> Any
```

Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.

Frammento testato C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime)
            => InJournalBetweenTimesCore(pattern, startTime, CurrentJournalTime(), -1, ignoreCase: false);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `InJournalBetweenTimes`.

#### 2. InJournalBetweenTimes

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

I moduli con due o tre argomenti fanno distinzione tra maiuscole e minuscole. I confini sono inclusi. Il calcolo dell'intervallo non mette in pausa lo script.

Frammento testato C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime)
            => InJournalBetweenTimesCore(pattern, startTime, endTime, -1, ignoreCase: false);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `InJournalBetweenTimes`.

#### 3. InJournalBetweenTimes

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Qui, passa intere etichette a Now(). LineTime restituisce un'altra unità. Directory principale: 

Frammento testato C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)
            => InJournalBetweenTimesCore(pattern, startTime, endTime,
                limit == -1 ? -1 : Math.Max(0, limit), ignoreCase: limit == -1);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `InJournalBetweenTimes`.

#### 4. ExecuteClientApiCompatibility

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Qui, passa intere etichette a Now(). LineTime restituisce un'altra unità. Directory principale: 

Frammento testato C#:
```csharp
case "injournalbetweentimes":
                    if (arguments.Length > 3)
                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));
                    if (arguments.Length > 2)
                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));
                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Integer - 0, se non c'è corrispondenza; in caso contrario, l'indice corrente della riga corrispondente più recente più 1 (1 è la voce più recente, 2 è quella precedente). Questo non è il numero di corrispondenze o serial. Scopri result > 0. Per il testo utilizzare GetFoundedText(), per la quantità utilizzare LineCount(). Questo BASIC API utilizza l'indice più 1; zero significa nessuna corrispondenza.


## Esempi

### Controlla i messaggi dopo l'azione

```vb
# Controlla i messaggi dopo l'azione
#
# Cerca una stringa tra due timestamp di esecuzione e memorizza la voce corrispondente più recente.
#
# Integer — 0, se non c'è corrispondenza; altrimenti l'indice corrente della riga corrispondente più recente più 1 (1
# - la voce più recente, 2 - la precedente). Questo non è il numero di corrispondenze o serial. Controlla
# result > 0. Per il testo utilizzare GetFoundedText(), per la quantità utilizzare LineCount(). In questo
# BASIC API viene utilizzato l'indice più 1; zero significa nessuna corrispondenza.

SUB Main()
    # started viene salvato fino a UseSkill. endTime omesso - fino all'ora corrente; hidden - esempio
    # testo del server.
    # Si tiene conto del caso. Il messaggio non dimostra lo stato attuale; UO.Hidden() legge lo stato
    # carattere.

    VAR started = Now()
    UO.UseSkill('Hiding')
    UO.Wait(500)
    IF UO.InJournalBetweenTimes('hidden', started) > 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- started viene salvato fino a UseSkill. endTime omesso - fino all'ora corrente; hidden è un esempio di testo del server.
- Si tiene conto del caso. Il messaggio non dimostra lo stato attuale; UO.Hidden() legge lo stato del personaggio.

### Intervallo fisso dall'inizio

```vb
# Intervallo fisso dall'inizio
#
# Cerca una stringa tra due timestamp di esecuzione e memorizza la voce corrispondente più recente.
#
# Integer — 0, se non c'è corrispondenza; altrimenti l'indice corrente della riga corrispondente più recente più 1 (1
# - la voce più recente, 2 - la precedente). Questo non è il numero di corrispondenze o serial. Controlla
# result > 0. Per il testo utilizzare GetFoundedText(), per la quantità utilizzare LineCount(). In questo
# BASIC API viene utilizzato l'indice più 1; zero significa nessuna corrispondenza.

SUB Main()
    # startTime=0 — inizio dell'esecuzione; ended è l'etichetta finale salvata in millisecondi.
    # I nuovi messaggi successivi a ended non sono inclusi. Sono state pubblicate anche le vecchie voci prima del lancio di runtime
    # intervallo.

    VAR ended = Now()
    VAR found = UO.InJournalBetweenTimes('notice', 0, ended)
    UO.Print('Search result: ' + STR(found))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- startTime=0 — inizio dell'esecuzione; ended è l'etichetta finale salvata in millisecondi.
- I nuovi messaggi successivi a ended non sono inclusi. Anche i vecchi record precedenti al lancio di runtime sono fuori intervallo.

### Alternative di intervallo e senza distinzione tra maiuscole e minuscole

```vb
# Alternative di intervallo e senza distinzione tra maiuscole e minuscole
#
# Cerca una stringa tra due timestamp di esecuzione e memorizza la voce corrispondente più recente.
#
# Integer — 0, se non c'è corrispondenza; altrimenti l'indice corrente della riga corrispondente più recente più 1 (1
# - la voce più recente, 2 - la precedente). Questo non è il numero di corrispondenze o serial. Controlla
# result > 0. Per il testo utilizzare GetFoundedText(), per la quantità utilizzare LineCount(). In questo
# BASIC API viene utilizzato l'indice più 1; zero significa nessuna corrispondenza.

SUB Main()
    # L'ultimo -1 rimuove il limite di riga e disabilita il caso. Il terzo argomento è l'etichetta finale,
    # non un ritardo.
    # Risultato ID: 0 per success, 1 per failed. È necessario controllare found > 0.

    VAR started = Now()
    UO.Wait(350)
    VAR found = UO.InJournalBetweenTimes('success|failed', started, Now(), -1)
    IF found > 0 THEN
        UO.Print(STR(UO.GetFoundedTextID()))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'ultimo -1 rimuove il limite di riga e disabilita il caso. Il terzo argomento è l'etichetta finale, non il ritardo.
- Risultato ID: 0 per success, 1 per failed. È necessario controllare found > 0.

---

[ru](API-UO-InJournalBetweenTimes) · [en](API-UO-InJournalBetweenTimes-en) · [uk](API-UO-InJournalBetweenTimes-uk) · [de](API-UO-InJournalBetweenTimes-de) · [fr](API-UO-InJournalBetweenTimes-fr) · [it](API-UO-InJournalBetweenTimes-it) · [es](API-UO-InJournalBetweenTimes-es) · [zh-tw](API-UO-InJournalBetweenTimes-zh-tw) · [ja](API-UO-InJournalBetweenTimes-ja) · [ko](API-UO-InJournalBetweenTimes-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
