[Українська](API-UO-LineTextFont) · [Русский](RU-API-UO-LineTextFont) · [English](EN-API-UO-LineTextFont) · [Deutsch](DE-API-UO-LineTextFont) · [Français](FR-API-UO-LineTextFont) · [Italiano](IT-API-UO-LineTextFont) · [Español](ES-API-UO-LineTextFont) · [繁體中文](ZH-TW-API-UO-LineTextFont) · [日本語](JA-API-UO-LineTextFont) · [한국어](KO-API-UO-LineTextFont)

# UO.LineTextFont

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.LineTextFont();
```

Restituisce il carattere della voce di registro selezionata.

## Parametri

Non ci sono parametri.

## Valore restituito

int — UO font ID del record selezionato (0…255 nel client); nessuna scelta 0. Questo è il carattere del gioco ID, non la dimensione del carattere IDE.

## Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salva il testo e i campi di una singola voce nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- Getter non esegue una ricerca e non seleziona la riga più recente. I valori nulli/vuoti possono essere dati validi; considerare il risultato della ricerca.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Campo di lettura dopo la ricerca - script diretto

**Parametri e flusso di esecuzione:**

- avviso: un esempio del testo cercato. Getter viene chiamato senza parametri solo dopo una ricerca riuscita.
- int — UO font ID del record selezionato (0…255 nel client); nessuna scelta 0. Questo è il carattere del gioco ID, non la dimensione del carattere IDE.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineTextFont();
    UO.Print("Font ID: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Campo di lettura di una riga specifica - funzione dello script

**Parametri e flusso di esecuzione:**

- Journal(0) seleziona una nuova voce. indice e valore vengono letti prima di Print.
- Il controllo dell'indice permette di distinguere tra l'assenza di un record e un campo valido nullo o vuoto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineTextFont();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Salva campo prima della ricerca successiva - Classe script

**Parametri e flusso di esecuzione:**

- La prima ricerca seleziona il successo, la seconda sostituisce o reimposta la selezione. salvato contiene già una copia del campo obbligatorio.
- Il var salvato non cambia con una nuova ricerca, cancellazione o ricezione di messaggi.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineTextFont();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
