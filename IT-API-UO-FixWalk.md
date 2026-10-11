[Українська](API-UO-FixWalk) · [Русский](RU-API-UO-FixWalk) · [English](EN-API-UO-FixWalk) · [Deutsch](DE-API-UO-FixWalk) · [Français](FR-API-UO-FixWalk) · [Italiano](IT-API-UO-FixWalk) · [Español](ES-API-UO-FixWalk) · [繁體中文](ZH-TW-API-UO-FixWalk) · [日本語](JA-API-UO-FixWalk) · [한국어](KO-API-UO-FixWalk)

# UO.FixWalk

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.FixWalk();
```

Stampa un avviso che la patch del client nativo legacy FixWalk non è richiesta da ClassicUO.

## Parametri

Non ci sono parametri.

## Valore restituito

void: nessun valore restituito.

## Comportamento

- Il ramo ExecuteLegacyManualAlias chiama solo SystemMessage. Non corregge il movimento, la voce, i contenitori o il protocollo di rete.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Avviso di compatibilità - Script diretto

**Parametri e flusso di esecuzione:**

- Il messaggio descrive la mancata necessità della vecchia patch.

```csharp
UO.FixWalk();
```

### 2. Procedura di chiamata - funzione script

**Parametri e flusso di esecuzione:**

- La procedura di compatibilità non modifica il mondo di gioco.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    CompatibilityNotice();
    return null;
}

void CompatibilityNotice()
{
    UO.FixWalk();
}
```

### 3. Continuazione dello script - Classe di script

**Parametri e flusso di esecuzione:**

- Dopo il messaggio diagnostico, l'esecuzione continua.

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
        UO.FixWalk();
        UO.Print("continued");
        return null;
    }
}
```
