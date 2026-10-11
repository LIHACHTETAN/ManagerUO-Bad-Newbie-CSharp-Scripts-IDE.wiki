[Українська](API-UO-WaitTargetTile) · [Русский](RU-API-UO-WaitTargetTile) · [English](EN-API-UO-WaitTargetTile) · [Deutsch](DE-API-UO-WaitTargetTile) · [Français](FR-API-UO-WaitTargetTile) · [Italiano](IT-API-UO-WaitTargetTile) · [Español](ES-API-UO-WaitTargetTile) · [繁體中文](ZH-TW-API-UO-WaitTargetTile) · [日本語](JA-API-UO-WaitTargetTile) · [한국어](KO-API-UO-WaitTargetTile)

# UO.WaitTargetTile

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.WaitTargetTile(object? arg0);
void UO.WaitTargetTile(object? arg0, object? arg1, object? arg2);
void UO.WaitTargetTile(object? arg0, object? arg1, object? arg2, object? arg3);
```

Prepara un target di coordinate con grafica a riquadri opzionale.

## Parametri

- `selector` - Solo nella forma ad un argomento: la stringa "lasttile" che ripete il punto memorizzato.
- `type` - Immagine/riquadro type, 0..65535, non serial. Zero indica un target di coordinate senza grafica specificata. Presente in forma di quattro argomenti; nella forma x/y/z è uguale a 0.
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

### 1. Coordinate senza graphic - scrittura diretta

**Parametri e flusso di esecuzione:**

- x=1445, y=1690, z=0; il type mancante è uguale a 0.
- Questo è il punto del mondo. Il comando non sposta il personaggio né posiziona l'oggetto nel gump.

```csharp
UO.CancelWaitTarget();
UO.WaitTargetTile(1445, 1690, 0);
```

### 2. Specificare esplicitamente graphic riquadro - funzione script

**Parametri e flusso di esecuzione:**

- type=0x0CCA — esempio di grafica; usa il vero type della tessera selezionata. x/y/z è la sua posizione mondiale.
- La grafica e le coordinate devono descrivere l'oggetto della mappa desiderato; il server verifica la validità del target.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    UO.WaitTargetTile(0x0CCA, 1445, 1690, 0);
    return null;
}
```

### 3. Ripete il punto salvato dell'ultima destinazione - classe di script

**Parametri e flusso di esecuzione:**

- Il selettore consente solo la stringa lasttile, senza distinzione tra maiuscole e minuscole. Un'altra stringa o numero nella forma di un argomento causa un errore.
- Vengono utilizzati gli ultimi campi del riquadro in TargetManager. Prima della prima scelta, possono essere zero: seleziona prima il punto desiderato nel gioco. Tre o quattro argomenti consentono di impostarlo in modo esplicito.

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
        UO.WaitTargetTile("lasttile");
        return null;
    }
}
```
