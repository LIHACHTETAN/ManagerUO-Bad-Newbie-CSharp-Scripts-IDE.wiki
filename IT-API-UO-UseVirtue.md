[Українська](API-UO-UseVirtue) · [Русский](RU-API-UO-UseVirtue) · [English](EN-API-UO-UseVirtue) · [Deutsch](DE-API-UO-UseVirtue) · [Français](FR-API-UO-UseVirtue) · [Italiano](IT-API-UO-UseVirtue) · [Español](ES-API-UO-UseVirtue) · [繁體中文](ZH-TW-API-UO-UseVirtue) · [日本語](JA-API-UO-UseVirtue) · [한국어](KO-API-UO-UseVirtue)

# UO.UseVirtue

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.UseVirtue(object? arg0);
```

Richiede l'applicazione della virtù.

## Parametri

- `VirtueName` — Nome onore/sacrificio/valore/compassione/onestà/umiltà/giustizia/spiritualità insensibile alle maiuscole e minuscole, con gli spazi esterni rimossi, o double-testo ID 1..8.

## Valore restituito

Flag numerico int: 1 - valido ID 1..8 inviato tramite Send_InvokeVirtueRequest; 0 - nome sconosciuto/non valido ID. Questa non è una conferma dell'effetto server.

## Comportamento

- I nomi corrispondono a ID: Onore=1, Sacrificio=2, Valore=3, Compassione=4, Onestà=5, Umiltà=6, Giustizia=7, Spiritualità=8. L'analisi numerica di questa funzione utilizza la conversione int.TryParse, non 0x.
- La squadra stessa non stabilisce un obiettivo successivo né controlla i punti virtù/disponibilità; questo è determinato dal server.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede l'applicazione della virtù.

```csharp
UO.Print(UO.UseVirtue("Honor"));
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- I nomi corrispondono a ID: Onore=1, Sacrificio=2, Valore=3, Compassione=4, Onestà=5, Umiltà=6, Giustizia=7, Spiritualità=8. L'analisi numerica di questa funzione utilizza la conversione int.TryParse, non 0x.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.UseVirtue("1"));
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- La squadra stessa non stabilisce un obiettivo successivo né controlla i punti virtù/disponibilità; questo è determinato dal server.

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
        var accepted = UO.UseVirtue("Honor");
        if (Truth(accepted))
        {
            UO.Print("Virtue request sent");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
