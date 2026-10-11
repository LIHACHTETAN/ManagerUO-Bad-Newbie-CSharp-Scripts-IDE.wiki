[Українська](API-UO-ProxyPort) · [Русский](RU-API-UO-ProxyPort) · [English](EN-API-UO-ProxyPort) · [Deutsch](DE-API-UO-ProxyPort) · [Français](FR-API-UO-ProxyPort) · [Italiano](IT-API-UO-ProxyPort) · [Español](ES-API-UO-ProxyPort) · [繁體中文](ZH-TW-API-UO-ProxyPort) · [日本語](JA-API-UO-ProxyPort) · [한국어](KO-API-UO-ProxyPort)

# UO.ProxyPort

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.ProxyPort();
```

Legge la porta proxy del profilo corrente per verificare la coppia indirizzo/porta.

## Parametri

Non ci sono parametri.

## Valore restituito

int: porta proxy configurata in 1..65535; 0 per collegamento diretto. Questa non è una porta del server di gioco.

## Comportamento

- Non ci sono parametri. Legge le impostazioni del proprietario di questa sessione, anche senza connessione. Non abilita né disabilita il proxy, non accede allo stesso, non si riconnette né rivela la password. Un normale Full senza proxy gestito restituisce valori di connessione diretta. Per applicare le modifiche alla connessione, modificare il profilo e riavviarne la sessione. Il profilo viene utilizzato sia per l'accesso che per la connessione di gioco.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. UO.ProxyPort - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Main ripristina l'impostazione corrente. Per proxy.example.invalid:1080 l'indirizzo è "proxy.example.invalid", porta 1080, UseProxy == 1. Per il collegamento diretto rispettivamente "", 0, 0. Il dominio di esempio è uno stub, non un proxy funzionante.

```csharp
return UO.ProxyPort();
```

### 2. UO.ProxyPort — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- RouteLabel costruisce la firma della rotta configurata: indirizzo:porta o “diretto” per una connessione diretta. Login e password non sono leggibili.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return RouteLabel();
    return null;
}

dynamic RouteLabel()
{
    if (Truth(UO.UseProxy()))
    {
        return UO.ProxyIP() + ":" + Convert.ToString(UO.ProxyPort());
    }

    return "direct";
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. UO.ProxyPort - 3 - classe dello scenario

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
