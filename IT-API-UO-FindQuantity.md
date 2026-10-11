[Українська](API-UO-FindQuantity) · [Русский](RU-API-UO-FindQuantity) · [English](EN-API-UO-FindQuantity) · [Deutsch](DE-API-UO-FindQuantity) · [Français](FR-API-UO-FindQuantity) · [Italiano](IT-API-UO-FindQuantity) · [Español](ES-API-UO-FindQuantity) · [繁體中文](ZH-TW-API-UO-FindQuantity) · [日本語](JA-API-UO-FindQuantity) · [한국어](KO-API-UO-FindQuantity)

# UO.FindQuantity

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.FindQuantity();
```

Legge la quantità corrente nel primo risultato della ricerca.

## Parametri

Non ci sono parametri.

## Valore restituito

int - Importo attuale dell'articolo con serial FindItem, 1 per un personaggio esistente, 0 per un oggetto mancante/eliminato. Gli altri stack trovati non sono cumulativi. A differenza di FindFullQuantity, la quantità viene letta dall'oggetto corrente quando viene chiamato.

## Comportamento

- I dati appartengono all'ultima ricerca normale di questo script. FindType con argomenti 1–5, FindTypeEx, Count/CountEx/CountGround sostituiscono i risultati. Non sono necessari comandi avanzati di caratteri filtrati per modificare questa istantanea.
- Una nuova ricerca senza corrispondenze cancella FindItem, FindCount e FindFullQuantity e cancella GetFoundItems. La sola lettura di un risultato non attiva una nuova ricerca.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Misura i risultati della ricerca sull'oro: script diretto

**Parametri e flusso di esecuzione:**

- type=0x0EED – oro; colore=-1 — qualsiasi hue; backpack - solo il contenuto diretto dello zaino in questo formato FindType.
- int - Importo attuale dell'articolo con serial FindItem, 1 per un personaggio esistente, 0 per un oggetto mancante/eliminato. Gli altri stack trovati non sono cumulativi. A differenza di FindFullQuantity, la quantità viene letta dall'oggetto corrente quando viene chiamato.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindQuantity();
UO.Print(Convert.ToString(value));
```

### 2. Confronta elementi e unità - Funzione script

**Parametri e flusso di esecuzione:**

- Tutte e quattro le letture appartengono a una ricerca finché non viene richiamata un'altra ricerca nel mezzo.
- Ad esempio, due pile di 50: Oggetti=2, Prima pila=50, Tutte le unità=100; Il primo ID contiene l'unico ID di uno stack.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 3. Salva il risultato fino alla ricerca successiva - classe di script

**Parametri e flusso di esecuzione:**

- Il primo type è oro, il secondo 0x0F7A è un tipo separato di reagente. La nuova squadra cambia l'inquadratura complessiva.
- salvato rimane il numero della prima ricerca. La seconda lettura si applica al reagente anche se non c'è corrispondenza.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindQuantity();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindQuantity()));
        return null;
    }
}
```
