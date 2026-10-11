[Українська](API-UO-IgnoreReset) · [Русский](RU-API-UO-IgnoreReset) · [English](EN-API-UO-IgnoreReset) · [Deutsch](DE-API-UO-IgnoreReset) · [Français](FR-API-UO-IgnoreReset) · [Italiano](IT-API-UO-IgnoreReset) · [Español](ES-API-UO-IgnoreReset) · [繁體中文](ZH-TW-API-UO-IgnoreReset) · [日本語](JA-API-UO-IgnoreReset) · [한국어](KO-API-UO-IgnoreReset)

# UO.IgnoreReset

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.IgnoreReset();
```

Cancella l'elenco normale di serial ignorati.

## Parametri

Non ci sono parametri.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Bridge.IgnoreReset chiama State.IgnoredSerials.Clear. Rimuove tutti i serial da questo filtro, compresi quelli aggiunti da un'altra ricerca nella sessione complessiva del bridge.
- Non cancella il nome AddIgnoreList, elimina oggetti o reimposta i risultati di FindType.
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Cancella l'elenco normale di serial ignorati.

```csharp
UO.IgnoreReset();
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Bridge.IgnoreReset chiama State.IgnoredSerials.Clear. Rimuove tutti i serial da questo filtro, compresi quelli aggiunti da un'altra ricerca nella sessione complessiva del bridge.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.GetIgnoreList());
    UO.IgnoreReset();
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Non cancella il nome AddIgnoreList, elimina oggetti o reimposta i risultati di FindType.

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
        UO.Ignore("lasttarget");
        UO.IgnoreReset();
        UO.Print(UO.GetIgnoreList());
        return null;
    }
}
```
