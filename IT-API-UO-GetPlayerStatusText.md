[Українська](API-UO-GetPlayerStatusText) · [Русский](RU-API-UO-GetPlayerStatusText) · [English](EN-API-UO-GetPlayerStatusText) · [Deutsch](DE-API-UO-GetPlayerStatusText) · [Français](FR-API-UO-GetPlayerStatusText) · [Italiano](IT-API-UO-GetPlayerStatusText) · [Español](ES-API-UO-GetPlayerStatusText) · [繁體中文](ZH-TW-API-UO-GetPlayerStatusText) · [日本語](JA-API-UO-GetPlayerStatusText) · [한국어](KO-API-UO-GetPlayerStatusText)

# UO.GetPlayerStatusText

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetPlayerStatusText(object? arg0);
```

Genera un breve testo con il nome e la salute dell'oggetto.

## Parametri

- `ObjID` — Seriale/ID di un oggetto specifico: int, stringa decimale/esadecimale o set alias self, backpack, lasttarget, lastobject o nome AddObject. Questo non è graphic/type.

## Valore restituito

string nel formato "nome HP/MaxHP". Ad esempio "Raven 75/100". Per un oggetto sconosciuto, solitamente "0/0" con uno spazio iniziale. Questo è testo, non struttura, bool o un gump di stato aperto.

## Comportamento

- GetName/GetHP/GetMaxHP vengono letti senza richiedere un aggiornamento. Non analizzare il testo in base allo spazio per ottenere ID o HP: il nome può contenere spazi, utilizzare comandi getter separati per i numeri.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Mostra la tua salute - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- ObjID=self - carattere corrente.
- Print mostra il testo finito nel diario.

```csharp
UO.Print(UO.GetPlayerStatusText("self"));
```

### 2. Controlla il target prima di mostrarlo - funzione script

**Parametri e flusso di esecuzione:**

- ObjID=serial dell'ultimo target.
- Exists impedisce l'output di un oggetto sconosciuto come 0/0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        UO.Print(UO.GetPlayerStatusText(target));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Salva due istantanee: classe di script

**Parametri e flusso di esecuzione:**

- 500 - millisecondi tra le letture.
- Viene confrontato il testo del nome/HP, non tutte le caratteristiche del carattere.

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
        var before = UO.GetPlayerStatusText("self");
        await Delay(500);
        var after = UO.GetPlayerStatusText("self");
        if (Truth(before != after))
        {
            UO.Print(after);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
