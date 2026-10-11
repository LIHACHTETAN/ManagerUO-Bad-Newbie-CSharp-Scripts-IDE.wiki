[Українська](API-UO-GetUserCodepage) · [Русский](RU-API-UO-GetUserCodepage) · [English](EN-API-UO-GetUserCodepage) · [Deutsch](DE-API-UO-GetUserCodepage) · [Français](FR-API-UO-GetUserCodepage) · [Italiano](IT-API-UO-GetUserCodepage) · [Español](ES-API-UO-GetUserCodepage) · [繁體中文](ZH-TW-API-UO-GetUserCodepage) · [日本語](JA-API-UO-GetUserCodepage) · [한국어](KO-API-UO-GetUserCodepage)

# UO.GetUserCodepage

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.GetUserCodepage();
```

Restituisce Encoding.Default.CodePage senza leggere le impostazioni del profilo.

## Parametri

Non ci sono parametri.

## Valore restituito

int — Encoding.Default.CodePage del processo corrente. Questa è la codifica .NET, non la codifica vocale selezionata UO.

## Comportamento

- Restituisce Encoding.Default.CodePage senza leggere le impostazioni del profilo. Il valore dipende dall'ambiente .NET; non può essere considerato garantito Windows ANSI.
- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Restituisce Encoding.Default.CodePage senza leggere le impostazioni del profilo.

```csharp
UO.Print(UO.GetUserCodepage());
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Restituisce Encoding.Default.CodePage senza leggere le impostazioni del profilo. Il valore dipende dall'ambiente .NET; non può essere considerato garantito Windows ANSI.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var codepage = UO.GetUserCodepage();
    if (Truth(codepage == 65001))
    {
        UO.Print("UTF-8");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.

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
        var before = UO.GetUserCodepage();
        UO.Wait(500);
        var after = UO.GetUserCodepage();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
