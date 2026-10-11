[Українська](API-UO-ContainerOf) · [Русский](RU-API-UO-ContainerOf) · [English](EN-API-UO-ContainerOf) · [Deutsch](DE-API-UO-ContainerOf) · [Français](FR-API-UO-ContainerOf) · [Italiano](IT-API-UO-ContainerOf) · [Español](ES-API-UO-ContainerOf) · [繁體中文](ZH-TW-API-UO-ContainerOf) · [日本語](JA-API-UO-ContainerOf) · [한국어](KO-API-UO-ContainerOf)

# UO.ContainerOf

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
string UO.ContainerOf(object? arg0);
```

Legge il genitore immediato dell'elemento.

## Parametri

- `name` — Seriale/ID di un oggetto specifico: int, stringa decimale/esadecimale o set alias self, backpack, lasttarget, lastobject o nome AddObject. Questo non è graphic/type.

## Valore restituito

string della forma "0x40001234" - serial del proprietario del contenitore/carattere. Per un oggetto a terra è "0x00000000" o "0xFFFFFFFF". Per nome/oggetto sconosciuto o cellulare - "0x00000000". Non è il graphic del contenitore, non il ID dell'oggetto stesso e non il proprietario principale del sacchetto nidificato.

## Comportamento

- Viene letto il campo Contenitore di un elemento locale, senza attraversamento ricorsivo e chiamando il server. Controlla Exists prima di interpretare un risultato nullo. Ground utilizza due rappresentazioni valide.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Scopri il contenitore di un oggetto: script diretto

**Parametri e flusso di esecuzione:**

- l'elemento è serial dello stack trovato. type=0x0EED viene trasmesso solo da FindType.
- parent denota lo zaino vero e proprio, non il carattere che contiene lo zaino.

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var parent = UO.ContainerOf(item);
    UO.Print(Convert.ToString(parent));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Scopri il proprietario dello zaino - funzione script

**Parametri e flusso di esecuzione:**

- L'argomento è lo zaino stesso.
- Il genitore dello zaino equipaggiato sarà il serial del personaggio.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bag = UO.GetSerial("backpack");
    if (Truth(UO.Exists(bag)))
    {
        UO.Print(Convert.ToString(UO.ContainerOf(bag)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Controlla l'oggetto a terra - Classe di script

**Parametri e flusso di esecuzione:**

- GetContent("ground") fornisce ID oggetti all'esterno dei contenitori.
- Entrambe le rappresentazioni della terra sono valide. Un genitore null senza Exists non è sufficiente per dedurre la posizione di un elemento.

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
        var items = UO.GetContent("ground");
        if (Truth(ArrayLength(items) > 0))
        {
            var item = items[0];
            if (Truth(UO.Exists(item)))
            {
                UO.Print(Convert.ToString(UO.ContainerOf(item)));
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
