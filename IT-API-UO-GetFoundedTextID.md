[Українська](API-UO-GetFoundedTextID) · [Русский](RU-API-UO-GetFoundedTextID) · [English](EN-API-UO-GetFoundedTextID) · [Deutsch](DE-API-UO-GetFoundedTextID) · [Français](FR-API-UO-GetFoundedTextID) · [Italiano](IT-API-UO-GetFoundedTextID) · [Español](ES-API-UO-GetFoundedTextID) · [繁體中文](ZH-TW-API-UO-GetFoundedTextID) · [日本語](JA-API-UO-GetFoundedTextID) · [한국어](KO-API-UO-GetFoundedTextID)

# UO.GetFoundedTextID

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.GetFoundedTextID();
```

Restituisce il numero dell'alternativa del modello di ricerca corrispondente.

## Parametri

Non ci sono parametri.

## Valore restituito

int è l'indice da 0 nell'elenco delle alternative non vuote fino a |: successo|fallito dà 0 per successo e 1 per fallito. Se sono presenti più alternative adatte, viene presa la prima nel modello. Senza partita o dopo un diretto Journal anche 0. Questo non è il serial dell'autore, né il numero di riga, né il type del messaggio.

## Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salva il testo e i campi di una singola voce nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- Per prima cosa controlla il risultato della ricerca > 0. Il valore di 0 di per sé non conferma il successo. Gli spazi marginali e le alternative vuote vengono rimossi prima della numerazione.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  . In questo adattamento, ID sta per alternativa, i campi autore e tipo sono disponibili separatamente tramite LineID/LineMsgType.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Due risultati: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- il successo è un'alternativa a 0, il fallimento è un'alternativa a 1. Il successo della ricerca viene controllato separatamente.
- Questa è l'analisi del testo, non la conferma di un'operazione di gioco da parte del server.

```csharp
if (Truth(UO.InJournal("success|failed") > 0))
{
    var outcome = UO.GetFoundedTextID();
    if (Truth(outcome == 0))
    {
        UO.Print("Success text");
    }
    else
    {
        UO.Print("Failure text");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Tre selezioni senza maiuscole e minuscole - funzione script

**Parametri e flusso di esecuzione:**

- -1 disabilita il registro. I risultati 0, 1, 2 corrispondono all'ordine delle alternative.
- Se la stringa contiene più opzioni, viene restituito il primo modello corrispondente in ordine.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.InJournal("mining|ore|empty", -1) > 0))
    {
        var kind = UO.GetFoundedTextID();
        UO.Print("Alternative: " + Convert.ToString(kind));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Salva risultato prima di leggere un'altra riga - Classe di script

**Parametri e flusso di esecuzione:**

- Journal(0) modifica la scelta e reimposta le alternative ID, quindi il risultato viene memorizzato in anticipo.
- La nuova chiamata getter dopo Journal non descrive più il modello precedente.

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
        if (Truth(UO.InJournal("success|failed") > 0))
        {
            var outcome = UO.GetFoundedTextID();
            var latest = UO.Journal(0);
            UO.Print("Saved outcome: " + Convert.ToString(outcome));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
