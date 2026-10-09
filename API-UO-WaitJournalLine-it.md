# UO.WaitJournalLine

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Attende un messaggio adatto nel registro locale.

## Sintassi esatta

```text
UO.WaitJournalLine(StartTime:Any, Str:Any, MaxWaitTimeMS:Any) -> Any
```

## Parametri

- `StartTime` — Etichetta di inizio richiesta: Integer Now() in millisecondi, 0 è l'inizio dell'esecuzione. È accettato anche Decimal OLE date da LineTime (date moderne 20000...100000 giorni). I numeri interi 20000...100000 sono sempre millisecondi, non una data. Non comunicare l'età dell'iscrizione.
- `Str` — La sottostringa cercata o più alternative tramite |, ad esempio success|failed. Gli spazi ai bordi di ciascuna alternativa vengono rimossi, le alternative vuote vengono saltate. Questo è testo semplice, non un'espressione regolare. Utilizza un modello non vuoto. Ricerca senza distinzione tra maiuscole e minuscole.
- `MaxWaitTimeMS` — Timeout Integer obbligatorio in millisecondi; un valore positivo limita l'attesa, 0 significa attesa senza limite. I valori negativi sono limitati a 0. L'arresto dello script interrompe l'attesa.

## Restituisce

Boolean - TRUE se viene trovato il testo, FALSE se c'è un timeout positivo senza corrispondenza. Questo non è un indice o una quantità. I valori booleani possono anche apparire nello script come 1/0.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- Il limite iniziale è fisso quando viene chiamato, il polling avviene circa ogni 25 ms. L'anticipazione in sé non attiva l'abilità o l'oggetto. LineCount dopo l'attesa si riferisce all'ultima ricerca.
- Per filtrare solo le stringhe di sistema, utilizzare WaitJournalLineSystem.
- Directory principale: 

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Attende un messaggio adatto nel registro locale.

Moduli registrati:
```text
UO.WaitJournalLine(StartTime:Any, Str:Any, MaxWaitTimeMS:Any) -> Any
```

Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.

Frammento testato C#:
```csharp
case "waitjournalline": return WaitJournalLine(arguments, false);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. WaitJournalLine

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il limite iniziale è fisso quando viene chiamato, il polling avviene circa ogni 25 ms. L'anticipazione in sé non attiva l'abilità o l'oggetto. LineCount dopo l'attesa si riferisce all'ultima ricerca.

Frammento testato C#:
```csharp
private InjectionValue WaitJournalLine(InjectionValue[] arguments, bool systemOnly)
        {
            string pattern = arguments.Length > 1 ? arguments[1].ToString() : string.Empty;
            int timeout = arguments.Length > 2 ? Math.Max(0, NumberConversions.ToInt(arguments[2])) : 0;
            int startAge = GetJournalStartAge(arguments.Length > 0 ? arguments[0] : InjectionValue.Zero);
            DateTime startedAt = timeSource.Now;
            DateTime deadline = timeSource.Now.AddMilliseconds(timeout);

            do
            {
                int currentStartAge = (int)Math.Min(int.MaxValue,
                    startAge + Math.Max(0d, (timeSource.Now - startedAt).TotalMilliseconds));
                int result = systemOnly
                    ? bridge.InJournalSystemBetweenTimes(pattern, currentStartAge, 0, -1)
                    : bridge.InJournalBetweenTimes(pattern, currentStartAge, 0, -1);
                SelectJournalSearchResult(result, pattern, ignoreCase: true);
                if (result > 0)
                {
                    return InjectionValue.True;
                }
                if (timeout > 0 && timeSource.Now >= deadline)
                {
                    return InjectionValue.False;
                }
                bridge.Wait(25);
            }
            while (true);
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitJournalLine`.

#### 3. InJournalSystemBetweenTimes

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per filtrare solo le stringhe di sistema, utilizzare WaitJournalLineSystem.

Frammento testato C#:
```csharp
public int InJournalSystemBetweenTimes(string pattern, int startTime, int endTime, int limit)
        {
            DateTime now = DateTime.Now;
            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));
            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));
            return FindJournal(pattern, start, end, limit, true, true);
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `InJournalSystemBetweenTimes`.

#### 4. InJournalBetweenTimes

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Directory principale: 

Frammento testato C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)
        {
            DateTime now = DateTime.Now;
            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));
            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));
            return FindJournal(pattern, start, end, limit, false, true);
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `InJournalBetweenTimes`.

#### 5. Wait

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Directory principale: 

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

Boolean - TRUE se viene trovato il testo, FALSE se c'è un timeout positivo senza corrispondenza. Questo non è un indice o una quantità. I valori booleani possono anche apparire nello script come 1/0.


## Esempi

### In attesa dopo il salvataggio del tag

```vb
# In attesa dopo il salvataggio del tag
#
# Attende un messaggio adatto nel registro locale.
#
# Boolean - TRUE se viene trovato il testo, FALSE se c'è un timeout positivo senza corrispondenza. Questo non lo è
# indice e non quantità. I valori booleani possono anche apparire nello script come 1/0.

SUB Main()
    # started — confine prima dell'attesa. 3000 - attesa massima in millisecondi. Il modello ne contiene due
    # risultato.
    # FALSE - testo non trovato durante questo periodo; il server avrebbe potuto utilizzare una formulazione diversa.

    VAR started = Now()
    VAR found = UO.WaitJournalLine(started, 'success|failed', 3000)
    IF found THEN
        UO.Print(UO.GetFoundedText())
    ELSE
        UO.Print('Timeout')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- started — confine prima dell'attesa. 3000 - attesa massima in millisecondi. Il modello contiene due risultati.
- FALSE - testo non trovato durante questo periodo; il server avrebbe potuto utilizzare una formulazione diversa.

### Un breve controllo dall'inizio dell'esecuzione

```vb
# Un breve controllo dall'inizio dell'esecuzione
#
# Attende un messaggio adatto nel registro locale.
#
# Boolean - TRUE se viene trovato il testo, FALSE se c'è un timeout positivo senza corrispondenza. Questo non lo è
# indice e non quantità. I valori booleani possono anche apparire nello script come 1/0.

SUB Main()
    # 0 è l'inizio di runtime, non il timeout. 100 - timeout.
    # La riga trovata potrebbe già essere nel registro prima della chiamata.

    IF UO.WaitJournalLine(0, 'notice', 100) THEN
        VAR author = UO.LineName()
        UO.Print(author)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0 è l'inizio di runtime, non il timeout. 100 - timeout.
- La riga trovata potrebbe già essere nel registro prima della chiamata.

### Confine del calendario della riga selezionata

```vb
# Confine del calendario della riga selezionata
#
# Attende un messaggio adatto nel registro locale.
#
# Boolean - TRUE se viene trovato il testo, FALSE se c'è un timeout positivo senza corrispondenza. Questo non lo è
# indice e non quantità. I valori booleani possono anche apparire nello script come 1/0.

SUB Main()
    # stamp memorizza Decimal LineTime senza CInt/STR: questa è una data di calendario, non Now(). 1500 —
    # millisecondi di attesa.
    # Il confine è attivato. La stringa selezionata stessa potrebbe essere adatta se contiene response.

    VAR text = UO.Journal(0)
    IF UO.LineIndex() >= 0 THEN
        VAR stamp = UO.LineTime()
        VAR found = UO.WaitJournalLine(stamp, 'response', 1500)
        UO.Print(STR(found))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- stamp memorizza Decimal LineTime senza CInt/STR: questa è una data di calendario, non Now(). 1500 - millisecondi da aspettare.
- Il confine è attivato. La stringa selezionata stessa potrebbe essere adatta se contiene response.

---

[ru](API-UO-WaitJournalLine) · [en](API-UO-WaitJournalLine-en) · [uk](API-UO-WaitJournalLine-uk) · [de](API-UO-WaitJournalLine-de) · [fr](API-UO-WaitJournalLine-fr) · [it](API-UO-WaitJournalLine-it) · [es](API-UO-WaitJournalLine-es) · [zh-tw](API-UO-WaitJournalLine-zh-tw) · [ja](API-UO-WaitJournalLine-ja) · [ko](API-UO-WaitJournalLine-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
