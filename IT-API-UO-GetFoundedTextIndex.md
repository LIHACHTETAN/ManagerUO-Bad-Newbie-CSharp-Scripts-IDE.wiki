[Українська](API-UO-GetFoundedTextIndex) · [Русский](RU-API-UO-GetFoundedTextIndex) · [English](EN-API-UO-GetFoundedTextIndex) · [Deutsch](DE-API-UO-GetFoundedTextIndex) · [Français](FR-API-UO-GetFoundedTextIndex) · [Italiano](IT-API-UO-GetFoundedTextIndex) · [Español](ES-API-UO-GetFoundedTextIndex) · [繁體中文](ZH-TW-API-UO-GetFoundedTextIndex) · [日本語](JA-API-UO-GetFoundedTextIndex) · [한국어](KO-API-UO-GetFoundedTextIndex)

# UO.GetFoundedTextIndex

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.GetFoundedTextIndex();
```

Restituisce l'indice corrente della voce selezionata, se è ancora memorizzato nel registro.

## Parametri

Non ci sono parametri.

## Valore restituito

int è l'indice corrente da 0 (riga più recente). -1 significa che non c'è scelta o che la voce selezionata è già stata cancellata/precedente. Questo non è il risultato di InJournal: non è necessario sottrarre 1 dall'indice.

## Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salva il testo e i campi di una singola voce nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- L'indice viene ricalcolato in base all'identità del record. Nuovi messaggi lo aumentano. Il vecchio indice memorizzato non è costante ID; per il testo, GetFoundedText è più sicuro.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Indice del record trovato - scrittura diretta

**Parametri e flusso di esecuzione:**

- Getter senza argomenti legge la selezione dello script corrente. 0 — nuova riga, -1 — nessuna riga nel buffer corrente.
- Il testo viene preso dalla voce salvata in modo che nuovi messaggi non lo sostituiscano.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var index = UO.GetFoundedTextIndex();
    var text = UO.GetFoundedText();
    UO.Print(Convert.ToString(index) + ": " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Controlla lettura successiva - Funzione script

**Parametri e flusso di esecuzione:**

- Journal(0) seleziona l'ultima voce; il controllo esclude un log vuoto.
- Per una voce valida è consentito il testo vuoto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.Journal(0);
    if (Truth(UO.GetFoundedTextIndex() >= 0))
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Aggiorna indice dopo l'attesa - Classe di script

**Parametri e flusso di esecuzione:**

- L'attesa 100 ms consente l'arrivo di nuovi messaggi. dopo trova di nuovo la stessa voce.
- dopo può aumentare o diventare -1 quando viene rimosso; GetFoundedText contiene ancora il testo salvato.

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
        if (Truth(UO.InJournal("needle") > 0))
        {
            var before = UO.GetFoundedTextIndex();
            UO.Wait(100);
            var after = UO.GetFoundedTextIndex();
            UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
