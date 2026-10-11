[Українська](API-UO-StealthCnt) · [Русский](RU-API-UO-StealthCnt) · [English](EN-API-UO-StealthCnt) · [Deutsch](DE-API-UO-StealthCnt) · [Français](FR-API-UO-StealthCnt) · [Italiano](IT-API-UO-StealthCnt) · [Español](ES-API-UO-StealthCnt) · [繁體中文](ZH-TW-API-UO-StealthCnt) · [日本語](JA-API-UO-StealthCnt) · [한국어](KO-API-UO-StealthCnt)

# UO.StealthCnt

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.StealthCnt();
```

Legge il contatore dello spostamento furtivo locale del personaggio.

## Parametri

Non ci sono parametri.

## Valore restituito

int è la somma accumulata max(abs(deltaX),abs(deltaY)) tra le chiamate a IsHidden. Questo non è un numero garantito di passaggi invisibili del server o il limite rimanente.

## Comportamento

- Senza Giocatore o quando il Giocatore non è nascosto, reimposta il conteggio=0 e salva l'X/Y corrente (o -1). In modalità invisibile, confronta con X/Y salvati in precedenza, aggiunge offset e aggiorna le coordinate.
- Il contatore cambia man mano che viene letto. È possibile saltare lo spostamento avanti e indietro tra le chiamate; la modifica di Z senza X/Y non aumenta il contatore.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Legge il contatore dello spostamento furtivo locale del personaggio.

```csharp
UO.Print(UO.StealthCnt());
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Senza Giocatore o quando il Giocatore non è nascosto, reimposta il conteggio=0 e salva l'X/Y corrente (o -1). In modalità invisibile, confronta con X/Y salvati in precedenza, aggiunge offset e aggiorna le coordinate.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.StealthCnt();
    UO.Wait(500);
    UO.Print(UO.StealthCnt() - before);
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Il contatore cambia man mano che viene letto. È possibile saltare lo spostamento avanti e indietro tra le chiamate; la modifica di Z senza X/Y non aumenta il contatore.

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
        if (Truth(UO.Hidden()))
        {
            UO.Print(UO.StealthCnt());
        }
        else
        {
            UO.Print(UO.StealthCnt());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
