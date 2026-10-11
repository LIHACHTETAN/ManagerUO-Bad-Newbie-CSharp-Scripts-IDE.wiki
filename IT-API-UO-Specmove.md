[Українська](API-UO-Specmove) · [Русский](RU-API-UO-Specmove) · [English](EN-API-UO-Specmove) · [Deutsch](DE-API-UO-Specmove) · [Français](FR-API-UO-Specmove) · [Italiano](IT-API-UO-Specmove) · [Español](ES-API-UO-Specmove) · [繁體中文](ZH-TW-API-UO-Specmove) · [日本語](JA-API-UO-Specmove) · [한국어](KO-API-UO-Specmove)

# UO.Specmove

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.Specmove(object? arg0);
void UO.Specmove(object? arg0, object? arg1);
```

Invia una richiesta di passaggio direttamente al bridge.

## Parametri

- `direction` — int; direzione & 7 daët 0..7 N,NE,E,SE,S,SW,W,NW.
- `running` - Flag numerico opzionale int: 0/none - camminare, diverso da zero - correre.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteLegacyManualAlias chiama bridge.Step(direzione & 7, esecuzione != 0) e scarta tutto il codice risultato 0/2/3/4/5/7; void ritorna all'esterno. Questo è un passo/giro, non un percorso. Viene mantenuta l'attesa compresa tra Step e 10000 ms, ma lo script non riceve un codice di riconoscimento, errore o timeout.
- Il ramo non soddisfa le condizioni di runtime MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor da UO.Step. Bridge/Player.Walk stesso e il server continuano a controllare il movimento.
- QueueStep sullo streaming del gioco controlla il giocatore, la connessione, la direzione, la coda, il tempo e il traffico locale. Prima di Player.Walk, ciascuna chiamata registra separatamente le generazioni Conferma/Nega della sua sequenza e del Walker; quindi restituisce Risultato insieme a questa istantanea. Step e in sospeso StepControlled controlla solo questa coppia memorizzata, non i campi comuni della richiesta successiva; il giocatore/Walker sostitutivo conclude l'attesa con un rifiuto generale. La conferma di un altro comando regolare non conferma questo passaggio. La rotazione senza movimento resta un caso a parte.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Invia una richiesta di passaggio direttamente al bridge.

```csharp
UO.Specmove(0);
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ExecuteLegacyManualAlias chiama bridge.Step(direction&7,running!=0), quindi scarta il 1/0 restituito. Questo è un passo, non un percorso verso una coordinata.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Specmove(2, 1);
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Il ramo non soddisfa le condizioni di runtime MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor da UO.Step. Bridge/Player.Walk stesso e il server continuano a controllare il movimento.

## Velocità di guida standard

Intervallo minimo di passo: camminare - camminare 400 ms, correre 200 ms; cavalcare - camminare 200 ms, correre 100 ms.

Questi sono limiti client standard, non impostazioni definite automaticamente per il tuo shard. La velocità del server e le modalità di volo vengono conteggiate separatamente. I timer degli script possono rallentare il movimento, ma non riducono questi limiti.

Passi, percorsi, Follow, controlli mouse/tasti e mappa utilizzano la coda condivisa del personaggio. La sostituzione del percorso, la svolta o la regolazione della posizione da parte del server non annulla la pausa rimanente dopo la richiesta del passo. Dopo il ritardo, non vi è alcuna raffica veloce per compensare i fotogrammi persi. L'attesa di conferme, gli ostacoli e la scarsa comunicazione possono rallentare il movimento.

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
        var before = UO.GetX();
        UO.Specmove(2, 0);
        UO.Wait(500);
        UO.Print(UO.GetX() - before);
        return null;
    }
}
```
