[Українська](API-UO-HighJournal) · [Русский](RU-API-UO-HighJournal) · [English](EN-API-UO-HighJournal) · [Deutsch](DE-API-UO-HighJournal) · [Français](FR-API-UO-HighJournal) · [Italiano](IT-API-UO-HighJournal) · [Español](ES-API-UO-HighJournal) · [繁體中文](ZH-TW-API-UO-HighJournal) · [日本語](JA-API-UO-HighJournal) · [한국어](KO-API-UO-HighJournal)

# UO.HighJournal

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.HighJournal();
```

Restituisce l'indice di log massimo disponibile.

## Parametri

Non ci sono parametri.

## Valore restituito
int: -1 quando il caricatore è vuoto; altrimenti il ​​numero di record memorizzati meno 1 è l'indice del record più vecchio disponibile. Journal/GetJournal utilizza indici zero dalla nuova voce alla vecchia voce; un risultato positivo InJournal utilizza un conteggio singolo diverso.

## Comportamento

- Nuovi messaggi e pulizia cambiano i confini. L'ordine qui è Journal(0) dalla nuova voce alla vecchia voce.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Controlla le voci: script diretto

**Parametri e flusso di esecuzione:**

- Un limite negativo indica un buffer vuoto.
- Se il buffer non è vuoto, Journal(0) legge una nuova voce.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Numero di righe disponibili - funzione dello script

**Parametri e flusso di esecuzione:**

- HighJournal=-1 quando il log è vuoto, quindi totale=0. LowJournal descrive il limite inferiore, non il numero di righe.
- Questo è il numero totale di righe archiviate localmente; LineCount si riferisce all'ultima ricerca.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var total = UO.HighJournal() + 1;
    UO.Print("Rows: " + Convert.ToString(total));
    return null;
}
```

### 3. Leggi la riga sul bordo - Classe di script

**Parametri e flusso di esecuzione:**

- l'indice viene passato direttamente al Journal, senza sottrarre uno.
- L'indice potrebbe spostarsi con i messaggi in arrivo; Il buffer non viene congelato tra le chiamate.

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
        var index = UO.HighJournal();
        if (Truth(index >= 0))
        {
            var text = UO.Journal(index);
            UO.Print(text);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
