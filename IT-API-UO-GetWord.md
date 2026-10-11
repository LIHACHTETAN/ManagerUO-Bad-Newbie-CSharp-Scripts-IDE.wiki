[Українська](API-UO-GetWord) · [Русский](RU-API-UO-GetWord) · [English](EN-API-UO-GetWord) · [Deutsch](DE-API-UO-GetWord) · [Français](FR-API-UO-GetWord) · [Italiano](IT-API-UO-GetWord) · [Español](ES-API-UO-GetWord) · [繁體中文](ZH-TW-API-UO-GetWord) · [日本語](JA-API-UO-GetWord) · [한국어](KO-API-UO-GetWord)

# UO.GetWord

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
string UO.GetWord(object? arg0, object? arg1);
string UO.GetWord(object? arg0, object? arg1, object? arg2);
```

Ottiene una singola parola o campo dal testo. Utile per analizzare coordinate, un elenco di priorità o impostazioni di script salvate.

## Parametri

- `value` — Stringa di origine. La funzione analizza esattamente il testo trasmesso: non legge da sola la rivista, il file, l'attrezzatura o il mondo.
- `wordIndex` — Indice intero della parola da 0: 0 è il primo, 1 è il secondo. Un indice negativo e un indice non inferiore al numero di parole restituiscono una stringa vuota.
- `delimiter` — Delimitatore opzionale. Senza di esso, con "" o con un singolo spazio " ", il testo viene diviso da qualsiasi carattere di spazio Unicode, comprese tabulazioni e ritorni a capo. Un altro delimitatore è la sequenza esatta nella sua interezza: "::" significa due due punti di fila, non tutti i due punti. Le parti vuote vengono scartate; le parti non vuote non vengono ritagliate.

## Valore restituito

string: parte non vuota selezionata o "" se non è presente alcun indice. Questo è testo, non ID, type o un numero: per un numero, seleziona IsNumeric separatamente e converti il ​​valore.

## Comportamento

- Funziona localmente, senza pacchetti o azioni di gioco. GetWord e UO.GetWord chiamano lo stesso gestore; Anche GetWordCount e UO.GetWordCount sono uguali. Ogni chiamata ri-suddivide l'intero testo. Nel ciclo, salva la quantità in anticipo; Per analisi ripetute di grandi dimensioni, è preferibile archiviare i campi già analizzati in un array. Questo non è un parser CSV: le virgolette non proteggono i delimitatori, le colonne vuote vengono perse.
- GetWord · GetWordCount · IsNumeric

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. UO.GetWord - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- ReadX riceve la stringa "move 1445 1690". Prova tre parole e il nome mossa; l'indice 1 seleziona X. IsNumeric controlla il testo, Converti. ToInt32 restituisce 1445. Questa è solo una ripartizione della configurazione; il personaggio non si muove. Se il modulo non è corretto, viene restituito -1.
- ReadX richiede anche l'intero X nell'intervallo 0..65535 prima di Convert.ToInt32; NaN, infinito e frazionario X vengono rifiutati. Y non è testato qui.

```csharp
return ReadX("move   1445 1690");

dynamic ReadX(dynamic text)
{
    if (Truth(UO.GetWordCount(text) != 3))
    {
        return -1;
    }
    if (Truth(UO.GetWord(text, 0) != "move"))
    {
        return -1;
    }
    var xText = UO.GetWord(text, 1);
    if (!(Truth(IsNumeric(xText))))
    {
        return -1;
    }
    var x = Convert.ToDouble(xText);
    if (Truth(Convert.ToString(x) == "NaN") || Truth(x < 0) || Truth(x > 65535))
    {
        return -1;
    }
    if (Truth(x != Math.Truncate(x)))
    {
        return -1;
    }
    return Convert.ToInt32(x);
}

bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. UO.GetWord — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- PriorityAt ottiene la lista "mago||tank|archer|" e indice=1. Separatore | scarta gli elementi vuoti, quindi il risultato è tank. I nomi sono arbitrari; qui non registrano ClassMask né controllano gli indumenti. Utilizza le stesse regole di divisione durante il conteggio e la selezione.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return PriorityAt("mage||tank|archer|", 1);
    return null;
}

dynamic PriorityAt(dynamic names, dynamic index)
{
    return UO.GetWord(names, index, "|");
}
```

### 3. UO.GetWord - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- ReadPlace divide "Britain::Bank:west" con il delimitatore esatto ::. L'indice 1 restituisce Bank:west, lasciando i due punti interni. Se non ci sono esattamente due parti non vuote, l'helper restituisce "". Gli spazi attorno alle parti vengono preservati.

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
        return ReadPlace("Britain::Bank:west");
        return null;
    }

    dynamic ReadPlace(dynamic text)
    {
        if (Truth(UO.GetWordCount(text, "::") != 2))
        {
            return "";
        }

        return UO.GetWord(text, 1, "::");
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
