# UO.InJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cerca un messaggio nel registro locale e salva il record trovato con i relativi campi.

## Sintassi esatta

```text
UO.InJournal(Str:Any) -> Any
UO.InJournal(pattern:Any, serial:Any, color:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any, caseSensitive:Any) -> Integer
UO.InJournal(pattern:String) -> Integer
UO.InJournal(pattern:String, maxLinesOrIgnoreCase:Integer) -> Integer
```

## Parametri

- `pattern` — La sottostringa cercata o più alternative tramite |, ad esempio success|failed. Gli spazi ai bordi di ciascuna alternativa vengono rimossi, le alternative vuote vengono saltate. Questo è testo semplice, non un'espressione regolare. Utilizza un modello non vuoto.
- `Str` — La sottostringa cercata o più alternative tramite |, ad esempio success|failed. Gli spazi ai bordi di ciascuna alternativa vengono rimossi, le alternative vuote vengono saltate. Questo è testo semplice, non un'espressione regolare. Utilizza un modello non vuoto.
- `maxLinesOrIgnoreCase` — Solo la forma di due argomenti: -1 - l'intero registro disponibile, senza distinzione tra maiuscole e minuscole; 0 - non seleziona nessuna riga; numero positivo: seleziona non più di questo numero di ultime righe, con distinzione tra maiuscole e minuscole. Altri valori negativi sono limitati a 0.
- `serial` — Il terzo e i successivi argomenti includono la forma estesa. Il secondo argomento di questo modulo è il numero serial dell'autore del messaggio, non graphic/type. -1 disabilita il filtro; 0 sceglie serial=0. Anche la stringa Hex con un numero viene convertita in un numero; il nome alias dell'oggetto non è consentito qui.
- `color` — Il terzo argomento della forma estesa è il numerico UO hue; -1 o 0xFFFF disabilita il filtro. 0 sceglie hue=0. Questo non è RGB.
- `startTime` — Etichetta iniziale opzionale Now(), Integer in millisecondi. Quando viene specificato un endTime positivo, il valore startTime=0 indica l'inizio dell'esecuzione. Se entrambi i contrassegni sono mancanti/non positivi, non è presente alcun filtro temporale.
- `endTime` — Etichetta finale opzionale Now(), Integer in millisecondi. Assente o 0 - ora corrente. L'ordine dei confini positivi non è significativo. L'etichetta futura è limitata all'ora corrente.
- `newestOnly` — Boolean opzionale, FALSE predefinito. TRUE interrompe la ricerca dopo la prima corrispondenza; LineCount quindi 0 o 1. FALSE conta tutte le righe corrispondenti, scegliendo comunque quella più recente.
- `caseSensitive` — Forma estesa opzionale Boolean, predefinita FALSE. TRUE fa distinzione tra maiuscole e minuscole. Il formato solo pattern, invece, fa sempre distinzione tra maiuscole e minuscole.

## Restituisce

Integer - 0, se non c'è corrispondenza; in caso contrario, l'indice corrente della riga corrispondente più recente più 1 (1 è la voce più recente, 2 è quella precedente). Questo non è il numero di corrispondenze o serial. Scopri result > 0. Per il testo utilizzare GetFoundedText(), per la quantità utilizzare LineCount(). Questo BASIC API utilizza l'indice più 1; zero significa nessuna corrispondenza.

## Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- La ricerca non prevede nuovo testo. Il modello vuoto nell'attuale InJournal corrisponde a qualsiasi stringa, ma non specifica un'alternativa ID; per verificare la presenza di stringhe, utilizzare HighJournal/LowJournal.
- La forma a due argomenti specifica il limite/registro, non serial. Per serial è obbligatorio trasmettere anche color. SetJournalLine a un argomento può limitare l'area di ricerca.
- Directory primarie: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. InJournal

Cerca un messaggio nel registro locale e salva il record trovato con i relativi campi.

Moduli registrati:
```text
UO.InJournal(pattern:String) -> Integer
UO.InJournal(Str:Any) -> Any
UO.InJournal(pattern:String, maxLinesOrIgnoreCase:Integer) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any, caseSensitive:Any) -> Integer
```

Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.

Frammento testato C#:
```csharp
public int InJournal(string pattern)
            => InJournalCore(pattern, -1, ignoreCase: false);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `InJournal`.

#### 2. InJournal

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

La ricerca non prevede nuovo testo. Il modello vuoto nell'attuale InJournal corrisponde a qualsiasi stringa, ma non specifica un'alternativa ID; per verificare la presenza di stringhe, utilizzare HighJournal/LowJournal.

Frammento testato C#:
```csharp
public int InJournal(string pattern, int maxLinesOrIgnoreCase)
            => InJournalCore(pattern,
                maxLinesOrIgnoreCase == -1 ? -1 : Math.Max(0, maxLinesOrIgnoreCase),
                ignoreCase: maxLinesOrIgnoreCase == -1);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `InJournal`.

#### 3. ExecuteClientApiCompatibility

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

La forma a due argomenti specifica il limite/registro, non serial. Per serial è obbligatorio trasferire anche color. SetJournalLine a un argomento può limitare l'area di ricerca.

Frammento testato C#:
```csharp
case "injournal": return new InjectionValue(InJournal(Text(0)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 4. Register

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Directory primarie: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Frammento verificato C#:
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int>)InJournal));
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int, int>)InJournal));
            // Compact journal search keeps the historical 1/2-argument meanings intact and
            // extends arities 3..7 with real serial/color/time/newest/case filters.
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Register`.

#### 5. Register

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Directory primarie: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Frammento verificato C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int>)InJournal));
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int, int>)InJournal));
            // Compact journal search keeps the historical 1/2-argument meanings intact and
            // extends arities 3..7 with real serial/color/time/newest/case filters.
            for (int arity = 3; arity <= 7; arity++)
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Register`.

#### 6. Register

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Directory primarie: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Frammento verificato C#:
```csharp
                string[] names = { "pattern", "serial", "color", "startTime", "endTime", "newestOnly", "caseSensitive" };
                metadata.Add(new NativeSubrutineDefinition("UO.InJournal", capturedArity,
                    values => new InjectionValue(CompactInJournal(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactInJournal", names, capturedArity,
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Register`.

Integer - 0, se non c'è corrispondenza; in caso contrario, l'indice corrente della riga corrispondente più recente più 1 (1 è la voce più recente, 2 è quella precedente). Questo non è il numero di corrispondenze o serial. Scopri result > 0. Per il testo utilizzare GetFoundedText(), per la quantità utilizzare LineCount(). Questo BASIC API utilizza l'indice più 1; zero significa nessuna corrispondenza.


## Esempi

### Controlla il messaggio con la distinzione tra maiuscole e minuscole

```vb
# Controlla il messaggio con la distinzione tra maiuscole e minuscole
#
# Cerca un messaggio nel registro locale e salva il record trovato con i relativi campi.
#
# Integer — 0, se non c'è corrispondenza; altrimenti l'indice corrente della riga corrispondente più recente più 1 (1
# - la voce più recente, 2 - la precedente). Questo non è il numero di corrispondenze o serial. Controlla
# result > 0. Per il testo utilizzare GetFoundedText(), per la quantità utilizzare LineCount(). In questo
# BASIC API viene utilizzato l'indice più 1; zero significa nessuna corrispondenza.

SUB Main()
    # pattern=You see è una sottostringa, le maiuscole sono importanti. found=0 significa assenza.
    # Il testo viene copiato dalla voce trovata; l'arrivo di un nuovo messaggio non lo sostituisce.

    VAR found = UO.InJournal('You see')
    IF found > 0 THEN
        VAR text = UO.GetFoundedText()
        UO.Print(text)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- pattern=You see è una sottostringa, le maiuscole sono importanti. found=0 significa assenza.
- Il testo viene copiato dalla voce trovata; l'arrivo di un nuovo messaggio non lo sostituisce.

### Le selezioni multiple non fanno distinzione tra maiuscole e minuscole

```vb
# Le selezioni multiple non fanno distinzione tra maiuscole e minuscole
#
# Cerca un messaggio nel registro locale e salva il record trovato con i relativi campi.
#
# Integer — 0, se non c'è corrispondenza; altrimenti l'indice corrente della riga corrispondente più recente più 1 (1
# - la voce più recente, 2 - la precedente). Questo non è il numero di corrispondenze o serial. Controlla
# result > 0. Per il testo utilizzare GetFoundedText(), per la quantità utilizzare LineCount(). In questo
# BASIC API viene utilizzato l'indice più 1; zero significa nessuna corrispondenza.

SUB Main()
    # Il secondo argomento -1 rimuove il limite di riga e disabilita la distinzione tra maiuscole e minuscole.
    # outcome=0 per success, 1 per failed; questo è il numero dell'alternativa, non lo ID dell'oratore.

    VAR found = UO.InJournal('success|failed', -1)
    IF found > 0 THEN
        VAR outcome = UO.GetFoundedTextID()
        UO.Print('Alternative: ' + STR(outcome))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il secondo argomento -1 rimuove il limite di riga e disabilita la distinzione tra maiuscole e minuscole.
- outcome=0 per success, 1 per failed; questo è il numero dell'alternativa, non lo ID dell'oratore.

### Controlla solo le ultime venti righe

```vb
# Controlla solo le ultime venti righe
#
# Cerca un messaggio nel registro locale e salva il record trovato con i relativi campi.
#
# Integer — 0, se non c'è corrispondenza; altrimenti l'indice corrente della riga corrispondente più recente più 1 (1
# - la voce più recente, 2 - la precedente). Questo non è il numero di corrispondenze o serial. Controlla
# result > 0. Per il testo utilizzare GetFoundedText(), per la quantità utilizzare LineCount(). In questo
# BASIC API viene utilizzato l'indice più 1; zero significa nessuna corrispondenza.

SUB Main()
    # 20 - linee massime da controllare, le maiuscole sono importanti. matches - numero di linee adatte in
    # zona controllata.
    # found contiene la posizione più 1, non matches. È anche possibile registrare il testo diagnostico
    # rifornire la rivista.

    VAR found = UO.InJournal('bank', 20)
    VAR matches = UO.LineCount()
    UO.Print('Matches: ' + STR(matches))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 20 - linee massime da controllare, le maiuscole sono importanti. matches è il numero di righe corrispondenti nell'area selezionata.
- found contiene la posizione più 1, non matches. Anche la scrittura di testo diagnostico può essere aggiunto al registro.

### Tutte le opzioni avanzate

```vb
# Tutte le opzioni avanzate
#
# Cerca un messaggio nel registro locale e salva il record trovato con i relativi campi.
#
# Integer — 0, se non c'è corrispondenza; altrimenti l'indice corrente della riga corrispondente più recente più 1 (1
# - la voce più recente, 2 - la precedente). Questo non è il numero di corrispondenze o serial. Controlla
# result > 0. Per il testo utilizzare GetFoundedText(), per la quantità utilizzare LineCount(). In questo
# BASIC API viene utilizzato l'indice più 1; zero significa nessuna corrispondenza.

SUB Main()
    # serial=0x00001234 - esempio dell'autore, color=0x0044 - hue. Sostituisci con valori reali.
    # started/endTime - tacche dei millisecondi.
    # TRUE ferma la ricerca alla prima riga; FALSE non fa distinzione tra maiuscole e minuscole. In attesa di 350 ms
    # separatamente, lo stesso InJournal non aspetta.

    VAR started = Now()
    UO.Wait(350)
    VAR found = UO.InJournal('hello', 0x00001234, 0x0044, started, Now(), TRUE, FALSE)
    IF found > 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- serial=0x00001234 - esempio dell'autore, color=0x0044 - hue. Sostituisci con valori reali. started/endTime - simboli dei millisecondi.
- TRUE ferma la ricerca alla prima riga; FALSE non fa distinzione tra maiuscole e minuscole. 350 attende ms separatamente, InJournal non attende se stesso.

### Filtra solo per ora

```vb
# Filtra solo per ora
#
# Cerca un messaggio nel registro locale e salva il record trovato con i relativi campi.
#
# Integer — 0, se non c'è corrispondenza; altrimenti l'indice corrente della riga corrispondente più recente più 1 (1
# - la voce più recente, 2 - la precedente). Questo non è il numero di corrispondenze o serial. Controlla
# result > 0. Per il testo utilizzare GetFoundedText(), per la quantità utilizzare LineCount(). In questo
# BASIC API viene utilizzato l'indice più 1; zero significa nessuna corrispondenza.

SUB Main()
    # serial=-1 e color=-1 disabilitano entrambi i filtri. Due marcatori limitano il tempo.
    # newestOnly e caseSensitive sono omessi: FALSE e FALSE. Senza una corrispondenza, viene restituito 0.

    VAR started = Now()
    UO.Wait(100)
    VAR found = UO.InJournal('notice', -1, -1, started, Now())
    IF found = 0 THEN
        UO.Print('No matching message')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- serial=-1 e color=-1 disabilitano entrambi i filtri. Due marcatori limitano il tempo.
- newestOnly e caseSensitive sono omessi: FALSE e FALSE. Senza una corrispondenza, viene restituito 0.

---

[ru](API-UO-InJournal) · [en](API-UO-InJournal-en) · [uk](API-UO-InJournal-uk) · [de](API-UO-InJournal-de) · [fr](API-UO-InJournal-fr) · [it](API-UO-InJournal-it) · [es](API-UO-InJournal-es) · [zh-tw](API-UO-InJournal-zh-tw) · [ja](API-UO-InJournal-ja) · [ko](API-UO-InJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
