[Українська](API-UO-ExtChangeProfile) · [Русский](RU-API-UO-ExtChangeProfile) · [English](EN-API-UO-ExtChangeProfile) · [Deutsch](DE-API-UO-ExtChangeProfile) · [Français](FR-API-UO-ExtChangeProfile) · [Italiano](IT-API-UO-ExtChangeProfile) · [Español](ES-API-UO-ExtChangeProfile) · [繁體中文](ZH-TW-API-UO-ExtChangeProfile) · [日本語](JA-API-UO-ExtChangeProfile) · [한국어](KO-API-UO-ExtChangeProfile)

# UO.ExtChangeProfile

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.ExtChangeProfile(object? arg0);
dynamic UO.ExtChangeProfile(object? arg0, object? arg1);
dynamic UO.ExtChangeProfile(object? arg0, object? arg1, object? arg2);
```

Modifica il profilo selezionato per la successiva connessione self-client quando la sessione viene disconnessa.

## Parametri

- `ProfileName` — Nome del profilo/personaggio salvato risolto da TryResolveProfileCharacter per il frammento selezionato. Un nome vuoto/sconosciuto dà -4.
- `ShardName` — Nome del frammento opzionale. Un valore vuoto utilizza CurrentProfile.ServerName, World.ServerName o LastServerName.
- `CharName` - Nome del carattere opzionale. Un valore vuoto utilizza il nome del profilo salvato.

## Valore restituito

int: 0 — la selezione è preparata; -2 — la sessione del manager o la connessione/mondo di gioco è attiva; -3 — viene eseguito più di uno script; -4 - il nome/shard del profilo non è consentito.

## Comportamento

- ChangeProfile passa frammento/carattere vuoto; ExtChangeProfile consente shard e caratteri espliciti. Nella sessione del manager, devi selezionare un'altra sessione in ClassicUO Manager: la sessione di corsa salva il suo profilo.
- In caso di successo, salva e scarica il profilo corrente, modifica LastServerName, salva le impostazioni e assegna il carattere successivo. La connessione stessa non si avvia; Connect viene richiamato separatamente.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Controlla il codice di errore: script diretto

**Parametri e flusso di esecuzione:**

- Utilizza il nome del profilo effettivamente salvato; un codice negativo descrive un guasto.

```csharp
var status = UO.ExtChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

### 2. Nome vuoto - funzione dello script

**Parametri e flusso di esecuzione:**

- Un client autonomo disabilitato senza altre violazioni restituisce -4 per un nome vuoto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = UO.ExtChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

### 3. Connessione dopo la selezione riuscita - classe di script

**Parametri e flusso di esecuzione:**

- Connect viene chiamato solo dopo il codice 0; La risposta del server non è stata ancora confermata.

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
        var status = UO.ExtChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
