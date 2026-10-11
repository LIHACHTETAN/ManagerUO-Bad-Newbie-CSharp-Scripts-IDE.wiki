[Українська](API-UO-JournalTimer) · [Русский](RU-API-UO-JournalTimer) · [English](EN-API-UO-JournalTimer) · [Deutsch](DE-API-UO-JournalTimer) · [Français](FR-API-UO-JournalTimer) · [Italiano](IT-API-UO-JournalTimer) · [Español](ES-API-UO-JournalTimer) · [繁體中文](ZH-TW-API-UO-JournalTimer) · [日本語](JA-API-UO-JournalTimer) · [한국어](KO-API-UO-JournalTimer)

# UO.JournalTimer

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.JournalTimer(object? arg0);
```

Legge il campo timestamp di una riga all'indice corrente senza modificare la voce selezionata.

## Parametri

- `index` - Obbligatorio int - indice corrente: 0 indica la riga più recente, 1 - quella precedente. Gli indici vengono spostati quando arrivano i messaggi. Questo non è un serial, non una variante ID del modello e non un risultato positivo di InJournal.

## Valore restituito

int — etichetta discografica in millisecondi dall'inizio del runtime, compatibile con Now(). 0 per la registrazione prima dell'esecuzione; -1 per indice/ora non validi. Questa non è l'età del record o i decimi di secondo UO.Timer().

## Comportamento

- Ogni chiamata legge la posizione corrente. Per testo e campi coerenti dello stesso record, prima Journal(index), quindi GetFoundedText/Line*. I valori nulli possono essere dati reali.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Nuovo campo record: script diretto

**Parametri e flusso di esecuzione:**

- 0 è l'indice della nuova riga. Viene verificata la presenza di un buffer.
- int — etichetta discografica in millisecondi dall'inizio del runtime, compatibile con Now(). 0 per la registrazione prima dell'esecuzione; -1 per indice/ora non validi. Questa non è l'età del record o i decimi di secondo UO.Timer().

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.JournalTimer(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Campo record precedente - Funzione script

**Parametri e flusso di esecuzione:**

- 1 è la riga precedente, non serial=1.
- La voce GetFoundedText/Line* selezionata dalla ricerca non viene modificata.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.JournalTimer(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Salva il valore prima dell'azione successiva: classe di script

**Parametri e flusso di esecuzione:**

- value copia il campo al momento della chiamata. L'attesa non aggiorna la variabile.
- Per leggere nuovamente la riga corrente 0, richiamare nuovamente il comando; questa potrebbe già essere un'altra voce.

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
        var value = UO.JournalTimer(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```
