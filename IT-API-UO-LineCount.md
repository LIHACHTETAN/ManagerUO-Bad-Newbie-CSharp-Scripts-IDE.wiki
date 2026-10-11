[Українська](API-UO-LineCount) · [Русский](RU-API-UO-LineCount) · [English](EN-API-UO-LineCount) · [Deutsch](DE-API-UO-LineCount) · [Français](FR-API-UO-LineCount) · [Italiano](IT-API-UO-LineCount) · [Español](ES-API-UO-LineCount) · [繁體中文](ZH-TW-API-UO-LineCount) · [日本語](JA-API-UO-LineCount) · [한국어](KO-API-UO-LineCount)

# UO.LineCount

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.LineCount();
```

Legge il numero di righe corrispondenti dall'ultima ricerca.

## Parametri

Non ci sono parametri.

## Valore restituito

int è il numero di record corrispondenti nell'ultima area controllata. 0 se non ci sono corrispondenze; per newestOnly=true non più di 1. Questo non è il numero di righe nell'intero log, né il numero di occorrenze di una sottostringa in un messaggio, né la posizione del testo trovato.

## Comportamento

- La ricerca prende in considerazione limite, tempo, serial, hue e un argomento SetJournalLine. Diretto Journal/GetJournal non ricalcola il contatore. La pulizia lo ripristina. Il contatore appartiene al bridge dello script corrente.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Tutte le corrispondenze sono script diretti

**Parametri e flusso di esecuzione:**

- Cerca senza limiti e registrati. Vengono contate le linee, non il numero di minerali all'interno della linea.
- risultato — posizione più 1; fiammiferi: una quantità separata.

```csharp
var result = UO.InJournal("ore", -1);
var matches = UO.LineCount();
UO.Print(Convert.ToString(matches));
```

### 2. Le corrispondenze tra le ultime dieci righe sono una funzione dello script

**Parametri e flusso di esecuzione:**

- 10 — linee massime da controllare; viene preso in considerazione il caso.
- Il conteggio può variare da 0 a 10, anche se ci sono molte più partite più vecchie.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var result = UO.InJournal("ore", 10);
    UO.Print(Convert.ToString(UO.LineCount()));
    return null;
}
```

### 3. Ricerca di fine anticipata - Lezione di script

**Parametri e flusso di esecuzione:**

- serial/color=-1, time=0/0 — i filtri sono disabilitati. true interrompe la ricerca alla prima riga corrispondente.
- checkedMatches è uguale a 0 o 1 e non indica il numero totale di corrispondenze nell'intero registro.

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
        var result = UO.InJournal("ore", -1, -1, 0, 0, true, false);
        var checkedMatches = UO.LineCount();
        UO.Print(Convert.ToString(checkedMatches));
        return null;
    }
}
```
