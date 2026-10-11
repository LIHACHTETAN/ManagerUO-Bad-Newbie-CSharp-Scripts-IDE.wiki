[Українська](API-UO-EUO2Inj) · [Русский](RU-API-UO-EUO2Inj) · [English](EN-API-UO-EUO2Inj) · [Deutsch](DE-API-UO-EUO2Inj) · [Français](FR-API-UO-EUO2Inj) · [Italiano](IT-API-UO-EUO2Inj) · [Español](ES-API-UO-EUO2Inj) · [繁體中文](ZH-TW-API-UO-EUO2Inj) · [日本語](JA-API-UO-EUO2Inj) · [한국어](KO-API-UO-EUO2Inj)

# UO.EUO2Inj

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
string UO.EUO2Inj(object? arg0);
```

Decodifica la notazione letterale EasyUO in radice 26 con A=0.

## Parametri

- `easyValue` — Stringa/valore EasyUO. Le lettere vengono convertite in maiuscolo; i caratteri non alfabetici vengono saltati.

## Valore restituito

string è la stringa esadecimale dell'Iniezione del risultante serial.

## Comportamento

- Calcola in sequenza valore=valore*26+(lettera-A). L'accumulatore uint viene eseguito senza controllo, quindi l'overflow avvolge i bit 32. La stringa vuota e la stringa senza lettere danno 0. Non cerca nessun oggetto nel mondo.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Valore a lettera singola: script diretto

**Parametri e flusso di esecuzione:**

- B codifica il numero 1.

```csharp
var value = UO.EUO2Inj("B");
UO.Print(Convert.ToString(value));
```

### 2. Caratteri diversi dalle lettere: funzione dello script

**Parametri e flusso di esecuzione:**

- Il caso non è importante; Il trattino e il punto esclamativo vengono saltati.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.EUO2Inj("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

### 3. Voce nulla: classe di script

**Parametri e flusso di esecuzione:**

- A codifica zero; il risultato non indica l'oggetto trovato.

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
        var value = UO.EUO2Inj("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```
