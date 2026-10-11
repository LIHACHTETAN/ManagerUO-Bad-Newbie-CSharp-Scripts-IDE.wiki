[Українська](API-UO-TerminateAll) · [Русский](RU-API-UO-TerminateAll) · [English](EN-API-UO-TerminateAll) · [Deutsch](DE-API-UO-TerminateAll) · [Français](FR-API-UO-TerminateAll) · [Italiano](IT-API-UO-TerminateAll) · [Español](ES-API-UO-TerminateAll) · [繁體中文](ZH-TW-API-UO-TerminateAll) · [日本語](JA-API-UO-TerminateAll) · [한국어](KO-API-UO-TerminateAll)

# UO.TerminateAll

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.TerminateAll();
```

## Parametri

Non ci sono parametri.

## Valore restituito

void: nessun risultato. Il comando richiede l'annullamento di tutte le esecuzioni correnti e restituisce il controllo al codice chiamante se non è stato annullato. I thread di lavoro vengono ripuliti dopo l'attivazione dei controlli di annullamento.

## Comportamento

- La sintassi esatta è UO.TerminateAll(), senza spazi all'interno del nome e senza argomenti. UO.Terminate("all") è supportato come notazione alternativa compatibile.
- Interrompe le procedure in esecuzione, le procedure sospese manualmente e con punti di interruzione, le attese integrate e le esecuzioni ritardate registrate. Richiamare quando non c'è lavoro è sicuro.
- La rimozione delle attrazioni locali e dei percorsi automatici tiene conto dei loro proprietari. Il percorso rimanente dello script interrotto viene annullato nel thread del gioco; il nuovo percorso dell'utente che lo ha sostituito viene salvato. I pacchetti motion già inviati non verranno annullati.
- Annulla non ripristina le azioni già inviate al server. Il codice del plug-in nativo di terze parti senza supporto per la cancellazione non può essere distrutto in modo sicuro insieme allo streaming. Sono consentiti nuovi avvii espliciti dopo l'esecuzione del comando; quando la casella è abilitata, aspettano che lo spazio si liberi, nel senso che il tentativo viene saltato anziché messo in coda fino al completamento della pulizia.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Impedisce a tutti gli script di controllare all'interno di uno script funzionante - script diretto

**Parametri e flusso di esecuzione:**

- TerminateAll non ha parametri. La condizione UO.Dead() verifica la morte del personaggio prima dell'iterazione successiva.
- Quando la condizione è soddisfatta, sia l'attuale esecuzione principale che quelle rimanenti C# vengono annullate. Il messaggio Print si trova prima dell'arresto perché dopo di esso il codice per questa procedura si interrompe.
- WaitAsync(250) specifica la pausa 250 millisecondi tra i controlli in questo esempio. Il comando stop non modifica la lunghezza delle normali pause dello script.

```csharp
for (int cycle = (int)(1); cycle <= 10; cycle += (int)(1))
{
    if (Truth(UO.Dead()))
    {
        UO.Print("Character is dead: stopping all C# scripts");
        UO.TerminateAll();
    }
    await Delay(250);
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Modulo compatibile con la funzione all-script

**Parametri e flusso di esecuzione:**

- Questa notazione alternativa utilizza UO.Terminate con un parametro subrutineName="all". Questo è l'equivalente di UO.TerminateAll().
- La stringa all è un valore speciale, non il nome della procedura che deve essere dichiarata. Anche EmergencyStop viene cancellato.
- Per la chiave di gioco di emergenza, utilizzare il comando a riga singola del primo esempio: la procedura separata EmergencyStop è essa stessa soggetta al divieto di esecuzioni parallele.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print("Stopping all C# scripts");
    UO.Terminate("all");
    return null;
}
```

### 3. Arresta il funzionamento generale se un oggetto richiesto diventa non disponibile - classe script

**Parametri e flusso di esecuzione:**

- GetSerial memorizza serial l'oggetto richiesto, qui il proprio zaino. Exists=0 significa che questo oggetto è attualmente sconosciuto al client.
- TerminateAll viene chiamato senza argomenti solo quando la condizione selezionata viene violata. Questa politica interrompe tutte le procedure, non solo il lavoro su un determinato zaino.
- Innanzitutto viene visualizzato il motivo dell'arresto. Una volta effettuata la richiesta di cancellazione, viene chiusa anche la procedura in corso; non si può contare sull'azione successiva.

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
        var bag = UO.GetSerial("backpack");
        if (Truth(UO.Exists(bag) == 0))
        {
            UO.Print("Required backpack is unavailable: stopping all scripts");
            UO.TerminateAll();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Interrompi tutto il lavoro dopo aver perso la connessione: script diretto

**Parametri e flusso di esecuzione:**

- Se non c'è connessione, tutti gli avvii vengono interrotti. Il comando non restituisce il numero di script annullati e annulla anche l'esecuzione corrente.

```csharp
if (UO.Connected() == 0)
{
    UO.Print("Disconnected: requesting cancellation of every active script");
    UO.TerminateAll();
}
```
