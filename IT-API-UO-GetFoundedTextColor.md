[Українська](API-UO-GetFoundedTextColor) · [Русский](RU-API-UO-GetFoundedTextColor) · [English](EN-API-UO-GetFoundedTextColor) · [Deutsch](DE-API-UO-GetFoundedTextColor) · [Français](FR-API-UO-GetFoundedTextColor) · [Italiano](IT-API-UO-GetFoundedTextColor) · [Español](ES-API-UO-GetFoundedTextColor) · [繁體中文](ZH-TW-API-UO-GetFoundedTextColor) · [日本語](JA-API-UO-GetFoundedTextColor) · [한국어](KO-API-UO-GetFoundedTextColor)

# UO.GetFoundedTextColor

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
string UO.GetFoundedTextColor();
```

Restituisce il colore della voce di registro selezionata.

## Parametri

Non ci sono parametri.

## Valore restituito

string - UO hue nel formato 0x0044 (4 cifre esadecimali). Nessuna scelta - 0x0000; Per un messaggio è accettabile anche hue=0. Questo non è RGB.

## Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salva il testo e i campi di una singola voce nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- Getter non esegue una ricerca e non seleziona la riga più recente. I valori nulli/vuoti possono essere dati validi; considerare il risultato della ricerca.
- Directory primaria: https://forum.yoko.com.ua/viewtopic.php?p=27633.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Campo di lettura dopo la ricerca - script diretto

**Parametri e flusso di esecuzione:**

- avviso: un esempio del testo cercato. Getter viene chiamato senza parametri solo dopo una ricerca riuscita.
- string - UO hue nel formato 0x0044 (4 cifre esadecimali). Nessuna scelta - 0x0000; Per un messaggio è accettabile anche hue=0. Questo non è RGB.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.GetFoundedTextColor();
    UO.Print("Hue: " + Convert.ToString(value));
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
    var value = UO.GetFoundedTextColor();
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
            var saved = UO.GetFoundedTextColor();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
