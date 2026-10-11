[Українська](API-UO-Messenger) · [Русский](RU-API-UO-Messenger) · [English](EN-API-UO-Messenger) · [Deutsch](DE-API-UO-Messenger) · [Français](FR-API-UO-Messenger) · [Italiano](IT-API-UO-Messenger) · [Español](ES-API-UO-Messenger) · [繁體中文](ZH-TW-API-UO-Messenger) · [日本語](JA-API-UO-Messenger) · [한국어](KO-API-UO-Messenger)

# UO.Messenger

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.Messenger(object? arg0);
```

Crea un oggetto per le notifiche di testo e la ricezione di messaggi Telegram, Discord o Viber. Ad esempio, lo script potrebbe segnalare la fine della raccolta delle risorse o verificare una richiesta di interruzione da parte di un utente prespecificato. La creazione di un oggetto non connette ancora il bot e non invia nulla.

## Parametri

- `provider` - string: "telegramma", "discord" o "viber"; il caso non è importante Altri valori causano un errore.

## Valore restituito

Oggetto Messenger. Questo non è bool e non ID. ID messaggi, mittenti e chat in questo oggetto sono sempre string: confrontali con stringhe, non convertire tramite Convert.ToInt32/Convert.ToDouble.

## Comportamento

- `Provider() → string`; `Connected() → 1/0` (true/false): Venditore ed esito dell'ultimo controllo autorizzativo. Connected non garantisce la disponibilità di Internet in questo momento.
- `Connect(token) → null`: controlla il token del bot; `ConnectFromFile(path) → null`: legge il token UTF-8 dal file fino a 1024 byte. Il percorso relativo viene calcolato dalla cartella dello script corrente. La riconnessione richiede Disconnect. Gli errori possono essere rilevati da Try/Catch.
- `Disconnect() → null`: interrompe la ricezione locale, cancella token e cursori; l'oggetto può essere nuovamente collegato. `Dispose() → null`: chiude completamente l'oggetto.
- `SendMessage(text, recipient) → string`: ID messaggio ricevuto. Parametri: chat di testo e stringhe ID Telegram, canale ID Discord o abbonato ID Viber. Limiti di lunghezza: 4096/2000/7000 rispettivamente; anche Viber JSON ≤30000 byte. Il testo vuoto è vietato. Discord non crea menzioni di tutti/ruoli.
- `WatchChannel(channelId) → null`: Discord, ricorda l'ultimo messaggio corrente e legge solo quelli successivi. `WatchChannel(channelId, afterMessageId) → null`: inizia dopo la stringa data ID; "0" include la cronologia. Fino a 32 canali per oggetto.
- `Receive(timeoutSeconds) → Array`; `Receive()`: 0 timeout. Intervallo 0..20 secondi; un array vuoto significa che non ci sono messaggi di testo disponibili. Telegram utilizza il polling long, Discord interroga i canali selezionati, Viber legge la coda del webhook. La richiesta di rete può richiedere fino a 30 secondi.
- Ciascuno MessengerMessage: `Id()`, `SenderId()`, `SenderName()`, `ChatId()`, `Text()` → string. Un post di Telegram da un canale potrebbe non avere SenderId. Gli allegati, gli eventi non testuali e i messaggi Discord dei bot non verranno restituiti.
- `RetryAfter() → int`: quanti secondi attendere dopo aver limitato il servizio. Prima della scadenza di questo periodo, le nuove richieste HTTP non vengono eseguite. L'invio dopo un errore non viene ripetuto automaticamente: il server potrebbe aver già ricevuto il messaggio.
- `StartReceiver(localPort, publicHttpsUrl) → int`: solo Viber; port 1..65535, restituisce la porta locale occupata. L'indirizzo pubblico HTTPS deve terminare con /viber/ e inoltrare POST a 127.0.0.1:port/viber/ con il corpo originale e l'intestazione della firma in anticipo. Il metodo registra un webhook con Viber.
- Hai bisogno di un token bot, non di una password per un account personale. Telegram con un webhook esistente viene rifiutato senza rimuoverlo. Discord richiede permessi di lettura/invio del canale e MESSAGE_CONTENT per il testo accessibile; Viber invia agli utenti iscritti.
- Receive salva il cursore solo dopo aver analizzato l'intero stack. Telegram/Discord restituisce fino a 100 voci per richiesta; richiamare nuovamente la ricezione per i pacchetti successivi. Discord senza il secondo argomento WatchChannel salta la vecchia storia.
- Viber controlla HMAC-SHA256 del corpo di origine. Coda - I messaggi 100, ripetuti ID vengono memorizzati per le ultime consegne 2048; l'overflow dà HTTP 503 per riprovare da parte del servizio. Hai bisogno di un proxy HTTPS con Content-Length; le richieste in blocchi sull'input locale vengono rifiutate.
- Il token non viene registrato nel profilo Connect, nel testo dell'errore o nella cronologia degli argomenti. Utilizzare ConnectFromFile per evitare di memorizzarlo in variabili di script visibili al debugger. Non pubblicare file token.
- Creare un oggetto all'interno di una procedura. Non più di 32 contemporaneamente; Using/Dispose lo libera prima. Quando uno script viene completato, fallisce o si interrompe, tutti i suoi oggetti messenger vengono chiusi. La chiusura del ricevitore Viber non elimina il webhook dal servizio.
- Questa è un'interfaccia testuale: non esegue il testo ricevuto come codice e non collega account di gioco. Le condizioni per fidarsi del mittente sono impostate dallo script stesso.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Telegram: notifica al termine dei lavori - script diretto

**Parametri e flusso di esecuzione:**

- Posiziona telegram-token.txt accanto allo script, sostituisci 12345678 con la tua chat ID. L'esempio invia una notifica e restituisce la stringa ID; la ricezione di una risposta dal server non conferma la lettura umana.
- Hai bisogno delle tue impostazioni del bot. Gli esempi vengono testati con risposte ai test locali; non sono stati inviati a utenti reali.

```csharp
var bot = UO.Messenger("telegram");
using (var resource = bot)
{
    bot.ConnectFromFile("telegram-token.txt");
    var messageId = bot.SendMessage("Harvest finished", "12345678");
    return messageId;
}
```

### 2. Discord: richiesta di interruzione da parte dell'utente selezionato - Funzione script

**Parametri e flusso di esecuzione:**

- Inserisci il tuo canale e ID mittente consentito. true significa che questo controllo ha ricevuto da lui il testo stop; l'esempio in sé non ferma il movimento. Questo risultato può essere utilizzato nella propria condizione di ciclo di lavoro.
- Hai bisogno delle tue impostazioni del bot. Gli esempi vengono testati con risposte ai test locali; non sono stati inviati a utenti reali.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bot = UO.Messenger("discord");
    using (var resource = bot)
    {
        bot.ConnectFromFile("discord-token.txt");
        bot.WatchChannel("123456789012345678");
        var messages = bot.Receive(5);
        foreach (var message in messages)
        {
            if (Truth(message.SenderId() == "987654321098765432") && Truth(Convert.ToString(TrimText(message.Text())) == "stop"))
            {
                return true;
            }
        }

        return false;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

### 3. Carica le impostazioni del ricevitore dal file JSON - classe script

**Parametri e flusso di esecuzione:**

- System.Text.Json legge la porta locale/publicUrl. Il token viene archiviato in un file locale separato; gli invii effettivi non vengono eseguiti da questo esempio. È selezionato Trusted SenderId, non testo in entrata arbitrario.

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
        var settingsDocument = System.Text.Json.JsonDocument.Parse(System.IO.File.ReadAllText("viber-settings.json"));
        using (settingsDocument)
        {
            var settings = settingsDocument.RootElement;
            var bot = UO.Messenger("viber");
            using (var resource = bot)
            {
                bot.ConnectFromFile("viber-token.txt");
                bot.StartReceiver(settings.GetProperty("port").GetInt32(), settings.GetProperty("publicUrl").GetString());
                var messages = bot.Receive(5);
                foreach (var message in messages)
                {
                    if (Truth(message.SenderId() == "trusted-subscriber-id"))
                    {
                        return message.Text();
                    }
                }

                return "";
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
