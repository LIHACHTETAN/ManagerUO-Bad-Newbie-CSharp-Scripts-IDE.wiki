[Українська](API-UO-UseRec) · [Русский](RU-API-UO-UseRec) · [English](EN-API-UO-UseRec) · [Deutsch](DE-API-UO-UseRec) · [Français](FR-API-UO-UseRec) · [Italiano](IT-API-UO-UseRec) · [Español](ES-API-UO-UseRec) · [繁體中文](ZH-TW-API-UO-UseRec) · [日本語](JA-API-UO-UseRec) · [한국어](KO-API-UO-UseRec)

# UO.UseRec

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.UseRec();
```

Ripete il comando legacy salvato UO.

## Parametri

Non ci sono parametri.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- TryDeserializeRecordedLegacyAction controlla il prefisso YOKOREC1 e gli argomenti digitati. Voce nessuna/non valida: messaggio locale, nessuna azione. Una voce valida chiama ExecuteLegacyManualAlias con il nome e gli argomenti salvati.
- Il flag replayingLegacyAction protegge il replay dalla scrittura stessa e viene cancellato `finally`, anche in caso di errore. La voce non viene cancellata dopo aver ripetuto: UseRec può essere richiamato nuovamente. I nomi/serial vengono risolti in base ai tipi salvati e al mondo attuale.
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.
- La voce conserva i tipi di argomento int, double, string, recursive Array e void. Altri oggetti sono scritti come testo ToString; l'oggetto/handle live non viene ripristinato quando ripetuto.
- RecordedAction è lo stato generale del profilo e recordNextLegacyAction/replayingLegacyAction sono i campi privati ​​di questo InjectionApiUO. Solo questa istanza registra la successiva chiamata legacy. Un altro script può cancellare o ripetere una scrittura condivisa, ma non consuma il flag di attesa di scrittura di quell'istanza.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Ripete il comando legacy salvato UO.

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- TryDeserializeRecordedLegacyAction controlla il prefisso YOKOREC1 e gli argomenti digitati. Voce nessuna/non valida: messaggio locale, nessuna azione. Una voce valida chiama ExecuteLegacyManualAlias con il nome e gli argomenti salvati.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.Wait(250);
    UO.UseRec();
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Il flag replayingLegacyAction protegge il replay dalla scrittura stessa e viene cancellato `finally`, anche in caso di errore. La voce non viene cancellata dopo aver ripetuto: UseRec può essere richiamato nuovamente. I nomi/serial vengono risolti in base ai tipi salvati e al mondo attuale.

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
        UO.SetRec();
        UO.Light(15);
        UO.UseRec();
        UO.Wait(250);
        UO.UseRec();
        return null;
    }
}
```
