[Українська](API-UO-DropHere) · [Русский](RU-API-UO-DropHere) · [English](EN-API-UO-DropHere) · [Deutsch](DE-API-UO-DropHere) · [Français](FR-API-UO-DropHere) · [Italiano](IT-API-UO-DropHere) · [Español](ES-API-UO-DropHere) · [繁體中文](ZH-TW-API-UO-DropHere) · [日本語](JA-API-UO-DropHere) · [한국어](KO-API-UO-DropHere)

# UO.DropHere

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.DropHere(object? arg0);
```

Trasferisce l'intero oggetto/pila specificato a terra nel punto attuale del personaggio.

## Parametri

- `object` — Numero di serie di un oggetto/carattere specifico: numero, stringa esadecimale/decimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nome salvato AddObject. Questo non è type. L'oggetto deve essere caricato; controllare Exists prima dell'azione.

## Valore restituito

int 1 — la richiesta di trasferimento è stata accettata dal cliente; 0 - non completato. Questa non è serial o la conferma del server.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

## Comportamento

- Un modulo è stato registrato esattamente con un argomento. Per parte dello stack, usa Drop(item,count) o MoveItem.
- X/Y/Z vengono presi dal personaggio durante la chiamata. Non è richiesto alcun DragItem precedente.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Lancia un oggetto noto: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- object - serial, sostituisci con reale.
- L'intero stack viene trasferito al personaggio.

```csharp
var ok = UO.DropHere(0x40001234);
```

### 2. Utilizza nome salvato - Funzione script

**Parametri e flusso di esecuzione:**

- il bottino è specificato tramite AddObject.
- Exists controlla la disponibilità anziché l'autorizzazione del server per la migrazione.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("loot")))
    {
        var ok = UO.DropHere("loot");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Gestire gli errori del client: classe di script

**Parametri e flusso di esecuzione:**

- ok — int 1/0.
- Per confermare il risultato del server, controlla separatamente la posizione e il contenitore dell'articolo.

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
        var ok = UO.DropHere("loot");
        if (Truth(ok == 0))
        {
            UO.Print("Drop request was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
