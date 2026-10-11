[Українська](API-UO-WaitTargetGround) · [Русский](RU-API-UO-WaitTargetGround) · [English](EN-API-UO-WaitTargetGround) · [Deutsch](DE-API-UO-WaitTargetGround) · [Français](FR-API-UO-WaitTargetGround) · [Italiano](IT-API-UO-WaitTargetGround) · [Español](ES-API-UO-WaitTargetGround) · [繁體中文](ZH-TW-API-UO-WaitTargetGround) · [日本語](JA-API-UO-WaitTargetGround) · [한국어](KO-API-UO-WaitTargetGround)

# UO.WaitTargetGround

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.WaitTargetGround(object? arg0);
void UO.WaitTargetGround(object? arg0, object? arg1);
```

Cerca un oggetto in graphic/hue e lo inserisce nella coda del bersaglio successivo.

## Parametri

- `type` - Grafico/type int, stringa esadecimale o set denominato type. Questo non è un articolo serial.
- `color` - Opzionale int hue; predefinito -1 - qualsiasi colore.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Ambito: ground/selettore contenitore 1 senza ricerca ricorsiva. Bridge.FindType restituisce il serial trovato; quando viene chiamato il bridge serial>0.WaitTargetObject. Questi metodi non aggiornano direttamente il runtime TicksTarget.
- Nessun elemento: messaggio e CancelNextTarget. La ricerca può cambiare il generale FindItem/FoundItems; Il comando non utilizza l'elemento trovato e non attende il cursore.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Cerca un oggetto in graphic/hue e lo inserisce nella coda del bersaglio successivo.

```csharp
UO.WaitTargetGround("0x0E21");
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Ambito: ground/selettore contenitore 1 senza ricerca ricorsiva. Bridge.FindType restituisce il serial trovato; quando viene chiamato il bridge serial>0.WaitTargetObject. Questi metodi non aggiornano direttamente il runtime TicksTarget.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetGround("0x0E21", -1);
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Nessun elemento: messaggio e CancelNextTarget. La ricerca può cambiare il generale FindItem/FoundItems; Il comando non utilizza l'elemento trovato e non attende il cursore.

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
        UO.WaitTargetGround("0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
