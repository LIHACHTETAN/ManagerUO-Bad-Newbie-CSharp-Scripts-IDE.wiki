[Українська](API-UO-LastMessage) · [Русский](RU-API-UO-LastMessage) · [English](EN-API-UO-LastMessage) · [Deutsch](DE-API-UO-LastMessage) · [Français](FR-API-UO-LastMessage) · [Italiano](IT-API-UO-LastMessage) · [Español](ES-API-UO-LastMessage) · [繁體中文](ZH-TW-API-UO-LastMessage) · [日本語](JA-API-UO-LastMessage) · [한국어](KO-API-UO-LastMessage)

# UO.LastMessage

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
string UO.LastMessage();
```

Legge il testo della voce di registro locale più recente.

## Parametri

Non ci sono parametri.

## Valore restituito

string — testo della nuova voce; stringa vuota se non è presente alcun registro o la voce stessa contiene testo vuoto.

## Comportamento

- Questo getter legge la nuova voce ma mantiene la vecchia selezione GetFoundedText/Line*. Per selezionare l'ultima voce, utilizzare LastJournalMessage o Journal(0).
- Directory primaria: https://forum.yoko.com.ua/viewtopic.php?p=27633.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Leggi e salva testo - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti; text copia l'ultima riga corrente.
- La stampa dopo la lettura potrebbe diventare essa stessa l'ultimo messaggio.

```csharp
var text = UO.LastMessage();
UO.Print(text);
```

### 2. Controlla la sottostringa - funzione dello script

**Parametri e flusso di esecuzione:**

- FindText restituisce la posizione da 1 o 0. Viene controllata solo l'ultima riga.
- Per cercare nell'intero registro, utilizzare InJournal.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.LastMessage();
    if (Truth(FindText(text, "bank") > 0))
    {
        UO.Print("Text contains bank");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

### 3. Confronta con il risultato della ricerca: classe di script

**Parametri e flusso di esecuzione:**

- la corrispondenza viene salvata fino alla lettura dell'ultima, quindi non cambia con una nuova selezione.
- L'ultimo messaggio potrebbe essere diverso da quello trovato; trovato > 0 significa ricerca riuscita.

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
        var found = UO.InJournal("needle");
        var matched = UO.GetFoundedText();
        var latest = UO.LastMessage();
        UO.Print("Found: " + matched);
        UO.Print("Latest: " + latest);
        return null;
    }
}
```
