[Українська](API-UO-GetGumpsCount) · [Русский](RU-API-UO-GetGumpsCount) · [English](EN-API-UO-GetGumpsCount) · [Deutsch](DE-API-UO-GetGumpsCount) · [Français](FR-API-UO-GetGumpsCount) · [Italiano](IT-API-UO-GetGumpsCount) · [Español](ES-API-UO-GetGumpsCount) · [繁體中文](ZH-TW-API-UO-GetGumpsCount) · [日本語](JA-API-UO-GetGumpsCount) · [한국어](KO-API-UO-GetGumpsCount)

# UO.GetGumpsCount

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.GetGumpsCount();
```

Restituisce il numero di gump del server attivi.

## Parametri

Non ci sono parametri.

## Valore restituito

int >= 0 — numero di finestre, non l'indice dell'ultima finestra. 0 — l'elenco è vuoto.

## Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Verifica la presenza di Windows: script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti. count=0 significa che non ci sono finestre del server nell'elenco corrente.

```csharp
var count = UO.GetGumpsCount();
if (Truth(count == 0))
{
    UO.Print("No server gumps");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Elenco ID - funzione dello script

**Parametri e flusso di esecuzione:**

- i è l'indice con 0. Il ID risultante identifica i tipi di finestra anziché le posizioni nell'elenco.
- Se le finestre cambiano durante la passeggiata è necessario rileggere l'elenco; count non blocca l'interfaccia.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGumpsCount();
    var i = 0;
    while (Truth(i < count))
    {
        UO.Print(Hex(UO.GetGumpID(i)));
        i = i + 1;
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Leggi l'ultimo elemento dell'elenco: classe di script

**Parametri e flusso di esecuzione:**

- count-1 è l'ultimo indice dell'elenco corrente, non una garanzia della finestra più recente. info è vuoto se la finestra è scomparsa prima della lettura.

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
        var count = UO.GetGumpsCount();
        if (Truth(count > 0))
        {
            var info = UO.GetGumpInfo(count - 1);
            UO.Print(ArrayLength(info));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
