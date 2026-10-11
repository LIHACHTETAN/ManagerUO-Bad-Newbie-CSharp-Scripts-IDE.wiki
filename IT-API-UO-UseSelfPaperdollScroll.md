[Українська](API-UO-UseSelfPaperdollScroll) · [Русский](RU-API-UO-UseSelfPaperdollScroll) · [English](EN-API-UO-UseSelfPaperdollScroll) · [Deutsch](DE-API-UO-UseSelfPaperdollScroll) · [Français](FR-API-UO-UseSelfPaperdollScroll) · [Italiano](IT-API-UO-UseSelfPaperdollScroll) · [Español](ES-API-UO-UseSelfPaperdollScroll) · [繁體中文](ZH-TW-API-UO-UseSelfPaperdollScroll) · [日本語](JA-API-UO-UseSelfPaperdollScroll) · [한국어](KO-API-UO-UseSelfPaperdollScroll)

# UO.UseSelfPaperdollScroll

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.UseSelfPaperdollScroll();
```

Utilizza il personaggio corrente, solitamente aprendo una bambola di carta.

## Parametri

Non ci sono parametri.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteClientApiCompatibility chiama bridge.UseObject(bridge.Self). Non è prevista alcuna lettura o clic separato dell'elemento paperdoll; questa è la normale richiesta UseObject per self.
- Negli esempi, UO.Wait specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Utilizza il personaggio corrente, solitamente aprendo una bambola di carta.

```csharp
UO.UseSelfPaperdollScroll();
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ExecuteClientApiCompatibility chiama bridge.UseObject(bridge.Self). Non è prevista alcuna lettura o clic separato dell'elemento paperdoll; questa è la normale richiesta UseObject per self.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Self() != 0))
    {
        UO.UseSelfPaperdollScroll();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Negli esempi, UO.Wait specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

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
        UO.UseSelfPaperdollScroll();
        UO.Wait(500);
        UO.Print(UO.Name());
        return null;
    }
}
```
