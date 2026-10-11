[Українська](API-UO-GetBuffBarInfo) · [Русский](RU-API-UO-GetBuffBarInfo) · [English](EN-API-UO-GetBuffBarInfo) · [Deutsch](DE-API-UO-GetBuffBarInfo) · [Français](FR-API-UO-GetBuffBarInfo) · [Italiano](IT-API-UO-GetBuffBarInfo) · [Español](ES-API-UO-GetBuffBarInfo) · [繁體中文](ZH-TW-API-UO-GetBuffBarInfo) · [日本語](JA-API-UO-GetBuffBarInfo) · [한국어](KO-API-UO-GetBuffBarInfo)

# UO.GetBuffBarInfo

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetBuffBarInfo();
```

Restituisce un'istantanea delle icone dei buff del personaggio corrente.

## Parametri

Non ci sono parametri.

## Valore restituito

Matrice di righe di formato type|graphic|remainingMilliseconds|testo. remainingMilliseconds=-1 per Timer=uint.MaxValue; altrimenti max(0,Timer-Time.Ticks). Nessun carattere/icona: array vuoto.

## Comportamento

- I dati vengono presi da Player.BuffIcons.Values, senza una richiesta al server. Il valore remainingMilliseconds si riferisce al timer del client e potrebbe non essere aggiornato; -1 denota un timer indefinito, non un errore. Il testo può contenere | caratteri, quindi non è previsto che contenga esattamente quattro parole semplici.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Visualizza un'istantanea della barra dei buff - script diretto

**Parametri e flusso di esecuzione:**

- Ogni riga contiene type, graphic, resto del timer e testo.

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Numero di potenziamenti conosciuti - funzione script

**Parametri e flusso di esecuzione:**

- La dimensione riflette le icone del client corrente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var buffs = UO.GetBuffBarInfo();
    UO.Print(Convert.ToString(ArrayLength(buffs)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. Scatto fresco dopo una pausa - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- La nuova chiamata rilegge il set corrente; il vecchio array rimane un'istantanea.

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
        var before = UO.GetBuffBarInfo();
        await Delay(1000);
        var after = UO.GetBuffBarInfo();
        UO.Print(Convert.ToString(ArrayLength(before)) + " " + Convert.ToString(ArrayLength(after)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
