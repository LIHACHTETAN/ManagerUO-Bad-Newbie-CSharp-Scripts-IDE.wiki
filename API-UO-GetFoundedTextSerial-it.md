# UO.GetFoundedTextSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce serial l'autore della registrazione a giornale selezionata.

## Sintassi esatta

```text
UO.GetFoundedTextSerial() -> String
```

## Parametri

Nessun parametro.

## Restituisce

String - serial dell'autore nel formato 0x00001234 (cifre 8 hex). Nessuna scelta: 0x00000000. Questo non è lo type dell'argomento o l'indice della rivista.

## Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- Getter non esegue la ricerca e non seleziona la riga più recente. I valori nulli/vuoti possono essere dati validi; considerare il risultato della ricerca.
- Directory principale: https://forum.yoko.com.ua/viewtopic.php?p=27633.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetFoundedTextSerial

Restituisce serial l'autore della registrazione a giornale selezionata. Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituisce -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione. Getter non esegue una ricerca e non seleziona la riga più recente. I valori nulli/vuoti possono essere dati validi; considerare il risultato della ricerca. Directory principale: https://forum.yoko.com.ua/viewtopic.php?p=27633.

```csharp
public string GetFoundedTextSerial() => selectedJournalEntry != null
            ? $"0x{unchecked((uint)selectedJournalEntry.Serial):X8}" : "0x00000000";
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetFoundedTextSerial`.

Il risultato del comando esterno: String - serial dell'autore nel formato 0x00001234 (cifre 8 hex). Nessuna scelta: 0x00000000. Questo non è lo type dell'argomento o l'indice della rivista.


## Esempi

### Leggi il campo dopo la ricerca

```vb
# Leggi il campo dopo la ricerca
#
# Restituisce serial l'autore della registrazione a giornale selezionata.
#
# String - serial dell'autore nel formato 0x00001234 (cifre 8 hex). Nessuna scelta: 0x00000000.
# Questo non è lo type dell'argomento o l'indice della rivista.

SUB Main()
    # notice è un esempio del testo cercato. Getter viene richiamato senza parametri solo dopo una
    # ricerca riuscita.
    # String - serial dell'autore nel formato 0x00001234 (cifre 8 hex). Nessuna scelta: 0x00000000.
    # Questo non è lo type dell'argomento o l'indice della rivista.

    # notice è un esempio del testo cercato. Getter viene richiamato senza parametri solo dopo una ricerca riuscita.
    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.GetFoundedTextSerial()
        UO.Print('Speaker serial: ' + STR(value))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- notice è un esempio del testo cercato. Getter viene richiamato senza parametri solo dopo una ricerca riuscita.
- String - serial dell'autore nel formato 0x00001234 (cifre 8 hex). Nessuna scelta: 0x00000000. Questo non è lo type dell'argomento o l'indice della rivista.

### Campo di lettura di una riga specifica

```vb
# Campo di lettura di una riga specifica
#
# Restituisce serial l'autore della registrazione a giornale selezionata.
#
# String - serial dell'autore nel formato 0x00001234 (cifre 8 hex). Nessuna scelta: 0x00000000.
# Questo non è lo type dell'argomento o l'indice della rivista.

SUB Main()
    # Journal(0) seleziona una nuova voce. index e value vengono letti prima di Print.
    # Il controllo index permette di distinguere tra l'assenza di un record e un campo valido nullo
    # o vuoto.

    # Journal(0) seleziona una nuova voce. index e value vengono letti prima di Print.
    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.GetFoundedTextSerial()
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
# Restituisce serial l'autore della registrazione a giornale selezionata.
#
# String - serial dell'autore nel formato 0x00001234 (cifre 8 hex). Nessuna scelta: 0x00000000.
# Questo non è lo type dell'argomento o l'indice della rivista.

SUB Main()
    # La prima ricerca seleziona success, la seconda sostituisce o azzera la selezione. saved
    # contiene già una copia del campo obbligatorio.
    # Lo VAR salvato non cambia con una nuova ricerca, cancellazione o ricezione di messaggi.

    # La prima ricerca seleziona success, la seconda sostituisce o azzera la selezione. saved contiene già una copia del campo obbligatorio.
    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedTextSerial()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La prima ricerca seleziona success, la seconda sostituisce o azzera la selezione. saved contiene già una copia del campo obbligatorio.
- Lo VAR salvato non cambia con una nuova ricerca, cancellazione o ricezione di messaggi.

---

[ru](API-UO-GetFoundedTextSerial) · [en](API-UO-GetFoundedTextSerial-en) · [uk](API-UO-GetFoundedTextSerial-uk) · [de](API-UO-GetFoundedTextSerial-de) · [fr](API-UO-GetFoundedTextSerial-fr) · [it](API-UO-GetFoundedTextSerial-it) · [es](API-UO-GetFoundedTextSerial-es) · [zh-tw](API-UO-GetFoundedTextSerial-zh-tw) · [ja](API-UO-GetFoundedTextSerial-ja) · [ko](API-UO-GetFoundedTextSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
