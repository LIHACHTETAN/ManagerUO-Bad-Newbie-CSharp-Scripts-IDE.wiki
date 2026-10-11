[Українська](API-UO-GetPing) · [Русский](RU-API-UO-GetPing) · [English](EN-API-UO-GetPing) · [Deutsch](DE-API-UO-GetPing) · [Français](FR-API-UO-GetPing) · [Italiano](IT-API-UO-GetPing) · [Español](ES-API-UO-GetPing) · [繁體中文](ZH-TW-API-UO-GetPing) · [日本語](JA-API-UO-GetPing) · [한국어](KO-API-UO-GetPing)

# UO.GetPing

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.GetPing();
int UO.GetPing(object? arg0);
```

Legge il ritardo di risposta del server di gioco. Senza discussione, utilizza l'ultima dimensione; con un timeout richiede una nuova risposta.

## Parametri

- `timeout` — timeout / timeoutMS — tempo di attesa per un tentativo in millisecondi, convertito in int. Un valore negativo è limitato a zero. Con 0 si può inviare la richiesta, ma non si attende risposta; Non è un timeout infinito.

## Valore restituito

int, millisecondi. Valore >= 0 – misura; Sono accettabili anche 0 ms. -1 - nessuna misurazione: per un modulo con un argomento, la richiesta non è stata completata o la risposta non è stata ricevuta in tempo. Questo NON è bool; 0 non può essere considerato un fallimento e -1 un successo.

## Comportamento

- GetPing() non invia nulla e legge immediatamente l'ultimo ServerPing. Il vecchio valore di per sé non dimostra che la connessione ora funzioni. Questa è l'ultima misurazione dell'eco del server, non il ping dell'indicatore TCP livellato/backup e non il ping ICMP (host). GetPing(timeout) attende una nuova risposta e quindi legge l'ultima misurazione del server.
- L'attesa ritarda lo script chiamante anziché confermare l'azione di gioco. Il comando non si riconnette e non modifica le impostazioni di rete. Il server potrebbe non rispondere all'eco: il guasto di per sé non dimostra che la connessione si è interrotta. La tempistica dipende anche dalla programmazione dei flussi; Non chiamare il controllo attivo su ogni frame. L'arresto dello script interrompe l'attesa.
- [UO.GetPing](IT-API-UO-GetPing) · [UO.CheckLag](IT-API-UO-CheckLag) · [UO.IsOnline](IT-API-UO-IsOnline)

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. GetPing - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Leggi la cache senza una nuova richiesta di rete. L'esempio seleziona 50 o 200 ms per attendere lo script stesso a una soglia di 250 ms. La dimensione sconosciuta viene elaborata separatamente. Questi numeri rappresentano un'impostazione di esempio, non un limite universale del server.

```csharp
var pingMs = UO.GetPing();
if (Truth(pingMs < 0))
{
    UO.Print("No server latency sample");
    return null;
}
var delayMs = 50;
if (Truth(pingMs > 250))
{
    delayMs = 200;
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. GetPing — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- 1000: attesa massima per una nuova risposta in millisecondi. A -1 la procedura termina. Se la misurazione ha esito positivo viene richiesto di nascondere; una risposta eco non dimostra l'uso riuscito dell'abilità.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var pingMs = UO.GetPing(1000);
    if (Truth(pingMs == -1))
    {
        UO.Print("No fresh server response");
        return null;
    }

    UO.UseSkill("Hiding");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. GetPing - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- MeanPing(campioni, timeoutMs) mostrato per intero: 3 tentativi a 500 ms; le misurazioni non riuscite sono escluse dalla media. Se non ce ne sono di riusciti, viene restituito -1. campioni limitati a 1–10; UO.Wait(100) riduce il tasso di richieste tra i tentativi.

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
        var meanMs = await MeanPing(3, 500);
        if (Truth(meanMs < 0))
        {
            UO.Print("No successful samples");
        }
        else
        {
            UO.Print("Measured mean, ms: " + Convert.ToString(meanMs));
        }

        return null;
    }

    async Task<dynamic> MeanPing(dynamic samples, dynamic timeoutMs)
    {
        if (Truth(samples < 1) || Truth(samples > 10))
        {
            return -1;
        }

        var total = 0;
        var count = 0;
        for (int i = (int)(1); i <= samples; i += (int)(1))
        {
            var current = UO.GetPing(timeoutMs);
            if (Truth(current >= 0))
            {
                total = total + current;
                count = count + 1;
            }

            await Delay(100);
        }

        if (Truth(count == 0))
        {
            return -1;
        }

        return total / count;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
