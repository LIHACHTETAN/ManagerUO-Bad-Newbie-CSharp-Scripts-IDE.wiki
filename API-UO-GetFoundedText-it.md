# UO.GetFoundedText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il testo memorizzato della voce del diario selezionata da questo script.

## Sintassi esatta

```text
UO.GetFoundedText() -> String
```

## Parametri

Nessun parametro.

## Restituisce

String — testo selezionato, oppure stringa vuota se non è selezionata alcuna voce. Anche una voce esistente può avere testo vuoto. Non è un serial, un indice o un valore booleano di successo.

## Comportamento

- InJournal, InJournalBetweenTimes, Journal/GetJournal e LastJournalMessage sostituiscono la selezione. Una ricerca senza risultati, un indice Journal non valido o la cancellazione da questo script la azzera. Nessun argomento; nessuna nuova ricerca.
- I nuovi messaggi non sostituiscono il testo memorizzato. Se la voce viene rimossa, il testo resta disponibile, mentre GetFoundedTextIndex/LineIndex diventa -1. Un altro script può svuotare il diario condiviso; le variabili salvate non cambiano.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetFoundedText

Restituisce il testo della voce di registro selezionata. Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituisce -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione. Getter non esegue una ricerca e non seleziona la riga più recente. I valori nulli/vuoti possono essere dati validi; considerare il risultato della ricerca. Directory principale: https://forum.yoko.com.ua/viewtopic.php?p=27633.

```csharp
public string GetFoundedText() => selectedJournalEntry?.Text ?? string.Empty;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetFoundedText`.

Risultato del comando esterno: String - testo della voce selezionata; riga vuota senza selezione. Il testo vuoto è accettabile per una voce esistente.


## Esempi

### Leggere un messaggio trovato

```vb
# Leggere un messaggio trovato
#
# Legge il testo memorizzato della voce del diario selezionata da questo script.
#
# String — testo selezionato, oppure stringa vuota se non è selezionata alcuna voce. Anche una
# voce esistente può avere testo vuoto. Non è un serial, un indice o un valore booleano di
# successo.

SUB Main()
    # needle è una sottostringa con distinzione tra maiuscole e minuscole. Controllare InJournal >
    # 0: il risultato è la posizione più 1, non il numero di corrispondenze.

    IF UO.InJournal('needle') > 0 THEN
        VAR text = UO.GetFoundedText()
        UO.Print(text)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- needle è una sottostringa con distinzione tra maiuscole e minuscole. Controllare InJournal > 0: il risultato è la posizione più 1, non il numero di corrispondenze.

### Leggere una riga selezionata

```vb
# Leggere una riga selezionata
#
# Legge il testo memorizzato della voce del diario selezionata da questo script.
#
# String — testo selezionato, oppure stringa vuota se non è selezionata alcuna voce. Anche una
# voce esistente può avere testo vuoto. Non è un serial, un indice o un valore booleano di
# successo.

SUB Main()
    # Journal(0) seleziona la voce più recente. Salvare testo e indice prima di Print, che può
    # aggiungere un messaggio. Il testo vuoto non dimostra l’assenza della voce.

    VAR latest = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR text = UO.GetFoundedText()
    IF index >= 0 THEN
        UO.Print(text)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Journal(0) seleziona la voce più recente. Salvare testo e indice prima di Print, che può aggiungere un messaggio. Il testo vuoto non dimostra l’assenza della voce.

### Conservare il testo prima di un’altra ricerca

```vb
# Conservare il testo prima di un’altra ricerca
#
# Legge il testo memorizzato della voce del diario selezionata da questo script.
#
# String — testo selezionato, oppure stringa vuota se non è selezionata alcuna voce. Anche una
# voce esistente può avere testo vuoto. Non è un serial, un indice o un valore booleano di
# successo.

SUB Main()
    # saved copia il primo risultato prima che la seconda ricerca sostituisca la selezione. Messaggi
    # e ricerche successivi non modificano questa variabile.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedText()
        VAR another = UO.InJournal('failed')
        UO.Print(saved)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- saved copia il primo risultato prima che la seconda ricerca sostituisca la selezione. Messaggi e ricerche successivi non modificano questa variabile.

---

[ru](API-UO-GetFoundedText) · [en](API-UO-GetFoundedText-en) · [uk](API-UO-GetFoundedText-uk) · [de](API-UO-GetFoundedText-de) · [fr](API-UO-GetFoundedText-fr) · [it](API-UO-GetFoundedText-it) · [es](API-UO-GetFoundedText-es) · [zh-tw](API-UO-GetFoundedText-zh-tw) · [ja](API-UO-GetFoundedText-ja) · [ko](API-UO-GetFoundedText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
