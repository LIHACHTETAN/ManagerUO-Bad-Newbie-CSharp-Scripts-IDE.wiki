[Українська](API-UO-GetClilocByID) · [Русский](RU-API-UO-GetClilocByID) · [English](EN-API-UO-GetClilocByID) · [Deutsch](DE-API-UO-GetClilocByID) · [Français](FR-API-UO-GetClilocByID) · [Italiano](IT-API-UO-GetClilocByID) · [Español](ES-API-UO-GetClilocByID) · [繁體中文](ZH-TW-API-UO-GetClilocByID) · [日本語](JA-API-UO-GetClilocByID) · [한국어](KO-API-UO-GetClilocByID)

# UO.GetClilocByID

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetClilocByID(object? arg0, object? arg1);
```

Traduce il modello clicoc dai file di gioco e sostituisce i parametri passati.

## Parametri

- `ClilocID` - Obbligatorio int - ID di un messaggio localizzato, non serial di un oggetto e non graphic. Ad esempio, il numero dalla riga[0] del risultato GetTooltipRec.
- `Params` — Array<string> obbligatorio di sostituzioni nell'ordine ~1_...~, ~2_...~. È consentito un valore scalare: diventa un array di una stringa. Per un modello senza parametri, puoi passare una stringa vuota. L'elemento #number si riferisce ad un altro clicoc. Gli elementi vengono convertiti in stringhe; È preferibile passare le stringhe in modo esplicito.

## Valore restituito

string: modello tradotto con sostituzioni da Params. Se non è presente alcun caricatore cliloc, viene restituita una stringa vuota. Se ID è sconosciuto, caricato ClilocLoader restituisce il testo diagnostico MegaCliloc: mancante con questo numero e parametri sostituiti. Non restituisce clicoc ID o un segno di successo.

## Comportamento

- Per le proprietà dell'oggetto, prima GetTooltipRec(ObjID): il numero del messaggio e l'oggetto sono diversi ID. Per il testo già pronto di tutte le proprietà, utilizzare GetTooltip(ObjID).

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Modello senza caratteri jolly - script diretto

**Parametri e flusso di esecuzione:**

- ClilocID=1042971 — numero di esempio; sostituisci con quello che ti serve. Params è una stringa vuota passata come un singolo valore vuoto.
- Per un modello senza contrassegni jolly, un parametro vuoto non modifica il testo. Se il modello prevede dati, passare un array come nell'esempio seguente.

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```

### 2. Passa due valori: funzione script

**Parametri e flusso di esecuzione:**

- ClilocID=1042971 è un esempio di modello. args[0] e args[1] occupano le posizioni del primo e del secondo parametro.
- La dichiarazione della variabile indice[1] crea due elementi: da 0 a 1. Utilizza il modello ID, che prevede parametri corrispondenti.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] args = new dynamic[checked((int)(1) + 1)];
    args[0] = "iron";
    args[1] = "ingot";
    UO.Print(UO.GetClilocByID(1042971, args));
    return null;
}
```

### 3. Traduci la prima proprietà immobiliare - classe di script

**Parametri e flusso di esecuzione:**

- Il primo argomento sono le proprietà clilocID; il secondo è la sua serie di parametri già pronti.
- Viene verificata la presenza di almeno un record. Tutti i parametri vengono ricevuti dal server e trasmessi insieme al loro ID.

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
        var rows = UO.GetTooltipRec("lasttarget");
        if (Truth(ArrayLength(rows) > 0))
        {
            var row = rows[0];
            UO.Print(UO.GetClilocByID(row[0], row[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
