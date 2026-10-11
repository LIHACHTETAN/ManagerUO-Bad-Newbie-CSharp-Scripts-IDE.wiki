[Українська](API-UO-Timer) · [Русский](RU-API-UO-Timer) · [English](EN-API-UO-Timer) · [Deutsch](DE-API-UO-Timer) · [Français](FR-API-UO-Timer) · [Italiano](IT-API-UO-Timer) · [Español](ES-API-UO-Timer) · [繁體中文](ZH-TW-API-UO-Timer) · [日本語](JA-API-UO-Timer) · [한국어](KO-API-UO-Timer)

# UO.Timer

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.Timer();
```

Legge il tempo di esecuzione del runtime corrente in decimi di secondo. Adatto per i tuoi ritardi e segni di azione.

## Parametri

Non ci sono parametri.

## Valore restituito

int 0..2147483647; l'unità è 100 ms. A 399 ms verrà restituito 3. Questa è la lettura dell'orologio, non true/false e non la ricarica rimanente.

## Comportamento

- Non ci sono parametri, né moduli con argomenti. Le parentesi vuote leggono solo l'ora: la chiamata non attende, non avvia un timer o non invia pacchetti al gioco.
- L'origine appartiene a questa istanza di runtime. Una nuova procedura in esecuzione può ricevere un nuovo orologio; Non è possibile confrontare valori di esecuzioni diverse o memorizzarli come data assoluta. Durante UO.Wait e una pausa dello script, il tempo reale continua a ticchettare.
- La parte frazionaria dei decimi viene scartata. Dopo circa 2485.5 giorni il numero raggiunge 2147483647 e rimane lì senza traboccare.
- Questo è il tuo ritardo, non il raffreddamento del server di un'abilità/incantesimo o una conferma di successo. Il comando non ti consente di aggirare le restrizioni del server su movimento, incantesimi o script.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Misurare la durata di un'operazione - script diretto

**Parametri e flusso di esecuzione:**

- WaitAsync(250) richiede 250 ms; il ritardo effettivo potrebbe essere più lungo. La differenza tra i due voti viene divisa per 10.0 per ottenere i secondi. Passo di indicazione UO.Timer - 100 ms.

```csharp
var started = UO.Timer();
await Delay(250);
var elapsed = UO.Timer() - started;
var seconds = elapsed / 10.0;
UO.Print("Elapsed seconds: " + Convert.ToString(seconds));

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 2. Limita a tre secondi l'attesa per un mirino già richiesto - funzione script

**Parametri e flusso di esecuzione:**

- Il limite 30 è dato in unità di questa funzione. UO.Wait(50) releases execution between checks. UO.Targeting reads the presence of a sight; example does not cast or target. If the sight does not appear, the cycle ends.
- Un ulteriore controllo del limite superiore pone fine all'attesa anche se il contatore si è fermato al limite int. Lo stato dell'oscilloscopio viene letto ripetutamente e può cambiare tra una lettura e l'altra.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var started = UO.Timer();
    while (Truth(UO.Timer() - started < 30) && !(Truth(UO.Targeting())))
    {
        if (Truth(UO.Timer() >= 2147483647))
        {
            break;
        }

        await Delay(50);
    }

    if (Truth(UO.Targeting()))
    {
        UO.Print("Target cursor available");
    }
    else
    {
        UO.Print("Target wait ended");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione intervallo tentativi personalizzato - Classe script

**Parametri e flusso di esecuzione:**

- IntervalPassed(iniziato,corrente,intervallo) è completamente definito in Main. interval=5 — mezzo secondo in unità di questo orologio. L'intervallo negativo, l'inversione e int sul limite superiore danno false; raggiungendo esattamente l'intervallo si ottiene true.
- Questo è il tuo ritardo, non il raffreddamento del server di un'abilità/incantesimo o una conferma di successo. Il comando non ti consente di aggirare le restrizioni del server su movimento, incantesimi o script.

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
        var started = UO.Timer();
        await Delay(500);
        var ready = IntervalPassed(started, UO.Timer(), 5);
        if (Truth(ready))
        {
            UO.Print("Local retry interval passed");
        }

        return null;
    }

    dynamic IntervalPassed(dynamic started, dynamic current, dynamic interval)
    {
        if (Truth(interval < 0) || Truth(current < started))
        {
            return false;
        }

        if (Truth(current >= 2147483647))
        {
            return false;
        }

        return current - started >= interval;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
