[Українська](API-UO-IsGump) · [Русский](RU-API-UO-IsGump) · [English](EN-API-UO-IsGump) · [Deutsch](DE-API-UO-IsGump) · [Français](FR-API-UO-IsGump) · [Italiano](IT-API-UO-IsGump) · [Español](ES-API-UO-IsGump) · [繁體中文](ZH-TW-API-UO-IsGump) · [日本語](JA-API-UO-IsGump) · [한국어](KO-API-UO-IsGump)

# UO.IsGump

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.IsGump();
```

Controlla se c'è almeno un server gump attivo.

## Parametri

Non ci sono parametri.

## Valore restituito

int — 1, se la lista non è vuota; 0 se vuoto. Questo è un segno di disponibilità, non il numero di finestre.

## Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Lettura condizionale - Script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti. GetGumpInfo(0) legge il primo elemento e può restituire un array vuoto se la finestra è già stata chiusa.

```csharp
if (Truth(UO.IsGump()))
{
    var info = UO.GetGumpInfo(0);
    UO.Print(ArrayLength(info));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Distinguere tra quantità e presenza - funzione dello script

**Parametri e flusso di esecuzione:**

- Con tre finestre stabili presenti=1, conteggio=3.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var present = UO.IsGump();
    var count = UO.GetGumpsCount();
    UO.Print(Convert.ToString(present) + "/" + Convert.ToString(count));
    return null;
}
```

### 3. Attesa limitata - Classe di script

**Parametri e flusso di esecuzione:**

- Attendere al massimo circa 3000 ms, controllare ogni 50 ms. Il regalo finale mostra lo stato dopo l'attesa.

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
        var started = Now();
        while (Truth(UO.IsGump() == 0) && Truth(Now() - started < 3000))
        {
            await Delay(50);
        }

        var present = UO.IsGump();
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
