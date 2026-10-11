[Українська](API-UO-Info) · [Русский](RU-API-UO-Info) · [English](EN-API-UO-Info) · [Deutsch](DE-API-UO-Info) · [Français](FR-API-UO-Info) · [Italiano](IT-API-UO-Info) · [Español](ES-API-UO-Info) · [繁體中文](ZH-TW-API-UO-Info) · [日本語](JA-API-UO-Info) · [한국어](KO-API-UO-Info)

# UO.Info

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.Info();
void UO.Info(object? arg0);
```

Mostra informazioni sull'oggetto o carattere caricato: serial, graphic/type, colore, coordinate e proprietà dell'oggetto.

## Parametri

- `object` — Numero di serie di un oggetto/carattere specifico: numero, stringa esadecimale/decimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nome salvato AddObject. Questo non è type. L'oggetto deve essere caricato; controllare Exists prima dell'azione. Nella forma senza argomenti, la procedura normale utilizza lasttarget; Il comando interattivo richiede di selezionare un oggetto con il mouse.

## Valore restituito

void - nessun valore restituito. Il risultato non può essere assegnato come serial, graphic/type, quantità o true/false. Le informazioni vengono inviate all'interfaccia/log anziché restituite allo script.

## Comportamento

- Il tipo di oggetto determina campi aggiuntivi: l'articolo ha Contenitore, Livello, Importo; il personaggio ha HP/Mana/Stamina, notorietà e altri stati. Un oggetto inaccessibile fornisce un messaggio, non informazioni su un altro oggetto.
- Info si riferisce agli oggetti; InfoGump/InfoGumps - alle finestre del server, InfoTile - a terra/statico.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Informazioni su di te dalla sceneggiatura: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- object=self - proprio carattere.
- Il testo viene inviato al giornale. Info non ha una stringa di ritorno.

```csharp
UO.Info("self");
```

### 2. Controllare Oggetto con nome - Funzione script

**Parametri e flusso di esecuzione:**

- il petto deve essere specificato tramite AddObject; Questo è serial del petto.
- Exists impedisce di richiedere informazioni su un oggetto mancante.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("chest")))
    {
        UO.Info("chest");
    }
    else
    {
        UO.Print("Chest is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Ultimo target e lettura separata type - classe scenario

**Parametri e flusso di esecuzione:**

- Info() in questa procedura seleziona lasttarget.
- GetGraphic restituisce separatamente il numerico graphic/type. Info stesso non restituisce nulla.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            UO.Info();
            var graphic = UO.GetGraphic("lasttarget");
            UO.Print(UO.Int2Hex(graphic));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
