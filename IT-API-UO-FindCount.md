[Українська](API-UO-FindCount) · [Русский](RU-API-UO-FindCount) · [English](EN-API-UO-FindCount) · [Deutsch](DE-API-UO-FindCount) · [Français](FR-API-UO-FindCount) · [Italiano](IT-API-UO-FindCount) · [Español](ES-API-UO-FindCount) · [繁體中文](ZH-TW-API-UO-FindCount) · [日本語](JA-API-UO-FindCount) · [한국어](KO-API-UO-FindCount)

# UO.FindCount

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.FindCount();
int UO.FindCount(object? arg0);
```

Legge il numero di uno nello stack specificato se viene passato ID. La forma senza argomenti mantiene un significato separato: il numero di oggetti dell'ultima ricerca.

## Parametri

- `id` — Seriale/ID di un oggetto specifico: int, stringa decimale/esadecimale o set alias self, backpack, lasttarget, lastobject o nome AddObject. Questo non è graphic/type. Argomento facoltativo. Quando viene passato ID, viene letto l'importo corrente di questo particolare articolo. L'alias finditem seleziona esplicitamente il primo risultato della ricerca. Senza argomenti, viene restituito il numero di oggetti trovati.

## Valore restituito

int: FindCount(id) — numero di unità nello stack specificato (Amount); un singolo elemento normale dà 1, un oggetto sconosciuto/rimosso, un alias errato o Mobile dà 0. FindCount() senza ID è il numero di oggetti nell'ultima ricerca: uno stack è considerato un oggetto indipendentemente dalla quantità. Ad esempio, tre pile di 20, 50 e 100: FindCount()=3, FindCount(ID della seconda pila)=50, FindFullQuantity()=170.

## Comportamento

- FindCount(id) equivale a leggere GetQuantity(id), non attiva una ricerca e non modifica FindItem/FindCount()/FindFullQuantity/GetFoundItems.
- ID significa serial di un particolare articolo, non type. La variazione della quantità si rifletterà la prossima volta che viene chiamato FindCount(id). La quantità nell'articolo rimosso è 0; non cerca automaticamente un altro stack.
- La compatibilità originale senza argomenti viene preservata: FindCount() conta gli oggetti. FindQuantity() legge uno stack trovato, FindFullQuantity() somma le unità dell'ultima ricerca.
- I dati appartengono all'ultima ricerca normale di questo script. FindType con argomenti 1–5, FindTypeEx, Count/CountEx/CountGround sostituiscono i risultati. Non sono necessari comandi avanzati di caratteri filtrati per modificare questa istantanea.
- Una nuova ricerca senza corrispondenze cancella FindItem, FindCount e FindFullQuantity e cancella GetFoundItems. La sola lettura di un risultato non attiva una nuova ricerca.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Quantità in uno stack specifico per ID - script diretto

**Parametri e flusso di esecuzione:**

- id=0x40001234 è un esempio di uno stack serial. Sostituisci il ID dell'articolo con il tuo.
- Uno stack di unità 50 restituirà 50; elemento singolo - 1; sconosciuto ID - 0.

```csharp
var amount = UO.FindCount("0x40001234");
UO.Print("Units: " + Convert.ToString(amount));
```

### 2. Trova un articolo e leggi la sua quantità - funzione script

**Parametri e flusso di esecuzione:**

- FindType riceve type oro 0x0EED, qualsiasi hue=-1, area backpack e restituisce serial.
- L'elemento restituito serial viene passato a FindCount. type 0x0EED stesso non può essere trasferito qui.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var units = UO.FindCount(item);
        UO.Print(Convert.ToString(units));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. La quantità nell'ultimo target e nel nome salvato è la classe dello scenario

**Parametri e flusso di esecuzione:**

- lasttarget deve indicare un oggetto. AddObject memorizza questo serial sotto il nome selezionato_stack.
- FindCount risolve il nome in ID e legge l'importo. Se viene selezionato un carattere di destinazione, viene restituito 0.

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
        var item = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(item)))
        {
            UO.AddObject("selected_stack", item);
            UO.Print(Convert.ToString(UO.FindCount("selected_stack")));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Misura i risultati della ricerca sull'oro: script diretto

**Parametri e flusso di esecuzione:**

- type=0x0EED – oro; colore=-1 — qualsiasi hue; backpack - solo il contenuto diretto dello zaino in questo formato FindType.
- int — numero di elementi/caratteri trovati, 0 senza corrispondenze. Una pila di unità 1000 conta come un oggetto. Questa non è una somma di unità; richiede FindFullQuantity.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindCount();
UO.Print(Convert.ToString(value));
```

### 5. Confronta elementi e unità - Funzione script

**Parametri e flusso di esecuzione:**

- Tutte e quattro le letture appartengono a una ricerca finché non viene richiamata un'altra ricerca nel mezzo.
- Ad esempio, due pile di 50: Oggetti=2, Prima pila=50, Tutte le unità=100; Il primo ID contiene l'unico ID di uno stack.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 6. Salva il risultato fino alla ricerca successiva - classe di script

**Parametri e flusso di esecuzione:**

- Il primo type è oro, il secondo 0x0F7A è un tipo separato di reagente. La nuova squadra cambia l'inquadratura complessiva.
- salvato rimane il numero della prima ricerca. La seconda lettura si applica al reagente anche se non c'è corrispondenza.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindCount();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindCount()));
        return null;
    }
}
```
