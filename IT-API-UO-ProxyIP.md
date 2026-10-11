[Українська](API-UO-ProxyIP) · [Русский](RU-API-UO-ProxyIP) · [English](EN-API-UO-ProxyIP) · [Deutsch](DE-API-UO-ProxyIP) · [Français](FR-API-UO-ProxyIP) · [Italiano](IT-API-UO-ProxyIP) · [Español](ES-API-UO-ProxyIP) · [繁體中文](ZH-TW-API-UO-ProxyIP) · [日本語](JA-API-UO-ProxyIP) · [한국어](KO-API-UO-ProxyIP)

# UO.ProxyIP

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.ProxyIP();
```

Legge l'indirizzo proxy del profilo corrente per verificare il percorso selezionato prima di connettersi.

## Parametri

Non ci sono parametri.

## Valore restituito

string: Il IP o DNS specificato è il nome del proxy. Una stringa vuota per un join diretto. DNS-name non viene convertito in IP qui; Questo non è l'indirizzo del server di gioco.

## Comportamento

- Non ci sono parametri. Legge le impostazioni del proprietario di questa sessione, anche senza connessione. Non abilita né disabilita il proxy, non accede allo stesso, non si riconnette né rivela la password. Un normale Full senza proxy gestito restituisce valori di connessione diretta. Per applicare le modifiche alla connessione, modificare il profilo e riavviarne la sessione. Il profilo viene utilizzato sia per l'accesso che per la connessione di gioco.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. UO.ProxyIP - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Main ripristina l'impostazione corrente. Per proxy.example.invalid:1080 l'indirizzo è "proxy.example.invalid", porta 1080, UseProxy == 1. Per il collegamento diretto rispettivamente "", 0, 0. Il dominio di esempio è uno stub, non un proxy funzionante.

```csharp
return UO.ProxyIP();
```

### 2. UO.ProxyIP — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- L'array contiene due indirizzi risolti con una corrispondenza esatta. Il ciclo confronta il nome configurato solo se UseProxy == 1 e restituisce 1 se c'è una corrispondenza, altrimenti 0. Sostituisci i nomi con i tuoi. Si tratta di un controllo della configurazione, non dell'autenticità del proxy remoto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] allowed = new dynamic[checked((int)(1) + 1)];
    allowed[0] = "proxy.example.invalid";
    allowed[1] = "127.0.0.1";
    if (Truth(UO.UseProxy()))
    {
        var index = 0;
        while (Truth(index < ArrayLength(allowed)))
        {
            if (Truth(UO.ProxyIP() == allowed[index]))
            {
                return 1;
            }

            index = index + 1;
        }
    }

    return 0;
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. UO.ProxyIP - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- RequireRoute riceve indirizzo="proxy.example.invalid", porta=1080. Controlla tutte e tre le impostazioni fino a UO.Connect. Una mancata corrispondenza dà 0 senza connessione. La partita chiede di connettersi e dà 1; Questa è una richiesta, non una conferma di ingresso nel gioco. Sostituire entrambe le spine; UO.Connected controllare separatamente.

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
        return RequireRoute("proxy.example.invalid", 1080);
        return null;
    }

    dynamic RequireRoute(dynamic address, dynamic port)
    {
        if (!(Truth(UO.UseProxy())))
        {
            return 0;
        }

        if (Truth(UO.ProxyIP() != address) || Truth(UO.ProxyPort() != port))
        {
            return 0;
        }

        UO.Connect();
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
