[Українська](API-UO-InJournal) · [Русский](RU-API-UO-InJournal) · [English](EN-API-UO-InJournal) · [Deutsch](DE-API-UO-InJournal) · [Français](FR-API-UO-InJournal) · [Italiano](IT-API-UO-InJournal) · [Español](ES-API-UO-InJournal) · [繁體中文](ZH-TW-API-UO-InJournal) · [日本語](JA-API-UO-InJournal) · [한국어](KO-API-UO-InJournal)

# UO.InJournal

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.InJournal(object? arg0);
int UO.InJournal(object? arg0, object? arg1);
int UO.InJournal(object? arg0, object? arg1, object? arg2);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Cerca un messaggio nel registro locale e salva il record trovato con i relativi campi.

## Parametri

- `pattern` — La sottostringa cercata o diverse alternative tramite |, ad esempio successo|non riuscita. Gli spazi ai bordi di ciascuna alternativa vengono rimossi, le alternative vuote vengono saltate. Questo è testo semplice, non un'espressione regolare. Utilizza un modello non vuoto.
- `Convert.ToString` — La sottostringa cercata o diverse alternative tramite |, ad esempio successo|non riuscita. Gli spazi ai bordi di ciascuna alternativa vengono rimossi, le alternative vuote vengono saltate. Questo è testo semplice, non un'espressione regolare. Utilizza un modello non vuoto.
- `maxLinesOrIgnoreCase` — Solo la forma di due argomenti: -1 — l'intero registro disponibile, senza distinzione tra maiuscole e minuscole; 0 - non spuntare nessuna riga; numero positivo: seleziona non più di questo numero di ultime righe, con distinzione tra maiuscole e minuscole. Altri valori negativi sono limitati a 0.
- `serial` — Il terzo e i successivi argomenti includono la forma estesa. Il secondo argomento di questa forma è il numerico serial dell'autore del messaggio, non graphic/type. -1 disabilita il filtro; 0 seleziona serial=0. Anche una stringa esadecimale contenente un numero viene convertita in un numero; il nome alias dell'oggetto non è consentito qui.
- `color` — Il terzo argomento della forma estesa è numerico UO hue; -1 o 0xFFFF disabilita il filtro. 0 seleziona hue=0. Questo non è RGB.
- `startTime` - Etichetta iniziale opzionale Now(), int in millisecondi. Dato un endTime positivo, il valore startTime=0 indica l'inizio dell'esecuzione. Se entrambi i contrassegni sono mancanti/non positivi, non è presente alcun filtro temporale.
- `endTime` — Etichetta finale opzionale Now(), int in millisecondi. Assente o 0 - ora corrente. L'ordine dei confini positivi non è significativo. L'etichetta futura è limitata all'ora corrente.
- `newestOnly` - Opzionale bool, predefinito false. true interrompe la ricerca dopo la prima corrispondenza; LineCount poi 0 o 1. false conta tutte le righe corrispondenti, scegliendo comunque quella più recente.
- `caseSensitive` — Forma estesa bool opzionale, predefinita false. true fa distinzione tra maiuscole e minuscole. Un modulo solo modello, invece, fa sempre distinzione tra maiuscole e minuscole.

## Valore restituito
int: 0 – non esiste una linea adatta; un numero positivo è la posizione della voce corrispondente più recente, contando dalla fine dell'intero registro, iniziando con 1. Questo non è il numero di corrispondenze o il numero di alternative al modello. Per l'indice zero utilizzare LineIndex/GetFoundedTextIndex, per il numero di corrispondenze utilizzare LineCount, per il numero alternativo utilizzare GetFoundedTextID. Nuovi messaggi successivi potrebbero modificare l'indice, ma i campi salvati del record selezionato rimangono disponibili.

## Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salva il testo e i campi di una singola voce nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- La ricerca non prevede nuovo testo. Il modello vuoto nell'attuale InJournal corrisponde a qualsiasi stringa, ma non fornisce ID un'alternativa; per verificare la presenza di stringhe, utilizzare HighJournal/LowJournal.
- La forma a due argomenti specifica il limite/caso, non serial. Per serial è obbligatorio passare anche il colore. Un argomento SetJournalLine può limitare l'area di ricerca.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Now() fornisce l'host dell'esecuzione corrente: si tratta di un numero intero di millisecondi dello stesso orologio nativo utilizzato dal log. Non sostituirlo con Environment.TickCount, ora Unix o il tuo cronometro: l'origine sarà diversa. In un normale programma .cs/.csproj, chiama context.Now() sul CSharpScriptGlobals passato.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Controlla la distinzione tra maiuscole e minuscole del messaggio: script diretto

**Parametri e flusso di esecuzione:**

- pattern=Vedi è una sottostringa, le maiuscole sono importanti. trovato=0 significa assente.
- Il testo viene copiato dalla voce trovata; l'arrivo di un nuovo messaggio non lo sostituisce.

```csharp
var found = UO.InJournal("You see");
if (Truth(found > 0))
{
    var text = UO.GetFoundedText();
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Le selezioni multiple non fanno distinzione tra maiuscole e minuscole: funzione script

**Parametri e flusso di esecuzione:**

- Il secondo argomento -1 rimuove il limite di riga e disabilita la distinzione tra maiuscole e minuscole.
- risultato=0 per successo, 1 per fallito; questo è il numero dell'alternativa, non quello dell'oratore ID.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.InJournal("success|failed", -1);
    if (Truth(found > 0))
    {
        var outcome = UO.GetFoundedTextID();
        UO.Print("Alternative: " + Convert.ToString(outcome));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Controlla solo le ultime venti righe - classe script

**Parametri e flusso di esecuzione:**

- 20 - linee massime da controllare, le maiuscole sono importanti. corrispondenze: il numero di righe corrispondenti nell'area selezionata.
- trovato contiene la posizione più 1, non corrispondenze. Anche la scrittura di testo diagnostico può essere aggiunto al registro.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var found = UO.InJournal("bank", 20);
        var matches = UO.LineCount();
        UO.Print("Matches: " + Convert.ToString(matches));
        return null;
    }
}
```

### 4. Tutte le opzioni avanzate: script diretto

**Parametri e flusso di esecuzione:**

- serial=0x00001234 — esempio dell'autore, colore=0x0044 — hue. Sostituisci con valori reali. iniziato/endTime — contrassegni dei millisecondi.
- true interrompe la ricerca alla prima riga; false non fa distinzione tra maiuscole e minuscole. In attesa di 350 ms separatamente, InJournal non attende da solo.

```csharp
var started = Now();
UO.Wait(350);
var found = UO.InJournal("hello", 0x00001234, 0x0044, started, Now(), true, false);
if (Truth(found > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 5. Filtra solo per ora - funzione script

**Parametri e flusso di esecuzione:**

- serial=-1 e color=-1 disabilitano entrambi i filtri. Due marcatori limitano il tempo.
- newestOnly e caseSensitive vengono omessi: false e false. Senza corrispondenza, viene restituito 0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var started = Now();
    UO.Wait(100);
    var found = UO.InJournal("notice", -1, -1, started, Now());
    if (Truth(found == 0))
    {
        UO.Print("No matching message");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
