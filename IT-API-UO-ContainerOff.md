[Українська](API-UO-ContainerOff) · [Русский](RU-API-UO-ContainerOff) · [English](EN-API-UO-ContainerOff) · [Deutsch](DE-API-UO-ContainerOff) · [Français](FR-API-UO-ContainerOff) · [Italiano](IT-API-UO-ContainerOff) · [Español](ES-API-UO-ContainerOff) · [繁體中文](ZH-TW-API-UO-ContainerOff) · [日本語](JA-API-UO-ContainerOff) · [한국어](KO-API-UO-ContainerOff)

# UO.ContainerOff

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.ContainerOff();
```

Reimposta il contenitore di runtime di ricezione designato.

## Parametri

Non ci sono parametri.

## Valore restituito

void: nessun valore restituito.

## Comportamento

- Chiama UnsetReceivingContainer e scrive State.ReceivingContainer=0. Le seguenti operazioni Grab senza un'assegnazione esplicita utilizzano lo zaino, se disponibile. Gli elementi non si spostano e la finestra del contenitore non si chiude.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Reimposta assegnazione - script diretto

**Parametri e flusso di esecuzione:**

- Lo stato ReceivingContainer diventa 0.

```csharp
UO.ContainerOff();
```

### 2. Reset dopo l'assegnazione - funzione script

**Parametri e flusso di esecuzione:**

- L'incarico è stato cancellato; l'azione non sposta il contenuto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetReceivingContainer("backpack");
    UO.ContainerOff();
    return null;
}
```

### 3. Reimposta - Classe script

**Parametri e flusso di esecuzione:**

- Lo stato nullo consente il ripristino ripetuto.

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
        UO.ContainerOff();
        UO.ContainerOff();
        return null;
    }
}
```
