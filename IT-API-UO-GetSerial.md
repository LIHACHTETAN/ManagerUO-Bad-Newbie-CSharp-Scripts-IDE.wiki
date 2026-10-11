[Українська](API-UO-GetSerial) · [Русский](RU-API-UO-GetSerial) · [English](EN-API-UO-GetSerial) · [Deutsch](DE-API-UO-GetSerial) · [Français](FR-API-UO-GetSerial) · [Italiano](IT-API-UO-GetSerial) · [Español](ES-API-UO-GetSerial) · [繁體中文](ZH-TW-API-UO-GetSerial) · [日本語](JA-API-UO-GetSerial) · [한국어](KO-API-UO-GetSerial)

# UO.GetSerial

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
string UO.GetSerial();
string UO.GetSerial(object? arg0);
```

Risolve il nome dell'oggetto nel suo serial e formatta serial come una stringa esadecimale.

## Parametri

- `id` - Stringa opzionale: alias standard, nome AddObject o testo numerico (decimale/esadecimale). Senza argomento, viene utilizzato serial del carattere corrente.

## Valore restituito

string della forma "0x40001234" è un oggetto serial/ID univoco, otto cifre esadecimali dopo 0x. Il nome non risolto dà "0x00000000". Questo non è type. Il testo numerico viene formattato anche se non viene caricato alcun oggetto di questo tipo; GetSerial non controlla Exists.

## Comportamento

- I nomi degli alias vengono letti dallo stato corrente dello script/client. La stringa salvata serial non cambia automaticamente se l'alias punta successivamente a un oggetto diverso.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Ottieni ID del tuo personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Non ci sono parametri, è selezionato self.
- serial – stringa esadecimale. Il valore 0x00000000 significa nessun carattere serial.

```csharp
var serial = UO.GetSerial();
UO.Print(serial);
```

### 2. Utilizza in modo sicuro il cognome selezionato - Funzione script

**Parametri e flusso di esecuzione:**

- id="lasttarget" si risolve nell'ultimo bersaglio serial.
- Exists verifica la presenza dell'oggetto, GetName legge il suo nome noto al client.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var serial = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(serial)))
    {
        UO.Print(UO.GetName(serial));
    }
    else
    {
        UO.Print("Target is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Confronta rappresentazioni numeriche - Classe di script

**Parametri e flusso di esecuzione:**

- id è una stringa con decimale serial 1073746484.
- Il risultato 0x40001234 mostra la formattazione. Questo è un esempio di numero, non crea un oggetto e non ne garantisce l'esistenza.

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
        var serial = UO.GetSerial("1073746484");
        UO.Print(serial);
        return null;
    }
}
```
