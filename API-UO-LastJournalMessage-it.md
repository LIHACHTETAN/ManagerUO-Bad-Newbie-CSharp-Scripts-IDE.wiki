# UO.LastJournalMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il testo della voce di registro locale più recente.

## Sintassi esatta

```text
UO.LastJournalMessage() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

String — testo della nuova voce; stringa vuota se non è presente alcun registro o la voce stessa contiene testo vuoto.

## Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- Aggiorna la selezione e i campi di Line* allo stesso modo di Journal(0).
- Directory principale: 

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Legge il testo della voce di registro locale più recente.

Moduli registrati:
```text
UO.LastJournalMessage() -> Any
```

Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.

Frammento testato C#:
```csharp
case "lastjournalmessage": return new InjectionValue(GetJournalText(0));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetJournalText

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Aggiorna la selezione e i campi di Line* allo stesso modo di Journal(0).

Frammento testato C#:
```csharp
public string GetJournalText(int index)
        {
            SelectJournalEntry(ReadJournalSnapshot(index));
            return selectedJournalEntry?.Text ?? string.Empty;
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetJournalText`.

String — testo della nuova voce; stringa vuota se non è presente alcun registro o la voce stessa contiene testo vuoto.


## Esempi

### Leggere e salvare il testo

```vb
# Leggere e salvare il testo
#
# Legge il testo della voce di registro locale più recente.
#
# String — testo della nuova voce; stringa vuota se non è presente alcun registro o la voce stessa contiene una stringa vuota
# testo.

SUB Main()
    # Non ci sono argomenti; text copia l'ultima riga corrente.
    # La stampa dopo la lettura potrebbe diventare essa stessa l'ultimo messaggio.

    VAR text = UO.LastJournalMessage()
    UO.Print(text)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti; text copia l'ultima riga corrente.
- La stampa dopo la lettura potrebbe diventare essa stessa l'ultimo messaggio.

### Controlla la sottostringa

```vb
# Controlla la sottostringa
#
# Legge il testo della voce di registro locale più recente.
#
# String — testo della nuova voce; stringa vuota se non è presente alcun registro o la voce stessa contiene una stringa vuota
# testo.

SUB Main()
    # InStr restituisce la posizione da 1 o 0. Viene controllata solo l'ultima riga.
    # Per cercare nell'intera rivista, utilizzare InJournal.

    VAR text = UO.LastJournalMessage()
    IF InStr(text, 'bank') > 0 THEN
        UO.Print('Text contains bank')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- InStr restituisce la posizione da 1 o 0. Viene controllata solo l'ultima riga.
- Per cercare nell'intera rivista, utilizzare InJournal.

### Confronta con il risultato della ricerca

```vb
# Confronta con il risultato della ricerca
#
# Legge il testo della voce di registro locale più recente.
#
# String — testo della nuova voce; stringa vuota se non è presente alcun registro o la voce stessa contiene una stringa vuota
# testo.

SUB Main()
    # matched viene salvato finché non viene letto latest, quindi non cambia con una nuova selezione.
    # L'ultimo messaggio potrebbe essere diverso da quello trovato; found > 0 significa ricerca riuscita.

    VAR found = UO.InJournal('needle')
    VAR matched = UO.GetFoundedText()
    VAR latest = UO.LastJournalMessage()
    UO.Print('Found: ' + matched)
    UO.Print('Latest: ' + latest)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- matched viene salvato finché non viene letto latest, quindi non cambia con una nuova selezione.
- L'ultimo messaggio potrebbe essere diverso da quello trovato; found > 0 significa ricerca riuscita.

---

[ru](API-UO-LastJournalMessage) · [en](API-UO-LastJournalMessage-en) · [uk](API-UO-LastJournalMessage-uk) · [de](API-UO-LastJournalMessage-de) · [fr](API-UO-LastJournalMessage-fr) · [it](API-UO-LastJournalMessage-it) · [es](API-UO-LastJournalMessage-es) · [zh-tw](API-UO-LastJournalMessage-zh-tw) · [ja](API-UO-LastJournalMessage-ja) · [ko](API-UO-LastJournalMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
