[Українська](API-UO-GetMobile) · [Русский](RU-API-UO-GetMobile) · [English](EN-API-UO-GetMobile) · [Deutsch](DE-API-UO-GetMobile) · [Français](FR-API-UO-GetMobile) · [Italiano](IT-API-UO-GetMobile) · [Español](ES-API-UO-GetMobile) · [繁體中文](ZH-TW-API-UO-GetMobile) · [日本語](JA-API-UO-GetMobile) · [한국어](KO-API-UO-GetMobile)

# UO.GetMobile

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetMobile(object? arg0);
```

Raccoglie un record compatto di proprietà una per una ID.

## Parametri

- `ID` — Seriale/ID di un oggetto specifico: int, stringa decimale/esadecimale o set alias self, backpack, lasttarget, lastobject o nome AddObject. Questo non è graphic/type.

## Valore restituito

Matrice di campi 9: [0] int serial, [1] string nome, [2] int X, [3] int Y, [4] int Z, [5] int HP, [6] int MaxHP, [7] int notorietà, [8] int direzione 0..7. Per lo sconosciuto ID l'array ha anche campi 9: il ID passato è memorizzato, il nome è vuoto, le proprietà numeriche non disponibili sono 0. Questo non è un record Pascal completo di TMobile.

## Comportamento

- Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server.
- Array - array con indici a partire da 0. Salvalo in var, controlla ArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire.
- Avere nove campi non conferma l'esistenza del personaggio; utilizzare Exists. Il comando stesso non verifica che ID appartenga a Mobile. Potrebbero essere restituiti il ​​nome/le coordinate dell'elemento e le proprietà di zero caratteri.
- HP/MaxHP di un altro personaggio dipende dalla scala inviata dal server. Z è l'altezza, non il livello dell'attrezzatura.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Leggi il nome e la salute del tuo personaggio: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- ID=self. [1] è il nome, [5]/[6] sono l'attuale e massimo HP, non Mana.
- L'array ha nove campi fissi. Nome vuoto e 0/0 sono possibili prima di entrare nel mondo.

```csharp
var mobile = UO.GetMobile("self");
UO.Print(mobile[1] + ": " + Convert.ToString(mobile[5]) + "/" + Convert.ToString(mobile[6]));
```

### 2. Leggere le coordinate del carattere selezionato - funzione script

**Parametri e flusso di esecuzione:**

- lasttarget dovrebbe puntare al personaggio. [2]/[3]/[4] - X/Y/Z del mondo.
- Innanzitutto viene verificata la presenza dell'oggetto. Se il bersaglio è un oggetto nella borsa, le coordinate si riferiscono al suo gump.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        var mobile = UO.GetMobile(target);
        UO.Print(Convert.ToString(mobile[2]) + "," + Convert.ToString(mobile[3]) + "," + Convert.ToString(mobile[4]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Controlla lo stato della classe di script Mobile selezionata

**Parametri e flusso di esecuzione:**

- [7] - significa notorietà, [8] - direzione 0..7. Nessun campo è type.
- Il comando legge i dati conosciuti, non dirige il personaggio né cambia la modalità di combattimento.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(target)))
        {
            var mobile = UO.GetMobile(target);
            UO.Print("Notoriety: " + Convert.ToString(mobile[7]));
            UO.Print("Direction: " + Convert.ToString(mobile[8]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
