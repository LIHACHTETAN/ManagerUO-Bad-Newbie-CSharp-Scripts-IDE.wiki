[Українська](API-UO-ConvertIntegerToFlags) · [Русский](RU-API-UO-ConvertIntegerToFlags) · [English](EN-API-UO-ConvertIntegerToFlags) · [Deutsch](DE-API-UO-ConvertIntegerToFlags) · [Français](FR-API-UO-ConvertIntegerToFlags) · [Italiano](IT-API-UO-ConvertIntegerToFlags) · [Español](ES-API-UO-ConvertIntegerToFlags) · [繁體中文](ZH-TW-API-UO-ConvertIntegerToFlags) · [日本語](JA-API-UO-ConvertIntegerToFlags) · [한국어](KO-API-UO-ConvertIntegerToFlags)

# UO.ConvertIntegerToFlags

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.ConvertIntegerToFlags(object? arg0, object? arg1);
```

Analizza una maschera numerica di flag di riquadro in un array di nomi di enumerazione TileFlag.

## Parametri

- `Group` - int: solo 1 o 2 abilitano la conversione; qualsiasi altro valore risulta in un array vuoto.
- `Value` — Una maschera che Arg converte in un int con segno 32-bit, quindi il bridge porta a ulong. Per i flag ad alto 64 bit, questo modulo non preserva la maschera completa.

## Valore restituito

Matrice di stringhe denominate diverse da zero TileFlag i cui bit sono completamente presenti nella maschera. La maschera 0 produce un array vuoto.

## Comportamento

- I gruppi 1 e 2 utilizzano la stessa Enum.GetValues<TileFlag> anziché directory diverse. Questa è una trasformazione della maschera locale; i Tiledata non sono richiesti.
- La registrazione API utilizza object?, ma il dispatcher Arg(1) invia int. Il segno negativo int si estende quando lanciato a ulong. GetTileFlags restituisce anche solo i bit bassi 32 come firmati int: questa coppia compatibile non fornisce l'intero contratto Tiledata a 64 bit.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Maschera nulla: script diretto

**Parametri e flusso di esecuzione:**

- Nella maschera 0 non è presente alcun flag diverso da zero.

```csharp
var flags = UO.ConvertIntegerToFlags(1,0);
UO.Print(Convert.ToString(ArrayLength(flags)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Maschera bit basso - Funzione script

**Parametri e flusso di esecuzione:**

- L'array contiene i nomi reali TileFlag della maschera selezionata.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var flags = UO.ConvertIntegerToFlags(2, 1);
    for (int i = (int)(0); i <= ArrayLength(flags) - 1; i += (int)(1))
    {
        UO.Print(flags[i]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. Gruppo non valido - Classe script

**Parametri e flusso di esecuzione:**

- Il gruppo 0 non è accettato da questo comando e restituisce un array vuoto.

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
        var flags = UO.ConvertIntegerToFlags(0, 1);
        UO.Print(Convert.ToString(ArrayLength(flags)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
