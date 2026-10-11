[Українська](API-UO-Wait) · [Русский](RU-API-UO-Wait) · [English](EN-API-UO-Wait) · [Deutsch](DE-API-UO-Wait) · [Français](FR-API-UO-Wait) · [Italiano](IT-API-UO-Wait) · [Español](ES-API-UO-Wait) · [繁體中文](ZH-TW-API-UO-Wait) · [日本語](JA-API-UO-Wait) · [한국어](KO-API-UO-Wait)

# UO.Wait

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.Wait(object? arg0);
```

Mette in pausa lo script corrente per il numero specificato di millisecondi. Utile tra controlli di stato ripetuti per impedire l'esecuzione dello script in un ciclo continuo.

## Parametri

- `WaitTimeMS` — Tempo intero in millisecondi: 1000 = un secondo. Usa 0..2147483647. Questo non è il numero di passaggi, non i secondi e non il timeout di conferma del server.

## Valore restituito

void - nessun risultato. Chiama su una linea separata. La fine del ritardo non significa che l'oggetto si è spostato, l'incantesimo si è concluso o la connessione è stata stabilita: verifica separatamente lo stato desiderato.

## Comportamento

- Lo zero non crea alcun ritardo reale e non è adatto come pausa in un ciclo veloce. Il tempo negativo non significa infinito: UO.Wait lo riduce a 0; UO.Wait/sleep può rifiutarlo con callback attivi e nel bridge client senza di essi non aspetterà. Per uno script portabile, utilizzare solo tempi non negativi.

## Esempio .csx

```csharp
UO.Wait(100);
// For an asynchronous script, use the host helper:
await WaitAsync(100);
```

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. UO.Wait - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- 250 - quarto di secondo. La riga successiva viene eseguita dopo l'attesa; Il messaggio Ritardo completamento è il testo dell'esempio, non il risultato restituito.

```csharp
UO.Wait(250);
UO.Print("Delay complete");
```

### 2. UO.Wait — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- WaitForOnline è completamente dichiarato in questo script. L'argomento 20 significa un massimo di venti pause di 250 ms. La connessione viene controllata prima delle pause e nuovamente dopo l'ultima. L'aiutante restituisce lo stato Connected (1/0); Il comando wait stesso non restituisce nulla e non si connette al server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return WaitForOnline(20);
    return null;
}

dynamic WaitForOnline(dynamic checks)
{
    while (Truth(checks > 0))
    {
        if (Truth(UO.Connected()))
        {
            return 1;
        }

        UO.Wait(250);
        checks = checks - 1;
    }

    return UO.Connected();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. UO.Wait - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- Il circuito effettua esattamente tre letture del peso. Tra le letture ci sono due pause di 500 ms, dopo l'ultima non c'è pausa. Viene stampato un messaggio la prima volta che viene letto e quando cambia il peso. La variabile precedente memorizza il valore da confrontare, anziché regolare il peso del gioco.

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
        var previous = -1;
        var checks = 0;
        while (Truth(checks < 3))
        {
            var weight = UO.Weight();
            if (Truth(weight != previous))
            {
                UO.Print("Weight: " + Convert.ToString(weight));
                previous = weight;
            }

            checks = checks + 1;
            if (Truth(checks < 3))
            {
                UO.Wait(500);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
