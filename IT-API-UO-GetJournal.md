[Українська](API-UO-GetJournal) · [Русский](RU-API-UO-GetJournal) · [English](EN-API-UO-GetJournal) · [Deutsch](DE-API-UO-GetJournal) · [Français](FR-API-UO-GetJournal) · [Italiano](IT-API-UO-GetJournal) · [Español](ES-API-UO-GetJournal) · [繁體中文](ZH-TW-API-UO-GetJournal) · [日本語](JA-API-UO-GetJournal) · [한국어](KO-API-UO-GetJournal)

# UO.GetJournal

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
string UO.GetJournal(object? arg0);
```

Legge il testo di una riga all'indice corrente e seleziona quella voce per GetFoundedText/Line*.

## Parametri

- `index` - Obbligatorio int - indice corrente: 0 indica la riga più recente, 1 - quella precedente. Gli indici vengono spostati quando arrivano i messaggi. Questo non è un serial, non una variante ID del modello e non un risultato positivo di InJournal.
- `StringIndex` - Obbligatorio int - indice corrente: 0 indica la riga più recente, 1 - quella precedente. Gli indici vengono spostati quando arrivano i messaggi. Questo non è un serial, non una variante ID del modello e non un risultato positivo di InJournal.

## Valore restituito

string — testo della riga o una riga vuota se l'indice non è corretto/il giornale è vuoto. Una riga esistente può anche avere testo vuoto: dopo la lettura, LineIndex >= 0 conferma che la voce è stata selezionata. Non è il numero di righe.

## Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salva il testo e i campi di una singola voce nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- Reset a lettura diretta ID alternative; GetFoundedTextID/FoundedParamId è seguito da 0. Journal stesso non ricalcola LineCount.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. L'ultima riga e il suo autore sono una sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- 0 è la linea più recente. Innanzitutto vengono letti il ​​testo e l'autore, quindi viene visualizzato il risultato.
- Print può aggiungere un messaggio; il testo/autore salvato si riferisce alla voce precedentemente selezionata.

```csharp
var text = UO.GetJournal(0);
var author = UO.LineName();
UO.Print(author + ": " + text);
```

### 2. La riga precedente, se esiste, è una funzione di script

**Parametri e flusso di esecuzione:**

- 1 è la voce precedente, HighJournal è l'indice massimo disponibile.
- Il registro potrebbe cambiare tra una chiamata e l'altra. Per i dati di una riga già trovata, utilizzare GetFoundedText.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var text = UO.GetJournal(1);
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Distinguere il testo vuoto da quello senza stringa: classe di script

**Parametri e flusso di esecuzione:**

- LineIndex=-1 significa che la voce selezionata è mancante/eliminata. Len(testo)=0 di per sé non significa questo.
- Memorizzare il risultato del test finché l'output diagnostico non viene aggiunto al registro.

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
        var text = UO.GetJournal(0);
        var index = UO.LineIndex();
        if (Truth(index < 0))
        {
            UO.Print("No record");
        }
        else
        {
            UO.Print("Text length: " + Convert.ToString(Len(text)));
        }

        return null;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
