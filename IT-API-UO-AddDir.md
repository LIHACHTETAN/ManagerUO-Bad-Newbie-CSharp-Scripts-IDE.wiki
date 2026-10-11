[Українська](API-UO-AddDir) · [Русский](RU-API-UO-AddDir) · [English](EN-API-UO-AddDir) · [Deutsch](DE-API-UO-AddDir) · [Français](FR-API-UO-AddDir) · [Italiano](IT-API-UO-AddDir) · [Español](ES-API-UO-AddDir) · [繁體中文](ZH-TW-API-UO-AddDir) · [日本語](JA-API-UO-AddDir) · [한국어](KO-API-UO-AddDir)

# UO.AddDir

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.AddDir(object? arg0);
```

## Parametri

- `directions` è una stringa salvata nell'elenco legacy. Il significato e il formato del valore dipendono dallo script compatibile che lo utilizza.

## Valore restituito

`void`. L'iscrizione aggiunta non costituisce conferma del movimento.

## Comportamento

- Il valore viene aggiunto all'elenco `AddDir` dello stato di runtime corrente. La chiamata stessa non trasmette un pacchetto di movimento, non sposta il carattere e non dispone di un getter pubblico documentato per leggere questo elenco.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Salva la direzione come voce compatibile con la versione precedente senza spostare il personaggio. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Salva la direzione come voce compatibile con la versione precedente senza spostare il personaggio.

```csharp
UO.AddDir("E");
```

### 2. Passa il valore dalla variabile all'elenco legacy AddDir. - funzione di script

**Parametri e flusso di esecuzione:**

- Passa il valore dalla variabile all'elenco legacy AddDir.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var directionEntry = "north-east";
    UO.AddDir(directionEntry);
    return null;
}
```

### 3. Ogni chiamata aggiunge un'altra voce di stringa allo stato di runtime. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Ogni chiamata aggiunge un'altra voce di stringa allo stato di runtime.
- Anche la procedura ausiliaria non invia un comando di movimento.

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
        AddLegacyDirection("W");
        return null;
    }

    void AddLegacyDirection(dynamic entry)
    {
        UO.AddDir(entry);
    }
}
```
