# UO.ClearSystemJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Rimuove le righe con il nome dell'autore System.

## Sintassi esatta

```text
UO.ClearSystemJournal() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore restituito. Non restituisce il numero di righe eliminate. Il contatore delle visite e la selezione dello script corrente vengono reimpostati.

## Comportamento

- Il buffer condiviso è disponibile per tutti gli script: le righe cancellate non sono più presenti. Le istantanee precedentemente salvate da altri script potrebbero rimanere, ma il loro indice diventerà -1.
- System si riconosce dal nome dell'autore, senza distinzione tra maiuscole e minuscole; questo è il filtro log generale ClassicUO.
- Directory principale: 

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Rimuove le righe con il nome dell'autore System. In questa fase vengono chiamati `DeleteSystemJournal`. Il buffer condiviso è disponibile per tutti gli script: le righe cancellate non sono più presenti. Le istantanee precedentemente salvate da altri script potrebbero rimanere, ma il loro indice diventerà -1. System è riconosciuto dal nome dell'autore, senza distinzione tra maiuscole e minuscole; Questo è il filtro di registro generale ClassicUO. Directory principale: 

```csharp
case "clearsystemjournal": bridge.DeleteSystemJournal(); SelectJournalEntry(null); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. SelectJournalEntry

Il metodo `SelectJournalEntry` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
private void SelectJournalEntry(JournalEntrySnapshot entry)
        {
            selectedJournalEntry = entry;
            foundedTextIndex = entry?.Index ?? -1;
            foundedTextId = -1;
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `SelectJournalEntry`.

#### 3. DeleteSystemJournal

Il metodo `DeleteSystemJournal` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void DeleteSystemJournal() => Invoke(() =>
        {
            for (int i = JournalManager.Entries.Count - 1; i >= 0; --i)
            {
                if (string.Equals(JournalManager.Entries[i].Name, "System", StringComparison.OrdinalIgnoreCase))
                {
                    JournalManager.Entries.RemoveAt(i);
                }
            }
            _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count);
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `DeleteSystemJournal`.

Risultato del comando esterno: Unit - nessun valore restituito. Non restituisce il numero di righe eliminate. Il contatore delle visite e la selezione dello script corrente vengono reimpostati.


## Esempi

### Cancella l'area del registro selezionata

```vb
# Cancella l'area del registro selezionata
#
# Rimuove le righe con il nome dell'autore System.
#
# Unit - nessun valore restituito. Non restituisce il numero di righe eliminate. Il contatore
# delle visite e la selezione dello script corrente vengono reimpostati.

SUB Main()
    # Non ci sono argomenti. Vengono eliminate solo le righe System.
    # L'ultimo contatore di ricerca diventa 0; Print può aggiungere una nuova riga dopo aver
    # cancellato.

    # Non ci sono argomenti. Vengono eliminate solo le righe System.
    UO.ClearSystemJournal()
    VAR count = UO.LineCount()
    UO.Print('Search matches after clear: ' + STR(count))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti. Vengono eliminate solo le righe System.
- L'ultimo contatore di ricerca diventa 0; Print può aggiungere una nuova riga dopo aver cancellato.

### Cancella prima di aspettare

```vb
# Cancella prima di aspettare
#
# Rimuove le righe con il nome dell'autore System.
#
# Unit - nessun valore restituito. Non restituisce il numero di righe eliminate. Il contatore
# delle visite e la selezione dello script corrente vengono reimpostati.

SUB Main()
    # La cancellazione avviene prima che il timestamp venga salvato. 1000 - attesa limitata in
    # millisecondi.
    # Un timestamp è solitamente sufficiente per escludere i vecchi messaggi; La pulizia influisce
    # anche su altri script.

    # La cancellazione avviene prima che il timestamp venga salvato. 1000 - attesa limitata in millisecondi.
    UO.ClearSystemJournal()
    VAR started = Now()
    VAR found = UO.WaitJournalLine(started, 'notice', 1000)
    UO.Print(STR(found))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La cancellazione avviene prima che il timestamp venga salvato. 1000 - attesa limitata in millisecondi.
- Un timestamp è solitamente sufficiente per escludere i vecchi messaggi; La pulizia influisce anche su altri script.

### Selezionare Reimposta voce selezionata

```vb
# Selezionare Reimposta voce selezionata
#
# Rimuove le righe con il nome dell'autore System.
#
# Unit - nessun valore restituito. Non restituisce il numero di righe eliminate. Il contatore
# delle visite e la selezione dello script corrente vengono reimpostati.

SUB Main()
    # Dopo aver cancellato lo script corrente index=-1, anche se è stata cancellata solo una parte
    # del buffer.
    # La variabile text memorizza la copia letta in precedenza e GetFoundedText è già cancellata.

    # Dopo aver cancellato lo script corrente index=-1, anche se è stata cancellata solo una parte del buffer.
    VAR text = UO.Journal(0)
    UO.ClearSystemJournal()
    VAR index = UO.LineIndex()
    UO.Print(STR(index))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Dopo aver cancellato lo script corrente index=-1, anche se è stata cancellata solo una parte del buffer.
- La variabile text memorizza la copia letta in precedenza e GetFoundedText è già cancellata.

---

[ru](API-UO-ClearSystemJournal) · [en](API-UO-ClearSystemJournal-en) · [uk](API-UO-ClearSystemJournal-uk) · [de](API-UO-ClearSystemJournal-de) · [fr](API-UO-ClearSystemJournal-fr) · [it](API-UO-ClearSystemJournal-it) · [es](API-UO-ClearSystemJournal-es) · [zh-tw](API-UO-ClearSystemJournal-zh-tw) · [ja](API-UO-ClearSystemJournal-ja) · [ko](API-UO-ClearSystemJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
