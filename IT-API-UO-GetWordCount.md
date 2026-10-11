[Українська](API-UO-GetWordCount) · [Русский](RU-API-UO-GetWordCount) · [English](EN-API-UO-GetWordCount) · [Deutsch](DE-API-UO-GetWordCount) · [Français](FR-API-UO-GetWordCount) · [Italiano](IT-API-UO-GetWordCount) · [Español](ES-API-UO-GetWordCount) · [繁體中文](ZH-TW-API-UO-GetWordCount) · [日本語](JA-API-UO-GetWordCount) · [한국어](KO-API-UO-GetWordCount)

# UO.GetWordCount

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.GetWordCount(object? arg0);
int UO.GetWordCount(object? arg0, object? arg1);
```

Conta i campi di testo non vuoti. Consente di verificare il numero di coordinate prima dell'analisi e di determinare i limiti di enumerazione dell'elenco.

## Parametri

- `value` — Stringa di origine. La funzione analizza esattamente il testo trasmesso: non legge da sola la rivista, il file, l'attrezzatura o il mondo.
- `delimiter` — Delimitatore opzionale. Senza di esso, con "" o con un singolo spazio " ", il testo viene diviso da qualsiasi carattere di spazio Unicode, comprese tabulazioni e ritorni a capo. Un altro delimitatore è la sequenza esatta nella sua interezza: "::" significa due due punti di fila, non tutti i due punti. Le parti vuote vengono scartate; le parti non vuote non vengono ritagliate.

## Valore restituito

int — numero di parti non vuote. Una stringa vuota e una stringa solo delimitata producono 0. Questo è un contatore, non un bool: anche 2 è un risultato valido; controlla il conteggio > 0 o la quantità esatta di cui hai bisogno.

## Comportamento

- Funziona localmente, senza pacchetti o azioni di gioco. GetWord e UO.GetWord chiamano lo stesso gestore; Anche GetWordCount e UO.GetWordCount sono uguali. Ogni chiamata ri-suddivide l'intero testo. Nel ciclo, salva la quantità in anticipo; Per analisi ripetute di grandi dimensioni, è preferibile archiviare i campi già analizzati in un array. Questo non è un parser CSV: le virgolette non proteggono i delimitatori, le colonne vuote vengono perse.
- GetWord · GetWordCount · IsNumeric

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. UO.GetWordCount - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- HasPoint accetta "1445 1690 0". Richiede esattamente tre parole e testo numerico in ciascuna, quindi restituisce 1; altrimenti 0. Questo è solo un controllo del modulo e non della validità della mappa, dei confini delle coordinate o della percorribilità. GetWordCount qui restituisce 3 e bool viene restituito dal nostro helper.
- HasPoint rifiuta inoltre NaN e gli infiniti, che IsNumeric stesso può accettare. Sono ammessi numeri finiti frazionari; Prima del movimento è necessario un controllo separato di tutte le coordinate del gioco.

```csharp
return HasPoint("1445 1690 0");

dynamic HasPoint(dynamic text)
{
    if (Truth(UO.GetWordCount(text) != 3))
    {
        return 0;
    }
    var i = 0;
    while (Truth(i < 3))
    {
        if (!(Truth(IsNumeric(UO.GetWord(text, i)))))
        {
            return 0;
        }
        var value = Convert.ToString(Convert.ToDouble(UO.GetWord(text, i)));
        if (Truth(value == "NaN") || Truth(value == "Infinity") || Truth(value == "-Infinity"))
        {
            return 0;
        }
        i = i + 1;
    }
    return 1;
}

bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. UO.GetWordCount — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- JoinPriorities ottiene "mago||tank|archer|". Conta tre elementi non vuoti una volta, scorre gli indici 0..2 e restituisce "mago > carro armato > arciere". Inizio, fine e ripetizione | non creare una priorità separata.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return JoinPriorities("mage||tank|archer|");
    return null;
}

dynamic JoinPriorities(dynamic names)
{
    var count = UO.GetWordCount(names, "|");
    var i = 0;
    var result = "";
    while (Truth(i < count))
    {
        if (Truth(i > 0))
        {
            result = result + " > ";
        }

        result = result + UO.GetWord(names, i, "|");
        i = i + 1;
    }

    return result;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. UO.GetWordCount - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- CountPlaces ottiene "Britain::Bank:west::". Il separatore :: fornisce due campi, il campo vuoto finale viene rimosso: il risultato è 2. Singolo: Bank:west non divide il testo all'interno. Questo non è un elenco di città dal client, ma un esempio del formato di configurazione.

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
        return CountPlaces("Britain::Bank:west::");
        return null;
    }

    dynamic CountPlaces(dynamic text)
    {
        return UO.GetWordCount(text, "::");
    }
}
```
