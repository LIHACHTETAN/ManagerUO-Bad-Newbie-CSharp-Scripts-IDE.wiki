[Українська](API-UO-IsHouse) · [Русский](RU-API-UO-IsHouse) · [English](EN-API-UO-IsHouse) · [Deutsch](DE-API-UO-IsHouse) · [Français](FR-API-UO-IsHouse) · [Italiano](IT-API-UO-IsHouse) · [Español](ES-API-UO-IsHouse) · [繁體中文](ZH-TW-API-UO-IsHouse) · [日本語](JA-API-UO-IsHouse) · [한국어](KO-API-UO-IsHouse)

# UO.IsHouse

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.IsHouse(object? arg0);
```

Controlla il multi flag per un oggetto caricato: una casa, una nave o un'altra struttura multi-tile.

## Parametri

- `ObjID` — Obbligatorio serial/ID di un oggetto specifico: int, stringa esadecimale o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre alcuna nuova destinazione.

## Valore restituito

int 1: un elemento con l'attributo IsMulti. int 0 - oggetto normale, oggetto mobile, sconosciuto o remoto. Il nome non limita il risultato alle case: una nave può anche dare 1. La squadra non restituisce il proprietario di casa, regione o zona.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

## Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo UO.Wait o altra azione, l'oggetto e i suoi flag potrebbero cambiare.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Controlla il design selezionato - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- target dovrebbe contenere il serial dell'oggetto multiplo, non il graphic del singolo muro.
- 1 significa classe multi; Ciò non è la prova che la struttura sia un edificio residenziale.

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.IsHouse(target)))
{
    UO.Print("Loaded multi structure");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Separare il multi dall'elemento normale: funzione dello script

**Parametri e flusso di esecuzione:**

- Innanzitutto viene verificata la presenza, quindi mobile viene eliminato.
- Uno zero senza Exists potrebbe significare nessun oggetto, piuttosto che un oggetto ordinario.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        if (Truth(UO.IsNPC(target) == 0))
        {
            if (Truth(UO.IsHouse(target)))
            {
                UO.Print("Multi");
            }
            else
            {
                UO.Print("Ordinary item");
            }
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Non confondere la posizione del personaggio con la classe oggetto casa - scenario

**Parametri e flusso di esecuzione:**

- self è mobile, quindi il primo risultato è 0 anche all'interno della casa.
- Per testare un costrutto, passa il proprio serial; la squadra non sta cercando una casa attorno al personaggio.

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
        var selfIsMulti = UO.IsHouse("self");
        var selectedIsMulti = UO.IsHouse("lasttarget");
        UO.Print("Self: " + Convert.ToString(selfIsMulti));
        UO.Print("Selected object: " + Convert.ToString(selectedIsMulti));
        return null;
    }
}
```
