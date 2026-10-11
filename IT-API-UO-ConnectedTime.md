[Українська](API-UO-ConnectedTime) · [Русский](RU-API-UO-ConnectedTime) · [English](EN-API-UO-ConnectedTime) · [Deutsch](DE-API-UO-ConnectedTime) · [Français](FR-API-UO-ConnectedTime) · [Italiano](IT-API-UO-ConnectedTime) · [Español](ES-API-UO-ConnectedTime) · [繁體中文](ZH-TW-API-UO-ConnectedTime) · [日本語](JA-API-UO-ConnectedTime) · [한국어](KO-API-UO-ConnectedTime)

# UO.ConnectedTime

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.ConnectedTime();
```

Restituisce il timbro del calendario dell'ultimo ingresso riuscito del personaggio nel mondo. Ti aiuta a capire se la connessione è cambiata durante l'attesa o la pausa prima di continuare la stessa attività.

## Parametri

Non ci sono parametri.

## Valore restituito

double: numero di giorni da 1899-12-30, parte frazionaria - ora del giorno (OLE Data di automazione). 0 significa che questo proprietario della sessione non è ancora entrato nel mondo. Dopo la disconnessione viene mantenuto l'ultimo contrassegno immesso. Non si tratta di un bool o di una durata in secondi.

## Comportamento

- Non ci sono argomenti. La cronologia è comune per gli script dello stesso proprietario della sessione: avvio ritardato, pausa e chiusura IDE non cambiano i contrassegni. Un nuovo processo di sessione inizia una nuova storia; non è un registro di tutte le connessioni.
- Un tentativo di accesso fallito senza che il personaggio appaia nel mondo non è considerato un accesso riuscito. I controlli offline ripetuti non modificano l'orario di spegnimento. Per lo stato corrente, utilizzare UO.Connected() anziché una data diversa da zero.
- Gli orologi vengono presi dall'orologio locale del computer. La differenza moltiplicata per 86400 dà i secondi di calendario; La modifica dell'orologio/fuso orario potrebbe distorcere i risultati. Per i timeout, utilizzare monotonico Timer(). Le singole chiamate non formano un'istantanea atomica; lo stesso segno non è una connessione ID univoca.
- UO.Wait impiega millisecondi. La pausa automatica quando si perde la connessione e la pausa manuale ritardano l'esecuzione degli esempi: il controllo del timeout continuerà solo dopo la rimozione della pausa. Questi comandi non riattivano la pausa e non abilitano la riconnessione automatica.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Richiedi il primo input: script diretto

**Parametri e flusso di esecuzione:**

- 0 controlla l'assenza di input in questo particolare processo. Connect utilizza il profilo salvato e richiede solo il login. Questo esempio non ripristina intenzionalmente una connessione già terminata.
- UO.Wait impiega millisecondi. La pausa automatica quando si perde la connessione e la pausa manuale ritardano l'esecuzione degli esempi: il controllo del timeout continuerà solo dopo la rimozione della pausa. Questi comandi non riattivano la pausa e non abilitano la riconnessione automatica.

```csharp
if (Truth(UO.ConnectedTime() == 0))
{
    UO.Connect();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Reimposta il target previsto dopo il nuovo accesso - funzione script

**Parametri e flusso di esecuzione:**

- 30.0 — monitoraggio del budget in pochi secondi Timer; 250 — intervallo UO.Wait in ms. Dopo aver modificato il contrassegno di immissione, CancelWaitTarget cancella il target differito precedente. Se non c'è nessun nuovo input, il ciclo termina senza questa azione.
- UO.Wait impiega millisecondi. La pausa automatica quando si perde la connessione e la pausa manuale ritardano l'esecuzione degli esempi: il controllo del timeout continuerà solo dopo la rimozione della pausa. Questi comandi non riattivano la pausa e non abilitano la riconnessione automatica.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var login = UO.ConnectedTime();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 30.0))
    {
        if (Truth(UO.Connected()) && Truth(UO.ConnectedTime() != login))
        {
            UO.CancelWaitTarget();
            return null;
        }

        await Delay(250);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Testare la connessione prima di continuare - Classe di script

**Parametri e flusso di esecuzione:**

- SameConnection(login) restituisce bool. Salviamo il contrassegno, aspettiamo 500 ms, quindi vietiamo la continuazione se non c'è connessione o se l'ingresso cambia. Si tratta di un nuovo test e non di una garanzia della futura disponibilità del server.
- UO.Wait impiega millisecondi. La pausa automatica quando si perde la connessione e la pausa manuale ritardano l'esecuzione degli esempi: il controllo del timeout continuerà solo dopo la rimozione della pausa. Questi comandi non riattivano la pausa e non abilitano la riconnessione automatica.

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
        var login = UO.ConnectedTime();
        await Delay(500);
        if (!(Truth(SameConnection(login))))
        {
            return null;
        }

        UO.AddToSystemJournal("Same connection; continue this batch");
        return null;
    }

    dynamic SameConnection(dynamic login)
    {
        return Truth(login != 0) && Truth(UO.Connected()) && Truth(UO.ConnectedTime() == login);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
