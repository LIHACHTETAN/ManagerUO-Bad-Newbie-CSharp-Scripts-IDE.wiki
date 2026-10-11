[Українська](API-UO-HTTP_Post) · [Русский](RU-API-UO-HTTP_Post) · [English](EN-API-UO-HTTP_Post) · [Deutsch](DE-API-UO-HTTP_Post) · [Français](FR-API-UO-HTTP_Post) · [Italiano](IT-API-UO-HTTP_Post) · [Español](ES-API-UO-HTTP_Post) · [繁體中文](ZH-TW-API-UO-HTTP_Post) · [日本語](JA-API-UO-HTTP_Post) · [한국어](KO-API-UO-HTTP_Post)

# UO.HTTP_Post

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.HTTP_Post(object? arg0, object? arg1);
```

Invia un testo al suo servizio HTTP utilizzando il metodo POST e restituisce il testo di risposta. Ad esempio, uno script può segnalare una fermata del percorso. Questo non è un comando Telegram/Discord già pronto: il loro protocollo, l'autorizzazione e il formato della richiesta richiedono un supporto separato.

## Parametri

- `URL` - Obbligatorio string: indirizzo completo http:// oppure https://. Sostituisci example.com con l'indirizzo del tuo servizio. Per questa richiesta non sono necessari il gioco e il server di gioco; Viene utilizzata la normale connessione di rete del processo e non il profilo proxy del gioco.
- `PostData` — Obbligatorio string con corpo della richiesta. Inviato da UTF-8 con tipo di contenuto: text/plain; set di caratteri=utf-8. Non è prevista la codifica automatica dei moduli e il passaggio ad application/json. System.Text.Json.JsonSerializer.Serialize genera solo testo: il server di esempio dovrebbe accettare JSON esattamente come text/plain. Non è possibile configurare intestazioni personalizzate utilizzando questi comandi.

## Valore restituito

string — testo della risposta; è accessibile anche tramite HTTP_Body(). Questo non è bool e non è il codice HTTP. Una stringa vuota non indica un errore, ma una stringa non vuota non indica il successo dell'operazione sul server.

## Comportamento

- L'ultima risposta viene archiviata solo nel runtime corrente dello script. Il successivo GET/POST di questo runtime lo sostituisce; altri script eseguiti contemporaneamente non lo modificano. La risposta non viene salvata nel profilo. Se ne hai bisogno dopo la richiesta successiva, copia in anticipo il corpo e le intestazioni nelle variabili.
- GET/POST attende una risposta nel thread dello script in esecuzione. Il tempo totale per la richiesta e la lettura del corpo è di 20 secondi. L'arresto dello script annulla l'attesa; HTTP_Body/HTTP_Header non aspettarti nulla. L'intero corpo viene caricato in memoria anche quando viene trasferito FileStream; Non si tratta di un download in streaming di file di grandi dimensioni.
- Il testo viene decodificato in base al set di caratteri della risposta, in assenza/codifica sconosciuta - UTF-8. Vengono lette anche le risposte HTTP 4xx/5xx. Quando si verifica un errore di rete o un timeout, il client scrive un errore, il corpo e le intestazioni diventano vuoti; Try/Catch non sostituisce il controllo della risposta prevista. La cancellazione dello script si estende ulteriormente. Un errore di scrittura del file locale o di argomento non valido può essere rilevato da Try/Catch.
- POST aggiorna il corpo e le intestazioni e restituisce lo stesso corpo come stringa. Non ripetere POST automaticamente solo perché la risposta è vuota: il server potrebbe aver già eseguito l'azione. Il controllo accettato/stato negli esempi è un accordo con il tuo servizio, non un segno incorporato di HTTP-successo.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Controlla la risposta concordata del servizio - script diretto

**Parametri e flusso di esecuzione:**

- Il servizio accetta il testo Itinerario interrotto e, previo accordo, risponde con accettato. Main restituisce true solo con questo testo; Questo è un controllo del protocollo del tuo servizio, non un controllo del codice HTTP.
- Gli indirizzi example.com sono illustrativi e non forniscono tale servizio. Sostituiscili con i tuoi; l'esecuzione dell'esempio crea una vera query HTTP. L'esempio non esegue azioni di gioco.

```csharp
var reply = UO.HTTP_Post("https://example.com/C#-event", "Route stopped");
return Truth(TrimText(reply) == "accepted");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

### 2. Invia risposta JSON serializzata e analizza la risposta JSON - funzione script

**Parametri e flusso di esecuzione:**

- System.Text.Json.JsonSerializer evita le stringhe del dizionario. Il valore dello stato viene letto dopo aver controllato JSON; Sostituisci l'indirizzo demo con il tuo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var report = new Dictionary<string, string>
    {
        ["event"] = "route-stopped",
        ["text"] = "line one\nline two"
    };
    string payload = System.Text.Json.JsonSerializer.Serialize(report);
    string reply = Convert.ToString(UO.HTTP_Post("https://example.com/csharp-report", payload)) ?? "";
    try
    {
        using (var document = System.Text.Json.JsonDocument.Parse(reply))
        {
            return document.RootElement.TryGetProperty("status", out var value) ? value.GetString() : "unknown";
        }
    }
    catch (System.Text.Json.JsonException)
    {
        return "invalid response";
    }

    return null;
}
```

### 3. Salva la risposta fino alla richiesta successiva: classe di script

**Parametri e flusso di esecuzione:**

- firstReply e firstHeaders memorizzano la risposta POST. Il successivo GET sostituisce i buffer interni, ma le variabili locali contengono ancora la prima risposta.
- Gli indirizzi example.com sono illustrativi e non forniscono tale servizio. Sostituiscili con i tuoi; l'esecuzione dell'esempio crea una vera query HTTP. L'esempio non esegue azioni di gioco.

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
        var firstReply = UO.HTTP_Post("https://example.com/C#-event", "Route stopped");
        var firstHeaders = UO.HTTP_Header();
        UO.HTTP_Get("https://example.com/C#-status");
        return firstReply + "|" + firstHeaders;
        return null;
    }
}
```
