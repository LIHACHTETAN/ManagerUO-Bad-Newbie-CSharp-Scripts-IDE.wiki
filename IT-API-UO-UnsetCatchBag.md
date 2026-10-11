[Українська](API-UO-UnsetCatchBag) · [Русский](RU-API-UO-UnsetCatchBag) · [English](EN-API-UO-UnsetCatchBag) · [Deutsch](DE-API-UO-UnsetCatchBag) · [Français](FR-API-UO-UnsetCatchBag) · [Italiano](IT-API-UO-UnsetCatchBag) · [Español](ES-API-UO-UnsetCatchBag) · [繁體中文](ZH-TW-API-UO-UnsetCatchBag) · [日本語](JA-API-UO-UnsetCatchBag) · [한국어](KO-API-UO-UnsetCatchBag)

# UO.UnsetCatchBag

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.UnsetCatchBag();
```

Cancella il contenitore di ricezione per Grab.

## Parametri

Non ci sono parametri.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteLegacyManualAlias chiama UnsetReceivingContainer; il ponte assegna ReceivingContainer=0. Il successivo Grab utilizza uno zaino. Questa non è la rimozione della borsa.
- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Cancella il contenitore di ricezione per Grab.

```csharp
UO.UnsetCatchBag();
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ExecuteLegacyManualAlias chiama UnsetReceivingContainer; il ponte assegna ReceivingContainer=0. Il successivo Grab utilizza uno zaino. Questa non è la rimozione della borsa.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetCatchBag("backpack");
    UO.UnsetCatchBag();
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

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
        UO.UnsetCatchBag();
        UO.Print(UO.Backpack());
        return null;
    }
}
```
