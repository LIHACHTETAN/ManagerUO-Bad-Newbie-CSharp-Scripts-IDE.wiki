[Українська](API-UO-TicksTarget) · [Русский](RU-API-UO-TicksTarget) · [English](EN-API-UO-TicksTarget) · [Deutsch](DE-API-UO-TicksTarget) · [Français](FR-API-UO-TicksTarget) · [Italiano](IT-API-UO-TicksTarget) · [Español](ES-API-UO-TicksTarget) · [繁體中文](ZH-TW-API-UO-TicksTarget) · [日本語](JA-API-UO-TicksTarget) · [한국어](KO-API-UO-TicksTarget)

# UO.TicksTarget

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.TicksTarget();
```

Legge l'ultimo timestamp di provisioning del target tramite WaitTargetObject/WaitTargetTile e le relative shell chiamanti.

## Parametri

Non ci sono parametri.

## Valore restituito

int — il valore di UO.Timer al momento della preparazione, in decimi di secondo dall'inizio del runtime. Prima del primo allenamento di questo tipo - 0. Questo è un segno, non una durata di attesa, non un millisecondo e non un obiettivo ID.

## Comportamento

- Immediato TargetToObject/TargetToTile/TargetToXYZ non prepara la coda e non aggiorna questo contrassegno.
- Alcuni comandi di ricerca inseriscono la risposta direttamente attraverso il bridge; TicksTarget non è l'ora universale di qualsiasi modifica del target.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Ricorda il momento della preparazione: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti; WaitTargetSelf aggiorna la quota.
- il timbro si misura in decimi di secondo.

```csharp
UO.WaitTargetSelf();
var stamp = UO.TicksTarget();
UO.Print(Convert.ToString(stamp));
UO.CancelWaitTarget();
```

### 2. Calcola il tempo trascorso - Funzione script

**Parametri e flusso di esecuzione:**

- UO.Wait=250 millisecondi.
- A causa della natura discreta del voto, il tempo trascorso è solitamente 2 o 3 anziché 250.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetObject("self");
    await Delay(250);
    var elapsed = UO.Timer() - UO.TicksTarget();
    UO.Print("Tenths: " + Convert.ToString(elapsed));
    UO.CancelWaitTarget();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3. Garantire lo stesso tempo per la classe numerica serial - scenario

**Parametri e flusso di esecuzione:**

- selfId - int serial del tuo personaggio.
- La forma numerica aggiorna il segno come la forma stringa; TicksTarget non ha parametri.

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
        var selfId = UO.Hex2Int(UO.GetSerial("self"));
        UO.WaitTargetObject(selfId);
        UO.Print(Convert.ToString(UO.TicksTarget()));
        UO.CancelWaitTarget();
        return null;
    }
}
```
