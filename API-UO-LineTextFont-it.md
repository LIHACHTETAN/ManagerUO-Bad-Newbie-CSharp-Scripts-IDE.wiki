# UO.LineTextFont

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce il carattere della voce di registro selezionata.

## Sintassi esatta

```text
UO.LineTextFont() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer — UO font ID del record selezionato (0...255 nel client); senza selezionare 0. Questo è il carattere del gioco ID, non la dimensione del carattere IDE.

## Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- Getter non esegue la ricerca e non seleziona la riga più recente. I valori nulli/vuoti possono essere dati validi; considerare il risultato della ricerca.
- Directory principale: 

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Restituisce il carattere della voce di registro selezionata.

Moduli registrati:
```text
UO.LineTextFont() -> Any
```

Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.

Frammento testato C#:
```csharp
case "linetextfont": return new InjectionValue(selectedJournalEntry?.Font ?? 0);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Integer — UO font ID del record selezionato (0...255 nel client); senza selezionare 0. Questo è il carattere del gioco ID, non la dimensione del carattere IDE.


## Esempi

### Leggi il campo dopo la ricerca

```vb
# Leggi il campo dopo la ricerca
#
# Restituisce il carattere della voce di registro selezionata.
#
# Integer — UO font ID del record selezionato (0...255 nel client); senza selezionare 0. Questo è il carattere di gioco ID,
# non la dimensione del carattere IDE.

SUB Main()
    # notice è un esempio del testo cercato. Getter viene chiamato senza parametri solo dopo aver avuto successo
    # ricerca.
    # Integer — UO font ID del record selezionato (0...255 nel client); senza selezionare 0. Questo è il carattere di gioco ID,
    # non la dimensione del carattere IDE.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineTextFont()
        UO.Print('Font ID: ' + STR(value))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- notice è un esempio del testo cercato. Getter viene richiamato senza parametri solo dopo una ricerca riuscita.
- Integer — UO font ID del record selezionato (0...255 nel client); senza selezionare 0. Questo è il carattere del gioco ID, non la dimensione del carattere IDE.

### Campo di lettura di una riga specifica

```vb
# Campo di lettura di una riga specifica
#
# Restituisce il carattere della voce di registro selezionata.
#
# Integer — UO font ID del record selezionato (0...255 nel client); senza selezionare 0. Questo è il carattere di gioco ID,
# non la dimensione del carattere IDE.

SUB Main()
    # Journal(0) seleziona una nuova voce. index e value vengono letti prima di Print.
    # Il controllo index permette di distinguere tra l'assenza di un record e un campo valido nullo o vuoto.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineTextFont()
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
# Restituisce il carattere della voce di registro selezionata.
#
# Integer — UO font ID del record selezionato (0...255 nel client); senza selezionare 0. Questo è il carattere di gioco ID,
# non la dimensione del carattere IDE.

SUB Main()
    # La prima ricerca seleziona success, la seconda sostituisce o azzera la selezione. saved contiene già una copia
    # il campo richiesto.
    # Lo VAR salvato non cambia con una nuova ricerca, cancellazione o ricezione di messaggi.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineTextFont()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La prima ricerca seleziona success, la seconda sostituisce o azzera la selezione. saved contiene già una copia del campo obbligatorio.
- Lo VAR salvato non cambia con una nuova ricerca, cancellazione o ricezione di messaggi.

---

[ru](API-UO-LineTextFont) · [en](API-UO-LineTextFont-en) · [uk](API-UO-LineTextFont-uk) · [de](API-UO-LineTextFont-de) · [fr](API-UO-LineTextFont-fr) · [it](API-UO-LineTextFont-it) · [es](API-UO-LineTextFont-es) · [zh-tw](API-UO-LineTextFont-zh-tw) · [ja](API-UO-LineTextFont-ja) · [ko](API-UO-LineTextFont-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
