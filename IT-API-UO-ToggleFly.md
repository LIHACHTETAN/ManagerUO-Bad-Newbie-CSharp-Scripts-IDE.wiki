[Українська](API-UO-ToggleFly) · [Русский](RU-API-UO-ToggleFly) · [English](EN-API-UO-ToggleFly) · [Deutsch](DE-API-UO-ToggleFly) · [Français](FR-API-UO-ToggleFly) · [Italiano](IT-API-UO-ToggleFly) · [Español](ES-API-UO-ToggleFly) · [繁體中文](ZH-TW-API-UO-ToggleFly) · [日本語](JA-API-UO-ToggleFly) · [한국어](KO-API-UO-ToggleFly)

# UO.ToggleFly

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.ToggleFly();
```

Richiede di cambiare il volo del proprio Gargoyle: da terra a volo, da volo a terra. Questa è un'azione e UO.Flying() controlla solo lo stato. Il comando sarà utile prima di un percorso che richiede una determinata modalità.

## Parametri

Non ci sono parametri.

## Valore restituito

void - nessun valore. Questa non è true/false o la conferma del server. Controllare il risultato effettivo tramite UO.Flying() dopo aver elaborato la risposta del server.

## Comportamento

- L'unica forma è UO.ToggleFly(), senza ID, coordinate e parametro true/false. Si riferisce al tuo personaggio; il volo di un altro mobile non può essere modificato.
- Invia una richiesta 0xBF con un sottocomando 0x0032. La chiamata in sé non controlla la razza, la versione del protocollo, le autorizzazioni del server o la modalità corrente; sceglilo per il tuo Gargoyle su un server abilitato al volo.
- Il server potrebbe non funzionare e l'aggiornamento dello stato arriverà successivamente. Non chiamare ToggleFly in un ciclo di attesa: richiamare nuovamente potrebbe annullare il passaggio precedente. Invia una richiesta e leggi Flying fino al timeout.
- L'altitudine Z e il segno di volo sono dati diversi. UO.Flying() restituisce int 1/true o 0/false; false è possibile anche se non è presente alcun carattere o il vecchio protocollo.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Abilita il volo se necessario e controlla il risultato: script diretto

**Parametri e flusso di esecuzione:**

- L'esempio è per il tuo Gargoyle su un server che supporta il volo. EnsureFlight(timeoutMs) restituisce 1/true se si osserva il volo, altrimenti 0/false. 2000 — limite di attesa in millisecondi; controlla ogni 50 ms. Se stai già volando, ToggleFly non viene chiamato. Viene inviata al massimo una richiesta, poi viene controllato lo stato della risposta. La pausa dello script/il ritardo della pianificazione può aumentare il tempo reale.

```csharp
if (Truth(await EnsureFlight(2000)))
{
    UO.Print("Flight confirmed; ready for the next stage");
}
else
{
    UO.Print("Flight not confirmed; route was not started");
}

async Task<dynamic> EnsureFlight(dynamic timeoutMs)
{
    if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
    {
        return false;
    }
    if (Truth(UO.Flying()))
    {
        return true;
    }
    UO.ToggleFly();
    var waited = 0;
    while (Truth(waited < timeoutMs))
    {
        if (!(Truth(UO.Connected())))
        {
            return false;
        }
        if (Truth(UO.Flying()))
        {
            return true;
        }
        await Delay(50);
        waited += 50;
    }
    return UO.Flying();
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Richiedi l'imbarco solo durante il volo - funzione script

**Parametri e flusso di esecuzione:**

- Fino a 40 attende 50 ms, solo una richiesta. Il controllo Connected impedisce che l'arresto venga accettato come atterraggio riuscito. Mettere in pausa lo script può aumentare il tempo effettivo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()) && Truth(UO.Flying()))
    {
        UO.ToggleFly();
        var checks = 0;
        while (Truth(UO.Connected()) && Truth(UO.Flying()) && Truth(checks < 40))
        {
            await Delay(50);
            checks += 1;
        }

        if (Truth(UO.Connected()) && !(Truth(UO.Flying())))
        {
            UO.Print("Landing state observed");
        }
        else
        {
            UO.Print("Landing not confirmed");
        }
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Comando di attivazione/disattivazione manuale per tasto di scelta rapida - Classe di script

**Parametri e flusso di esecuzione:**

- Assegna Main a un tasto per una richiesta di commutazione. Questo non è EnsureFlight: premendo nuovamente durante l'atterraggio delle richieste di volo. Una ripetizione chiave o due script paralleli possono inviare più richieste; nessun limitatore è installato qui.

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
        if (Truth(UO.Connected()) && !(Truth(UO.Dead())))
        {
            UO.ToggleFly();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
