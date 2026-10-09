# UO.GetFoundedTextTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce il timestamp in millisecondi della voce di log selezionata.

## Sintassi esatta

```text
UO.GetFoundedTextTimer() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Integer — momento di registrazione in millisecondi dall'inizio di runtime, compatibile con Now(). Le voci prima dell'inizio danno 0. Nessuna scelta anche 0; un segno di calendario errato dà -1. Questo non è il tempo passato e non i decimi di secondo UO.Timer().

## Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- Getter non esegue la ricerca e non seleziona la riga più recente. I valori nulli/vuoti possono essere dati validi; considerare il risultato della ricerca.
- Directory principale: https://forum.yoko.com.ua/viewtopic.php?p=27633.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetFoundedTextTimer

Restituisce il timestamp in millisecondi della voce di log selezionata. Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituisce -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione. Getter non esegue una ricerca e non seleziona la riga più recente. I valori nulli/vuoti possono essere dati validi; considerare il risultato della ricerca. Directory principale: https://forum.yoko.com.ua/viewtopic.php?p=27633.

```csharp
public int GetFoundedTextTimer() => selectedJournalEntry != null ? JournalEntryTime(selectedJournalEntry.Timestamp) : 0;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetFoundedTextTimer`.

Risultato del comando esterno: Integer - momento di registrazione in millisecondi dall'inizio di runtime, compatibile con Now(). Le voci prima dell'inizio danno 0. Nessuna scelta anche 0; un segno di calendario errato dà -1. Questo non è il tempo passato e non i decimi di secondo UO.Timer().


## Esempi

### Leggi il campo dopo la ricerca

```vb
# Leggi il campo dopo la ricerca
#
# Restituisce il timestamp in millisecondi della voce di log selezionata.
#
# Integer — momento di registrazione in millisecondi dall'inizio di runtime, compatibile con
# Now(). Le voci prima dell'inizio danno 0. Nessuna scelta anche 0; un segno di calendario
# errato dà -1. Questo non è il tempo passato e non i decimi di secondo UO.Timer().

SUB Main()
    # notice è un esempio del testo cercato. Getter viene richiamato senza parametri solo dopo una
    # ricerca riuscita.
    # Integer — momento di registrazione in millisecondi dall'inizio di runtime, compatibile con
    # Now(). Le voci prima dell'inizio danno 0. Nessuna scelta anche 0; un segno di calendario
    # errato dà -1. Questo non è il tempo passato e non i decimi di secondo UO.Timer().

    # notice è un esempio del testo cercato. Getter viene richiamato senza parametri solo dopo una ricerca riuscita.
    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.GetFoundedTextTimer()
        UO.Print('Timestamp ms: ' + STR(value))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- notice è un esempio del testo cercato. Getter viene richiamato senza parametri solo dopo una ricerca riuscita.
- Integer — momento di registrazione in millisecondi dall'inizio di runtime, compatibile con Now(). Le voci prima dell'inizio danno 0. Nessuna scelta anche 0; un segno di calendario errato dà -1. Questo non è il tempo passato e non i decimi di secondo UO.Timer().

### Campo di lettura di una riga specifica

```vb
# Campo di lettura di una riga specifica
#
# Restituisce il timestamp in millisecondi della voce di log selezionata.
#
# Integer — momento di registrazione in millisecondi dall'inizio di runtime, compatibile con
# Now(). Le voci prima dell'inizio danno 0. Nessuna scelta anche 0; un segno di calendario
# errato dà -1. Questo non è il tempo passato e non i decimi di secondo UO.Timer().

SUB Main()
    # Journal(0) seleziona una nuova voce. index e value vengono letti prima di Print.
    # Il controllo index permette di distinguere tra l'assenza di un record e un campo valido nullo
    # o vuoto.

    # Journal(0) seleziona una nuova voce. index e value vengono letti prima di Print.
    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.GetFoundedTextTimer()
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
# Restituisce il timestamp in millisecondi della voce di log selezionata.
#
# Integer — momento di registrazione in millisecondi dall'inizio di runtime, compatibile con
# Now(). Le voci prima dell'inizio danno 0. Nessuna scelta anche 0; un segno di calendario
# errato dà -1. Questo non è il tempo passato e non i decimi di secondo UO.Timer().

SUB Main()
    # La prima ricerca seleziona success, la seconda sostituisce o azzera la selezione. saved
    # contiene già una copia del campo obbligatorio.
    # Lo VAR salvato non cambia con una nuova ricerca, cancellazione o ricezione di messaggi.

    # La prima ricerca seleziona success, la seconda sostituisce o azzera la selezione. saved contiene già una copia del campo obbligatorio.
    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedTextTimer()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La prima ricerca seleziona success, la seconda sostituisce o azzera la selezione. saved contiene già una copia del campo obbligatorio.
- Lo VAR salvato non cambia con una nuova ricerca, cancellazione o ricezione di messaggi.

---

[ru](API-UO-GetFoundedTextTimer) · [en](API-UO-GetFoundedTextTimer-en) · [uk](API-UO-GetFoundedTextTimer-uk) · [de](API-UO-GetFoundedTextTimer-de) · [fr](API-UO-GetFoundedTextTimer-fr) · [it](API-UO-GetFoundedTextTimer-it) · [es](API-UO-GetFoundedTextTimer-es) · [zh-tw](API-UO-GetFoundedTextTimer-zh-tw) · [ja](API-UO-GetFoundedTextTimer-ja) · [ko](API-UO-GetFoundedTextTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
