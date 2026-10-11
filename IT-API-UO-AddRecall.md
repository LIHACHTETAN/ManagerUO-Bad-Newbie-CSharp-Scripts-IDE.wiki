[Українська](API-UO-AddRecall) · [Русский](RU-API-UO-AddRecall) · [English](EN-API-UO-AddRecall) · [Deutsch](DE-API-UO-AddRecall) · [Français](FR-API-UO-AddRecall) · [Italiano](IT-API-UO-AddRecall) · [Español](ES-API-UO-AddRecall) · [繁體中文](ZH-TW-API-UO-AddRecall) · [日本語](JA-API-UO-AddRecall) · [한국어](KO-API-UO-AddRecall)

# UO.AddRecall

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.AddRecall(object? arg0);
```

## Parametri

- `bookSerial` è un valore identificativo che lo script compatibile salva come voce dell'elenco legacy. Il runtime serializza il valore passato in una stringa.

## Valore restituito

`void`. La chiamata non restituisce esito e non conferma la presenza del libro.

## Comportamento

- Il valore viene aggiunto all'elenco `AddRecall` dello stato di runtime corrente. In ClassicUO, questo stesso elenco di compatibilità non invia comandi di gioco e non dispone di un getter pubblico documentato da leggere.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Salvare il valore come dati di compatibilità, non eseguire Recall. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Salvare il valore come dati di compatibilità, non eseguire Recall.

```csharp
UO.AddRecall("0x40012345");
```

### 2. Passa l'identificatore tramite una variabile stringa. - funzione di script

**Parametri e flusso di esecuzione:**

- Passa l'identificatore tramite una variabile stringa.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bookSerial = "0x40012345";
    UO.AddRecall(bookSerial);
    return null;
}
```

### 3. Ogni chiamata aggiunge una voce separata a AddRecall del runtime corrente. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Ogni chiamata aggiunge una voce separata a AddRecall del runtime corrente.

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
        UO.AddRecall("0x40012345");
        UO.AddRecall("0x40012346");
        return null;
    }
}
```
