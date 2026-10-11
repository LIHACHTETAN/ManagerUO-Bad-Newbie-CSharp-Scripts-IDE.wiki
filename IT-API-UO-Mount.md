[Українська](API-UO-Mount) · [Русский](RU-API-UO-Mount) · [English](EN-API-UO-Mount) · [Deutsch](DE-API-UO-Mount) · [Français](FR-API-UO-Mount) · [Italiano](IT-API-UO-Mount) · [Español](ES-API-UO-Mount) · [繁體中文](ZH-TW-API-UO-Mount) · [日本語](JA-API-UO-Mount) · [한국어](KO-API-UO-Mount)

# UO.Mount

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.Mount();
void UO.Mount(object? arg0);
```

Richieste di montare la montatura/oggetto selezionato.

## Parametri

- `mount` - Obiettivi serial opzionali. Senza argomento, viene preso LastTarget. Questo è ID, non graphic/type. Un live mobile deve essere caricato e non più lontano di una cella; l'oggetto deve essere nell'inventario del personaggio (ad esempio, una cavalcatura eterea). Un oggetto arbitrario nell'inventario non diventa montabile: lo decide il server.

## Valore restituito

void - nessun valore restituito. Chiama come una linea separata, non confrontare il risultato con 1/true. Controlla il livello 25 dopo che il server ha risposto.

## Comportamento

- Il comando invia una richiesta per utilizzare l'oggetto protocollo UO (0x06), senza emulazione del mouse. Ignora il comune gestore double-click dell'interfaccia: in modalità guerra, la richiesta non viene sostituita da un attacco.
- Lo stato della montatura viene letto dal layer 25. Cambia dopo i dati del server; il rientro dal comando non conferma il completamento dell'atterraggio/discesa.
- Le richieste ripetute di montaggio/smontaggio vengono temporaneamente unite: nessuna nuova richiesta viene inviata finché non sono trascorsi un cambio di livello, un cambio di carattere o 5 secondi. Ciò protegge dalla duplicazione tra gli script.
- Se il personaggio è assente, fuori gioco o per un personaggio morto, la richiesta non viene inviata. Le regole finali per proprietà, disponibilità e posti a sedere sono determinate dal server.
- Se il personaggio è già montato, il bersaglio è 0/self, distrutto, morto o non disponibile nelle condizioni specificate, la richiesta non viene inviata. L'oggetto a terra viene respinto.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Atterraggio su lasttarget senza parametri - script diretto

**Parametri e flusso di esecuzione:**

- Nessun argomento: viene utilizzato LastTarget. Print non conferma il consenso del server.

```csharp
if (Truth(UO.GetSerial("lasttarget") == "0x00000000"))
{
    UO.Print("Mount target not selected");
    return null;
}
UO.Mount();
UO.Print("Mount request processed locally");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Passa ID esplicito e controlla la funzione layer - script

**Parametri e flusso di esecuzione:**

- mount=target, il numero 25 si riferisce al livello di carattere personalizzato. Se già in sella non è necessaria una nuova richiesta.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(target == "0x00000000"))
    {
        return null;
    }

    if (Truth(UO.ObjAtLayer(25) == 0))
    {
        UO.Mount(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione completa con attesa limitata - Classe di script

**Parametri e flusso di esecuzione:**

- bersaglio - bersagli ID. Una richiesta, poi fino a 20 attende 50 ms. true/false restituisce il nostro helper, UO.Mount stesso restituisce Unit.
- false significa che il livello non è apparso durante questo periodo; è ancora possibile una risposta tardiva del server.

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
        var mounted = await TryMount("lasttarget");
        UO.Print("Mounted within one second: " + Convert.ToString(mounted));
        return null;
    }

    async Task<dynamic> TryMount(dynamic target)
    {
        if (Truth(UO.ObjAtLayer(25) != 0))
        {
            return true;
        }

        if (Truth(target == "0x00000000"))
        {
            return false;
        }

        UO.Mount(target);
        var attempts = 0;
        while (Truth(attempts < 20))
        {
            if (Truth(UO.ObjAtLayer(25) != 0))
            {
                return true;
            }

            await Delay(50);
            attempts = attempts + 1;
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
