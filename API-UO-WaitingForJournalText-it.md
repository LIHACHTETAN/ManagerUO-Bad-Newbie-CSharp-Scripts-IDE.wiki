# UO.WaitingForJournalText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

È previsto testo con modalità di confronto aggiuntive e lancio di abilità/oggetti opzionali.

## Sintassi esatta

```text
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer, skillNameOrObjectId:Any) -> Unit
```

## Parametri

- `startTime` — Etichetta obbligatoria Now(), Integer millisecondi dall'inizio di runtime. Vengono controllate le righe con etichetta non inferiore a startTime; 0 include voci con etichetta zero.
- `maxDelay` — Tempo di attesa massimo obbligatorio in millisecondi. 0 e valori negativi indicano un passaggio immediato anziché un'attesa infinita.
- `text` — La sottostringa cercata o più alternative tramite |, ad esempio success|failed. Gli spazi ai bordi di ciascuna alternativa vengono rimossi, le alternative vuote vengono saltate. Questo è testo semplice, non un'espressione regolare. Utilizza un modello non vuoto.
- `equals` — Integer opzionale: 0 (predefinito) - sottostringa; valore diverso da zero: tutto il testo deve corrispondere a un'alternativa.
- `ignoreCase` — Integer opzionale: 0 (predefinito) - con distinzione tra maiuscole e minuscole; diverso da zero: ignora.
- `skillNameOrObjectId` — Competenza opzionale per nome, stringa serial/hex o alias oggetto risolvibile. Prima viene riconosciuto il nome dell'abilità, altrimenti viene utilizzato l'oggetto. 0/stringa vuota disabilita l'azione. L'abilità/oggetto viene attivato una volta prima della ricerca.

## Restituisce

Unit - nessun valore restituito, non assegnare la chiamata a una variabile. Al termine GetFoundedTextIndex >= 0 significa che la voce selezionata è ancora disponibile; -1 - non trovato/record eliminato. GetFoundedTextID mostra l'alternativa corrispondente solo se la selezione ha esito positivo.

## Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- Interrogazione con pausa fino a 25 ms; l'interruzione dello script lo interrompe. Un elenco vuoto di alternative non trova il testo. Per il risultato Boolean, utilizzare WaitJournalLine con i propri parametri e il significato di un timeout pari a zero.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. WaitingForJournalText

È previsto testo con modalità di confronto aggiuntive e lancio di abilità/oggetti opzionali.

Moduli registrati:
```text
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer, skillNameOrObjectId:Any) -> Unit
```

Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.

Frammento testato C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text)
            => WaitingForJournalText(startTime, maxDelay, text, 0, 0, InjectionValue.Zero);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitingForJournalText`.

#### 2. WaitingForJournalText

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Interrogazione con pausa fino a 25 ms; l'interruzione dello script lo interrompe. Un elenco vuoto di alternative non trova il testo. Per il risultato Boolean, utilizzare WaitJournalLine con i propri parametri e il significato di un timeout pari a zero.

Frammento testato C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)
            => WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitingForJournalText`.

#### 3. WaitingForJournalText

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Interrogazione con pausa fino a 25 ms; l'interruzione dello script lo interrompe. Un elenco vuoto di alternative non trova il testo. Per il risultato Boolean, utilizzare WaitJournalLine con i propri parametri e il significato di un timeout pari a zero.

Frammento testato C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase)
            => WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, InjectionValue.Zero);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitingForJournalText`.

#### 4. WaitingForJournalText

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Interrogazione con pausa fino a 25 ms; l'interruzione dello script lo interrompe. Un elenco vuoto di alternative non trova il testo. Per il risultato Boolean, utilizzare WaitJournalLine con i propri parametri e il significato di un timeout pari a zero.

Frammento testato C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase, InjectionValue skillNameOrObjectId)
        {
            int timeout = Math.Max(0, maxDelay);
            bool exactMatch = equals != 0;
            bool caseInsensitive = ignoreCase != 0;
            string pattern = text ?? string.Empty;
            DateTime deadline = timeSource.Now.AddMilliseconds(timeout);
            SelectJournalEntry(null);

            TriggerWaitAction(skillNameOrObjectId);

            do
            {
                int journalCount = Math.Max(0, bridge.JournalEntryCount());
                for (int index = 0; index < journalCount; index++)
                {
                    JournalEntrySnapshot entry = ReadJournalSnapshot(index);
                    int lineTime = entry == null ? -1 : JournalEntryTime(entry.Timestamp);
                    if (lineTime < 0 || lineTime < startTime)
                        continue;

                    string journalText = entry.Text;
                    int matchId = FindJournalPatternId(journalText, pattern, exactMatch, caseInsensitive);
                    if (matchId >= 0)
                    {
                        SelectJournalEntry(entry);
                        foundedTextId = matchId;
                        return;
                    }
                }
                if (timeSource.Now >= deadline)
                    break;
                bridge.Wait(Math.Min(25, Math.Max(1, timeout)));
            }
            while (true);
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitingForJournalText`.

#### 5. JournalEntryCount

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Interrogazione con pausa fino a 25 ms; l'interruzione dello script lo interrompe. Un elenco vuoto di alternative non trova il testo. Per il risultato Boolean, utilizzare WaitJournalLine con i propri parametri e il significato di un timeout pari a zero.

Frammento testato C#:
```csharp
public int JournalEntryCount() => Invoke(() => JournalManager.Entries.Count);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `JournalEntryCount`.

#### 6. Wait

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Interrogazione con pausa fino a 25 ms; l'interruzione dello script lo interrompe. Un elenco vuoto di alternative non trova il testo. Per il risultato Boolean, utilizzare WaitJournalLine con i propri parametri e il significato di un timeout pari a zero.

Frammento testato C#:
```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Wait`.

Unit - nessun valore restituito, non assegnare la chiamata a una variabile. Al termine GetFoundedTextIndex >= 0 significa che la voce selezionata è ancora disponibile; -1 - non trovato/record eliminato. GetFoundedTextID mostra l'alternativa corrispondente solo se la selezione ha esito positivo.


## Esempi

### È prevista una sottostringa

```vb
# È prevista una sottostringa
#
# È previsto testo con modalità di confronto aggiuntive e lancio di abilità/oggetti opzionali.
#
# Unit - nessun valore restituito, non assegnare la chiamata a una variabile. Dopo il completamento
# GetFoundedTextIndex >= 0 significa che la voce selezionata è ancora disponibile; -1 - non trovato/registrato
# cancellato. GetFoundedTextID mostra l'alternativa corrispondente solo se la selezione ha esito positivo.

SUB Main()
    # startTime: contrassegnare prima di attendere; maxDelay=2000 ms; confronto di sottostringhe con distinzione tra maiuscole e minuscole.
    # Il comando non restituisce TRUE/FALSE: la voce selezionata viene controllata.

    VAR started = Now()
    UO.WaitingForJournalText(started, 2000, 'notice')
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- startTime: contrassegnare prima di attendere; maxDelay=2000 ms; confronto di sottostringhe con distinzione tra maiuscole e minuscole.
- Il comando non restituisce TRUE/FALSE: la voce selezionata viene controllata.

### Corrispondenza esatta senza custodia

```vb
# Corrispondenza esatta senza custodia
#
# È previsto testo con modalità di confronto aggiuntive e lancio di abilità/oggetti opzionali.
#
# Unit - nessun valore restituito, non assegnare la chiamata a una variabile. Dopo il completamento
# GetFoundedTextIndex >= 0 significa che la voce selezionata è ancora disponibile; -1 - non trovato/registrato
# cancellato. GetFoundedTextID mostra l'alternativa corrispondente solo se la selezione ha esito positivo.

SUB Main()
    # startTime=0; maxDelay=0 - una passata. equals=1 - tutto il testo, ignoreCase=1 - senza maiuscole e minuscole.
    # Viene visualizzato il numero alternativo 0 o 1; una lunga riga con parole aggiuntive non funzionerà.

    UO.WaitingForJournalText(0, 0, 'success|failed', 1, 1)
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(STR(UO.GetFoundedTextID()))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- startTime=0; maxDelay=0 - una passata. equals=1 - tutto il testo, ignoreCase=1 - senza maiuscole e minuscole.
- Viene visualizzato il numero alternativo 0 o 1; una lunga riga con parole aggiuntive non funzionerà.

### Esegui l'abilità e aspettati risultati

```vb
# Esegui l'abilità e aspettati risultati
#
# È previsto testo con modalità di confronto aggiuntive e lancio di abilità/oggetti opzionali.
#
# Unit - nessun valore restituito, non assegnare la chiamata a una variabile. Dopo il completamento
# GetFoundedTextIndex >= 0 significa che la voce selezionata è ancora disponibile; -1 - non trovato/registrato
# cancellato. GetFoundedTextID mostra l'alternativa corrispondente solo se la selezione ha esito positivo.

SUB Main()
    # Il sesto argomento Hiding esegue l'abilità una volta. equals=0 - sottostringa, ignoreCase=1 - senza
    # registrarsi.
    # Le parole hidden/failed sono esempi, sostituiscile con il testo del tuo server. Invece di un'abilità, puoi specificare
    # serial o lastobject per utilizzare l'oggetto.

    VAR started = Now()
    UO.WaitingForJournalText(started, 3000, 'hidden|failed', 0, 1, 'Hiding')
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il sesto argomento Hiding esegue l'abilità una volta. equals=0 - sottostringa, ignoreCase=1 - nessuna distinzione tra maiuscole e minuscole.
- Le parole hidden/failed sono esempi, sostituiscile con il testo del tuo server. Invece di un'abilità, puoi specificare serial o lastobject per utilizzare l'oggetto.

---

[ru](API-UO-WaitingForJournalText) · [en](API-UO-WaitingForJournalText-en) · [uk](API-UO-WaitingForJournalText-uk) · [de](API-UO-WaitingForJournalText-de) · [fr](API-UO-WaitingForJournalText-fr) · [it](API-UO-WaitingForJournalText-it) · [es](API-UO-WaitingForJournalText-es) · [zh-tw](API-UO-WaitingForJournalText-zh-tw) · [ja](API-UO-WaitingForJournalText-ja) · [ko](API-UO-WaitingForJournalText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
