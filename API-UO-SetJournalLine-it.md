# UO.SetJournalLine

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Modifica il testo di una riga; una forma separata con un argomento specifica il limite inferiore della ricerca.

## Sintassi esatta

```text
UO.SetJournalLine(StringIndex:Any, Text:Any) -> Unit
UO.SetJournalLine(index:Integer) -> Unit
UO.SetJournalLine(index:Integer, text:String) -> Unit
```

## Parametri

- `index` — Per il modulo (index,text): l'indice corrente proviene da 0, dove 0 è una nuova riga. Per la forma (index): il numero di vecchie righe da saltare dall'inizio del buffer interno, non l'indice Journal; 0 rimuove la restrizione. Un limite negativo di un argomento è limitato a 0.
- `StringIndex` — Nome index nella registrazione compatibile a due argomenti: indice corrente Journal da 0.
- `text` — Nuovo testo per una riga esistente, inclusa la riga vuota. Obbligatorio nel modulo di sostituzione del testo.
- `Text` — Stesso valore di text nella registrazione compatibile.

## Restituisce

Unit - nessun valore restituito. Se l'indice non è valido, la forma a due argomenti non cambia nulla. La forma con un argomento non modifica il testo.

## Comportamento

- La sostituzione è locale, non viene inviato nulla al server. I campi autore/ora vengono conservati. Un'istantanea di testo già selezionata rimane la stessa finché non viene ripetuta Journal o la ricerca.
- Il limite a un argomento è un'estensione deprecata: il numero di vecchie righe nel buffer corrente; quando i record vengono estromessi/eliminati, il loro significato cambia. Per un confine affidabile tra le azioni, utilizzare InJournalBetweenTimes con Now().
- Riferimento primario del modulo a due argomenti:  .

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. SetJournalLine

Modifica il testo di una riga; una forma separata con un argomento specifica il limite inferiore della ricerca.

Moduli registrati:
```text
UO.SetJournalLine(index:Integer) -> Unit
UO.SetJournalLine(index:Integer, text:String) -> Unit
UO.SetJournalLine(StringIndex:Any, Text:Any) -> Unit
```

La sostituzione è locale, non viene inviato nulla al server. I campi autore/ora vengono conservati. Un'istantanea di testo già selezionata rimane la stessa finché non viene ripetuta Journal o la ricerca.

Frammento testato C#:
```csharp
public void SetJournalLine(int index) => bridge.SetJournalLine(index);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `SetJournalLine`.

#### 2. SetJournalLine

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il limite a un argomento è un'estensione deprecata: il numero di vecchie righe nel buffer corrente; quando i record vengono estromessi/eliminati, il loro significato cambia. Per un confine affidabile tra le azioni, utilizzare InJournalBetweenTimes con Now().

Frammento testato C#:
```csharp
public void SetJournalLine(int index, string text) => bridge.SetJournalLine(index, text);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `SetJournalLine`.

#### 3. ExecuteClientApiCompatibility

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Riferimento primario del modulo a due argomenti:  .

Frammento testato C#:
```csharp
case "setjournalline":
                    if (arguments.Length > 1) bridge.SetJournalLine(Arg(0), Text(1));
                    else bridge.SetJournalLine(Arg(0));
                    return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 4. SetJournalLine

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Riferimento primario del modulo a due argomenti:  .

Frammento testato C#:
```csharp
public void SetJournalLine(int index) => _journalLine = Math.Max(0, index);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SetJournalLine`.

#### 5. SetJournalLine

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Riferimento primario del modulo a due argomenti:  .

Frammento testato C#:
```csharp
public void SetJournalLine(int index, string text) => Invoke(() =>
        {
            JournalEntry entry = GetJournalEntryUnsafe(index);
            if (entry != null)
            {
                entry.Text = text ?? string.Empty;
            }
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SetJournalLine`.

Unit - nessun valore restituito. Se l'indice non è valido, la forma a due argomenti non cambia nulla. La forma con un argomento non modifica il testo.


## Esempi

### Segna l'ultima riga

```vb
# Segna l'ultima riga
#
# Modifica il testo di una riga; una forma separata con un argomento specifica il limite inferiore della ricerca.
#
# Unit - nessun valore restituito. Se l'indice non è valido, la forma a due argomenti non fa nulla
# cambiamenti. La forma con un argomento non modifica il testo.

SUB Main()
    # 0 - nuova linea; il secondo argomento è il suo nuovo testo completo.
    # Ciò modifica il buffer locale. Tra la lettura e la scrittura possono arrivare nuovi messaggi; nessun indice
    # è costante ID.

    IF UO.HighJournal() >= 0 THEN
        VAR text = UO.Journal(0)
        UO.SetJournalLine(0, '[read] ' + text)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0 - nuova linea; il secondo argomento è il suo nuovo testo completo.
- Ciò modifica il buffer locale. Tra la lettura e la scrittura possono arrivare nuovi messaggi; l'indice non è costante ID.

### Sostituisci il testo con una stringa vuota

```vb
# Sostituisci il testo con una stringa vuota
#
# Modifica il testo di una riga; una forma separata con un argomento specifica il limite inferiore della ricerca.
#
# Unit - nessun valore restituito. Se l'indice non è valido, la forma a due argomenti non fa nulla
# cambiamenti. La forma con un argomento non modifica il testo.

SUB Main()
    # Una riga vuota sostituisce il testo, ma non rimuove la voce o il suo autore.
    # L'indice non valido viene ignorato. exists può essere TRUE anche con text="".

    UO.SetJournalLine(0, '')
    VAR text = UO.Journal(0)
    VAR exists = UO.LineIndex() >= 0
    UO.Print(STR(exists))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Una riga vuota sostituisce il testo, ma non rimuove la voce o il suo autore.
- L'indice non valido viene ignorato. exists può essere TRUE anche con text="".

### Rimuovi la limitazione della ricerca

```vb
# Rimuovi la limitazione della ricerca
#
# Modifica il testo di una riga; una forma separata con un argomento specifica il limite inferiore della ricerca.
#
# Unit - nessun valore restituito. Se l'indice non è valido, la forma a due argomenti non fa nulla
# cambiamenti. La forma con un argomento non modifica il testo.

SUB Main()
    # Un argomento 0 significa non saltare le vecchie righe; questa è un'altra forma di comando.
    # Ricerca senza restrizioni e senza distinzione tra maiuscole e minuscole. Nessun testo viene sostituito da questo modulo.

    UO.SetJournalLine(0)
    VAR found = UO.InJournal('notice', -1)
    UO.Print(STR(found))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Un argomento 0 significa non saltare le vecchie righe; questa è un'altra forma di comando.
- Ricerca senza restrizioni e senza distinzione tra maiuscole e minuscole. Nessun testo viene sostituito da questo modulo.

---

[ru](API-UO-SetJournalLine) · [en](API-UO-SetJournalLine-en) · [uk](API-UO-SetJournalLine-uk) · [de](API-UO-SetJournalLine-de) · [fr](API-UO-SetJournalLine-fr) · [it](API-UO-SetJournalLine-it) · [es](API-UO-SetJournalLine-es) · [zh-tw](API-UO-SetJournalLine-zh-tw) · [ja](API-UO-SetJournalLine-ja) · [ko](API-UO-SetJournalLine-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
