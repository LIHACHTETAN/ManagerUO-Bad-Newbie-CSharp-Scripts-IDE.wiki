[Українська](API-UO-InJournalBetweenTimes) · [Русский](RU-API-UO-InJournalBetweenTimes) · [English](EN-API-UO-InJournalBetweenTimes) · [Deutsch](DE-API-UO-InJournalBetweenTimes) · [Français](FR-API-UO-InJournalBetweenTimes) · [Italiano](IT-API-UO-InJournalBetweenTimes) · [Español](ES-API-UO-InJournalBetweenTimes) · [繁體中文](ZH-TW-API-UO-InJournalBetweenTimes) · [日本語](JA-API-UO-InJournalBetweenTimes) · [한국어](KO-API-UO-InJournalBetweenTimes)

# UO.InJournalBetweenTimes

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.InJournalBetweenTimes(object? arg0, object? arg1);
int UO.InJournalBetweenTimes(object? arg0, object? arg1, object? arg2);
int UO.InJournalBetweenTimes(object? arg0, object? arg1, object? arg2, object? arg3);
```

Cerca una stringa tra due timestamp di esecuzione e memorizza la voce corrispondente più recente.

## Parametri

- `pattern` — La sottostringa cercata o diverse alternative tramite |, ad esempio successo|non riuscita. Gli spazi ai bordi di ciascuna alternativa vengono rimossi, le alternative vuote vengono saltate. Questo è testo semplice, non un'espressione regolare. Utilizza un modello non vuoto.
- `text` — La sottostringa cercata o diverse alternative tramite |, ad esempio successo|non riuscita. Gli spazi ai bordi di ciascuna alternativa vengono rimossi, le alternative vuote vengono saltate. Questo è testo semplice, non un'espressione regolare. Utilizza un modello non vuoto.
- `startTime` — Etichetta obbligatoria Now(): int millisecondi dall'inizio del runtime. 0 - inizio dell'esecuzione. Questa non è l'età del record o la data frazionaria LineTime.
- `endTime` - Etichetta finale opzionale Now(). Se omesso o non positivo, viene utilizzata l'ora corrente. I confini positivi possono essere trasmessi in ordine inverso; il confine futuro è limitato all'ora corrente.
- `limit` - Quarto argomento opzionale: -1 - nessun limite e senza distinzione tra maiuscole e minuscole; numero positivo: numero massimo di righe nell'intervallo, con distinzione tra maiuscole e minuscole; 0 e valori negativi tranne -1 - non controllano le stringhe.
- `maxLinesOrIgnoreCase` — Un altro nome per il quarto argomento da limitare nella registrazione compatibile: -1 disabilita il limite e la distinzione tra maiuscole e minuscole, altrimenti limite di riga non negativo.

## Valore restituito
int: 0 – non esiste una linea adatta; un numero positivo è la posizione della voce corrispondente più recente, contando dalla fine dell'intero registro, iniziando con 1. Questo non è il numero di corrispondenze o il numero di alternative al modello. Per l'indice zero utilizzare LineIndex/GetFoundedTextIndex, per il numero di corrispondenze utilizzare LineCount, per il numero alternativo utilizzare GetFoundedTextID. Nuovi messaggi successivi potrebbero modificare l'indice, ma i campi salvati del record selezionato rimangono disponibili.

## Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salva il testo e i campi di una singola voce nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- Nei moduli con due o tre argomenti, viene fatta distinzione tra maiuscole e minuscole. I confini sono inclusi. Il calcolo dell'intervallo non mette in pausa lo script.
- Qui, passa intere etichette a Now(). LineTime restituisce un'altra unità. Directory primaria: .

Now() fornisce l'host dell'esecuzione corrente: si tratta di un numero intero di millisecondi dello stesso orologio nativo utilizzato dal log. Non sostituirlo con Environment.TickCount, ora Unix o il tuo cronometro: l'origine sarà diversa. In un normale programma .cs/.csproj, chiama context.Now() sul CSharpScriptGlobals passato.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Controlla i messaggi dopo l'azione: script diretto

**Parametri e flusso di esecuzione:**

- avviato viene salvato fino al UseSkill. endTime omesso - fino all'ora corrente; hidden è un esempio di testo lato server.
- Si tiene conto del caso. Il messaggio non dimostra lo stato attuale; UO.Hidden() legge lo stato del personaggio.

```csharp
var started = Now();
UO.UseSkill("Hiding");
UO.Wait(500);
if (Truth(UO.InJournalBetweenTimes("hidden", started) > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Intervallo fisso dall'inizio - funzione script

**Parametri e flusso di esecuzione:**

- startTime=0 — inizio dell'esecuzione; terminato: etichetta finale salvata in millisecondi.
- I nuovi messaggi dopo la fine non sono inclusi. Anche i vecchi record prima del runtime sono fuori dall'intervallo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ended = Now();
    var found = UO.InJournalBetweenTimes("notice", 0, ended);
    UO.Print("Search result: " + Convert.ToString(found));
    return null;
}
```

### 3. Alternative all'intervallo e senza distinzione tra maiuscole e minuscole - Classe di script

**Parametri e flusso di esecuzione:**

- L'ultimo -1 rimuove il limite di linea e disabilita maiuscole e minuscole. Il terzo argomento è l'etichetta finale, non il ritardo.
- Risultato ID: 0 per successo, 1 per fallito. È richiesto il controllo trovato > 0.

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
        var started = Now();
        UO.Wait(350);
        var found = UO.InJournalBetweenTimes("success|failed", started, Now(), -1);
        if (Truth(found > 0))
        {
            UO.Print(Convert.ToString(UO.GetFoundedTextID()));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
