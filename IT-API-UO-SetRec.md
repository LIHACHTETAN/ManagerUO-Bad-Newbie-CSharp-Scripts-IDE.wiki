[Українська](API-UO-SetRec) · [Русский](RU-API-UO-SetRec) · [English](EN-API-UO-SetRec) · [Deutsch](DE-API-UO-SetRec) · [Français](FR-API-UO-SetRec) · [Italiano](IT-API-UO-SetRec) · [Español](ES-API-UO-SetRec) · [繁體中文](ZH-TW-API-UO-SetRec) · [日本語](JA-API-UO-SetRec) · [한국어](KO-API-UO-SetRec)

# UO.SetRec

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.SetRec();
```

Prepara la registrazione del prossimo comando legacy UO.

## Parametri

Non ci sono parametri.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteLegacyManualAlias cancella lo stato. RecordedAction e imposta recordNextLegacyAction=true. La chiamata successiva allo stesso dispatcher legacy, eccetto SetRec/UseRec, serializza il nome e gli argomenti prima di eseguire il comando, quindi cancella il flag.
- Questo non registra tutte le azioni del mouse, eventuali getter UO o eventi del server. Ripete solo un comando da un dispatcher legacy supportato. Il vecchio salvataggio viene cancellato immediatamente.
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.
- La voce conserva i tipi di argomento int, double, string, recursive Array e void. Altri oggetti sono scritti come testo ToString; l'oggetto/handle live non viene ripristinato quando ripetuto.
- RecordedAction è lo stato generale del profilo e recordNextLegacyAction/replayingLegacyAction sono i campi privati ​​di questo InjectionApiUO. Solo questa istanza registra la successiva chiamata legacy. Un altro script può cancellare o ripetere una scrittura condivisa, ma non consuma il flag di attesa di scrittura di quell'istanza.
- Viene registrato solo SetRec(), rigorosamente senza argomenti. Cancella immediatamente RecordedAction, quindi stay() restituisce 0 prima che un'azione legacy successiva venga scritta da quell'istanza; L'abilitazione dell'attesa di scrittura non crea di per sé un'azione salvata. stay() legge solo e non consuma il flag di attesa.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Prepara la registrazione del prossimo comando legacy UO.

```csharp
UO.SetRec();
UO.Light(15);
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ExecuteLegacyManualAlias cancella lo stato. RecordedAction e imposta recordNextLegacyAction=true. La chiamata successiva allo stesso dispatcher legacy, eccetto SetRec/UseRec, serializza il nome e gli argomenti prima di eseguire il comando, quindi cancella il flag.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.UseRec();
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Questo non registra tutte le azioni del mouse, eventuali getter UO o eventi del server. Ripete solo un comando da un dispatcher legacy supportato. Il vecchio salvataggio viene cancellato immediatamente.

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
        UO.TextPrint("This is not a legacy recording route");
        UO.Light(15);
        UO.UseRec();
        return null;
    }
}
```
