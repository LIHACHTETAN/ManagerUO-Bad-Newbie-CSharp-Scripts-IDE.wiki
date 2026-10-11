[Українська](API-UO-WaitForClientTargetResponse) · [Русский](RU-API-UO-WaitForClientTargetResponse) · [English](EN-API-UO-WaitForClientTargetResponse) · [Deutsch](DE-API-UO-WaitForClientTargetResponse) · [Français](FR-API-UO-WaitForClientTargetResponse) · [Italiano](IT-API-UO-WaitForClientTargetResponse) · [Español](ES-API-UO-WaitForClientTargetResponse) · [繁體中文](ZH-TW-API-UO-WaitForClientTargetResponse) · [日本語](JA-API-UO-WaitForClientTargetResponse) · [한국어](KO-API-UO-WaitForClientTargetResponse)

# UO.WaitForClientTargetResponse

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.WaitForClientTargetResponse(object? arg0);
```

Attende il completamento della selezione locale ClientRequestObjectTarget/ClientRequestTileTarget.

## Parametri

- `MaxWaitTimeMS` — Tempo massimo in millisecondi. 0 e valori negativi danno un controllo, senza attendere indefinitamente.

## Valore restituito

int 1 - la risposta è già stata ricevuta, compreso l'annullamento; 0 - il timeout è scaduto. Per 1, controlla ancora la lunghezza di ClientTargetResponse. Con 0 il cursore stesso non si chiude automaticamente.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

## Comportamento

- L'attesa avviene nel thread dello script a intervalli fino a 25 ms e viene interrotta interrompendo lo script.
- Senza il precedente ClientRequest* la nuova selezione non parte.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Seleziona un oggetto o un personaggio - script diretto

**Parametri e flusso di esecuzione:**

- 5000: timeout di attesa del clic in millisecondi. La nuova query reimposta il risultato precedente.
- Una serie di cinque campi indica l'oggetto selezionato. il risultato[0] è serial, non type.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Leggi le coordinate della tessera selezionata - funzione script

**Parametri e flusso di esecuzione:**

- risultato[1] - graphic, risultato[2]/[3]/[4] - X/Y/Z. La tessera del mondo serial ha un risultato[0] pari a 0.
- Tipo, coordinate e serial sono campi separati. Non è presente alcun indice di livello statico in questo array.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClientRequestTileTarget();
    if (Truth(UO.WaitForClientTargetResponse(5000)))
    {
        var result = UO.ClientTargetResponse();
        if (Truth(ArrayLength(result) == 5))
        {
            UO.Print("Type: " + UO.Int2Hex(result[1]));
            UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Timeout separato dalla struttura di risposta completa: classe di script

**Parametri e flusso di esecuzione:**

- Il timeout è specificato in millisecondi. Un'attesa riuscita significa una risposta, il cui contenuto deve essere controllato separatamente.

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
        UO.ClientRequestTileTarget();
        int ready = UO.WaitForClientTargetResponse(3000);
        if (ready == 0)
        {
            UO.CancelTarget();
            UO.Print("Selection timed out");
            return false;
        }

        var response = (object? [])UO.ClientTargetResponse();
        if (response.Length != 5)
            return false;
        UO.Print($"Tile coordinates: {response[2]}, {response[3]}, {response[4]}");
        return true;
        return null;
    }
}
```
