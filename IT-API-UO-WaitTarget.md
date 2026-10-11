[Українська](API-UO-WaitTarget) · [Русский](RU-API-UO-WaitTarget) · [English](EN-API-UO-WaitTarget) · [Deutsch](DE-API-UO-WaitTarget) · [Français](FR-API-UO-WaitTarget) · [Italiano](IT-API-UO-WaitTarget) · [Español](ES-API-UO-WaitTarget) · [繁體中文](ZH-TW-API-UO-WaitTarget) · [日本語](JA-API-UO-WaitTarget) · [한국어](KO-API-UO-WaitTarget)

# UO.WaitTarget

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.WaitTarget(object? arg0);
void UO.WaitTarget(object? arg0, object? arg1);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Posiziona serial nella coda della richiesta di destinazione successiva o seleziona una destinazione utilizzando i filtri.

## Parametri

- `target` — Il positivo consentito serial/alias viene impostato direttamente, gli altri parametri vengono ignorati. 0 o -1 abilita la ricerca; un'altra sentinella numerica cancella il prossimo bersaglio.
- `type` - Opzionale graphic/type o digita maschera; -1 senza limitazioni. I tipi con nome vengono risolti da ResolveType/ParseTypeMask.
- `color` - Opzionale hue: -1 o 0xFFFF senza limitazioni.
- `distance` - Distanza massima opzionale nelle celle; l'impostazione predefinita è GetFindDistance. L'analisi ResolveCompactDistance consente valori speciali in base all'impostazione di ricerca.
- `notoriety` - Notorietà numero/maschera opzionale. Una maschera non vuota limita i candidati mobili; senza di esso vengono considerati i cellulari e gli oggetti world.
- `nearest` - Opzionale bool, predefinito true: ordina per distanza, quindi serial.
- `maxZ` — Ass. massimo opzionale (Z-selfZ), predefinito GetFindVertical.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Durante la ricerca, esclude self, serial=0, l'elenco normale da ignorare e i filtri selezionati con nome type; i duplicati vengono rimossi. Il positivo diretto serial non supera questi filtri.
- La ricerca legge solo gli oggetti caricati. Nessuna corrispondenza/sentinella non valida: messaggio e CancelNextTarget. Una selezione riuscita richiama WaitTargetObject e aggiorna TicksTarget. WaitTarget stesso non utilizza l'elemento, non apre la destinazione e non attende che il server lo elabori.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Posiziona serial nella coda della richiesta di destinazione successiva o seleziona una destinazione utilizzando i filtri.

```csharp
UO.WaitTarget("self");
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Durante la ricerca, esclude self, serial=0, l'elenco normale da ignorare e i filtri selezionati con nome type; i duplicati vengono rimossi. Il positivo diretto serial non supera questi filtri.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTarget(0, -1, -1, 10, 3, true, 20);
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- La ricerca legge solo gli oggetti caricati. Nessuna corrispondenza/sentinella non valida: messaggio e CancelNextTarget. Una selezione riuscita richiama WaitTargetObject e aggiorna TicksTarget. WaitTarget stesso non utilizza l'elemento, non apre la destinazione e non attende che il server lo elabori.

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
        UO.WaitTarget("lasttarget");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
