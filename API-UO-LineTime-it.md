# UO.LineTime

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce il timestamp del calendario della voce di registro selezionata.

## Sintassi esatta

```text
UO.LineTime() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Decimal — OLE Automation Date, numero di giorni da 30.12.1899, la parte frazionaria specifica l'ora del giorno. Nessuna scelta 0. Non si tratta dei millisecondi Now() e non dell'intero Unix timestamp. La differenza di due di questi segni viene moltiplicata per 86400000 per millisecondi.

## Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- Getter non esegue la ricerca e non seleziona la riga più recente. I valori nulli/vuoti possono essere dati validi; considerare il risultato della ricerca.
- Directory principale: 

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Restituisce il timestamp del calendario della voce di registro selezionata.

Moduli registrati:
```text
UO.LineTime() -> Any
```

Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.

Frammento testato C#:
```csharp
case "linetime": return new InjectionValue(selectedJournalEntry?.Timestamp ?? 0d);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Decimal — OLE Automation Date, numero di giorni da 30.12.1899, la parte frazionaria specifica l'ora del giorno. Nessuna scelta 0. Non si tratta dei millisecondi Now() e non dell'intero Unix timestamp. La differenza di due di questi segni viene moltiplicata per 86400000 per millisecondi.


## Esempi

### Leggi il campo dopo la ricerca

```vb
# Leggi il campo dopo la ricerca
#
# Restituisce il timestamp del calendario della voce di registro selezionata.
#
# Decimal — OLE Automation Date, il numero di giorni da 30.12.1899, la parte frazionaria specifica l'ora del giorno. Senza
# selezionare 0. Non si tratta dei millisecondi Now() e non dell'intero Unix timestamp. La differenza tra due di questi marchi
# moltiplicato per 86400000 per i millisecondi.

SUB Main()
    # notice è un esempio del testo cercato. Getter viene chiamato senza parametri solo dopo aver avuto successo
    # ricerca.
    # Decimal — OLE Automation Date, il numero di giorni da 30.12.1899, la parte frazionaria specifica l'ora del giorno. Senza
    # selezionare 0. Non si tratta dei millisecondi Now() e non dell'intero Unix timestamp. La differenza tra due di questi marchi
    # moltiplicato per 86400000 per i millisecondi.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineTime()
        UO.Print('OLE date: ' + STR(value))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- notice è un esempio del testo cercato. Getter viene richiamato senza parametri solo dopo una ricerca riuscita.
- Decimal — OLE Automation Date, numero di giorni da 30.12.1899, la parte frazionaria specifica l'ora del giorno. Nessuna scelta 0. Non si tratta dei millisecondi Now() e non dell'intero Unix timestamp. La differenza di due di questi segni viene moltiplicata per 86400000 per millisecondi.

### Campo di lettura di una riga specifica

```vb
# Campo di lettura di una riga specifica
#
# Restituisce il timestamp del calendario della voce di registro selezionata.
#
# Decimal — OLE Automation Date, il numero di giorni da 30.12.1899, la parte frazionaria specifica l'ora del giorno. Senza
# selezionare 0. Non si tratta dei millisecondi Now() e non dell'intero Unix timestamp. La differenza tra due di questi marchi
# moltiplicato per 86400000 per i millisecondi.

SUB Main()
    # Journal(0) seleziona una nuova voce. index e value vengono letti prima di Print.
    # Il controllo index permette di distinguere tra l'assenza di un record e un campo valido nullo o vuoto.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineTime()
    IF index >= 0 THEN
        UO.Print(STR(value))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Journal(0) seleziona una nuova voce. index e value vengono letti prima di Print.
- Il controllo index permette di distinguere tra l'assenza di un record e un campo valido nullo o vuoto.

### Salva il campo prima della ricerca successiva

```vb
# Salva il campo prima della ricerca successiva
#
# Restituisce il timestamp del calendario della voce di registro selezionata.
#
# Decimal — OLE Automation Date, il numero di giorni da 30.12.1899, la parte frazionaria specifica l'ora del giorno. Senza
# selezionare 0. Non si tratta dei millisecondi Now() e non dell'intero Unix timestamp. La differenza tra due di questi marchi
# moltiplicato per 86400000 per i millisecondi.

SUB Main()
    # La prima ricerca seleziona success, la seconda sostituisce o azzera la selezione. saved contiene già una copia
    # il campo richiesto.
    # Lo VAR salvato non cambia con una nuova ricerca, cancellazione o ricezione di messaggi.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineTime()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La prima ricerca seleziona success, la seconda sostituisce o azzera la selezione. saved contiene già una copia del campo obbligatorio.
- Lo VAR salvato non cambia con una nuova ricerca, cancellazione o ricezione di messaggi.

---

[ru](API-UO-LineTime) · [en](API-UO-LineTime-en) · [uk](API-UO-LineTime-uk) · [de](API-UO-LineTime-de) · [fr](API-UO-LineTime-fr) · [it](API-UO-LineTime-it) · [es](API-UO-LineTime-es) · [zh-tw](API-UO-LineTime-zh-tw) · [ja](API-UO-LineTime-ja) · [ko](API-UO-LineTime-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
