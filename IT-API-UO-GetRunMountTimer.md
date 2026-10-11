[Українська](API-UO-GetRunMountTimer) · [Русский](RU-API-UO-GetRunMountTimer) · [English](EN-API-UO-GetRunMountTimer) · [Deutsch](DE-API-UO-GetRunMountTimer) · [Français](FR-API-UO-GetRunMountTimer) · [Italiano](IT-API-UO-GetRunMountTimer) · [Español](ES-API-UO-GetRunMountTimer) · [繁體中文](ZH-TW-API-UO-GetRunMountTimer) · [日本語](JA-API-UO-GetRunMountTimer) · [한국어](KO-API-UO-GetRunMountTimer)

# UO.GetRunMountTimer

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetRunMountTimer();
```

Mostra l'intervallo configurato di un passo di corsa del cavallo in millisecondi. Utile per verificare la modalità, stimare i tempi e salvare l'impostazione prima di rallentare temporaneamente.

## Parametri

Non ci sono parametri.

## Valore restituito

int da 100 a 2000 compreso - intervallo configurato in millisecondi. L'impostazione predefinita è 100. Questo è il numero di volte, non true/false, non ID e non il numero di celle passate.

## Comportamento

- L'impostazione si applica alla modalità di guida. Il valore standard e minimo consentito è 100 ms; il limite superiore è 2000 ms. Le altre tre modalità hanno impostazioni separate.
- Questo è l'intervallo di movimento locale del personaggio, non il ping, FPS, il timeout di ricerca del percorso o la durata misurata del passaggio del server. Aumentando il numero si rallenta il movimento; la diminuzione al di sotto dell'intervallo standard non accelera l'invio dei pacchetti.
- La squadra stessa non inizia a muoversi, non monta sulla cavalcatura e non cambia la modalità camminata/corsa. La modalità viene selezionata durante la guida; anche la modalità di velocità e il volo specificati dal server vengono presi in considerazione dal client.
- L'impostazione è generale per il movimento di questo client: può essere utilizzata dal controllo manuale, dal percorso della mappa e da altri script. Modificandolo temporaneamente, mantiene il valore precedente e lo ripristina dopo l'operazione; non modificare una modalità contemporaneamente da diverse procedure.
- I passi di svolta e deviazione sono diversi dai movimenti normali. La conferma del server, i ritardi di comunicazione e gli ostacoli possono aumentare il tempo effettivo. Il client non invia una serie di passaggi accelerati per recuperare i frame mancanti.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Controlla l'intervallo corrente - script diretto

**Parametri e flusso di esecuzione:**

- UO.GetRunMountTimer() viene chiamato senza argomenti. delayMs — intervallo di corsa a cavallo; le altre modalità non vengono misurate qui.

```csharp
var delayMs = UO.GetRunMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

### 2. Stimare il contributo dei ritardi su un percorso breve - funzione scenario

**Parametri e flusso di esecuzione:**

- passi=5 è il numero di passi da valutare, non un parametro di comando. La moltiplicazione dà solo il contributo dei ritardi configurati; non è una promessa dell'orario di arrivo o un timeout del percorso.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var steps = 5;
    var delayMs = UO.GetRunMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

### 3. Rimuovi il rallentamento aggiunto in precedenza: la classe di script

**Parametri e flusso di esecuzione:**

- precedente viene confrontato con 100 ms. Viene impostato l'intervallo standard, le altre tre modalità vengono salvate. Il personaggio non si sposta da nessuna parte dalla sfida stessa.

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
        var previous = UO.GetRunMountTimer();
        if (Truth(previous > 100))
        {
            UO.SetRunMountTimer(100);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
