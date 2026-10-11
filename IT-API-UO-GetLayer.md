[Українська](API-UO-GetLayer) · [Русский](RU-API-UO-GetLayer) · [English](EN-API-UO-GetLayer) · [Deutsch](DE-API-UO-GetLayer) · [Français](FR-API-UO-GetLayer) · [Italiano](IT-API-UO-GetLayer) · [Español](ES-API-UO-GetLayer) · [繁體中文](ZH-TW-API-UO-GetLayer) · [日本語](JA-API-UO-GetLayer) · [한국어](KO-API-UO-GetLayer)

# UO.GetLayer

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
string UO.GetLayer();
string UO.GetLayer(object? arg0);
```

## Parametri

- `id` — Numero di serie di un oggetto specifico o un alias risolvibile, ad esempio "self", "backpack", "lasttarget" o il nome salvato da AddObject. Il grafico/type non viene trasferito qui. La forma senza argomenti utilizza self.

## Valore restituito

string è il nome del livello, come "Rhand", "Lhand", "Hat", "Bpack" o "Mount". Viene restituito il primo nome canonico per il numero del livello, quindi Casco viene restituito come "Hat" e Backpack come "Bpack". Livello 0, oggetto sconosciuto o self danno "Non valido". Un numero sconosciuto diverso da zero viene formattato come "0xNN". Non è serial, non graphic e non è l'altezza Z.

## Comportamento

- Il comando legge i dati locali del client. Non invia target e non modifica l'oggetto sul server.
- Il numero 0 può essere un valore di dati valido. Verifica l'assenza di un oggetto tramite Exists(serial) e non solo tramite il valore della sua proprietà.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Determina il livello di un oggetto nella mano destra: script diretto

**Parametri e flusso di esecuzione:**

- ObjAtLayer("Rhand") seleziona un elemento sulla mano destra; 0 significa slot vuoto.
- GetLayer riceve serial dell'oggetto trovato e restituisce la stringa "Rhand".

```csharp
object? item = UO.ObjAtLayer("Rhand");
if (item is string serial)
{
    var layer = UO.GetLayer(serial);
    UO.Print(layer);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Controlla il nome del livello dello zaino - Funzione script

**Parametri e flusso di esecuzione:**

- id="backpack" — serial dello zaino del personaggio attuale.
- Viene selezionato il nome canonico Bpack, non l'alias Backpack.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var layer = UO.GetLayer("backpack");
    if (Truth(layer == "Bpack"))
    {
        UO.Print("Player backpack layer");
    }
    else
    {
        UO.Print("Layer: " + layer);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Gestire la mancanza di attrezzature - Classe di script

**Parametri e flusso di esecuzione:**

- lastobject deve essere un alias effettivo dell'elemento.
- Non valido significa livello zero. Ciò di per sé non prova la mancanza dell'oggetto: anche l'oggetto nella borsa non è equipaggiato.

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
        var layer = UO.GetLayer("lastobject");
        if (Truth(layer == "Invalid"))
        {
            UO.Print("No equipment layer");
        }
        else
        {
            UO.Print("Equipment layer: " + layer);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
