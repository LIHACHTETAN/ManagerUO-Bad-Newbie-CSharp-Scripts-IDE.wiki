[Українська](API-UO-Inj2EUO) · [Русский](RU-API-UO-Inj2EUO) · [English](EN-API-UO-Inj2EUO) · [Deutsch](DE-API-UO-Inj2EUO) · [Français](FR-API-UO-Inj2EUO) · [Italiano](IT-API-UO-Inj2EUO) · [Español](ES-API-UO-Inj2EUO) · [繁體中文](ZH-TW-API-UO-Inj2EUO) · [日本語](JA-API-UO-Inj2EUO) · [한국어](KO-API-UO-Inj2EUO)

# UO.Inj2EUO

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
string UO.Inj2EUO(object? arg0);
```

Codifica il numero di bit 32 serial con le lettere A..Z per EasyUO.

## Parametri

- `serialValue` — Numero fino a NumberConversions.ToInt, quindi uint senza segno con bit conservati. Per un alias, prendi prima GetSerial/Hex2Int.

## Valore restituito

string sono le solite cifre di base 26 con A=0..Z=25. Zero dà "A". Questo non è un nome esadecimale o di oggetto.

## Comportamento

- L'algoritmo inserisce la lettera A + valore % 26 a sinistra e divide uint per 26 a zero. Questa è la conversione del progetto, non il numero di colonna di Excel A1.
- EUO2Inj esegue la conversione inversa in una stringa esadecimale. La codifica non crea un oggetto e non lo richiede al client.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Codifica il numero di bit 32 serial con le lettere A..Z per EasyUO.

```csharp
UO.Print(UO.Inj2EUO(0));
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- L'algoritmo inserisce la lettera A + valore % 26 a sinistra e divide uint per 26 a zero. Questa è la conversione del progetto, non il numero di colonna di Excel A1.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Inj2EUO(26));
    UO.Print(UO.Inj2EUO(25));
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- EUO2Inj esegue la conversione inversa in una stringa esadecimale. La codifica non crea un oggetto e non lo richiede al client.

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
        var value = UO.Hex2Int("0x40001234");
        var encoded = UO.Inj2EUO(value);
        UO.Print(encoded);
        UO.Print(UO.EUO2Inj(encoded));
        return null;
    }
}
```
