[Українська](API-UO-GetGumpSerial) · [Русский](RU-API-UO-GetGumpSerial) · [English](EN-API-UO-GetGumpSerial) · [Deutsch](DE-API-UO-GetGumpSerial) · [Français](FR-API-UO-GetGumpSerial) · [Italiano](IT-API-UO-GetGumpSerial) · [Español](ES-API-UO-GetGumpSerial) · [繁體中文](ZH-TW-API-UO-GetGumpSerial) · [日本語](JA-API-UO-GetGumpSerial) · [한국어](KO-API-UO-GetGumpSerial)

# UO.GetGumpSerial

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.GetGumpSerial(object? arg0);
```

Legge il proprietario dell'istanza/finestra serial in base all'indice Gump del server.

## Parametri

- `GumpIndex` — Obbligatorio int — indice del server attivo gump, da 0 a GetGumpsCount()-1. Questo non è GumpID/serial. Il numero negativo e l'indice fuori dall'elenco non sono validi. L'apertura, la chiusura e il riordino delle finestre possono modificare l'indice; controlla GetGumpID/GetGumpSerial prima di agire.

## Valore restituito

int è il 32-bit serial dell'istanza/proprietario della finestra. 0 è un indice non valido (serial=0 potrebbe essere presente anche nella finestra stessa). Quando è impostato il bit più significativo, int è negativo: utilizzare Hex(valore) per visualizzare. Questo non è il type dell'argomento e non è un indice.

## Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- Per una coppia serial/GumpID abbinata, utilizza un GetGumpInfo: i campi info[0] e info[1].

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Mostra ID in esadecimale - script diretto

**Parametri e flusso di esecuzione:**

- 0 è il primo indice dell'elenco dei server. Hex memorizza la rappresentazione in bit del negativo int.

```csharp
var value = UO.GetGumpSerial(0);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2. Confini dell'elenco di controllo: funzione dello script

**Parametri e flusso di esecuzione:**

- Con un elenco immutabile, il conteggio è dopo l'ultimo indice, quindi mancante=0. L'ultimo indice valido è count-1.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGumpsCount();
    var missing = UO.GetGumpSerial(count);
    UO.Print(Hex(missing));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 3. Mostra i proprietari di tutte le finestre del server caricate - classe di script

**Parametri e flusso di esecuzione:**

- Serial è di proprietà della finestra del server o del suo proprietario in base al contratto di comando. Non può essere utilizzato al posto dell'indice Gump.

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
        int count = UO.GetGumpsCount();
        for (int index = 0; index < count; index++)
        {
            if (index >= UO.GetGumpsCount())
                break;
            int serial = UO.GetGumpSerial(index);
            UO.Print($"Window {index}: serial={UO.Int2Hex(serial)}, ID={UO.GetGumpID(index)}");
        }

        return null;
    }
}
```
