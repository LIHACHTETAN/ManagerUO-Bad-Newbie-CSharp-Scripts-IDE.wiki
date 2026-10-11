[Українська](API-UO-CharacterTitle) · [Русский](RU-API-UO-CharacterTitle) · [English](EN-API-UO-CharacterTitle) · [Deutsch](DE-API-UO-CharacterTitle) · [Français](FR-API-UO-CharacterTitle) · [Italiano](IT-API-UO-CharacterTitle) · [Español](ES-API-UO-CharacterTitle) · [繁體中文](ZH-TW-API-UO-CharacterTitle) · [日本語](JA-API-UO-CharacterTitle) · [한국어](KO-API-UO-CharacterTitle)

# UO.CharacterTitle

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
string UO.CharacterTitle();
```

Legge il titolo del personaggio.

## Parametri

Non ci sono parametri.

## Valore restituito

string è un titolo noto al cliente. Una stringa vuota indica un valore vuoto/sconosciuto o nessun oggetto. Questo non è serial o un percorso del profilo. Il nome/titolo del gioco non è tradotto dalla lingua IDE.

## Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Mostra testo dopo il login - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono parametri: viene letto self.
- La stringa vuota viene gestita in modo esplicito; questo non è il testo "0".

```csharp
var text = UO.CharacterTitle();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Aggiungi testo al messaggio di registro - funzione script

**Parametri e flusso di esecuzione:**

- Il tuo carattere viene letto, il valore viene memorizzato come una linea.
- L'operatore + unisce le stringhe; Convert.ToString non è necessario per questo risultato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.CharacterTitle();
    UO.Print("Player титул: " + text);
    return null;
}
```

### 3. Confronta due istantanee: classe scenario

**Parametri e flusso di esecuzione:**

- Entrambi i bandi si riferiscono a self; UO.Wait imposta la pausa 1000 ms.
- La differenza potrebbe significare aggiornare i dati o lasciare il mondo. L'esempio non modifica il nome o il titolo.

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
        var previous = UO.CharacterTitle();
        await Delay(1000);
        var current = UO.CharacterTitle();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
