[Українська](API-UO-Grab) · [Русский](RU-API-UO-Grab) · [English](EN-API-UO-Grab) · [Deutsch](DE-API-UO-Grab) · [Français](FR-API-UO-Grab) · [Italiano](IT-API-UO-Grab) · [Español](ES-API-UO-Grab) · [繁體中文](ZH-TW-API-UO-Grab) · [日本語](JA-API-UO-Grab) · [한국어](KO-API-UO-Grab)

# UO.Grab

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.Grab();
int UO.Grab(object? arg0);
int UO.Grab(object? arg0, object? arg1);
int UO.Grab(object? arg0, object? arg1, object? arg2);
int UO.Grab(object? arg0, object? arg1, object? arg2, object? arg3);
```

Trasferisce un articolo nel contenitore specificato/ricevente oppure apre la selezione degli articoli.

## Parametri

- `id` — Seriale/alias dell'articolo. Senza argomenti inizia la selezione interattiva; con un argomento esattamente 1 viene presa l'unità di questo elemento.
- `item` — Seriale/alias dell'articolo. Senza argomenti inizia la selezione interattiva; con un argomento esattamente 1 viene presa l'unità di questo elemento.
- `ObjID` — Seriale/alias dell'articolo. Senza argomenti inizia la selezione interattiva; con un argomento esattamente 1 viene presa l'unità di questo elemento.
- `amount` - Nei moduli 2..4 - quantità come primo argomento, poi articolo. 0 significa l'intero stack secondo le regole MoveItem; non modificare l'ordine con il modulo Grab(item).
- `Count` - Nei moduli 2..4 - quantità come primo argomento, poi articolo. 0 significa l'intero stack secondo le regole MoveItem; non modificare l'ordine con il modulo Grab(item).
- `container` - Solo moduli 3/4: assegnazione esplicita. Senza di esso - stato.ReceivingContainer, se >0, altrimenti backpack. Le linee self/my/backpack nella destinazione significano zaino; ground - terra.
- Solo forma `timeout` - 4, millisecondi. Inviato a CompactMoveItem in attesa di conferma; le coordinate ground sono prese da self, contenitore - 0xFFFF/0xFFFF/0.

## Valore restituito

Flag numerico int: 1 — selezione interattiva accettata, oppure trasferimento accettato/confermato a seconda del modulo selezionato; 0 - guasto/articolo non adatto. Un risultato senza argomenti non significa che l'elemento è già stato trasferito.

## Comportamento

- CompactGrab mantiene la forma storica Grab(item)=1 unità. I moduli senza timeout utilizzano CompactMoveItem senza forzare un'attesa di conferma; il modulo con timeout specifica UO.Wait=true.
- Il seriale 0 dà immediatamente 0. Gli oggetti non risolti/inappropriati vengono ulteriormente controllati da MoveItem. Le regole del server, la quantità di stack e il contenitore corrente influiscono sul risultato. Tre/quattro argomenti non sono coordinate di rilascio.
- amount<=0 richiede l'intero stack. In un modulo con timeout, la pausa negativa diventa 0, ma viene effettuato almeno un controllo locale; tra i controlli UO.Wait(10). Il trasferimento parziale è confermato dalla diminuzione della quantità iniziale, il trasferimento completo è confermato dall'assegnazione e per ground X/Y/Z. Questa è un'osservazione dello stato del mondo, non una nuova risposta di protocollo dalla richiesta ID; uno stato già idoneo può dare 1 immediatamente. Il timeout dà 0 anche se la richiesta potrebbe essere già stata inviata.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Trasferisce un articolo nel contenitore specificato/ricevente oppure apre la selezione degli articoli.

```csharp
var accepted = UO.Grab();
UO.Print(accepted);
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- CompactGrab mantiene la forma storica Grab(item)=1 unità. I moduli senza timeout utilizzano CompactMoveItem senza forzare un'attesa di conferma; il modulo con timeout specifica UO.Wait=true.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lastobject")))
    {
        UO.Print(UO.Grab("lastobject"));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Il seriale 0 dà immediatamente 0. Gli oggetti non risolti/inappropriati vengono ulteriormente controllati da MoveItem. Le regole del server, la quantità di stack e il contenitore corrente influiscono sul risultato. Tre/quattro argomenti non sono coordinate di rilascio.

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
        if (Truth(UO.Exists("lastobject")))
        {
            UO.Print(UO.Grab(0, "lastobject", "backpack", 2000));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
