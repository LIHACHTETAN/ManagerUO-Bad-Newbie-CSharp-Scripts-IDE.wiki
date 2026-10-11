[Українська](API-UO-WaitTargetXYZ) · [Русский](RU-API-UO-WaitTargetXYZ) · [English](EN-API-UO-WaitTargetXYZ) · [Deutsch](DE-API-UO-WaitTargetXYZ) · [Français](FR-API-UO-WaitTargetXYZ) · [Italiano](IT-API-UO-WaitTargetXYZ) · [Español](ES-API-UO-WaitTargetXYZ) · [繁體中文](ZH-TW-API-UO-WaitTargetXYZ) · [日本語](JA-API-UO-WaitTargetXYZ) · [한국어](KO-API-UO-WaitTargetXYZ)

# UO.WaitTargetXYZ

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.WaitTargetXYZ(object? arg0, object? arg1, object? arg2);
```

Prepara un bersaglio coordinato con graphic=0 per la prossima vista del server.

## Parametri

- `X` — Coordinata del mondo X sulla mappa corrente, 0..65535. Questo non è un pixel dello schermo o una coordinata Gump.
- `x` — Coordinata del mondo X sulla mappa corrente, 0..65535. Questo non è un pixel dello schermo o una coordinata Gump.
- `Y` — Coordinata Y del mondo sulla mappa corrente, 0..65535.
- `y` — Coordinata Y del mondo sulla mappa corrente, 0..65535.
- `Z` - Altezza del punto di gioco, per un bersaglio a rete utilizzare -128..127. Questo non è un pavimento o uno strato di attrezzature.
- `z` - Altezza del punto di gioco, per un bersaglio a rete utilizzare -128..127. Questo non è un pavimento o uno strato di attrezzature.

## Valore restituito

void - nessun valore restituito. Chiama su una linea separata; non utilizzare come true/false, serial o type. Metadati object? per i moduli compatibili non cambia il risultato effettivo void.

## Comportamento

- La squadra prepara solo una risposta: non utilizza l'oggetto, l'abilità o l'incantesimo stesso. La successiva destinazione del server riceve la destinazione preparata durante l'elaborazione del frame client.
- Le chiamate consecutive formano una coda client comune. Gli oggetti e i target delle coordinate vengono elaborati uno alla volta; le finestre di selezione locale ClientRequest*/Info/container non lo consumano.
- CancelWaitTarget cancella la coda. TerminateAll lo pulisce completamente; l'arresto di una procedura ancora in esecuzione invalida anche le sue risposte in sospeso. Il completamento di una procedura breve normalmente non cancella il target preparato.
- L'invio di una risposta non garantisce l'azione sul server: verifica il raggio d'azione, l'accessibilità dell'oggetto, la visibilità e le regole di azione. Per controllare, usa il risultato del gioco e accedi.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Specificare un punto nel mondo: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- X=1445, Y=1690, Z=0. Il grafico è uguale a 0.
- La risposta verrà inviata quando verrà visualizzata la vista delle coordinate del server.

```csharp
UO.WaitTargetXYZ(1445, 1690, 0);
```

### 2. Usa il punto sotto il carattere - funzione script

**Parametri e flusso di esecuzione:**

- X/Y/Z vengono letti dal tuo personaggio.
- Questo è un bersaglio coordinato, non un bersaglio object sul serial del personaggio. Per quest'ultimo è necessario WaitTargetSelf.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    UO.WaitTargetXYZ(x, y, z);
    return null;
}
```

### 3. Prepara punto strumento - Classe script

**Parametri e flusso di esecuzione:**

- Sostituisci le coordinate con il punto di estrazione. UseType cerca una pala type=0x0F39 di qualsiasi colore nello zaino.
- Se non è disponibile uno strumento adatto, rimuovere il preparato tramite CancelWaitTarget prima di passare ad un'altra azione.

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
        UO.CancelWaitTarget();
        UO.WaitTargetXYZ(1445, 1690, 0);
        UO.UseType(0x0F39, -1);
        return null;
    }
}
```
