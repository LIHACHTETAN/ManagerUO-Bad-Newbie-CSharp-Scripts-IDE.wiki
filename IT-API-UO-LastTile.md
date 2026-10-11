[Українська](API-UO-LastTile) · [Русский](RU-API-UO-LastTile) · [English](EN-API-UO-LastTile) · [Deutsch](DE-API-UO-LastTile) · [Français](FR-API-UO-LastTile) · [Italiano](IT-API-UO-LastTile) · [Español](ES-API-UO-LastTile) · [繁體中文](ZH-TW-API-UO-LastTile) · [日本語](JA-API-UO-LastTile) · [한국어](KO-API-UO-LastTile)

# UO.LastTile

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
string UO.LastTile();
int UO.LastTile(object? arg0);
```

Legge l'ultima destinazione riquadro salvata.

## Parametri

- `index` - Opzionale int 0..3: 0=graphic, 1=X, 2=Y, 3=Z. Fuori portata - 0. Senza indice, viene restituita la riga dell'intero record.

## Valore restituito

Senza argomenti string "graphic X Y Z" con campi decimali; con indice - int di un campo. La voce mancante/breve è riempita con zeri.

## Comportamento

- NormalizeLastTile completa i campi mancanti fino a quattro. La riga non contiene map/hue/serial. Il valore 0 può significare un reale graphic/coordinata o nessun campo.
- Il comando legge solo la destinazione del riquadro salvato; non crea una destinazione né seleziona una nuova cella. WaitTargetTile("lasttile") utilizza un controllo di presenza del record separato.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Legge l'ultima destinazione riquadro salvata.

```csharp
UO.Print(UO.LastTile());
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- NormalizeLastTile completa i campi mancanti fino a quattro. La riga non contiene map/hue/serial. Il valore 0 può significare un reale graphic/coordinata o nessun campo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.LastTile(1));
    UO.Print(UO.LastTile(2));
    UO.Print(UO.LastTile(3));
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Il comando legge solo la destinazione del riquadro salvato; non crea una destinazione né seleziona una nuova cella. WaitTargetTile("lasttile") utilizza un controllo di presenza del record separato.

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
        var graphic = UO.LastTile(0);
        var x = UO.LastTile(1);
        var y = UO.LastTile(2);
        var z = UO.LastTile(3);
        UO.Print(Convert.ToString(graphic) + " " + Convert.ToString(x) + " " + Convert.ToString(y) + " " + Convert.ToString(z));
        return null;
    }
}
```
