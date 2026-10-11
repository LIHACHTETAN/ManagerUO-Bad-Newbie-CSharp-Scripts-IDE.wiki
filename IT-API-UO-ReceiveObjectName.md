[Українська](API-UO-ReceiveObjectName) · [Русский](RU-API-UO-ReceiveObjectName) · [English](EN-API-UO-ReceiveObjectName) · [Deutsch](DE-API-UO-ReceiveObjectName) · [Français](FR-API-UO-ReceiveObjectName) · [Italiano](IT-API-UO-ReceiveObjectName) · [Español](ES-API-UO-ReceiveObjectName) · [繁體中文](ZH-TW-API-UO-ReceiveObjectName) · [日本語](JA-API-UO-ReceiveObjectName) · [한국어](KO-API-UO-ReceiveObjectName)

# UO.ReceiveObjectName

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.ReceiveObjectName(object? arg0);
void UO.ReceiveObjectName(object? arg0, object? arg1);
```

Richiede il nome di un oggetto con una richiesta con un solo clic.

## Parametri

- `id` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `timeout` - Opzionale int, millisecondi; l'impostazione predefinita è 0. Un valore negativo non aggiunge anticipazione.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Bridge.ReceiveObjectName chiama Click(id), quindi attende fino a quando max(0,timeout) finché GetName(id) è vuoto; pausa non superiore a 25 ms. Un nome già noto mette subito fine all'attesa.
- Senza timeout, viene eseguito solo Click. Non esiste un nome di ritorno: leggi GetName separatamente; la fine dell'attesa può significare timeout.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede il nome di un oggetto con una richiesta con un solo clic.

```csharp
UO.ReceiveObjectName("lasttarget");
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Bridge.ReceiveObjectName chiama Click(id), quindi attende fino a quando max(0,timeout) finché GetName(id) è vuoto; pausa non superiore a 25 ms. Un nome già noto mette subito fine all'attesa.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.ReceiveObjectName("lasttarget", 1000);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Senza timeout, viene eseguito solo Click. Non esiste un nome di ritorno: leggi GetName separatamente; la fine dell'attesa può significare timeout.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ReceiveObjectName(id, 1000);
            UO.Print(UO.GetName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
