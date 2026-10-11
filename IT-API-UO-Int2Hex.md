[Українська](API-UO-Int2Hex) · [Русский](RU-API-UO-Int2Hex) · [English](EN-API-UO-Int2Hex) · [Deutsch](DE-API-UO-Int2Hex) · [Français](FR-API-UO-Int2Hex) · [Italiano](IT-API-UO-Int2Hex) · [Español](ES-API-UO-Int2Hex) · [繁體中文](ZH-TW-API-UO-Int2Hex) · [日本語](JA-API-UO-Int2Hex) · [한국어](KO-API-UO-Int2Hex)

# UO.Int2Hex

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
string UO.Int2Hex(object? arg0);
```

Formatta int come una stringa esadecimale serial.

## Parametri

- `value` - int o testo numerico/esadecimale; double viene troncato a zero con un controllo di overflow. Impossibile trovare l'alias dell'oggetto.

## Valore restituito

string "0xXXXXXXXX": otto cifre esadecimali, tutti 32 bit int. Un valore negativo è rappresentato nel complemento a due.

## Comportamento

- NumberConversions.ToInt esegue la conversione, quindi ToHex utilizza il formato X8. Ad esempio -1 restituisce "0xFFFFFFFF". Il testo numerico non valido causa un errore; questo non è un test per l'esistenza di serial.
- Per rappresentare un numero è sufficiente la conversione; la presenza dell'oggetto viene verificata da UO.Exists separatamente.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Formatta int come una stringa esadecimale serial.

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- NumberConversions.ToInt esegue la conversione, quindi ToHex utilizza il formato X8. Ad esempio -1 restituisce "0xFFFFFFFF". Il testo numerico non valido causa un errore; questo non è un test per l'esistenza di serial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Int2Hex(-1));
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Per rappresentare un numero è sufficiente la conversione; la presenza dell'oggetto viene verificata da UO.Exists separatamente.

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
        var encoded = UO.Int2Hex(255);
        UO.Print(encoded);
        UO.Print(UO.Hex2Int(encoded));
        return null;
    }
}
```
