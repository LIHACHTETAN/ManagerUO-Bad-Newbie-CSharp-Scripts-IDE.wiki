[Українська](API-UO-GetZ) · [Русский](RU-API-UO-GetZ) · [English](EN-API-UO-GetZ) · [Deutsch](DE-API-UO-GetZ) · [Français](FR-API-UO-GetZ) · [Italiano](IT-API-UO-GetZ) · [Español](ES-API-UO-GetZ) · [繁體中文](ZH-TW-API-UO-GetZ) · [日本語](JA-API-UO-GetZ) · [한국어](KO-API-UO-GetZ)

# UO.GetZ

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.GetZ();
int UO.GetZ(object? arg0);
```

Legge il campo Z dell'oggetto caricato o del carattere corrente.

## Parametri

- `id` è il Serial/ID dell'oggetto, non graphic/type. Numero, stringa esadecimale, nome standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nome AddObject. L'alias deve essere impostato; l'esistenza è controllata da Exists. La forma registrata senza argomenti utilizza self.
- `ObjID` è il Serial/ID dell'oggetto, non graphic/type. Numero, stringa esadecimale, nome standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nome AddObject. L'alias deve essere impostato; l'esistenza è controllata da Exists. La forma registrata senza argomenti utilizza self.

## Valore restituito

int è l'altezza di Z. Per un oggetto sconosciuto, viene restituito 0. Anche lo zero è una coordinata valida. L'altezza può essere negativa; Questo non è un livello di attrezzatura o un indice statico.

## Comportamento

- Vengono letti gli ultimi dati già noti al client; la richiesta di aggiornamento non viene inviata al server.
- Un oggetto sconosciuto e una proprietà non ancora recuperata possono avere un valore nullo/vuoto. Controlla Exists e le condizioni di una particolare azione.
- Per un personaggio o un oggetto a terra, questa è la coordinata del mondo. L'oggetto all'interno del contenitore ha una posizione X/Y all'interno del gump; il comando non li traduce nelle coordinate mondiali del proprietario.
- Viene letta la coordinata corrente dell'oggetto. I passaggi in attesa di conferma non vengono convertiti in calcoli di percorso da questo comando.

## Esempio .csx

```csharp
int z = UO.GetZ();
UO.Print($"Z = {z}");
```

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Leggi le tue coordinate - script diretto

**Parametri e flusso di esecuzione:**

- La forma senza argomento seleziona self, il carattere corrente.
- la posizione contiene l'altezza di Z, non serial.

```csharp
var position = UO.GetZ();
UO.Print("Z: " + Convert.ToString(position));
```

### 2. Confronta con il carattere selezionato - funzione script

**Parametri e flusso di esecuzione:**

- lasttarget dovrebbe puntare al personaggio o all'oggetto caricato a terra.
- delta: differenza lungo un asse. Non è la lunghezza del percorso; il valore potrebbe essere negativo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetZ(other) - UO.GetZ();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Ricorda il punto e confronta più tardi: classe di script

**Parametri e flusso di esecuzione:**

- id="self" è una forma esplicita di selezione dei caratteri. UO.Wait=500 millisecondi.
- Il confronto mostra la variazione solo nell'asse Z. Le modifiche nell'altro asse o nella rotazione non vengono qui prese in considerazione.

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
        var before = UO.GetZ("self");
        await Delay(500);
        var after = UO.GetZ("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
