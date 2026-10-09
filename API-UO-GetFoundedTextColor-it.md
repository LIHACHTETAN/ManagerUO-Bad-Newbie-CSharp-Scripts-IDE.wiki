# UO.GetFoundedTextColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce il colore della voce di registro selezionata.

## Sintassi esatta

```text
UO.GetFoundedTextColor() -> String
```

## Parametri

Nessun parametro.

## Restituisce

String - UO hue nel formato 0x0044 (cifre 4 hex). Nessuna scelta: 0x0000; Per il messaggio è accettabile anche hue=0. Questo non è RGB.

## Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- Getter non esegue la ricerca e non seleziona la riga più recente. I valori nulli/vuoti possono essere dati validi; considerare il risultato della ricerca.
- Directory principale: https://forum.yoko.com.ua/viewtopic.php?p=27633.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetFoundedTextColor

Restituisce il colore della voce di registro selezionata. Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituisce -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione. Getter non esegue una ricerca e non seleziona la riga più recente. I valori nulli/vuoti possono essere dati validi; considerare il risultato della ricerca. Directory principale: https://forum.yoko.com.ua/viewtopic.php?p=27633.

```csharp
public string GetFoundedTextColor() => selectedJournalEntry != null ? $"0x{selectedJournalEntry.Color:X4}" : "0x0000";
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetFoundedTextColor`.

Risultato del comando esterno: String - UO hue nel formato 0x0044 (cifre 4 hex). Nessuna scelta: 0x0000; Per il messaggio è accettabile anche hue=0. Questo non è RGB.


## Esempi

### Leggi il campo dopo la ricerca

```vb
# Leggi il campo dopo la ricerca
#
# Restituisce il colore della voce di registro selezionata.
#
# String - UO hue nel formato 0x0044 (cifre 4 hex). Nessuna scelta: 0x0000; Per il messaggio è
# accettabile anche hue=0. Questo non è RGB.

SUB Main()
    # notice è un esempio del testo cercato. Getter viene richiamato senza parametri solo dopo una
    # ricerca riuscita.
    # String - UO hue nel formato 0x0044 (cifre 4 hex). Nessuna scelta: 0x0000; Per il messaggio è
    # accettabile anche hue=0. Questo non è RGB.

    # notice è un esempio del testo cercato. Getter viene richiamato senza parametri solo dopo una ricerca riuscita.
    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.GetFoundedTextColor()
        UO.Print('Hue: ' + STR(value))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- notice è un esempio del testo cercato. Getter viene richiamato senza parametri solo dopo una ricerca riuscita.
- String - UO hue nel formato 0x0044 (cifre 4 hex). Nessuna scelta: 0x0000; Per il messaggio è accettabile anche hue=0. Questo non è RGB.

### Campo di lettura di una riga specifica

```vb
# Campo di lettura di una riga specifica
#
# Restituisce il colore della voce di registro selezionata.
#
# String - UO hue nel formato 0x0044 (cifre 4 hex). Nessuna scelta: 0x0000; Per il messaggio è
# accettabile anche hue=0. Questo non è RGB.

SUB Main()
    # Journal(0) seleziona una nuova voce. index e value vengono letti prima di Print.
    # Il controllo index permette di distinguere tra l'assenza di un record e un campo valido nullo
    # o vuoto.

    # Journal(0) seleziona una nuova voce. index e value vengono letti prima di Print.
    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.GetFoundedTextColor()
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
# Restituisce il colore della voce di registro selezionata.
#
# String - UO hue nel formato 0x0044 (cifre 4 hex). Nessuna scelta: 0x0000; Per il messaggio è
# accettabile anche hue=0. Questo non è RGB.

SUB Main()
    # La prima ricerca seleziona success, la seconda sostituisce o azzera la selezione. saved
    # contiene già una copia del campo obbligatorio.
    # Lo VAR salvato non cambia con una nuova ricerca, cancellazione o ricezione di messaggi.

    # La prima ricerca seleziona success, la seconda sostituisce o azzera la selezione. saved contiene già una copia del campo obbligatorio.
    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedTextColor()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La prima ricerca seleziona success, la seconda sostituisce o azzera la selezione. saved contiene già una copia del campo obbligatorio.
- Lo VAR salvato non cambia con una nuova ricerca, cancellazione o ricezione di messaggi.

---

[ru](API-UO-GetFoundedTextColor) · [en](API-UO-GetFoundedTextColor-en) · [uk](API-UO-GetFoundedTextColor-uk) · [de](API-UO-GetFoundedTextColor-de) · [fr](API-UO-GetFoundedTextColor-fr) · [it](API-UO-GetFoundedTextColor-it) · [es](API-UO-GetFoundedTextColor-es) · [zh-tw](API-UO-GetFoundedTextColor-zh-tw) · [ja](API-UO-GetFoundedTextColor-ja) · [ko](API-UO-GetFoundedTextColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
