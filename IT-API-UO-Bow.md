[Українська](API-UO-Bow) · [Русский](RU-API-UO-Bow) · [English](EN-API-UO-Bow) · [Deutsch](DE-API-UO-Bow) · [Français](FR-API-UO-Bow) · [Italiano](IT-API-UO-Bow) · [Español](ES-API-UO-Bow) · [繁體中文](ZH-TW-API-UO-Bow) · [日本語](JA-API-UO-Bow) · [한국어](KO-API-UO-Bow)

# UO.Bow

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.Bow();
```

Invia l'azione del personaggio dell'arco tramite GameActions.EmoteAction.

## Parametri

Non ci sono parametri.

## Valore restituito

void: nessun valore restituito.

## Comportamento

- Questa è l'animazione/azione del personaggio. Il comando non restituisce una conferma del server e non attende il completamento dell'animazione.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Arco - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Invia un inchino.

```csharp
UO.Bow();
```

### 2. Inchinarsi durante la connessione - funzione script

**Parametri e flusso di esecuzione:**

- Il controllo della connessione precede l'invio dell'azione.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.Bow();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Procedura Hello - Classe di script

**Parametri e flusso di esecuzione:**

- La procedura completamente dichiarata invia la stessa azione.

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
        Greet();
        return null;
    }

    void Greet()
    {
        UO.Bow();
    }
}
```
