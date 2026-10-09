# UO.DeleteJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Rimuove le righe dal registro locale condiviso.

## Sintassi esatta

```text
UO.DeleteJournal() -> Unit
UO.DeleteJournal(text:Any) -> Unit
```

## Parametri

- `text` — La sottostringa cercata o più alternative tramite |, ad esempio success|failed. Gli spazi ai bordi di ciascuna alternativa vengono rimossi, le alternative vuote vengono saltate. Questo è testo semplice, non un'espressione regolare. Utilizza un modello non vuoto. Opzionale solo per DeleteJournal: durante il trasferimento, le stringhe corrispondenti vengono cancellate senza distinzione tra maiuscole e minuscole; senza argomenti, l'intero buffer viene cancellato.

## Restituisce

Unit - nessun valore restituito. Non restituisce il numero di righe eliminate. Il contatore delle visite e la selezione dello script corrente vengono reimpostati.

## Comportamento

- Il buffer condiviso è disponibile per tutti gli script: le righe cancellate non sono più presenti. Le istantanee precedentemente salvate da altri script potrebbero rimanere, ma il loro indice diventerà -1.
- Senza un filtro di testo, l'intero buffer Classic UO viene cancellato, incluso System. Il file di registro locale e i messaggi del server non vengono eliminati.
- Directory principale: 

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. DeleteJournal

Rimuove le righe dal registro locale condiviso. In questa fase vengono chiamati `DeleteJournal`. Il buffer condiviso è disponibile per tutti gli script: le righe cancellate non sono più presenti. Le istantanee precedentemente salvate da altri script potrebbero rimanere, ma il loro indice diventerà -1. Senza un filtro di testo, l'intero buffer Classic UO viene cancellato, incluso System. Il file di registro locale e i messaggi del server non vengono eliminati. Directory principale: 

```csharp
public void DeleteJournal()
        {
            bridge.DeleteJournal();
            SelectJournalEntry(null);
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `DeleteJournal`.

#### 2. DeleteJournal

Il metodo `DeleteJournal` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void DeleteJournal(InjectionValue text) => DeleteJournal((string)text);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `DeleteJournal`.

#### 3. DeleteJournal

Il metodo `DeleteJournal` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `DeleteJournal`.

```csharp
public void DeleteJournal(string text)
        {
            bridge.DeleteJournal(text);
            SelectJournalEntry(null);
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `DeleteJournal`.

#### 4. DeleteJournal

Il metodo `DeleteJournal` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void DeleteJournal() => Invoke(() =>
        {
            JournalManager.Entries.Clear();
            _journalLine = 0;
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `DeleteJournal`.

#### 5. DeleteJournal

Il metodo `DeleteJournal` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void DeleteJournal(string text) => Invoke(() =>
        {
            string[] patterns = SplitPatterns(text);
            for (int i = JournalManager.Entries.Count - 1; i >= 0; --i)
            {
                if (Matches(JournalManager.Entries[i].Text, patterns))
                {
                    JournalManager.Entries.RemoveAt(i);
                }
            }
            _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count);
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `DeleteJournal`.

Risultato del comando esterno: Unit - nessun valore restituito. Non restituisce il numero di righe eliminate. Il contatore delle visite e la selezione dello script corrente vengono reimpostati.


## Esempi

### Cancella l'area del registro selezionata

```vb
# Cancella l'area del registro selezionata
#
# Rimuove le righe dal registro locale condiviso.
#
# Unit - nessun valore restituito. Non restituisce il numero di righe eliminate. Il contatore
# delle visite e la selezione dello script corrente vengono reimpostati.

SUB Main()
    # Non ci sono argomenti. Tutte le righe del buffer condiviso vengono cancellate.
    # L'ultimo contatore di ricerca diventa 0; Print può aggiungere una nuova riga dopo aver
    # cancellato.

    # Non ci sono argomenti. Tutte le righe del buffer condiviso vengono cancellate.
    UO.DeleteJournal()
    VAR count = UO.LineCount()
    UO.Print('Search matches after clear: ' + STR(count))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti. Tutte le righe del buffer condiviso vengono cancellate.
- L'ultimo contatore di ricerca diventa 0; Print può aggiungere una nuova riga dopo aver cancellato.

### Cancella prima di aspettare

```vb
# Cancella prima di aspettare
#
# Rimuove le righe dal registro locale condiviso.
#
# Unit - nessun valore restituito. Non restituisce il numero di righe eliminate. Il contatore
# delle visite e la selezione dello script corrente vengono reimpostati.

SUB Main()
    # La cancellazione avviene prima che il timestamp venga salvato. 1000 - attesa limitata in
    # millisecondi.
    # Un timestamp è solitamente sufficiente per escludere i vecchi messaggi; La pulizia influisce
    # anche su altri script.

    # La cancellazione avviene prima che il timestamp venga salvato. 1000 - attesa limitata in millisecondi.
    UO.DeleteJournal()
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
# Rimuove le righe dal registro locale condiviso.
#
# Unit - nessun valore restituito. Non restituisce il numero di righe eliminate. Il contatore
# delle visite e la selezione dello script corrente vengono reimpostati.

SUB Main()
    # Dopo aver cancellato lo script corrente index=-1, anche se è stata cancellata solo una parte
    # del buffer.
    # La variabile text memorizza la copia letta in precedenza e GetFoundedText è già cancellata.

    # Dopo aver cancellato lo script corrente index=-1, anche se è stata cancellata solo una parte del buffer.
    VAR text = UO.Journal(0)
    UO.DeleteJournal()
    VAR index = UO.LineIndex()
    UO.Print(STR(index))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Dopo aver cancellato lo script corrente index=-1, anche se è stata cancellata solo una parte del buffer.
- La variabile text memorizza la copia letta in precedenza e GetFoundedText è già cancellata.

### Rimuovi solo il testo corrispondente

```vb
# Rimuovi solo il testo corrispondente
#
# Rimuove le righe dal registro locale condiviso.
#
# Unit - nessun valore restituito. Non restituisce il numero di righe eliminate. Il contatore
# delle visite e la selezione dello script corrente vengono reimpostati.

SUB Main()
    # text contiene due sottostringhe. Le righe di uno qualsiasi di essi vengono cancellate senza
    # tenere conto del caso; i messaggi rimanenti rimangono.
    # found=0 se non ci sono nuovi messaggi adatti dopo la cancellazione. Il modello vuoto in questa
    # implementazione corrisponde a tutte le stringhe.

    # text contiene due sottostringhe. Le righe di uno qualsiasi di essi vengono cancellate senza tenere conto del caso; i messaggi rimanenti rimangono.
    UO.DeleteJournal('notice|warning')
    VAR found = UO.InJournal('notice|warning', -1)
    UO.Print(STR(found))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- text contiene due sottostringhe. Le righe di uno qualsiasi di essi vengono cancellate senza tenere conto del caso; i messaggi rimanenti rimangono.
- found=0 se non ci sono nuovi messaggi adatti dopo la cancellazione. Il modello vuoto in questa implementazione corrisponde a tutte le stringhe.

---

[ru](API-UO-DeleteJournal) · [en](API-UO-DeleteJournal-en) · [uk](API-UO-DeleteJournal-uk) · [de](API-UO-DeleteJournal-de) · [fr](API-UO-DeleteJournal-fr) · [it](API-UO-DeleteJournal-it) · [es](API-UO-DeleteJournal-es) · [zh-tw](API-UO-DeleteJournal-zh-tw) · [ja](API-UO-DeleteJournal-ja) · [ko](API-UO-DeleteJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
