# UO.LineID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce il numero serial dell'autore della registrazione a giornale selezionata.

## Sintassi esatta

```text
UO.LineID() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer - Autore 32-bit serial. Nessuna scelta: 0. Il bit più significativo può risultare in un numero negativo a causa di signed Integer; GetFoundedTextSerial mantiene la rappresentazione hex completa. Questo non è graphic/type.

## Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- Getter non esegue la ricerca e non seleziona la riga più recente. I valori nulli/vuoti possono essere dati validi; considerare il risultato della ricerca.
- Directory principale: 

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Restituisce il numero serial dell'autore della registrazione a giornale selezionata.

Moduli registrati:
```text
UO.LineID() -> Any
```

Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.

Frammento testato C#:
```csharp
case "lineid": return new InjectionValue(selectedJournalEntry?.Serial ?? 0);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Integer - Autore 32-bit serial. Nessuna scelta: 0. Il bit più significativo può risultare in un numero negativo a causa di signed Integer; GetFoundedTextSerial mantiene la rappresentazione hex completa. Questo non è graphic/type.


## Esempi

### Leggi il campo dopo la ricerca

```vb
# Leggi il campo dopo la ricerca
#
# Restituisce il numero serial dell'autore della registrazione a giornale selezionata.
#
# Integer - 32-bit serial dell'autore. Nessuna scelta: 0. Il bit più significativo può dare un numero negativo
# a causa di signed Integer; GetFoundedTextSerial mantiene la rappresentazione hex completa. Questo non lo è
# graphic/type.

SUB Main()
    # notice è un esempio del testo cercato. Getter viene chiamato senza parametri solo dopo aver avuto successo
    # ricerca.
    # Integer - 32-bit serial dell'autore. Nessuna scelta: 0. Il bit più significativo può dare un numero negativo
    # a causa di signed Integer; GetFoundedTextSerial mantiene la rappresentazione hex completa. Questo non lo è
    # graphic/type.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineID()
        UO.Print('Speaker serial: ' + STR(value))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- notice è un esempio del testo cercato. Getter viene richiamato senza parametri solo dopo una ricerca riuscita.
- Integer - Autore 32-bit serial. Nessuna scelta: 0. Il bit più significativo può risultare in un numero negativo a causa di signed Integer; GetFoundedTextSerial mantiene la rappresentazione hex completa. Questo non è graphic/type.

### Campo di lettura di una riga specifica

```vb
# Campo di lettura di una riga specifica
#
# Restituisce il numero serial dell'autore della registrazione a giornale selezionata.
#
# Integer - 32-bit serial dell'autore. Nessuna scelta: 0. Il bit più significativo può dare un numero negativo
# a causa di signed Integer; GetFoundedTextSerial mantiene la rappresentazione hex completa. Questo non lo è
# graphic/type.

SUB Main()
    # Journal(0) seleziona una nuova voce. index e value vengono letti prima di Print.
    # Il controllo index permette di distinguere tra l'assenza di un record e un campo valido nullo o vuoto.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineID()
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
# Restituisce il numero serial dell'autore della registrazione a giornale selezionata.
#
# Integer - 32-bit serial dell'autore. Nessuna scelta: 0. Il bit più significativo può dare un numero negativo
# a causa di signed Integer; GetFoundedTextSerial mantiene la rappresentazione hex completa. Questo non lo è
# graphic/type.

SUB Main()
    # La prima ricerca seleziona success, la seconda sostituisce o azzera la selezione. saved contiene già una copia
    # il campo richiesto.
    # Lo VAR salvato non cambia con una nuova ricerca, cancellazione o ricezione di messaggi.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineID()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La prima ricerca seleziona success, la seconda sostituisce o azzera la selezione. saved contiene già una copia del campo obbligatorio.
- Lo VAR salvato non cambia con una nuova ricerca, cancellazione o ricezione di messaggi.

---

[ru](API-UO-LineID) · [en](API-UO-LineID-en) · [uk](API-UO-LineID-uk) · [de](API-UO-LineID-de) · [fr](API-UO-LineID-fr) · [it](API-UO-LineID-it) · [es](API-UO-LineID-es) · [zh-tw](API-UO-LineID-zh-tw) · [ja](API-UO-LineID-ja) · [ko](API-UO-LineID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
