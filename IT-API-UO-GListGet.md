[Українська](API-UO-GListGet) · [Русский](RU-API-UO-GListGet) · [English](EN-API-UO-GListGet) · [Deutsch](DE-API-UO-GListGet) · [Français](FR-API-UO-GListGet) · [Italiano](IT-API-UO-GListGet) · [Español](ES-API-UO-GListGet) · [繁體中文](ZH-TW-API-UO-GListGet) · [日本語](JA-API-UO-GListGet) · [한국어](KO-API-UO-GListGet)

# UO.GListGet

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GListGet(object? arg0);
```

Legge un valore da un elenco temporaneo in base al nome della regola o del contatore.

## Parametri

- `nameValue` — object? viene convertito in una stringa. I nomi vengono confrontati senza distinzione tra maiuscole e minuscole: "bendaggio" e "BANDAGE" sono una chiave. Si consiglia un nome di stringa non vuoto; è accettabile anche un nome vuoto.

## Valore restituito

object? — valore salvato con lo stesso tipo. Se non è presente alcun tasto, int 0. Il 0 conservato è indistinguibile dall'assente GListGet; controlla i nomi

## Comportamento

- L'elenco appartiene all'istanza di runtime. Altre esecuzioni di script hanno i propri elenchi. GList non è un archivio condiviso tra profili; questi comandi non scrivono un file e non entrano in uno stato di profilo salvato. Il nuovo runtime riceve un elenco vuoto. Inoltre non è var/dichiarazione di variabile e non UO.SetGlobal.
- Il nuovo nome viene aggiunto alla fine. La ripetizione di un nome senza distinzione tra maiuscole e minuscole sostituisce il significato e l'ortografia del nome nella posizione originale. La lettura non cancella nulla. Non è possibile cancellare o aggiungere record nel mezzo di una ricerca se sono necessari indici stabili.
- Le operazioni sono locali: nessun pacchetto, nessuna ricerca di oggetti, nessuna latenza. Set/Get searches for the name sequentially; for larger sets use Dictionary. Non esiste un comando separato per eliminare una chiave in questa famiglia; Clear clears all entries.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. GListGet - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- BANDAGE trova la chiave della benda. 0x0E21 - graphic benda, non la sua unica serial.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var graphic = UO.GListGet("BANDAGE");
if (Truth(graphic == 0x0E21))
{
    UO.Print("Bandage rule selected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. GListGet — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- La funzione completa HasEntry scorre i nomi; quindi 0 in elaborato è diverso da mancante. Per le chiavi proprie, qui vengono utilizzati i nomi ASCII.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. GListGet - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- ritardo: numero di millisecondi; UO.Wait viene chiamato solo per un valore compreso nell'intervallo 50–5000. L'esempio attende 350 ms.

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
        UO.GListClear();
        UO.GListSet("delay", 350);
        var delayMs = UO.GListGet("delay");
        if (Truth(delayMs >= 50) && Truth(delayMs <= 5000))
        {
            await Delay(delayMs);
        }
        else
        {
            UO.Print("Delay outside the accepted range");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
