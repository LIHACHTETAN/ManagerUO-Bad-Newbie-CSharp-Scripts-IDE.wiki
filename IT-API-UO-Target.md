[Українська](API-UO-Target) · [Русский](RU-API-UO-Target) · [English](EN-API-UO-Target) · [Deutsch](DE-API-UO-Target) · [Français](FR-API-UO-Target) · [Italiano](IT-API-UO-Target) · [Español](ES-API-UO-Target) · [繁體中文](ZH-TW-API-UO-Target) · [日本語](JA-API-UO-Target) · [한국어](KO-API-UO-Target)

# UO.Target

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.Target();
void UO.Target(object? arg0);
void UO.Target(object? arg0, object? arg1);
void UO.Target(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Annulla/imposta la destinazione prevista o invia un pacchetto destinazione esplicito.

## Parametri

- `object` — Un argomento: serial/alias viene inserito in WaitTargetObject. Senza argomenti - CancelTarget.
- `targetKey` — Nelle forme 2/7 degli argomenti int della query di destinazione ID, solitamente UO.TargetID(). Viene passato direttamente nel pacchetto e non è necessario premere un tasto.
- `target` - Modulo 2: serial/alias o "lasttile". Forma 7: oggetto serial; "ground" lascia serial=0.
- Solo modulo `targetType` - 7: tipo di protocollo target, solitamente oggetto 0, riquadro 1. Ridotto a byte.
- Solo forma `type` - 7: graphic e coordinate mondiali per tessera/oggetto sconosciuto; graphic/X/Y vengono ridotti a ushort, da Z a sbyte. Per un bridge di entità noto, li sostituisce con i campi dell'entità effettivi.
- Solo forma `x` - 7: graphic e coordinate mondiali per tessera/oggetto sconosciuto; graphic/X/Y vengono ridotti a ushort, da Z a sbyte. Per un bridge di entità noto, li sostituisce con i campi dell'entità effettivi.
- Solo forma `y` - 7: graphic e coordinate mondiali per tessera/oggetto sconosciuto; graphic/X/Y vengono ridotti a ushort, da Z a sbyte. Per un bridge di entità noto, li sostituisce con i campi dell'entità effettivi.
- Solo forma `z` - 7: graphic e coordinate mondiali per tessera/oggetto sconosciuto; graphic/X/Y vengono ridotti a ushort, da Z a sbyte. Per un bridge di entità noto, li sostituisce con i campi dell'entità effettivi.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- I moduli senza/uno argomento vanno avanti ExecuteLegacyManualAlias e controllano la coda. I moduli 2/7 chiamano Target direttamente e inviano Send_TargetObject, non la coda del target successivo.
- Nella forma 2, "lasttile" prende il graphic/X/Y/Z della tessera bersaglio memorizzata; la sua assenza visualizza un messaggio. Anche un alias di oggetto sconosciuto visualizza un messaggio. La forma 7 con targetType=0 tenta di risolvere serial; gli altri tipi lasciano serial=0.
- Bridge.Target non controlla il cursore/corrispondenza attivo targetKey; passare la corrente ID. Non utilizzare la vecchia chiave della richiesta precedente. La chiamata non attende di essere accettata dal server.
- Le forme esplicite degli argomenti 2/7 inviano il pacchetto direttamente: il negativo serial diventa 0, targetKey viene ridotto a uint; questo ramo non cancella il cursore/coda locale né aggiorna TicksTarget. TargetToObject/TargetToTile utilizza un percorso diverso per l'obiettivo attivo del cliente.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Annulla/imposta la destinazione prevista o invia un pacchetto destinazione esplicito.

```csharp
UO.Target("self");
UO.Print(UO.Waiting());
UO.Target();
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- I moduli senza/uno argomento vanno avanti ExecuteLegacyManualAlias e controllano la coda. I moduli 2/7 chiamano Target direttamente e inviano Send_TargetObject, non la coda del target successivo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.Target(UO.TargetID(), "self");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Bridge.Target non controlla il cursore/corrispondenza attivo targetKey; passare la corrente ID. Non utilizzare la vecchia chiave della richiesta precedente. La chiamata non attende di essere accettata dal server.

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
        if (Truth(UO.TargetPresent()))
        {
            UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
